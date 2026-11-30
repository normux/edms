# 3.1. Контракты портов ядра

Каждый порт описан по одной схеме. Общие соглашения, действующие для всех портов, вынесены в раздел 0, чтобы не повторять их пятнадцать раз. Как порты обмена и подписи связаны в работающую систему (зоны, потоки, очереди, канонический пакет `ExchangeEnvelope`, безопасность) — в [документе 3.2](03-integration-architecture.md).

## 0. Общие соглашения

| Элемент | Правило |
|---|---|
| Транспорт | Синхронные операции — REST/JSON (OpenAPI 3.1), таймаут ≤ 5 с. Долгие операции — команда в шину (AsyncAPI) + событие-ответ. Адаптер решает, что внутри; ядро видит только контракт |
| Идентификаторы | Ядро передаёт `operationId` (UUID) в каждой команде. Адаптер обязан вернуть тот же результат на повтор с тем же `operationId` в течение ≥ 7 дней |
| Корреляция | `correlationId` сквозной от действия пользователя через ядро до адаптера; попадает в логи и аудит |
| Версия | Заголовок `X-Port-Version: <major>.<minor>`; ядро поддерживает две мажорные версии; адаптер объявляет поддерживаемые в `health()` |
| `health()` | Обязательна у всех адаптеров: `{status: UP\|DEGRADED\|DOWN, versions[], lastSuccessAt, details}`; студия показывает, алертинг читает |
| Ошибки | `{code, message, retryable: bool, details}`; `retryable=true` → ядро повторяет с экспоненциальной задержкой до 24 ч, затем очередь ручного разбора; `false` → операция завершается с ошибкой в карточке и задачей ответственному |
| Область действия | Экземпляр адаптера привязан к набору узлов (`scopeUnits[]`) и/или юрлиц; ядро выбирает адаптер по узлу документа/субъекта; при отсутствии — адаптер по умолчанию |
| Безопасность | mTLS между ядром и сателлитом (ENT); адаптер не получает прав на ядро шире своего порта; секреты адаптера — в secret-хранилище сателлита |
| Данные | Адаптер не хранит содержимое документов дольше, чем нужно для операции; каноническая модель — единственный формат на границе. Для портов обмена (`IntakePort`, `DeliveryPort`, `ExternalControlPort`) это `ExchangeEnvelope` (документ 3.2, п. 3.2.6); файлы передаются ссылками с хэшами, не по шине |
| Возможности | Адаптер объявляет `capabilities` в `health()`: поддерживаемые квитанции, отмена, идемпотентный приём, поиск статуса, лимиты размера, требования к подписи. Ядро и UI ветвятся по возможностям, а не по имени адаптера |
| Неопределённый исход | Таймаут после отправки во внешнюю систему → `UNKNOWN_OUTCOME` и сверка по нашему идентификатору; повтор только при подтверждённом «не получено»; сверка невозможна → `NEEDS_DECISION` (документ 3.2, ГД5) |
| Контракт-тесты | Набор обязательных тестов на каждый порт в CI; адаптер не публикуется в каталоге студии, пока не проходит их |

Обозначения в таблицах: **К→А** — операция ядра к адаптеру; **А→К** — вызов или событие адаптера в ядро.

---

## 1. `IdentityPort` — учётные записи и атрибуты людей

| Элемент | Контракт |
|---|---|
| Назначение | Привести внешние учётные записи к `Person` + аккаунту Keycloak; аутентификация остаётся за Keycloak |
| К→А | `fullExport(cursor?)` постранично для первичной сверки; `lookup(personKey)`; `health()` |
| А→К | `upsertPersons(batch)` с `sourceId`, `revision`; `deactivatePersons(batch, reason)`; события `PersonCreated`, `PersonUpdated`, `PersonDeactivated`, `PersonReactivated`, `SyncRunCompleted{created, updated, deactivated, quarantined}` |
| Каноническая модель | `IdentityPerson{externalId, personKey{employeeId?, email?}, username, fullName{given, family, middle?}, email, phone?, isActive, groups[]?, attributes{}, unitHint?, titleHint?, managerHint?}` |
| `personKey` | Сопоставление: `externalId` того же адаптера → `employeeId` → `email` → ручное подтверждение; по ФИО автоматически никогда |
| Область действия | Один экземпляр на домен/источник; `unitHint` по умолчанию из настроек экземпляра (домен → филиал) |
| Режим отказа | Вход пользователей не зависит от порта (Keycloak федерация); синхронизация ставится на повтор; через 24 ч — предупреждение; данные людей остаются последними известными |
| Идемпотентность | `revision` монотонна на источник; меньшая `revision` игнорируется |
| Карантин | > 20 % изменений за проход или > N деактиваций → остановка, подтверждение администратора |
| Конфликты | Поля из адаптера защищены от ручной правки и помечены источником; поле `email` пустое → предупреждение, уведомления не уходят |
| Адаптер по умолчанию `LocalAccounts` | Создание через UI/CSV вызывает `upsertPersons`; учётная запись в Keycloak через Admin API; приглашение по email; тот же контракт, что у `Ldap` |
| Контракт-тесты | Повтор `upsertPersons` с той же `revision` не создаёт дубль; деактивация не удаляет `Person`; смена `username` при том же `externalId` не создаёт нового; карантин срабатывает на 21 % |

---

## 2. `HrPort` — оргструктура, должности, назначения, отсутствия

| Элемент | Контракт |
|---|---|
| Назначение | Мастер-данные структуры и кадровых событий по узлам своей области действия |
| К→А | `fullExport(cursor?)`; `health()` |
| А→К | `upsertUnits(batch)`, `upsertPositions(batch)`, `upsertAssignments(batch)`, `upsertAbsences(batch)` с `sourceId`, `revision`; события `HireEvent`, `TransferEvent`, `DismissalEvent`, `AbsenceStarted`, `AbsenceEnded`, `UnitReorganized{from[], to, kind: MERGE\|SPLIT\|RENAME\|MOVE}` |
| Каноническая модель | `HrUnit{externalId, parentExternalId?, name, code?, type?, validFrom, validTo?}`, `HrPosition{externalId, unitExternalId, title, isHead, rank?}`, `HrAssignment{personKey, positionExternalId, type: PRIMARY\|SECONDARY\|ACTING, from, to?}`, `HrAbsence{personKey, from, to, kind: VACATION\|SICK\|TRIP\|OTHER, substitutePersonKey?}` |
| Область действия | Экземпляр — мастер только для узлов из `scopeUnits[]`; узлы вне области не трогает, даже если присылает |
| Режим отказа | Очередь событий 24 ч; ядро работает на последних данных; затем предупреждение |
| Идемпотентность | `revision` на источник; `externalId` стабилен |
| Карантин | > 20 % изменений за проход |
| Конфликты | Поля из адаптера защищены от ручной правки; ручные поля (роли, кураторство, точки регистрации) адаптер не перезаписывает; реорганизация применяется через мастер переноса, а не автоматически, если затронуты документы |
| Адаптер по умолчанию `ManualHr` | Редактор оргструктуры и CSV-импорт вызывают те же `upsert*`; `scopeUnits` = все узлы, не покрытые другими адаптерами |
| Контракт-тесты | Перенос узла меняет `path` всего поддерева; увольнение закрывает `Assignment` и не удаляет `Person`; `upsertAbsences` создаёт `Substitution` только при `substitution.from_hr`; узел вне `scopeUnits` отвергается с кодом `OUT_OF_SCOPE` |

---

## 3. `CalendarPort` — производственный календарь

| Элемент | Контракт |
|---|---|
| Назначение | Выходные, праздники, перенесённые и сокращённые дни, рабочие часы по региону для расчёта сроков |
| К→А | `getCalendar(regionCode, year)`; `health()` |
| А→К | `upsertCalendar(regionCode, year, days[])`; событие `CalendarChanged{regionCode, year, changedDates[]}` |
| Каноническая модель | `CalendarDay{date, kind: WORKING\|WEEKEND\|HOLIDAY\|SHORTENED\|TRANSFERRED_WORKING, workingHours?: {from, to}, note?}` |
| Область действия | `regionCode` привязывается к точкам регистрации / юрлицам в настройках; один регион может обслуживаться одним адаптером |
| Режим отказа | Ядро хранит полную копию календаря; при недоступности адаптера использует её; если года нет в копии — правило по умолчанию (сб, вс выходные) с предупреждением «календарь не загружен» |
| Идемпотентность | Полная замена года по `regionCode`; частичные правки — через `changedDates` |
| Конфликты | Изменение прошедших дат запрещено; изменение будущих дат вызывает пересчёт **не наступивших** сроков с уведомлением владельцам поручений; наступившие не трогаются |
| Адаптер по умолчанию `BuiltInCalendar` | Шаблоны популярных регионов в поставке (обновляются релизом) + ручное редактирование в студии через `upsertCalendar` |
| Контракт-тесты | Срок «5 рабочих дней» через праздник сдвигается корректно; `SHORTENED` не меняет счёт дней; изменение будущего праздника пересчитывает срок открытого поручения и не трогает закрытого |

---

## 4. `CounterpartyPort` — справочник корреспондентов

| Элемент | Контракт |
|---|---|
| Назначение | Поиск, обогащение и проверка контрагентов (юрлица, органы, физлица) |
| К→А | `search(query{name?, taxId?, registrationNumber?, country?}, limit)`; `enrich(taxId \| externalId)`; `checkStatus(taxId)` → `ACTIVE\|LIQUIDATED\|SUSPENDED\|UNKNOWN`; `health()` |
| А→К | `upsertCounterparties(batch)`; событие `CounterpartyChanged{externalId, changes}` (переименование, ликвидация) |
| Каноническая модель | `Counterparty{externalId, type: LEGAL\|GOV\|INDIVIDUAL, name, shortName?, taxId?, registrationNumber?, addresses[]{kind, text, postalCode?}, contacts[]{kind: EMAIL\|PHONE\|EDO, value, isPrimary}, headName?, status, validAt}` |
| Область действия | По юрлицу (у филиалов в разных странах — разные реестры); адаптер ЭДО-оператора даёт `EDO`-контакты |
| Режим отказа | Поиск падает обратно на локальный справочник; обогащение откладывается; регистрация не блокируется |
| Идемпотентность | `enrich` детерминирован по `taxId + validAt` |
| Конфликты | Локальная запись имеет приоритет для контактов, введённых вручную; внешние поля помечены источником и датой; дедупликация по `taxId` с предложением слить |
| ПДн | Для `INDIVIDUAL` адаптер не вызывается без явного согласия в настройках юрлица |
| Адаптер по умолчанию `LocalDirectory` | Ручной справочник с импортом; `search` по локальной БД; `checkStatus` → `UNKNOWN` |
| Контракт-тесты | Повтор `enrich` не создаёт дубля; переименование не меняет `externalId`; `LIQUIDATED` помечает корреспондента, но не блокирует регистрацию входящих от него |

---

## 5. `IntakePort` — входящий поток до регистрации

| Элемент | Контракт |
|---|---|
| Назначение | Принять документ из любого канала в очередь предрегистрации с исходными данными и подсказками |
| К→А | `acknowledge(intakeId, result: REGISTERED{documentRef} \| REJECTED{reason} \| DUPLICATE{documentRef})` — для каналов с квитированием (ЭДО, госшлюзы); `pull(cursor)` для каналов без push; `health()` |
| А→К | `submitIntake(item)`; события `IntakeReceived`, `IntakeWithdrawn{intakeId, reason}` (отправитель отозвал) |
| Каноническая модель | `IntakeItem{externalId, channel: EMAIL\|EDO\|GOV\|SECURE_MAIL\|PORTAL\|SCANNER\|API\|MANUAL, receivedAt, sender{counterpartyHint, email?, edoId?, name?}, subject?, bodyText?, files[]{name, mime, size, hash, uri}, senderDocNumber?, senderDocDate?, suggestedKind?, suggestedFields{}, requiresReceipt: bool, receiptDeadline?, rawReference}` — представление входящего `ExchangeEnvelope` (соответствие полей — документ 3.2, п. 3.2.6.5). С v1.1 `submitIntake` принимает конверт целиком, включая `messageType` двустороннего обмена (`COUNTERSIGNATURE`, `REJECTION`, `CLARIFICATION_REQUEST`, `REVOCATION_*`) на наши отправки — они маршрутизируются к `Delivery`, а не в очередь предрегистрации |
| Область действия | Экземпляр → точка регистрации (почтовый ящик канцелярии филиала, учётная запись ЭДО юрлица) |
| Режим отказа | Элементы остаются в источнике (почта, ящик оператора) до успешного `submitIntake`; ядро повторяет `pull`; потеря элемента недопустима — адаптер подтверждает источнику только после `201` от ядра |
| Идемпотентность | `externalId` канала уникален; повтор `submitIntake` возвращает существующий `intakeId` |
| Квитирование | Если `requiresReceipt`, ядро обязано вызвать `acknowledge` до `receiptDeadline`; просрочка — алерт регистратору |
| Безопасность | Файлы попадают в карантин и проходят конвейер проверки через `ContentScanPort` (раздел 15) до показа регистратору; `IntakeItem` в статусе `SCANNING` → `READY` / `QUARANTINED`; `rawReference` позволяет вернуться к источнику |
| Адаптер по умолчанию `ManualUpload` + `EmailImap` + `ScanFolder` | `ManualUpload` — ручная загрузка файлов и пакетов ручного обмена в UI ядра с выбором источника, `channel = MANUAL` (документ 3.2, п. 3.2.12); `EmailImap` и `ScanFolder` — IMAP-ящик канцелярии и папка сканера в базовой поставке `channel-gw`; `requiresReceipt=false` |
| Контракт-тесты | Повтор `submitIntake` с тем же `externalId` не создаёт второй элемент; `acknowledge(DUPLICATE)` доходит до адаптера; письмо с 15 вложениями сохраняет все с хэшами; отзыв элемента после регистрации не удаляет документ, а создаёт пометку |

---

## 6. `DeliveryPort` — исходящая доставка

| Элемент | Контракт |
|---|---|
| Назначение | Отправить зарегистрированный документ адресатам и получить юридически значимые квитанции |
| К→А | `send(delivery)`; `cancel(deliveryId)` (если канал позволяет); `getStatus(deliveryId)` (сверка при неопределённом исходе); `quote(delivery)` → стоимость (гибридная почта, если `capabilities.quote`); `countersign(deliveryRef, signatureParts)`, `reject(deliveryRef, reason)`, `requestClarification(deliveryRef, text)` — ответы нашей стороны на входящий двусторонний документ; `offerRevocation(deliveryRef, reason)`, `respondRevocation(deliveryRef, accept: bool, signatureParts?)`; `health()` |
| А→К | События `DeliveryAccepted{deliveryId, channelRef}`, `DeliveryDelivered{deliveryId, deliveredAt, receipt{file?, signature?}}`, `DeliveryRead{deliveryId, readAt}`, `DeliveryRegisteredByAddressee{deliveryId, addresseeRegNumber, addresseeRegDate}`, `DeliveryStatusUpdated{deliveryId, trackStatus, trackNumber?, at}` (гибридная почта), `DeliveryCountersigned{deliveryId, signatureParts}`, `DeliveryClarificationRequested{deliveryId, text}`, `RevocationOffered{deliveryId, reason}`, `RevocationAccepted{deliveryId}`, `RevocationDeclined{deliveryId}`, `DeliveryFailed{deliveryId, code, retryable, reason}`, `DeliveryRejected{deliveryId, reason}` (адресат отказал), `DeliveryOutcomeUnknown{deliveryId}` |
| Каноническая модель | `Delivery{deliveryId, documentRef, legalEntityRef, addressee{counterpartyRef, channelAddress}, files[]{uri, hash, isSigned}, subject, bodyText?, priority, requiresReadReceipt, metadata{regNumber, regDate, docType}}` — представление исходящего `ExchangeEnvelope` (документ 3.2, п. 3.2.6.5); один `Delivery` — один адресат. State-машина и ранги статусов — документ 3.2, п. 3.2.5.3 |
| Область действия | Экземпляр → юрлицо или точка регистрации (учётная запись у оператора, ящик филиала) |
| Режим отказа | Ядро держит очередь отправки; `retryable` — повтор до 24 ч, затем задача регистратору «отправить иначе»; `DELIVERY_FAILED` в карточке документа |
| Идемпотентность | `deliveryId` = `operationId`; повтор `send` не отправляет дважды |
| Квитанции | Файл квитанции и её подпись хранятся как вложение документа с типом `RECEIPT`; дата доставки — юридически значимое поле |
| Статусы ядра | `SENT` после `DeliveryAccepted`; `DELIVERED` после `DeliveryDelivered`; `DELIVERY_FAILED` после `DeliveryFailed(retryable=false)` |
| Адаптер по умолчанию `EmailSmtp` + `ManualDelivery` | SMTP без гарантированной квитанции (`DeliveryAccepted` сразу); `ManualDelivery` — формирует пакет ручного обмена или печатный вариант (`AWAITING_MANUAL_SEND`), регистратор отмечает отправку с реквизитами и подтверждением, ответы и квитанции загружает в доставку («Загрузить ответ») — они проходят ту же state-машину, что события шлюза (документ 3.2, п. 3.2.12) |
| Контракт-тесты | Повторный `send` с тем же `deliveryId` возвращает тот же результат; `DeliveryFailed(retryable=true)` → повтор; `cancel` после `DeliveryDelivered` отвергается; квитанция сохраняется с хэшем; таймаут после отправки → `DeliveryOutcomeUnknown` и `getStatus`, а не повторный `send`; `DeliveryAccepted` после `DeliveryDelivered` не откатывает статус; хэш части, не совпавший с конвертом, → `DeliveryFailed(INTEGRITY_MISMATCH, retryable=false)` |

---

## 7. `SignaturePort` — электронная подпись и штампы времени

| Элемент | Контракт |
|---|---|
| Назначение | Подписание хэшей, проверка подписей, TSA, сведения о сертификатах; ядро не видит ключей |
| К→А | `prepareSign(request)` → `{sessionId, challenge?, uiHint: SIMPLE\|CLIENT_PLUGIN\|CLOUD_CONFIRM\|SERVER_HSM, hash, allowedCertificates[]}`; `sign(sessionId \| request)` → `SignatureResult`; `submitClientSignature(sessionId, cms)` → `SignatureResult` (подпись, сформированная локальным криптопровайдером в браузере, проходит проверки П1–П8 документа 3.2 и усиливается штампом времени); `augment(signatureBlob, targetLevel: T\|LT\|LTA)` → усиленная подпись; `verify(file \| hash, signature)` → `VerificationResult`; `timestamp(hash)` → `TimestampToken`; `getCertificateInfo(subjectRef)`; `sealManifest(manifestHash)` → подпись печатью системы (при `signature.system_seal`); `health()` |
| А→К | События `SignatureCompleted{operationId, result}`, `SignatureFailed{operationId, code, reason}`, `CertificateExpiring{subjectRef, expiresAt}` (за 30/7/1 день) |
| Каноническая модель | `SignRequest{operationId, signerRef, documentRef, hash{alg, value}, fileUri?, format: DETACHED\|PADES\|CADES\|NATIONAL, level: SIMPLE\|QUALIFIED, withTimestamp: bool, reason, location?}`, `SignatureResult{signatureBlob, format, signedAt, certificate{subject, issuer, serial, validFrom, validTo, thumbprint}, timestamp?{tsa, time, token}}`, `VerificationResult{valid: bool, status: VALID\|VALID_REVOKED_LATER\|INVALID\|UNKNOWN, signer, signedAt, level, timestampValid?, certificateStatus: VALID\|EXPIRED\|REVOKED\|UNKNOWN, chain[]{subject, issuer, serial}, revocation{source: OCSP\|CRL, checkedAt, producedAt}, policyChecks[], checkedAt, errors[]}`, `CertificateBinding{personRef, thumbprint, subject, validTo, source: AUTO\|MANUAL, boundBy, boundAt}`; в `SignRequest` с v1.1 — `authorityRef?` (доверенность подписанта) |
| Клиентский коннектор | Адаптер поставляет модуль интерфейса `ClientSigner{detect(), listCertificates(filter), signHash(hash, thumbprint, format)}`; UI ядра работает только с этим интерфейсом (документ 3.2, ЭП1–ЭП7) |
| Область действия | Экземпляр → юрлицо (свой провайдер/HSM); `SimpleSignature` доступен всегда как уровень `SIMPLE` |
| Режим отказа | Подписание откладывается, задача подписанту остаётся, согласование не блокируется; при `withTimestamp` и недоступном TSA подпись **не создаётся**; `verify` при недоступности → `UNKNOWN`, страница QR показывает «проверка временно недоступна», а не «невалидна» |
| Идемпотентность | `operationId`; повторный `sign` возвращает ту же подпись |
| Безопасность | Хэш считает ядро и передаёт адаптеру; файл передаётся только если формат требует встроенной подписи; ключи никогда не покидают провайдера/HSM |
| Адаптер по умолчанию `SimpleSignature` | ПЭП: подтверждение действия аутентифицированным пользователем (пароль/MFA повторно), запись в аудит с хэшем файла, `format=DETACHED`, `level=SIMPLE`; `verify` сверяет хэш и аудит |
| Контракт-тесты | Повтор `sign` с тем же `operationId` → та же подпись; `verify` своей подписи → `valid=true`; подмена одного байта → `valid=false`; истёкший сертификат → `SignatureFailed(CERT_EXPIRED, retryable=false)`; TSA недоступен при `withTimestamp` → подпись не создана; `submitClientSignature` над хэшем, отличным от выданного в `prepareSign`, → `SIG_HASH_MISMATCH`; сертификат без `CertificateBinding` → `CERT_NOT_BOUND`; OCSP и CRL недоступны → `REVOCATION_UNKNOWN(retryable=true)`, подпись не создана; `augment` не меняет подписанное значение; сертификат отозван после штампа времени → `VALID_REVOKED_LATER` |

---

## 8. `RenderPort` — печатные формы, PDF, штампы, QR

| Элемент | Контракт |
|---|---|
| Назначение | Генерация документов из шаблонов, конвертация в PDF, штампы, QR, объединение файлов, предпросмотр |
| К→А | `render(templateRef, data, output: PDF\|PDFA\|DOCX)`; `convert(fileUri, to: PDF\|PDFA)`; `stamp(fileUri, stamps[])`; `merge(fileUris[])`; `renderVisualCopy(originalUri, stamps[], approvalSheet?, qr{url, shortCode}, layoutRef, embedFiles[]?)` → визуализация PDF/A (документ 3.2, ВЗ1–ВЗ8); `validatePdfa(fileUri)` → соответствие уровню PDF/A; `preview(fileUri, page)` → изображение; `validateTemplate(templateRef)` → список плейсхолдеров и ошибок; `health()` |
| А→К | События `RenderCompleted{operationId, fileUri, hash, pages}`, `RenderFailed{operationId, code, reason}` |
| Каноническая модель | `Stamp{kind: REGISTRATION\|SIGNATURE\|QR\|WATERMARK, page: FIRST\|LAST\|ALL\|n, position{anchor, dx, dy}, payload{text?, qrUrl?, image?}}`, `RenderData` — JSON по схеме типа документа + `participants[]`, `signatures[]` |
| Область действия | Общий для инсталляции; шаблоны — по юрлицу |
| Режим отказа | Асинхронно; карточка показывает «формируется»; подписание ждёт готового PDF; при отказе — задача регистратору и возможность загрузить PDF вручную |
| Идемпотентность | `operationId`; результат кэшируется по хэшу входа (`templateRef + templateVersion + data + stamps`) |
| Детерминизм | Один и тот же вход даёт побайтно одинаковый PDF (фиксированные шрифты, метаданные без времени) — иначе хэш подписи не воспроизводим |
| Безопасность | Шаблоны проверяются на макросы и внешние ссылки; `validateTemplate` блокирует неизвестные плейсхолдеры; файлы из внешнего мира рендерятся в изолированном контейнере без сети и только после вердикта `CLEAN`; `Stamp{kind: SIGNATURE}` заполняется из `VerificationResult`, не из полей карточки |
| Адаптер по умолчанию `BuiltInRender` | LibreOffice headless + библиотека шаблонов docx; шрифты в поставке |
| Контракт-тесты | Двойной `render` одного входа → одинаковый хэш; `stamp(QR)` на PDF/A сохраняет PDF/A; `validateTemplate` находит плейсхолдер вне схемы; 50 страниц ≤ 5 с |

---

## 9. `NotificationPort` — уведомления пользователям

| Элемент | Контракт |
|---|---|
| Назначение | Доставить уведомление по каналу, предпочтительному для пользователя, с дедупликацией и дайджестами |
| К→А | `notify(message)`; `notifyBatch(messages[])`; `getDeliveryStatus(messageId)`; `health()` |
| А→К | События `NotificationDelivered{messageId, channel, at}`, `NotificationFailed{messageId, channel, code, retryable}`, `NotificationRead{messageId, at}` (где канал умеет); `UserAction{messageId, action, payload}` — для кнопок «Согласовать» в мессенджере |
| Каноническая модель | `Message{messageId, recipientRef, channel: IN_APP\|EMAIL\|PUSH\|MESSENGER\|SMS, templateRef, locale, data{}, priority: LOW\|NORMAL\|HIGH\|URGENT, dedupKey?, digestGroup?, actions[]?{code, label, url}, expiresAt?}` |
| Область действия | Экземпляр канала на инсталляцию или юрлицо (разные боты/SMS-шлюзы) |
| Режим отказа | Отказ канала → fallback по предпочтениям пользователя (`MESSENGER → EMAIL → IN_APP`); `IN_APP` реализован в ядре и не отказывает |
| Идемпотентность | `dedupKey` подавляет повторы в окне 24 ч; `digestGroup` группирует в дайджест |
| Безопасность | Во внешние каналы не уходит содержание документа: только тема, номер, ссылка; действия из мессенджера требуют подтверждения в системе для `SIGN` и `DECIDE(REJECTED)` |
| Адаптер по умолчанию `InApp` + `Email` | Колокольчик в интерфейсе и SMTP |
| Контракт-тесты | Два `notify` с одним `dedupKey` → одна доставка; `URGENT` обходит дайджест; отказ мессенджера → письмо; `UserAction` без действительной сессии отвергается |

---

## 10. `AiPort` — извлечение, классификация, подсказки

| Элемент | Контракт |
|---|---|
| Назначение | Предложения для человека: извлечь поля из скана, классифицировать вид, резюмировать, предложить адресата/маршрут. Никогда не выполняет действий |
| К→А | `extract(fileUris[], schema)` → `{fields{name: {value, confidence, source{page, bbox}}}}`; `classify(text \| fileUri, taxonomy)` → `[{code, confidence}]`; `summarize(text, maxLen)`; `suggestRouting(documentData)` → `[{addresseeExpr, confidence, rationale}]`; `ocr(fileUri)` → текст с координатами; `health()` |
| А→К | События `AiCompleted{operationId, result}`, `AiFailed{operationId, code}` |
| Каноническая модель | `Suggestion{field, value, confidence: 0..1, source?, rationale?}`; схема извлечения — поля типа документа с типами и справочниками |
| Область действия | На инсталляцию; по юрлицу можно запретить внешние провайдеры (`CloudLlm`) для грифов выше `PUBLIC` |
| Режим отказа | Любой отказ → карточка без подсказок; регистрация не блокируется; таймаут 10 с |
| Идемпотентность | Кэш по хэшу файла и версии модели |
| Правила использования | Подсказки показываются с индикатором уверенности и подсвечены до подтверждения; порог автозаполнения настраивается (по умолчанию ≥ 0,9 заполняет, < 0,9 предлагает); каждое принятое/отклонённое предложение логируется для оценки качества |
| Безопасность и ПДн | Для `CONFIDENTIAL` и ПДн заявителей — только адаптеры в контуре (`LocalLlm`, `OcrOnly`); адаптер не хранит входы после ответа; маскирование ПДн перед внешним вызовом настраивается |
| Адаптер по умолчанию `NoopAi` | Все операции → `NOT_SUPPORTED`; флаги `ai.*` недоступны в студии |
| Контракт-тесты | Отказ адаптера не меняет статус документа; `confidence` всегда в [0, 1]; файл с грифом не уходит в адаптер вне контура; `NoopAi` скрывает блок подсказок |

---

## 11. `ArchivePort` — долговременное хранение

| Элемент | Контракт |
|---|---|
| Назначение | Передача дел и документов на хранение, подтверждение приёма, выдача по запросу, уничтожение по акту |
| К→А | `transferCase(casePackage)`; `getStatus(transferId)`; `retrieve(documentRef)` → временная ссылка; `destroy(destructionAct)`; `health()` |
| А→К | События `ArchiveAccepted{transferId, archiveRef}`, `ArchiveRejected{transferId, errors[]}`, `DestructionConfirmed{actRef, documentRefs[]}` |
| Каноническая модель | `CasePackage{caseRef, nomenclatureIndex, year, legalEntityRef, retentionYears, documents[]{documentRef, regNumber, regDate, files[]{uri, hash, format}, signatures[], metadata{}}, manifest{hash, signature}}` |
| Область действия | По юрлицу (разные архивы, разные форматы) |
| Режим отказа | Документы остаются `IN_CASE`; передача повторяется; уничтожение никогда не выполняется без `DestructionConfirmed` |
| Идемпотентность | `transferId` = `operationId`; повтор не создаёт второй экземпляр в архиве |
| Целостность | Манифест пакета подписан ядром; адаптер проверяет хэши при приёме; после `ArchiveAccepted` ядро хранит манифест и `archiveRef`, файлы может перевести в холодное хранилище |
| Legal Hold | `destroy` отвергается ядром до вызова адаптера, если на любой документ действует блокировка |
| Адаптер по умолчанию `InternalArchive` | Хранение в ядре с переводом в холодный класс объектного хранилища; `ArchiveAccepted` немедленно |
| Контракт-тесты | Повтор `transferCase` → тот же `archiveRef`; пакет с битым хэшем → `ArchiveRejected`; `destroy` при Legal Hold отвергается до адаптера; `retrieve` возвращает файл с исходным хэшем |

---

## 12. `AuditSinkPort` — экспорт аудита

| Элемент | Контракт |
|---|---|
| Назначение | Передать события аудита во внешние системы мониторинга безопасности без возможности их изменить |
| К→А | `publish(events[])` (пакетами, в порядке); `health()` |
| А→К | `AuditSinkLag{lastAcceptedSeq}` — для контроля отставания |
| Каноническая модель | `AuditEvent{seq, at, actor{personRef, positionRef, onBehalfOf?}, action, objectRef, objectType, result: ALLOWED\|DENIED\|FAILED, reason?, context{ip, userAgent, sessionId, correlationId}, prevHash, hash}`; формат на выходе — JSON, CEF или syslog по адаптеру |
| Область действия | На инсталляцию; фильтр событий по юрлицу для раздельных SIEM |
| Режим отказа | Внутренний журнал — источник правды и не зависит от порта; адаптер читает с `seq`; отставание > 1 ч → алерт `SECURITY_OFFICER` |
| Идемпотентность | `seq` монотонна; приёмник дедуплицирует |
| Целостность | `hash = H(prevHash + event)`; приёмник может проверить цепочку; события не редактируются и не удаляются |
| Адаптер по умолчанию `InternalAuditLog` | Хранение в ядре в append-only таблице; просмотр для `AUDITOR` и `SECURITY_OFFICER` |
| Контракт-тесты | Пропуск `seq` обнаруживается; подмена события ломает цепочку; `DENIED` события присутствуют; ПДн в `context` отсутствуют |

---

## 13. `ReferenceDataPort` — внешние справочники

| Элемент | Контракт |
|---|---|
| Назначение | Классификаторы и адресные справочники, которые организация не ведёт сама |
| К→А | `listDictionaries()`; `search(dictionaryCode, query, limit)`; `getItem(dictionaryCode, code)`; `getVersion(dictionaryCode)`; `health()` |
| А→К | `upsertDictionary(dictionaryCode, version, items[])` (для загружаемых целиком); событие `DictionaryUpdated{dictionaryCode, version}` |
| Каноническая модель | `DictionaryItem{code, name, parentCode?, validFrom?, validTo?, attributes{}}`; `Dictionary{code, name, isHierarchical, version, itemsCount}` |
| Область действия | По юрлицу/стране (разные классификаторы) |
| Режим отказа | Загружаемые справочники — локальная копия; онлайн-поиск (адреса) падает на ручной ввод строки |
| Идемпотентность | Версия справочника; полная замена версии атомарна |
| Конфликты | Документы хранят `code` + текст на момент выбора; обновление справочника не меняет старые документы; удалённый код помечается `validTo` |
| Адаптер по умолчанию `LocalReference` | Справочники, ведущиеся в студии и импортируемые из файлов |
| Контракт-тесты | Новая версия не меняет значение в закрытом документе; `search` по иерархическому справочнику возвращает путь; недоступность адаптера не блокирует форму |

---

## 14. `ExternalControlPort` — внешний контроль исполнения

| Элемент | Контракт |
|---|---|
| Назначение | Жизненный цикл поручений, выданных внешней системой контроля исполнения: приём, изменение срока, отзыв, отчёты, продление. Бизнес-правила — документ 3.2, п. 3.2.8.2 |
| К→А | `acknowledgeTask(externalTaskId, result: ACCEPTED{documentRef, regNumber, regDate} \| REJECTED_NOT_OURS{reason})`; `submitReport(report{externalTaskId, reportId, kind: INTERIM\|FINAL, text, parts[], signatures[]})`; `requestExtension(externalTaskId, requestId, newDeadline, reason, parts[])`; `getTaskState(externalTaskId)` (сверка); `pull(cursor)`; `health()` |
| А→К | События `ExternalTaskIssued{externalTaskId, revision, issuer, envelope, deadline, deadlineKind: HARD, reportSchedule[]?, controlLevel, requiresSignedReport}`, `ExternalTaskChanged{externalTaskId, revision, changes{deadline?, text?, responsibleOrg?}}`, `ExternalTaskWithdrawn{externalTaskId, reason}`, `ExternalTaskClosed{externalTaskId, closedAt}`, `ExternalReportAccepted{reportId}`, `ExternalReportRejected{reportId, reason, newDeadline?}`, `ExternalExtensionDecided{requestId, approved, newDeadline?}` |
| Каноническая модель | `ExternalTask{externalTaskId, revision, issuer{name, partyType: GOV\|ORG}, basisEnvelopeRef, text, deadline, deadlineKind, reportSchedule[]{dueAt, kind}, controlLevel, externalStatus}`; все сообщения передаются как `ExchangeEnvelope` с `docClass ORDER / REPORT` и блоком `document.control` |
| Область действия | Экземпляр → юрлицо (учётная запись организации во внешней системе) |
| Режим отказа | Сроки продолжают считаться по последним известным данным; `submitReport` в очереди с повторами до «срок отчёта − 1 рабочий день», затем эскалация контролёру и Руководителю как для `SPECIAL`; запасной путь — отправка отчёта другим каналом и ручная отметка |
| Идемпотентность | `externalTaskId + revision` для входящих (меньшая `revision` игнорируется); `reportId` и `requestId` = `operationId` |
| Возможности | `capabilities{reportDecision: bool, requiresSignedReport: bool, interimReports: bool, extensionRequests: bool}` |
| Адаптер по умолчанию `ManualExternalControl` | Делопроизводитель отмечает входящий документ как внешнее поручение (источник, номер, срок); срок блокируется так же, как при онлайн-адаптере; отправка отчёта — исходящим документом по любому каналу с ручной отметкой «отчёт направлен» и датой; решение источника вносит контролёр |
| Контракт-тесты | Повтор `ExternalTaskIssued` с той же `revision` не создаёт второе поручение; `ExternalTaskChanged` с новым сроком меняет срок L1 и не меняет дочерние; `DeadlineChangeRequest` по поручению с `deadlineLocked` превращается в `requestExtension`; `ExternalReportRejected` переводит поручение в `RETURNED`; `ManualExternalControl` блокирует срок так же, как онлайн-адаптер |

---

## 15. `ContentScanPort` — проверка файлов

| Элемент | Контракт |
|---|---|
| Назначение | Проверка внешних и загружаемых файлов до любого использования: распаковка, тип по содержимому, сигнатурный анализ, песочница, обезвреживание. Конвейер и правила — документ 3.2, п. 3.2.9.1 |
| К→А | `scan(fileUri, hash, context{source, declaredMime, legalEntityRef}, policy{dynamic: bool, cdr: bool, password?})` → асинхронно; `rescan(hashes[])` (ретро-проверка); `health()` с версией баз |
| А→К | События `ScanCompleted{hash, verdict: CLEAN\|SUSPICIOUS\|MALICIOUS\|UNSCANNABLE\|ENCRYPTED, detectedMime, engine, engineVersion, signaturesVersion, findings[], sanitizedUri?}`, `RetroDetection{hash, verdict, findings}`, `SignaturesUpdated{version}` |
| Каноническая модель | `ScanVerdict{hash, verdict, findings[]{kind: MALWARE\|ACTIVE_CONTENT\|TYPE_MISMATCH\|FORBIDDEN_TYPE\|ARCHIVE_LIMIT, detail}, sanitizedUri?, checkedAt, signaturesVersion}` |
| Область действия | На инсталляцию; политика (песочница, CDR, запрещённые типы) — по юрлицу |
| Режим отказа | **Fail-closed**: файлы остаются в карантине, метаданные карточки доступны; ручное освобождение — Администратор (`SECURITY`), в ENT двое |
| Идемпотентность | Кэш вердикта по `hash + signaturesVersion` |
| Безопасность | Адаптер читает файл по короткоживущей ссылке из `quarantine/`; результат обезвреживания пишет в отдельный путь; пароль архива используется один раз и не хранится |
| Адаптер по умолчанию `BuiltInAv` | Сигнатурный движок в поставке с офлайн-обновлением баз; проверка типа по содержимому, лимиты распаковки, поиск активного содержимого; `policy.dynamic` → `NOT_SUPPORTED` (флаг `security.intake_sandbox` недоступен) |
| Контракт-тесты | Стандартный тестовый файл антивирусов → `MALICIOUS`; архив с паролем → `ENCRYPTED`; архив-бомба → `UNSCANNABLE` до исчерпания ресурсов; повтор того же хэша → вердикт из кэша; смена версии баз → `rescan` находит ранее чистый тестовый файл; недоступность адаптера не освобождает файлы |

---

## 16. Сводка режимов отказа

| Порт | Что продолжает работать при отказе адаптера | Что ставится в очередь | Что блокируется |
|---|---|---|---|
| `IdentityPort` | Вход (через Keycloak), вся работа | Синхронизация | — |
| `HrPort` | Всё на последних данных | События | — |
| `CalendarPort` | Расчёт сроков по локальной копии | Обновление | — (предупреждение, если года нет) |
| `CounterpartyPort` | Регистрация с локальным справочником | Обогащение | — |
| `IntakePort` | Регистрация вручную | Приём из канала (элементы остаются в источнике) | — |
| `DeliveryPort` | Всё до отправки | Отправка | Статус `SENT` |
| `SignaturePort` | Согласование, ПЭП | Подписание УКЭП | Статус `SIGNED` для УКЭП |
| `RenderPort` | Карточка, согласование | Генерация PDF | Подписание (ждёт PDF) |
| `NotificationPort` | `IN_APP` всегда | Внешние каналы | — |
| `AiPort` | Всё без подсказок | — | — |
| `ArchivePort` | Всё; документы `IN_CASE` | Передача | Уничтожение |
| `AuditSinkPort` | Всё; внутренний журнал пишется | Экспорт | — (алерт при отставании) |
| `ReferenceDataPort` | Формы с локальной копией | Обновление | — |
| `ExternalControlPort` | Исполнение по последним данным, счёт сроков | Отчёты, запросы продления | — (эскалация перед сроком отчёта) |
| `ContentScanPort` | Регистрация карточки по метаданным | Проверка файлов | Доступ к непроверенным вложениям (fail-closed) |

Ни один отказ адаптера не блокирует регистрацию входящего, вынесение резолюции и исполнение поручений. Отказ `ContentScanPort` блокирует только доступ к непроверенным файлам, но не регистрацию карточки. Это проверяется chaos-тестом из критериев приёмки NFR (документ 11, п. 11.12).

**LITE-проверка.** Все пятнадцать портов работают на адаптерах по умолчанию из поставки; контракт-тесты адаптеров по умолчанию — часть CI ядра, поэтому LITE-инсталляция не требует ни одного внешнего сервиса.

**ENT-проверка.** Пять юрлиц с разными криптопровайдерами, операторами ЭДО и реестрами контрагентов подключают свои адаптеры к одним и тем же портам; ядро выбирает адаптер по узлу документа; отказ адаптера одного юрлица виден в студии и не влияет на другие.

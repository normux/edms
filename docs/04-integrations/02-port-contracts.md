# 3.1. Контракты портов ядра

Каждый порт описан по одной схеме. Общие соглашения, действующие для всех портов, вынесены в раздел 0, чтобы не повторять их тринадцать раз.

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
| Данные | Адаптер не хранит содержимое документов дольше, чем нужно для операции; каноническая модель — единственный формат на границе |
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
| Каноническая модель | `IntakeItem{externalId, channel: EMAIL\|EDO\|GOV\|PORTAL\|SCANNER\|API, receivedAt, sender{counterpartyHint, email?, edoId?, name?}, subject?, bodyText?, files[]{name, mime, size, hash, uri}, senderDocNumber?, senderDocDate?, suggestedKind?, suggestedFields{}, requiresReceipt: bool, receiptDeadline?, rawReference}` |
| Область действия | Экземпляр → точка регистрации (почтовый ящик канцелярии филиала, учётная запись ЭДО юрлица) |
| Режим отказа | Элементы остаются в источнике (почта, ящик оператора) до успешного `submitIntake`; ядро повторяет `pull`; потеря элемента недопустима — адаптер подтверждает источнику только после `201` от ядра |
| Идемпотентность | `externalId` канала уникален; повтор `submitIntake` возвращает существующий `intakeId` |
| Квитирование | Если `requiresReceipt`, ядро обязано вызвать `acknowledge` до `receiptDeadline`; просрочка — алерт регистратору |
| Безопасность | Файлы проходят антивирус и проверку MIME в ядре до показа регистратору; `rawReference` позволяет вернуться к источнику |
| Адаптер по умолчанию `EmailImap` + `ScanFolder` | IMAP-ящик канцелярии и папка сканера; `requiresReceipt=false` |
| Контракт-тесты | Повтор `submitIntake` с тем же `externalId` не создаёт второй элемент; `acknowledge(DUPLICATE)` доходит до адаптера; письмо с 15 вложениями сохраняет все с хэшами; отзыв элемента после регистрации не удаляет документ, а создаёт пометку |

---

## 6. `DeliveryPort` — исходящая доставка

| Элемент | Контракт |
|---|---|
| Назначение | Отправить зарегистрированный документ адресатам и получить юридически значимые квитанции |
| К→А | `send(delivery)`; `cancel(deliveryId)` (если канал позволяет); `getStatus(deliveryId)`; `health()` |
| А→К | События `DeliveryAccepted{deliveryId, channelRef}`, `DeliveryDelivered{deliveryId, deliveredAt, receipt{file?, signature?}}`, `DeliveryRead{deliveryId, readAt}`, `DeliveryFailed{deliveryId, code, retryable, reason}`, `DeliveryCancelled{deliveryId, cancelledAt, receipt?}`, `DeliveryRejected{deliveryId, reason}` (адресат отказал) |
| Каноническая модель | `Delivery{deliveryId, documentRef, legalEntityRef, addressee{counterpartyRef, channelAddress}, files[]{uri, hash, isSigned}, subject, bodyText?, priority, requiresReadReceipt, metadata{regNumber, regDate, docType}}` |
| Область действия | Экземпляр → юрлицо или точка регистрации (учётная запись у оператора, ящик филиала). Адаптер объявляет возможности: `providesReceipt` (выдаёт квитанции о вручении), `supportsCancel` (поддерживает `cancel`) |
| Режим отказа | Ядро держит очередь отправки; `retryable` — повтор до 24 ч, затем задача регистратору «отправить иначе»; `DELIVERY_FAILED` в карточке документа |
| Идемпотентность | `deliveryId` = `operationId`; повтор `send` не отправляет дважды |
| Квитанции | Файл квитанции и её подпись хранятся как вложение документа с типом `RECEIPT`; дата доставки — юридически значимое поле |
| Статусы ядра | `SENT` после `DeliveryAccepted`; `DELIVERED` после `DeliveryDelivered`; `DELIVERY_FAILED` после `DeliveryFailed(retryable=false)`; возврат в `REGISTERED` после `DeliveryCancelled` (ответ на `cancel`, возможен только до `DeliveryDelivered`); `cancel` не поддерживается каналом → `CancelNotSupported`, документ остаётся `SENT` |
| Адаптер по умолчанию `EmailSmtp` + `ManualDelivery` | SMTP без гарантированной квитанции (`DeliveryAccepted` сразу); `ManualDelivery` — регистратор отмечает «отправлено курьером/почтой» с реквизитами; оба объявляют `providesReceipt = false`: ядро не ждёт `DeliveryDelivered` и не переводит документ в `DELIVERY_FAILED` по таймауту |
| Контракт-тесты | Повторный `send` с тем же `deliveryId` возвращает тот же результат; `DeliveryFailed(retryable=true)` → повтор; `cancel` после `DeliveryDelivered` отвергается; квитанция сохраняется с хэшем |

---

## 7. `SignaturePort` — электронная подпись и штампы времени

| Элемент | Контракт |
|---|---|
| Назначение | Подписание хэшей, проверка подписей, TSA, сведения о сертификатах; ядро не видит ключей |
| К→А | `prepareSign(request)` → `{sessionId, challenge?, uiHint}` (для облачной подписи, подтверждения на устройстве); `sign(sessionId \| request)` → `SignatureResult`; `verify(file \| hash, signature)` → `VerificationResult`; `timestamp(hash)` → `TimestampToken`; `getCertificateInfo(subjectRef)`; `health()` |
| А→К | События `SignatureCompleted{operationId, result}`, `SignatureFailed{operationId, code, reason}`, `CertificateExpiring{subjectRef, expiresAt}` (за 30/7/1 день) |
| Каноническая модель | `SignRequest{operationId, signerRef, documentRef, hash{alg, value}, fileUri?, format: DETACHED\|PADES\|CADES\|NATIONAL, level: SIMPLE\|QUALIFIED, withTimestamp: bool, reason, location?}`, `SignatureResult{signatureBlob, format, signedAt, certificate{subject, issuer, serial, validFrom, validTo, thumbprint}, timestamp?{tsa, time, token}}`, `VerificationResult{valid: bool, signer, signedAt, timestampValid?, certificateStatus: VALID\|EXPIRED\|REVOKED\|UNKNOWN, errors[]}` |
| Область действия | Экземпляр → юрлицо (свой провайдер/HSM); `SimpleSignature` доступен всегда как уровень `SIMPLE` |
| Режим отказа | Подписание откладывается, задача подписанту остаётся, согласование не блокируется; при `withTimestamp` и недоступном TSA подпись **не создаётся**; `verify` при недоступности → `UNKNOWN`, страница QR показывает «проверка временно недоступна», а не «невалидна» |
| Идемпотентность | `operationId`; повторный `sign` возвращает ту же подпись |
| Безопасность | Хэш считает ядро и передаёт адаптеру; файл передаётся только если формат требует встроенной подписи; ключи никогда не покидают провайдера/HSM |
| Адаптер по умолчанию `SimpleSignature` | ПЭП: подтверждение действия аутентифицированным пользователем (пароль/MFA повторно), запись в аудит с хэшем файла, `format=DETACHED`, `level=SIMPLE`; `verify` сверяет хэш и аудит |
| Контракт-тесты | Повтор `sign` с тем же `operationId` → та же подпись; `verify` своей подписи → `valid=true`; подмена одного байта → `valid=false`; истёкший сертификат → `SignatureFailed(CERT_EXPIRED, retryable=false)`; TSA недоступен при `withTimestamp` → подпись не создана |

---

## 8. `RenderPort` — печатные формы, PDF, штампы, QR

| Элемент | Контракт |
|---|---|
| Назначение | Генерация документов из шаблонов, конвертация в PDF, штампы, QR, объединение файлов, предпросмотр |
| К→А | `render(templateRef, data, output: PDF\|DOCX)`; `convert(fileUri, to: PDF)`; `stamp(fileUri, stamps[])`; `merge(fileUris[])`; `preview(fileUri, page)` → изображение; `validateTemplate(templateRef)` → список плейсхолдеров и ошибок; `health()` |
| А→К | События `RenderCompleted{operationId, fileUri, hash, pages}`, `RenderFailed{operationId, code, reason}` |
| Каноническая модель | `Stamp{kind: REGISTRATION\|SIGNATURE\|QR\|WATERMARK, page: FIRST\|LAST\|ALL\|n, position{anchor, dx, dy}, payload{text?, qrUrl?, image?}}`, `RenderData` — JSON по схеме типа документа + `participants[]`, `signatures[]` |
| Область действия | Общий для инсталляции; шаблоны — по юрлицу |
| Режим отказа | Асинхронно; карточка показывает «формируется»; подписание ждёт готового PDF; при отказе — задача регистратору и возможность загрузить PDF вручную |
| Идемпотентность | `operationId`; результат кэшируется по хэшу входа (`templateRef + templateVersion + data + stamps`) |
| Детерминизм | Один и тот же вход даёт побайтно одинаковый PDF (фиксированные шрифты, метаданные без времени) — иначе хэш подписи не воспроизводим |
| Безопасность | Шаблоны проверяются на макросы и внешние ссылки; `validateTemplate` блокирует неизвестные плейсхолдеры |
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

## 14. Сводка режимов отказа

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

Ни один отказ адаптера не блокирует регистрацию входящего, вынесение резолюции и исполнение поручений. Это проверяется chaos-тестом из критериев приёмки NFR (документ 11, п. 11.12).

**LITE-проверка.** Все тринадцать портов работают на адаптерах по умолчанию из поставки; контракт-тесты адаптеров по умолчанию — часть CI ядра, поэтому LITE-инсталляция не требует ни одного внешнего сервиса.

**ENT-проверка.** Пять юрлиц с разными криптопровайдерами, операторами ЭДО и реестрами контрагентов подключают свои адаптеры к одним и тем же портам; ядро выбирает адаптер по узлу документа; отказ адаптера одного юрлица виден в студии и не влияет на другие.

# 13. Доменная модель данных

Документ фиксирует атрибутный состав сущностей ядра и связи между ними. Жизненные циклы вынесены в [документ 14](05-lifecycles.md), матрица действий — в [документе 10](02-permissions.md), оргструктура — в [документе 2](01-org-structure.md). Здесь описано **что хранится и как связано**, а не как выглядит на экране.

## 13.1. Принципы модели

| № | Принцип | Следствие |
|---|---|---|
| М1 | **Одна схема для обоих профилей.** Все атрибуты существуют всегда; скрытые в LITE заполняются дефолтами ([ADR-001](../ADR/ADR-001-profiles-as-flag-presets.md)) | Переход LITE → ENT без миграции |
| М2 | **Наследование типов.** `Document` — абстрактный тип; наследники добавляют атрибуты, не переопределяя базовые. В ядре это иерархия типов записей с общими формами, журналами и правами | Один журнал «Все документы», одна матрица прав, один поиск |
| М3 | **Ссылки на должности, снимки людей.** Все «кто» хранятся как ссылка на `Position` плюс снимок `Person` на момент действия ([ADR-002](../ADR/ADR-002-positions-not-persons.md)) | Смена человека на должности не ломает маршруты; история показывает реальные фамилии |
| М4 | **Оригинал неизменяем.** После `REGISTERED` (входящие) или `SIGNED` (остальные) содержимое фиксируется; изменение = новая версия или новый документ со связью | Хэши подписей воспроизводимы; аудит честный |
| М5 | **Статус ≠ юридическая сила.** `status` описывает, где документ в процессе; `validity` (действует / изменён / отменён / истёк) вычисляется из связей | Отменённый приказ остаётся `REGISTERED` и читаемым, но помечен как недействующий |
| М6 | **Вычисляемое не хранится как состояние.** Просрочка, вакантность, наличие ответа — вычисляемые флаги или денормализации с пересчётом по событию | Нет «застрявших» статусов |
| М7 | **Внешние ссылки — через карты по адаптерам портов** (`externalIds: {<port>:<adapter>: id}`) | Имя внешней системы не попадает в схему ядра ([ADR-005](../ADR/ADR-005-ports-and-adapters.md)) |

**LITE-проверка.** Секретарь видит «Входящие», «Исходящие», «Внутренние»; слова «тип записи», «снимок должности», «validity» не появляются. Дефолты заполняют филиал, юрлицо, гриф, контролёра.

**ENT-проверка.** Те же типы на 50 филиалов; наследование позволяет филиалу добавить поле в «Исходящее филиала» без ветвления схемы; снимки людей дают честную историю при текучке.

## 13.2. Обзор сущностей и связей

```
OrgUnit ──< Position ──< Assignment >── Person
   │            │  └──< RoleAssignment
   │            └──< Curatorship >──> OrgUnit[]           (ADR-003)
   │            └──< Substitution  (замещение, период, область)
   │            └──< PowerOfAttorney (доверенность на подписание)
   │
   └── ownerUnit / registrationPoint
         │
      Document (абстрактный) ──< DocumentVersion ──< Attachment ──< FileVersion
         ├─ IncomingDocument              ──< DocumentLink >── Document
         ├─ OutgoingDocument              ──< DocumentParticipant (проекция реляционных ролей)
         ├─ InternalDocument              ──< Resolution ──< Task (дерево, parent/root/path)
         ├─ Appeal                               │              ├──< TaskReport
         ├─ AgendaItem (вопрос повестки)         │              ├──< Contribution
         └─ Protocol                             │              └──< DeadlineChangeRequest
                                                 └── ControlCard
      Document ──< RouteInstance ──< StageInstance ──< ApprovalTask ──< Remark
                        └──< ApprovalSheet (на версию документа)
      SignatureRecord ──> {DocumentVersion | ApprovalSheet | Ballot | Protocol | Receipt}

      Коллегиальный контур (collegial.enabled):
      CollegialBody ──< Membership >── Position | Person
          └──< Meeting ──< Attendance
                  ├──< AgendaItem (Document) ──< Vote ──> SignatureRecord (бюллетень)
                  │        ▲ DERIVED_FROM / IN_EXECUTION_OF ── Task | Document (из поручения или документа)
                  └──  Protocol (Document) ──< Extract
                           └──< Task (resultingTasks, controlType = SPECIAL) ──> SignatureRecord (отчёт)
```

Сквозная цепочка критерия готовности «Документ → Резолюция → Поручение → Заседание → Подпись» читается так: входящий документ получает `Resolution`, она порождает `Task`; исполнитель выносит вопрос на орган — `AgendaItem` со связью `IN_EXECUTION_OF` на поручение; вопрос попадает в `Meeting`, голоса `Vote` подписываются (`SignatureRecord{subjectType = BALLOT}`), `Protocol` подписывают председатель и секретарь (`subjectType = PROTOCOL`); из решения рождаются новые `Task`, отчёт по которым закрывает исходное поручение. Каждое звено — ссылка по `id`, ни одно не копирует данные соседа.

Кардинальности: документ имеет 1..n версий, 0..n резолюций, 0..1 активный маршрут и 0..n завершённых, 0..n подписей на каждую версию, 0..n связей в каждую сторону.

**LITE-проверка.** Из схемы реально заполняются `Document`, `DocumentVersion`, `Attachment`, `Resolution`, `Task` одного уровня, `RouteInstance` с тремя задачами, `SignatureRecord{SIMPLE}`, `DocumentLink`. `Curatorship`, `PowerOfAttorney`, `AgendaItem`, `Protocol` пусты; `Substitution` — одна запись на отпуск.

**ENT-проверка.** Все сущности живут одновременно; связи между ними — только по `id`, поэтому реорганизация филиала, смена куратора или человека на должности не трогает документы, задачи и подписи.

## 13.3. `Document` — базовый абстрактный тип

### Идентификация и принадлежность

| Атрибут | Тип | Описание | LITE-дефолт при скрытии |
|---|---|---|---|
| `id` | UUID | Стабильный идентификатор; все ссылки только по нему | — |
| `kind` | enum | `INCOMING`, `OUTGOING`, `INTERNAL`, `APPEAL`, `AGENDA_ITEM`, `PROTOCOL` — определяет наследника | — |
| `docType` | ref DocType | Вид внутри `kind`: письмо, приказ, служебная записка, договор…; несёт маршрут по умолчанию, шаблон, срок исполнения по умолчанию | — |
| `title`, `summary` | string | Заголовок и краткое содержание | — |
| `legalEntity` | ref OrgUnit | Юрлицо-владелец (реквизиты, бланк, подписанты) | единственное юрлицо |
| `registrationPoint` | ref OrgUnit | Точка регистрации (из журнала) | корень |
| `ownerUnit` | ref OrgUnit | Подразделение-владелец: для входящих — адресат, для остальных — подразделение автора. У черновика в статусе `DRAFT` **без активного маршрута** пересчитывается при переводе автора в другое подразделение (вместе с `scopePath`, `legalEntity`, `registrationPoint`); документ на маршруте, подписанный или зарегистрированный остаётся в прежнем контуре | отдел автора |
| `scopePath` | string | Материализованный `path` контура видимости: `registrationPoint.path` или `ownerUnit.path` при `security.unit_scoped_visibility` | `path` корня |
| `curatorBlock` | ref OrgUnit | Денормализация: блок куратора `ownerUnit` на момент создания; пересчитывается при смене `ownerUnit` | `null` |
| `author` | ref Position + снимок Person | Создатель черновика / регистратор входящего | — |
| `createdAt`, `createdVia` | datetime, enum | Когда и откуда: `UI`, `INTAKE:<adapter>`, `API`, `TEMPLATE` | — |

### Регистрация

| Атрибут | Описание | LITE-дефолт |
|---|---|---|
| `journal` | ref RegistrationJournal | один из трёх |
| `regNumber`, `regDate` | Основной номер и дата; присваиваются атомарно (документ 4, п. 4.3) | — |
| `throughNumber` | Сквозной номер по юрлицу при `registration.through_numbering` | `null` |
| `forwardedFromNumber`, `forwardedFrom` | Исходный номер и документ при переадресации | `null` |
| `numberReservation` | Ссылка на резерв, если номер взят из резерва | `null` |
| `registeredBy` | ref Position + снимок Person | — |

### Содержимое и версии

| Атрибут | Описание |
|---|---|
| `currentVersion` | ref `DocumentVersion` — версия, с которой работают маршрут и подписи |
| `versions[]` | История версий (см. ниже) |
| `mainAttachment` | Основной файл текущей версии |
| `signedPdf` | Итоговый PDF с штампами, листом согласования и QR; появляется в `SIGNED` / `REGISTERED` |
| `contentHash` | Хэш основного файла текущей версии (алгоритм + значение); основа для подписи и дедупликации |
| `pageCount`, `language` | Служебные |

`DocumentVersion`: `number` (1, 2, 3…), `createdBy`, `createdAt`, `reason` (`INITIAL`, `REWORK`, `CORRECTION`, `REWORK_AFTER_SIGN_REFUSAL`), `attachments[]`, `fieldsSnapshot` (ключевые поля карточки на момент версии: сумма, адресаты, подписант), `isFrozen` (true после подписания/регистрации), `approvalSheet`, `signatures[]`. Новая версия создаётся **только** из `REWORK` или `DRAFT`; у замороженной версии ничего не меняется.

`Attachment`: `role` (`MAIN`, `ANNEX`, `APPROVAL_SHEET`, `RECEIPT`, `BALLOT`, `SCAN_OF_PAPER`, `SERVICE`), `fileVersions[]`, `isOriginal`, `isShareableWithExecutors` (см. 13.11, закрытый доступ), `qrVerificationUrl`, `mimeType`, `size`, `hash`, `uploadedBy`, `uploadedAt`, `ocrText` (через `AiPort`, опционально).

### Процесс, контроль, хранение

| Атрибут | Описание | LITE-дефолт |
|---|---|---|
| `status` | Статус процесса, набор общий для всех наследников (документ 14) | — |
| `statusChangedAt`, `statusChangedBy` | Для SLA и аудита | — |
| `validity` | enum, вычисляется из связей: `IN_FORCE`, `AMENDED`, `CANCELLED_BY_DOCUMENT`, `EXPIRED`, `NOT_APPLICABLE` (для писем) | — |
| `activeRoute` | ref RouteInstance в статусе ≠ `COMPLETED` / `CANCELLED` (0..1) | — |
| `controlCard` | ref ControlCard; появляется с первой резолюцией | — |
| `executionDeadline` | Общий срок исполнения документа (для входящих и обращений — статутный или из DMN) | из DMN вида |
| `hasOpenTasks`, `openTasksCount` | Денормализация по дереву поручений | — |
| `case`, `filedToCaseAt`, `retentionUntil`, `archiveRef` | Дело, списание, срок хранения, ссылка на архивный пакет | плоский список дел |

### Безопасность

| Атрибут | Описание | LITE-дефолт |
|---|---|---|
| `classification` | `PUBLIC`, `INTERNAL`, `CONFIDENTIAL`, `SECRET` (документ 10, п. 10.7); требует допуска | `PUBLIC` |
| `accessMode` | `SCOPE` — видимость по контуру и иерархии; `RESTRICTED` — **закрытый доступ**, только явные участники (13.11) | `SCOPE` |
| `restrictedBy`, `restrictedAt`, `restrictedReason` | Кто и зачем перевёл в `RESTRICTED` | `null` |
| `legalHold` | `{isActive, setBy, setAt, reason}` | выключен |
| `participants[]` | Проекция `DocumentParticipant` (13.11): кто и в каком качестве имеет отношение к документу | — |

### Связи и служебное

| Атрибут | Описание |
|---|---|
| `links[]` | Исходящие `DocumentLink`; входящие читаются обратным запросом |
| `tags[]`, `topics[]` | Свободные теги и тематический справочник (для DMN маршрутов и кураторов по теме) |
| `externalIds` | `{<port>:<adapter>: id}` — идентификаторы у операторов обмена, в архиве, в кадровой системе |
| `revision` | Оптимистическая блокировка карточки |
| `auditRef` | Ссылка на цепочку аудита документа |

**LITE-проверка.** Карточка на один экран: номер, дата, вид, корреспондент, содержание, файлы, ответственный, срок, дело. 11 атрибутов из таблиц выше скрыты и заполнены дефолтами (`legalEntity`, `registrationPoint`, `scopePath`, `curatorBlock`, `throughNumber`, `forwardedFrom*`, `classification`, `accessMode` показан одним чекбоксом «Закрытый доступ»).

**ENT-проверка.** `scopePath` и `participants[]` позволяют фильтровать журналы на уровне запроса для 50 филиалов без постфильтрации; `curatorBlock` даёт куратору сводку без обхода дерева; `validity` отделяет «приказ отменён» от «приказ в архиве».

## 13.4. Наследники `Document`

### `IncomingDocument` (`kind = INCOMING`), `Appeal` (`kind = APPEAL`)

| Атрибут | Описание |
|---|---|
| `correspondent` | ref Correspondent (контрагент, орган, физлицо); обогащение через `CounterpartyPort` |
| `outgoingNumber`, `outgoingDate` | Номер и дата отправителя |
| `receivedAt`, `receivedVia` | Дата поступления и канал: адаптер `IntakePort` (`EMAIL`, `EDO`, `SCANNER`, `PORTAL`, `API`, `PAPER`) |
| `deliveryType` | Способ доставки бумажного: почта, курьер, лично |
| `addressee` | ref Position — кому адресовано (первый получатель резолюции) |
| `addresseeUnits[]` | Подразделения-адресаты, если письмо «в адрес подразделения» |
| `resolutionRequired` | bool — идёт ли на резолюцию или «к сведению» |
| `pagesDeclared`, `annexesDeclared` | Заявленная комплектность для сверки с бумагой |
| `intakeItem` | ref IntakeItem, из которого создан |
| `duplicateOf` | ref IncomingDocument при подтверждённом повторе |
| `replyDueAt` | Срок ответа корреспонденту (если отличается от `executionDeadline`) |

`Appeal` добавляет: `applicant` (физлицо / юрлицо, персональные данные под маскировкой), `category`, `subcategory`, `isRepeated`, `isCollective`, `isAnonymous`, `statutoryDeadline`, `extensionGranted`, `interimReplySentAt`, `redirectedTo` (внешний орган), `redirectedAt`.

### `OutgoingDocument` (`kind = OUTGOING`)

| Атрибут | Описание |
|---|---|
| `addressees[]` | `{correspondent, contactPerson?, deliveryChannel, deliveryStatus, deliveredAt, receiptAttachment}` — по одному на получателя |
| `signatory` | ref Position — кто должен подписать (из таблицы подписантов юрлица или по доверенности) |
| `signatoryBasis` | `POSITION_AUTHORITY` или ref `PowerOfAttorney` |
| `inReplyTo` | ref IncomingDocument (дублирует связь `IN_REPLY_TO` для быстрого доступа) |
| `inExecutionOf` | ref Task — поручение, по которому подготовлен (дублирует связь `IN_EXECUTION_OF`) |
| `sendVia` | Адаптер `DeliveryPort` по умолчанию для документа |
| `sentAt`, `sentBy` | Факт отправки |
| `hasReply`, `replyDocument` | Вычисляется из входящей связи `IN_REPLY_TO` |
| `letterheadTemplate` | Бланк юрлица для рендера |

### `InternalDocument` (`kind = INTERNAL`)

Общие атрибуты: `addresseePositions[]`, `addresseeUnits[]`, `requiresAcknowledgement`, `acknowledgementList[]` (`{position, person, acknowledgedAt, signature?, isWithdrawn}` — строится по оргструктуре при регистрации, актуализируется при переводах), `requiresResolution`. Если у приказа есть пункты с ответственными, статус документа ведёт исполнение (`IN_EXECUTION`), а ознакомление идёт параллельно по списку без собственного статуса документа.

Два главных вида внутри `INTERNAL` различаются атрибутами `docType`:

| Вид | Дополнительные атрибуты | Смысл |
|---|---|---|
| **Приказ / распоряжение** (`ORDER`, `DIRECTIVE`) | `effectiveFrom`, `effectiveTo`, `items[]` (пункты: `{number, text, responsible, deadline, task}` — каждый пункт с ответственным порождает `Task`; роль `RESOLUTION_AUTHOR` для таких поручений — подписант приказа), `supersedes[]` / `amends[]` (связи), `publishScope` (кому доводится: юрлицо, филиал, подразделения), `isStandingOrder` (постоянного действия) | Нормативный документ с юридической силой; `validity` имеет смысл |
| **Служебная записка** (`MEMO`) | `addressee` (одна должность — кто выносит резолюцию), `requestedAction` (`DECIDE`, `INFORM`, `APPROVE`), `relatedDocument` | Обращение снизу вверх или между подразделениями; после резолюции ведёт себя как входящее |

### `AgendaItem` (`kind = AGENDA_ITEM`) и `Protocol` (`kind = PROTOCOL`)

Оба — наследники `Document`, чтобы получить версии, файлы, маршрут согласования, связи и права без дублирования. Специфика описана в документе 7; здесь — состав.

| Сущность | Атрибуты сверх базовых |
|---|---|
| `AgendaItem` | `body` (ref CollegialBody), `questionType`, `initiator` (Position), `speaker`, `materials[]` (→ `Attachment` с `role = ANNEX`), `completenessStatus`, `draftDecision`, `meeting` (ref), `orderInAgenda`, `conflictOfInterest[]` (Membership), `decision` (`ADOPTED`, `REJECTED`, `POSTPONED`, `NO_QUORUM`), `votesSummary` (`{for, against, abstain, quorumBase}`), `votes[]` (ref Vote), `isSecretBallot`, `resultingTasks[]` (→ `Task` с `document = Protocol`), `sourceItem` (вопрос комитета, из которого порождён вопрос Правления) |
| `Protocol` | `body`, `meeting`, `protocolNumber` (из `numberingSequence` органа), `attendance[]`, `quorumSnapshot`, `items[]` (ref AgendaItem в порядке рассмотрения), `editableSections` (ход обсуждения — редактируется секретарём до подписания; итоги голосования — нет), `signatures[]` (председатель, секретарь), `extracts[]` (ref Extract), `correctionOf` (связь `AMENDS` на протокол об исправлении) |

Статусы `AgendaItem` и `Protocol` — свои (документ 7, п. 7.3–7.4), но хранятся в том же атрибуте `status`; набор допустимых значений задаётся типом.

**LITE-проверка.** `AGENDA_ITEM` и `PROTOCOL` не предлагаются в «Создать» (`requiredFeatures: collegial.enabled`); приказ и служебная записка — два пункта в меню «Внутренние» с разными формами. Пункты приказа с ответственным сразу превращаются в задачи исполнителям.

**ENT-проверка.** `publishScope` приказа «все филиалы» разворачивается в списки ознакомления по 50 контурам; `AgendaItem` проходит маршрут Модуля 3 как любой документ, а `Protocol` регистрируется в журнале органа и порождает поручения особого контроля.

## 13.5. Резолюции и дерево поручений

### `Resolution`

| Атрибут | Описание |
|---|---|
| `id`, `document` | Документ (может быть `null` для устного поручения: тогда резолюция — «корень без документа») |
| `author` | ref Position + снимок Person |
| `actedBy`, `onBehalfOf` | Кто фактически внёс (замещающий) и за кого — заполняются при `Substitution` |
| `parentTask` | ref Task — если резолюция вынесена на полученное поручение (каскад) |
| `text`, `template` | Текст и шаблон («Для подготовки ответа», «К сведению») |
| `date` | Дата резолюции |
| `controlType` | `REGULAR`, `SPECIAL`, `NONE` — наследуется задачами |
| `controller` | ref Position — контролёр по умолчанию для задач резолюции |
| `tasks[]` | Порождённые поручения первого уровня этой резолюции |
| `status` | `ACTIVE`, `WITHDRAWN` (отозвана автором: все незакрытые задачи → `CANCELLED`) |

Резолюция после сохранения не редактируется: исправление — отзыв и новая резолюция. Это держит историю честной и совпадает с бумажной практикой.

### `Task` (поручение)

| Атрибут | Описание |
|---|---|
| `id`, `document`, `resolution` | Документ (0..1) и резолюция, породившая задачу |
| `parent` | ref Task — родительское поручение; `null` у поручений первого уровня |
| `root` | ref Task — корень дерева (денормализация) |
| `path` | Материализованный путь `/t1/t7/t12/`; запросы «всё поддерево» идут по префиксу |
| `depth` | Глубина: 1 для первого уровня; **не ограничена** технически |
| `orderInParent` | Порядок среди братьев (для отчётов и протоколов) |
| `text` | Что сделать (из резолюции или пункта приказа) |
| `responsible` | ref Position + снимок Person — ровно один |
| `coExecutors[]` | `{position, personSnapshot, deadline, contribution}` |
| `controller` | ref Position; по умолчанию наследуется от родителя / резолюции; в LITE = автор резолюции |
| `author` | ref Position — автор резолюции, выдавшей задачу (денормализация) |
| `deadline`, `deadlineType` | Дата; `CALENDAR` / `WORKING` / `NO_DEADLINE` (запрещён для `SPECIAL`) |
| `deadlineHistory[]` | `{oldDeadline, newDeadline, changedBy, reason, request}` |
| `controlType` | `REGULAR`, `SPECIAL`, `NONE` |
| `status` | Документ 14, п. 14.5 |
| `acceptedAt`, `reportedAt`, `completedAt`, `cancelledAt` | Метки времени |
| `report` | ref TaskReport (последний); история отчётов в `reports[]` |
| `childrenStats` | `{total, open, completed, cancelled}` — денормализация для сворачивания дерева |
| `reassignments[]` | `{from, to, by, at, reason}` |
| `visibilityGrant` | Что из документа видит ответственный: `FULL` (по умолчанию), `CARD_AND_SHAREABLE` (закрытый доступ: карточка + файлы с `isShareableWithExecutors`), `TASK_ONLY` (только текст поручения и вложения отчёта) |
| `isOverdue`, `daysOverdue` | Вычисляемые: `now > deadline AND status NOT IN (REPORTED, COMPLETED, CANCELLED)` и нет открытой заявки на перенос |
| `sourceClause` | Ссылка на пункт приказа или решение органа, из которого создана |

### Инварианты дерева

| № | Правило |
|---|---|
| Д1 | `child.deadline ≤ parent.deadline`; нарушение только через `DeadlineChangeRequest` к владельцу родителя (документ 5, К1) |
| Д2 | Ответственный не может создать дочернее поручение своему предку по `path` (защита от цикла) |
| Д3 | `path` и `root` неизменяемы: поручение не «переезжает» в другое дерево; перепоручение — новое дочернее |
| Д4 | Закрытие родителя не закрывает детей (документ 5, К6); у родителя с открытыми детьми `CLOSE_TASK` недоступен, пока `control.auto_close_parent = off`, и ждёт детей при `on` |
| Д5 | Отзыв резолюции каскадно переводит в `CANCELLED` все незакрытые задачи дерева с причиной «резолюция отозвана»; завершённые не трогаются |
| Д6 | Удаление `Task` запрещено; ошибочное — `CANCELLED` с причиной |
| Д7 | `responsible` — всегда должность; снимок человека обновляется при переназначении, а не при смене человека на должности (новый человек на должности наследует поручение и уведомляется). При переводе сотрудника контролёр решает чеклистом, какие поручения «уезжают» за ним через `REASSIGN` (документ 14, п. 14.5; п. 13.11 «Привязка отношений») |

Сопутствующие сущности (`TaskReport`, `Contribution`, `DeadlineChangeRequest`, `ControlCard`, `EscalationRule`, `WorkCalendar`) — в документе 5, п. 5.2; их состав не меняется.

**LITE-проверка.** `depth = 1` всегда, `controller = author`, `path` и `root` заполняются автоматически и не видны; «Мои задачи» — плоский список.

**ENT-проверка.** Каскад Председатель → куратор → директор филиала → начальник отдела → специалист даёт `depth = 5`; `childrenStats` позволяет службе контроля видеть «висящие» дочерние без обхода 10 000 задач; `visibilityGrant` решает проблему «исполнитель видит весь закрытый документ Правления».

## 13.6. Согласование: маршрут, задачи, лист

| Сущность | Атрибуты | Примечание |
|---|---|---|
| `RouteInstance` | `document`, `documentVersion`, `template` + `templateVersion` (снимок), `status` (`STARTED`, `IN_PROGRESS`, `REWORK`, `SIGNING`, `COMPLETED`, `CANCELLED`), `currentStageIndex`, `startedBy`, `startedAt`, `finishedAt`, `cancelReason`, `reworkCount`, `isAdHoc` | Один активный на документ; завершённые хранятся — это история попыток |
| `StageInstance` | `routeInstance`, `order`, `type` (`APPROVAL`, `SIGNING`, `ACKNOWLEDGE`, `REGISTRATION`, `REVIEW`, `NOTIFY`), `mode`, `completionRule`, `status` (`PENDING`, `ACTIVE`, `COMPLETED`, `SKIPPED`, `FAILED`), `activatedAt`, `dueAt`, `completedAt`, `participantsResolvedAt` | Участники разрешаются при активации этапа |
| `ApprovalTask` | `stage`, `assigneePosition`, `assigneePerson` (разрешён на момент выдачи), `actedBy`, `onBehalfOf` (замещение), `delegatedFrom`, `addedAdHocBy`, `decision` (`APPROVED`, `APPROVED_WITH_REMARKS`, `REJECTED`, `DELEGATED`, `SKIPPED`, `OBSOLETE`), `comment`, `remarks[]`, `attachments[]`, `documentVersionSeen`, `createdAt`, `dueAt`, `decidedAt`, `signature` (ref SignatureRecord для `SIGNING`) | `OBSOLETE` — задача закрыта системой, потому что этап провалился или документ отозван |
| `Remark` | `task`, `anchor` (страница / фрагмент / поле), `text`, `status` (`OPEN`, `RESOLVED`, `DECLINED`), `resolvedInVersion` | Замечания переходят на новую версию с отметкой «устранено в v2» |
| `ApprovalSheet` | `document`, `documentVersion`, `routeInstance`, `rows[]` (снимок: участник, должность, за кого, решение, комментарий, время, тип подписи), `generatedFile`, `hash`, `generatedAt`, `isFinal`, `signature` (ПЭП секретаря или системная) | Формируется на каждую версию; `isFinal = true` — у версии, которая ушла на подписание; прикладывается к `signedPdf` |

Правила:

1. Лист согласования — **снимок**, а не представление: после подписания его строки не пересчитываются при смене людей на должностях.
1а. После `isFinal = true` печатная форма листа внутри итогового PDF **не меняется**, иначе хэш, уже подписанный первым подписантом, перестанет совпадать. Строки, возникающие позже (замена подписанта, «за кого» у второго подписанта, регистрация), пишутся в электронный лист (`rows[]`) и на страницу регистрационного штампа, которая накладывается на PDF поверх подписей как отдельный слой проверки по QR.
2. Решения этапов, пройденных до возврата на доработку, хранятся в прежнем `RouteInstance`-цикле и показываются в листе новой версии как «согласовано в v1, сохранено» при политике `FROM_REJECTING_STAGE`.
3. `ApprovalTask.decision = REJECTED` обязателен с `comment`; `REJECTED` подписанта на этапе `SIGNING` — это **отказ в подписании** (документ 14, п. 14.4).

**LITE-проверка.** Лист — таблица «кто / решение / когда», три строки, PDF формируется автоматически (`signature.approval_sheet_pdf = on`).

**ENT-проверка.** Параллельные этапы с `N_OF_M`, ad hoc участники, «за кого» при замещении, замечания с привязкой к фрагменту; лист версии v3 показывает сохранённые решения v1–v2.

## 13.7. `SignatureRecord` — криптографическая подпись

| Атрибут | Описание |
|---|---|
| `id`, `operationId` | Идемпотентный ключ операции `SignaturePort` |
| `subjectType`, `subjectRef` | Что подписано: `DOCUMENT_VERSION`, `APPROVAL_SHEET`, `BALLOT`, `PROTOCOL`, `RECEIPT`, `TASK_REPORT` |
| `fileRef`, `hash` | Файл и его хэш `{alg, value}` — хэш считает ядро |
| `signer` | ref Person — чей ключ / чьё подтверждение |
| `signerPosition` | ref Position + снимок `title` — в каком качестве |
| `onBehalfOf` | ref Position — за кого (замещение); `null` при личной подписи |
| `powerOfAttorney` | ref `PowerOfAttorney` + снимок `{number, issuedAt, validTo, scope}` — если право подписи по доверенности |
| `level` | `SIMPLE` (ПЭП), `QUALIFIED` (УКЭП), `PAPER` (скан собственноручной подписи) |
| `format` | `DETACHED`, `PADES`, `CADES`, `NATIONAL` — из канонической модели порта |
| `signatureBlobRef` | Ссылка на контейнер подписи в хранилище (не в карточке) |
| `certificate` | Снимок `{subject, issuer, serial, validFrom, validTo, thumbprint}`; `null` для `SIMPLE` / `PAPER` |
| `timestamp` | `{tsa, time, tokenRef}` при `signature.timestamp` |
| `signedAt`, `reason`, `location` | Момент, цель («Подписание исходящего № …»), место |
| `adapterId` | Адаптер `SignaturePort`, выполнивший операцию (для верификации тем же провайдером) |
| `verification` | `{status: VALID \| INVALID \| UNKNOWN, checkedAt, certificateStatus, errors[]}` — результат последней проверки |
| `qrVerificationId` | Публичный идентификатор для страницы проверки (без раскрытия содержимого) |
| `appliesToVersion` | Номер версии документа; подпись устаревшей версии остаётся в истории с пометкой `SUPERSEDED_BY_VERSION` |
| `paperScanRef`, `paperSignedAt` | Для `PAPER`: скан и дата, указанная регистратором |

Правила:

1. Подпись принадлежит **версии**, а не документу: новая версия после отказа подписанта требует всех подписей заново; старые остаются в истории.
2. Ядро не хранит ключи и не видит их; оно хранит хэш, контейнер подписи и снимок сертификата, достаточные для независимой проверки через `SignaturePort.verify`.
3. Подпись с `onBehalfOf` или `powerOfAttorney` всегда отражается в штампе PDF и листе согласования: «за кого» и «по доверенности № … от …».
4. `PAPER` не является электронной подписью: `verification.status = UNKNOWN`, в карточке — пометка «подписано на бумаге».

**LITE-проверка.** `SimpleSignature`: подтверждение паролем, запись `level = SIMPLE`, в панели «кто, когда». Сертификатов и TSA нет.

**ENT-проверка.** УКЭП через адаптер юрлица, TSA, параллельные подписанты, облачная подпись с мобильного, доверенности; верификация по QR для внешних сторон.

## 13.8. `DocumentLink` — связи между документами

Связь направленная, типизированная, с обратным именем для чтения с другой стороны.

| Атрибут | Описание |
|---|---|
| `fromDocument`, `toDocument` | Источник и цель |
| `type` | Тип из таблицы ниже |
| `clauseRef` | Пункт целевого документа, к которому относится связь (пункт 3 приказа) |
| `effectiveFrom` | С какой даты действует (для `CANCELS`, `AMENDS`) |
| `comment` | Пояснение |
| `createdBy`, `createdAt`, `isSystem` | Кто создал: человек или система (автопоиск ответа, переадресация) |
| `status` | `ACTIVE`, `REMOVED` (удаление — пометка, не физическое) |

| Тип (from → to) | Обратное имя | Смысл | Побочный эффект на `to` |
|---|---|---|---|
| `IN_REPLY_TO` | `REPLIED_BY` | Исходящий — ответ на входящий | `hasReply = true`; если входящий `IN_EXECUTION` и все задачи закрыты — предлагается `EXECUTED` |
| `IN_EXECUTION_OF` | `BASIS_FOR` | Документ подготовлен во исполнение поручения / документа | Задача получает `resultDocument`; отчёт предзаполняется |
| `CANCELS` | `CANCELLED_BY` | Новый документ отменяет действие целевого (приказ отменяет приказ, отзыв письма) | `to.validity = CANCELLED_BY_DOCUMENT` с даты `effectiveFrom`; `status` не меняется |
| `AMENDS` | `AMENDED_BY` | Дополняет или изменяет часть целевого (пункт) | `to.validity = AMENDED`; в карточке — список изменений по пунктам |
| `SUPERSEDES` | `SUPERSEDED_BY` | Полностью заменяет (новая редакция) | `to.validity = CANCELLED_BY_DOCUMENT`; поиск по старому номеру ведёт на новый |
| `FORWARDED_TO` | `FORWARDED_FROM` | Переадресация между точками регистрации | `from.status = FORWARDED` |
| `DUPLICATE_OF` | `HAS_DUPLICATE` | Повторно поступивший тот же документ | Дубликат получает `FOR_INFO`, срок считается по оригиналу |
| `RELATED` | `RELATED` (симметричная) | Тематическая связь без юридического эффекта | Нет |
| `DERIVED_FROM` | `SOURCE_OF` | Вопрос Правления из вопроса комитета; выписка из протокола | Нет |

Правила:

1. Побочные эффекты `CANCELS`, `AMENDS`, `SUPERSEDES` наступают, когда исходный документ достиг `REGISTERED` (для приказов) или `SENT` (для писем); до этого связь — намерение.
2. Связь видна субъекту, только если он видит **оба** документа; иначе карточка показывает «есть связанный документ без доступа» без номера и названия (для `RESTRICTED` — не показывает ничего).
3. Типы связей — справочник студии: делопроизводство может добавить тип без побочных эффектов (`RELATED`-семейство); типы с эффектами фиксированы ядром.

**LITE-проверка.** Секретарь видит «Ответ на», «Отменяет», «Дополняет», «Связанный»; выбор из выпадающего списка при создании исходящего.

**ENT-проверка.** Отмена приказа ГО помечает недействующими 50 копий ознакомления в филиалах через `validity` родителя; переадресация строит цепочку `FORWARDED_TO` через три точки регистрации с сохранением срока от первой.

## 13.9. Кураторство в модели данных

Решение [ADR-003](../ADR/ADR-003-curatorship-as-edge.md): кураторство — связь, а не уровень дерева. Как это читается из данных:

| Вопрос | Где в данных | Как вычисляется |
|---|---|---|
| Кто куратор подразделения X? | `Curatorship{curatorPosition, curatedUnits[], scope, validFrom, validTo}` | Все `Curatorship`, у которых какой-либо `curatedUnits[i].path` — префикс `X.path` и период активен. Денормализуется в `OrgUnit.curator` (ближайший по глубине) |
| Какие документы видит куратор? | `RoleAssignment{role = MANAGER, contextType = CURATED_UNITS}` создаётся автоматически из `Curatorship` | `scopeOk`: `document.scopePath` или `document.ownerUnit.path` начинается с `path` любого курируемого узла (документ 10, п. 10.6) |
| Куда идёт резолюция первого лица? | Маршрут / резолюция использует выражение `curator(ownerUnit)` | Разрешается на момент выдачи задачи; при `null` (LITE) этап пропускается |
| Какой блок указать на карточке? | `Document.curatorBlock` | Снимок при создании и при смене `ownerUnit`; смена куратора блока **не** меняет документы |
| Куратор по теме, а не по подразделению | `Curatorship.topics[]` (опционально) + DMN адресации | DMN выбирает куратора по `document.topics` при нескольких кандидатах |
| Два куратора у одного узла | Две `Curatorship` с разным `scope` (`RESOLUTIONS` / `APPROVAL`) | При пересечении `scope` валидация требует `priority` |
| Куратор ушёл | `Curatorship.validTo` закрывается, новая запись на преемника | Открытые задачи остаются за должностью; если должность вакантна — fallback (документ 2, п. 2.5) |

Кураторство **не** даёт прав на документы с `accessMode = RESTRICTED`, если куратор не является явным участником: иерархическая видимость для закрытых документов выключена (13.11).

**LITE-проверка.** `Curatorship` пуста, `OrgUnit.curator = null`, `curatorBlock = null`; выражения `curator(...)` возвращают `null`, этапы пропускаются молча.

**ENT-проверка.** Зам. по регионам курирует 20 филиалов одной записью; перевод филиала под другого заместителя — правка `curatedUnits`, документы и их `scopePath` не трогаются; видимость куратора пересчитывается на уровне предиката запроса.

## 13.10. Временное замещение, И. О. и доверенности

Три разных жизненных ситуации — три сущности. Смешивать их нельзя: у них разный источник права, разный след в документах и разный аудит.

| Ситуация | Сущность | Источник права | Что получает замещающий | След в документе |
|---|---|---|---|---|
| Должность вакантна или занята, человек **назначен исполняющим обязанности** приказом | `Assignment{type = ACTING}` | Приказ о назначении (`basisDocument`) | Все роли и полномочия должности на период, как штатный; подписывает «И. о. директора» | `signerPosition` = должность, `onBehalfOf = null`, в должности снимок «И. о.» |
| Сотрудник временно отсутствует (отпуск, болезнь, командировка) и **его задачи должен делать другой** | `Substitution` | Правило, введённое сотрудником / руководителем / кадровым событием через `HrPort` | Реляционные и назначенные роли замещаемого в заданной области, кроме Администратора и `AUDIT` | `actedBy` = замещающий, `onBehalfOf` = замещаемый; в листе «за кого» |
| Нужно **право подписи от имени юрлица** лицу, у которого его нет по должности | `PowerOfAttorney` | Доверенность (документ юрлица, при наличии — машиночитаемая через адаптер `SignaturePort`) | Только `SIGN` по видам документов и лимитам доверенности; видимость документов не расширяет | `powerOfAttorney` в подписи, штамп «по доверенности № … от …» |

### `Substitution`

| Атрибут | Описание | LITE |
|---|---|---|
| `absentPosition`, `absentPerson` | Кого замещают (должность; снимок человека) | сотрудник сам |
| `substitutePosition`, `substitutePerson` | Кто замещает | выбирает из списка |
| `validFrom`, `validTo` | Период; `validTo` может быть открытым до события «вернулся» | даты |
| `scope` | `{docKinds[], roles[], registrationPoints[], excludeRestricted: bool}`; пусто = всё, кроме неснимаемого (Администратор, `AUDIT`); при `substitution.scoped = off` всегда «всё» | скрыто = всё |
| `mode` | `REDIRECT` — новые задачи идут замещающему; `SHARED` — оба видят, первый взявший исполняет; `TAKE_OVER` — плюс переназначение уже выданных открытых задач | `REDIRECT` |
| `takeOverPolicy` | Какие существующие задачи переносить при `TAKE_OVER`: `SPECIAL_ONLY`, `ALL`, `NONE` | — |
| `source` | `MANUAL` (адаптер `HrPort` по умолчанию), `HR:<adapter>` при `substitution.from_hr`, `MANAGER` | `MANUAL` |
| `basisDocument` | Приказ об отпуске / командировке (необязателен) | нет |
| `status` | `PLANNED`, `ACTIVE`, `EXPIRED`, `REVOKED` | — |
| `createdBy`, `approvedBy` | Кто создал и кто утвердил (в ENT замещение руководителя утверждает его руководитель) | сам |

### `PowerOfAttorney` (флаг `signature.power_of_attorney`)

| Атрибут | Описание |
|---|---|
| `legalEntity` | Юрлицо-доверитель |
| `principalPosition` | Должность, выдавшая доверенность (первое лицо или лицо с правом передоверия) |
| `attorneyPosition`, `attorneyPerson` | Кому выдана; доверенность персональна — привязана к человеку, должность — для адресации |
| `number`, `issuedAt`, `validFrom`, `validTo` | Реквизиты и период |
| `scope` | `{docTypes[], maxAmount?, currency?, counterpartyTypes[]?, registrationPoints[]?}` |
| `allowsSubdelegation` | Право передоверия |
| `basisDocument` | Сам документ-доверенность в системе (`INTERNAL` / `OUTGOING`), подписанный доверителем |
| `externalRef` | Идентификатор в реестре доверенностей у адаптера `SignaturePort` / `CounterpartyPort`, если применимо |
| `status` | `ACTIVE`, `REVOKED`, `EXPIRED`; `revocationDocument`, `revokedAt` |

### Правила

| № | Правило |
|---|---|
| З1 | Проверка права подписи в момент `SIGN`: `signatory` имеет полномочие по таблице подписантов юрлица **или** активную `PowerOfAttorney`, покрывающую `docType`, сумму и точку регистрации. Иначе задача подписания не создаётся, автору — понятное сообщение |
| З2 | `Substitution` **не передаёт** право подписи от имени юрлица: заместитель подписывает только если сам подписант по юрлицу, И. о. (`ACTING`) или имеет доверенность. Замещение передаёт согласование, резолюции, регистрацию, контроль |
| З3 | `ACTING` на должность с правом подписи даёт право подписи как у должности, если `Position.authorities` не помечено `PERSONAL_ONLY` (например, право первой подписи по банковской карточке) |
| З4 | Все действия замещающего пишутся в аудит с `onBehalfOf`; замещаемый по возвращении получает дайджест действий «за него» |
| З5 | Истечение `validTo` закрывает `Substitution` автоматически (`EXPIRED`); задачи, взятые замещающим в работу, остаются у него до завершения с уведомлением замещаемого |
| З6 | Доверенность с истекшим сроком блокирует `SIGN` до подписания и помечает подписанные ранее документы как валидные (проверка на момент подписи) |
| З7 | Замещение не распространяется на `RESTRICTED`-документы, если `excludeRestricted = true` (по умолчанию в ENT); в LITE замещение полное |
| З8 | Цепочка замещений (A → B, B → C) не схлопывается автоматически: задачи A идут B; если B тоже отсутствует — fallback по оргструктуре, а не к C, чтобы не было неявных передоверий |
| З9 | Перевод или увольнение **замещающего** переводит все `Substitution`, где он `substitute`, в `REVOKED`; замещаемому уведомление «назначьте другого»; задачи, уже взятые замещающим, — по чеклисту перевода |
| З10 | Создание `Assignment{ACTING}` переадресует И. о. открытые задачи, выданные этой должности, включая `SIGN`; `basisDocument` обязателен в ENT (приказ), в LITE основанием служит отметка мастера «Исполняет обязанности», фиксируемая в аудите |

**LITE-проверка.** Один экран «Я в отпуске с … по …, меня замещает X». `scope`, `mode`, доверенности скрыты; директор подписывает сам, при его отсутствии — И. о. через галочку «Исполняет обязанности директора» (создаёт `ACTING`).

**ENT-проверка.** Кадровое событие через `HrPort` создаёт `Substitution` автоматически; руководитель филиала уходит в отпуск — его `UNIT_HEAD` переходит заместителю по области «филиал», а право подписи остаётся у него или у И. о. по приказу; доверенности на 50 директоров филиалов с лимитами по сумме проверяются при каждом подписании.

## 13.11. Модель разграничения доступа и изоляция данных

Полная формула решения и матрица «полномочие × действие» — документ 10. Ролей ровно пять ([документ 12](03-role-model.md)): Сотрудник, Руководитель, Делопроизводитель, Контролёр, Администратор. Здесь — какие данные обеспечивают изоляцию и как читаются три её измерения: горизонтальное, вертикальное и закрытый доступ.

### Данные, на которых стоит изоляция

| Данные | Назначение |
|---|---|
| `OrgUnit.path` | Префиксные запросы «поддерево» для вертикальной видимости |
| `Document.scopePath` | Контур документа: `registrationPoint.path` (изоляция филиалов) или `ownerUnit.path` (изоляция подразделений) |
| `RoleAssignment.contextRef.path` | Поддерево, на котором действует Руководитель / Делопроизводитель / Контролёр |
| `Curatorship.curatedUnits[].path` | Поддеревья куратора |
| `DocumentParticipant` | Проекция реляционных ролей (ниже) |
| `Document.accessMode`, `Document.classification`, `Clearance` | Закрытый доступ и грифы |

### `DocumentParticipant` — проекция реляционных ролей

Реляционные роли документа 10 (п. 10.2.B) логически вычисляются из резолюций, задач, маршрутов и «поделиться». Для фильтрации журналов на 50 филиалов и для режима `RESTRICTED` они **материализуются** при каждом событии в таблицу-проекцию; источником правды остаются сами резолюции, задачи и маршруты, проекция перестраивается из них.

| Атрибут | Описание |
|---|---|
| `document`, `subjectType`, `subjectRef` | Документ и субъект: `POSITION` (по умолчанию) или `PERSON` (внешние, замещение) |
| `relation` | `AUTHOR`, `DOC_REGISTRAR`, `ADDRESSEE`, `RESOLUTION_AUTHOR`, `RESPONSIBLE`, `CO_EXECUTOR`, `TASK_CONTROLLER`, `APPROVER`, `SIGNATORY`, `ACKNOWLEDGER`, `SHARED`, `MEETING_MEMBER`, `PARTICIPANT_MANAGER` |
| `sourceType`, `sourceRef` | Откуда: задача, резолюция, этап маршрута, грант «поделиться», список ознакомления |
| `grantLevel` | `FULL`, `CARD_AND_SHAREABLE`, `TASK_ONLY`, `CARD_ONLY` (для `SHARED` — `READ` / `COMMENT`) |
| `validFrom`, `validTo` | Срок (обязателен для `SHARED`) |
| `grantedBy` | Кто дал (для явных грантов) |

### Привязка отношений: должность или человек

Отношение в `DocumentParticipant` хранит и должность, и снимок человека, но **действует** через одно из них. Это снимает вопрос «что происходит при переводе или увольнении».

| Отношение | Действует через | При переводе / увольнении |
|---|---|---|
| Открытая работа: `RESPONSIBLE`, `CO_EXECUTOR`, `TASK_CONTROLLER`, `ADDRESSEE`, активные `APPROVER` / `SIGNATORY` | Должность | Остаётся за должностью: преемник наследует, до него — fallback на руководителя узла; контролёр может передать за человеком чеклистом перевода (документ 14, п. 14.5) |
| Совершённые действия: решение согласующего, подпись, отметка об ознакомлении, текст резолюции, отчёт | Человек (должность — снимок) | Остаётся у человека для истории и чтения; преемник действия не «наследует» и не может их отменить от чужого имени |
| Живые обязанности автора резолюции: решить по `DECLINED`, по заявке на перенос, отозвать резолюцию, снять поручения своего дерева | Должность (`RESOLUTION_AUTHOR` как полномочие) | Переходят преемнику на должности (в LITE это согласуется с `Task.controller` = должность автора); человек сохраняет чтение. Контролёр может чеклистом передать их за человеком |
| Ожидающая отметка об ознакомлении (`ACKNOWLEDGER` до отметки) | Должность | Выбывший помечается в списке «выбыл» и из знаменателя исключается, преемник добавляется; `ACKNOWLEDGED` считается по актуальному списку |
| Участник маршрута по правилу `PERSON` | Человек | Задача следует за человеком; если он покинул организацию — владельцу маршрута «участник не найден» |
| `AUTHOR` черновика в `DRAFT` без активного маршрута, `SHARED` | Человек | Уезжают с человеком; `ownerUnit` черновика пересчитывается (п. 13.3). Документ на маршруте остаётся в контуре, автор сохраняет `AUTHOR` реляционно |
| `AUTHOR` зарегистрированного документа | Человек для чтения; должность для видимости контура | Автор сохраняет `READ_*`; подразделение видит документ как свой |
| `MEETING_MEMBER` | `Membership` (должность или человек по уставу органа) | По правилам органа (документ 7) |

### Горизонтальная изоляция (филиал А не видит филиал Б)

| № | Правило | LITE (`security.branch_isolation = off`) | ENT (`on`) |
|---|---|---|---|
| Г1 | Базовая видимость карточки есть у субъекта, если `path` его должности начинается с `document.scopePath` | Контур один — видят все | Только свой филиал |
| Г2 | Делопроизводитель видит документы своей точки регистрации (`contextRef = REGISTRATION_POINT`), а не всего юрлица | То же | Канцелярия «Восток» не видит «Запад» |
| Г3 | Документ, адресованный в другой контур, виден там через переадресацию (`FORWARDED_TO`) или через явное участие (`DocumentParticipant`) | — | Исходный контур видит `FORWARDED` без новых файлов |
| Г4 | Поиск по номеру из другого контура возвращает «документ существует в контуре X, запросить доступ» только `REGISTRAR`+ своего юрлица; остальным — ничего | — | Запрос доступа = задача `CHIEF_REGISTRAR` контура X |
| Г5 | Один человек на двух должностях в двух филиалах видит объединение контуров; UI показывает, «в каком качестве» открыт документ | — | Две `Assignment` |
| Г6 | Поручение сотруднику другого филиала даёт ему `RESPONSIBLE` на **этот** документ, не на контур | Не актуально | Да |

### Вертикальная видимость (руководитель видит подчинённые подразделения)

| № | Правило |
|---|---|
| В1 | Руководитель(узел) видит документы, у которых `ownerUnit.path` или `scopePath` начинается с `path` его узла: **вниз по дереву, никогда вверх и не вбок** |
| В2 | Куратор видит вниз от каждого курируемого узла (13.9); в дерево выше курируемых узлов не смотрит |
| В3 | Руководитель(юрлицо) видит всё юрлицо, включая филиалы, несмотря на `branch_isolation`; холдинг — только при контексте `HOLDING` |
| В4 | Контролёр видит документы с поручениями своего контекста и дерево поручений целиком, включая ветви, ушедшие в другие контуры (иначе контроль каскада невозможен) |
| В5 | `PARTICIPANT_MANAGER`: начальник видит документ, в котором его подчинённый — автор, ответственный или согласующий, даже если документ из другого контура; видимость — карточка и файлы, без действий |
| В6 | Вертикальная видимость **не наследуется** на `RESTRICTED` и на документы с грифом выше допуска субъекта |
| В7 | Сотрудник без ролей выше `EMPLOYEE` видит только то, где он участник; «вверх» он не видит ничего, кроме адресованного ему |

### Закрытый доступ (`accessMode = RESTRICTED`, флаг `security.restricted_access`)

Для чувствительных документов руководства (кадровые решения, сделки, конфликты) недостаточно грифа: гриф требует допуска, но внутри допуска видимость всё равно идёт по иерархии. Закрытый доступ отключает иерархию.

| Аспект | Правило |
|---|---|
| Кто видит | Только субъекты из `DocumentParticipant` документа; `SECURITY_OFFICER` — карточку без файлов; `AUDITOR` — всё в режиме чтения; `CHIEF_REGISTRAR` журнала с `isRestricted = true` — для регистрации и корректировки |
| Что выключено | Г1 (контур), В1–В5 (иерархия, кураторы, руководство юрлица, `PARTICIPANT_MANAGER`), поиск по существованию (Г4 возвращает «не найдено»), счётчики в журналах и отчётах не включают документ для не-участников |
| Как исполнители получают работу | Автор резолюции при выдаче поручения выбирает `visibilityGrant`: `FULL`, `CARD_AND_SHAREABLE` (карточка + вложения с `isShareableWithExecutors`), `TASK_ONLY`. По умолчанию для `RESTRICTED` — `CARD_AND_SHAREABLE` |
| Кто устанавливает | `AUTHOR` до регистрации; `TOP_MANAGER` (в LITE — директор как Руководитель(организация), документ 12, п. 12.4), `CHIEF_REGISTRAR`, `SECURITY_OFFICER` — на любом этапе; при установке все `SHARED` без участия отзываются с уведомлением |
| Кто снимает | `SECURITY_OFFICER`; в LITE — тот же человек, что и `CHIEF_REGISTRAR` (разделение выключено). Снятие — с причиной и двойным подтверждением в ENT |
| Совместимость с грифом | Независимы: `RESTRICTED + CONFIDENTIAL` требует и участия, и допуска. `RESTRICTED` работает без грифов — это делает его доступным в LITE |
| Экспорт, печать реестров | `EXPORT` запрещён всем, кроме `AUDITOR`; `DOWNLOAD` — с водяным знаком «закрытый доступ, ФИО, время» |
| Замещение | По правилу З7: замещающий получает доступ только при `excludeRestricted = false` или явном участии |
| Связи | Для не-участника связь с `RESTRICTED`-документом не отображается вовсе (13.8, правило 2) |

### Сводная картина для куратора и головного офиса

Изоляция филиалов не должна лишать руководство обзора. Разводим два уровня доступа: **карточка** (открыть документ) и **сводка** (видеть документ как строку реестра или единицу в отчёте без содержимого). Правила С1–С6 дополняют Г и В, не отменяя их.

| № | Кто | Карточка и файлы | Сводка (реестры, дашборды, дисциплина) | Как считается |
|---|---|---|---|---|
| С1 | Руководитель юрлица (`TOP_MANAGER`) | Всё юрлицо, включая филиалы (В3) | Всё юрлицо с drill-down до карточки | `contextRef = LEGAL_ENTITY` |
| С2 | Куратор (`CURATOR`) | Документы курируемых филиалов и департаментов (В2) | Сводка по курируемым контурам: входящие, на контроле, просрочено, по филиалам | Объединение `curatedUnits[].path` как фильтр |
| С3 | Служба контроля юрлица (`CONTROLLER`, контекст юрлицо) | Документы с поручениями на контроле, деревья целиком (В4) | Исполнительская дисциплина по всем филиалам | Фильтр по `Task.controller` и контексту |
| С4 | Канцелярия ГО (`REGISTRAR` / `CHIEF_REGISTRAR` точки ГО) | Только контур ГО (Г2) | Сквозной реестр регистрации юрлица: номер, дата, вид, филиал, статус — **без** содержания и файлов; при `registration.through_numbering` — по сквозному номеру | Проекция «реестр» из карточек с полями уровня `CARD_ONLY` |
| С5 | Сотрудники ГО без ролей выше `EMPLOYEE` / `UNIT_HEAD` | Только свой контур и участие | Нет сводки по филиалам: ГО как подразделение не равен юрлицу | — |
| С6 | Любая сводка | — | Документ с `RESTRICTED` входит в сводку только для своих участников и `AUDITOR`; документ с грифом выше допуска — как «есть документ с грифом» без реквизитов | `accessModeOk`, `clearanceOk` применяются и к агрегатам |

Правило drill-down: из сводки открывается карточка только там, где у субъекта есть право на карточку по Г и В; иначе строка показывает «документ контура X» и кнопку «Запросить доступ» (Г4). Счётчики в сводке считаются по тем же предикатам, что и журналы (документ 10, п. 10.11), чтобы цифры в дашборде не «утекали» больше, чем список.

**LITE-проверка.** Один контур, С1 совпадает с «директор видит всё», остальное не отличимо от обычных журналов; слово «сводка» в интерфейсе не нужно.

**ENT-проверка.** Филиал «Восток» не видит «Запад» (Г1), но Зам. по регионам видит оба в одном дашборде (С2), Председатель — все 50 (С1), служба контроля — дисциплину по 50 филиалам (С3), канцелярия ГО — сквозной реестр без содержания (С4); рядовой сотрудник ГО не видит филиалы вовсе (С5).

### Сводная матрица: роль × измерение видимости

| Роль (код полномочия) | Горизонталь (чужой контур) | Вертикаль (вниз) | Вертикаль (вверх / вбок) | `RESTRICTED` без участия |
|---|---|---|---|---|
| Сотрудник (`EMPLOYEE`) | Нет; только как участник | Нет | Нет | Нет |
| Руководитель (`UNIT_HEAD`) | Нет; только как участник | Да, своё поддерево | Нет | Нет |
| Руководитель-куратор (`CURATOR`) | Да, курируемые контуры | Да, от курируемых узлов | Нет | Нет |
| Руководитель юрлица (`TOP_MANAGER`) | Да, всё юрлицо | Да | — | Нет |
| Делопроизводитель (`REGISTRAR`, `CHIEF_REGISTRAR`) | Нет; «существует, запросить доступ» | Своя точка регистрации целиком | Нет | Только журнал `isRestricted` |
| Делопроизводитель органа (`CORP_SECRETARY`) | Материалы органа независимо от контура | — | — | Да, если материал органа и секретарь — участник (всегда) |
| Контролёр (`CONTROLLER`) | Дерево поручений своего контекста, включая чужие ветви | Да | Нет | Только документы, где он `TASK_CONTROLLER` |
| Контролёр-аудитор (`AUDITOR`) | Да, чтение | Да | Да | Да, чтение |
| Администратор (`OFFICE_ADMIN`, `SYSTEM_ADMIN`) | Нет содержимого | Нет | Нет | Нет |
| Администратор безопасности (`SECURITY_OFFICER`) | Карточки без файлов | Карточки | Карточки | Карточка без файлов |

Формула документа 10 дополняется пятым множителем: `accessModeOk(subject, document)` = `document.accessMode = SCOPE` **или** субъект есть в `DocumentParticipant` **или** субъект — `AUDITOR` / `SECURITY_OFFICER` (карточка) / `CHIEF_REGISTRAR` закрытого журнала.

**LITE-проверка.** Контур один, иерархия плоская: директор видит всё, начальники отделов — свои отделы, сотрудники — своё. Единственный нужный малой компании инструмент — чекбокс «Закрытый доступ» на кадровых приказах и документах директора: их не видит даже секретарь, если он не зарегистрировал их в закрытом журнале. Грифы и допуски не нужны.

**ENT-проверка.** 50 филиалов изолированы `scopePath`; кураторы и Правление видят вниз по правилам В2–В3; служба контроля видит каскад сквозь контуры; закрытые документы Правления видны только членам, секретарю и аудитору — проекция `DocumentParticipant` делает это одним предикатом в запросе журнала, без постфильтрации и без утечки счётчиков.

## 13.12. Edge-cases

| Ситуация | Правило |
|---|---|
| Исполнитель получил `TASK_ONLY` по закрытому документу и готовит ответ | Исходящий создаётся со связью `IN_EXECUTION_OF`; наследует `RESTRICTED` и список участников задачи; автор исходящего видит только то, что было в поручении |
| Руководитель перевёл документ в `RESTRICTED`, а у документа 12 открытых поручений в трёх филиалах | Все ответственные остаются участниками (проекция не трогается), их `visibilityGrant` понижается до `CARD_AND_SHAREABLE`; руководители филиалов теряют видимость и получают уведомление «документ переведён в закрытый доступ» без содержания |
| Куратор и директор департамента — один человек | Две `RoleAssignment`; видимость объединяется; в `participants` он один раз |
| И. о. назначен на должность, у которой доверенность на имя прежнего человека | Доверенность персональна — не действует; И. о. подписывает по полномочиям должности (З3) или получает свою доверенность |
| Замещающий подписал исходящее от имени юрлица | Запрещено З2, если он сам не подписант / не И. о. / без доверенности; задача подписания к нему не приходит, автору — сообщение «подписант отсутствует, назначьте И. о. или другого подписанта» |
| Приказ отменён приказом, который сам потом отменили | `validity` первого пересчитывается: `IN_FORCE`, если `CANCELS` второго снята его отменой; история связей показывает цепочку |
| Два документа ссылаются друг на друга `IN_REPLY_TO` | Валидация: цикл запрещён для направленных типов с эффектом; допустим только `RELATED` |
| Удалили `Curatorship`, а у куратора 40 задач по блоку | Задачи остаются (они на должности, не на связи); видимость по контуру пропадает, остаётся реляционная по каждому документу |
| LITE-компания включила `RESTRICTED` на 300 документах и перешла в ENT | Ничего не меняется: `RESTRICTED` не зависит от контуров и грифов |
| Внешний независимый директор — участник `RESTRICTED`-вопроса Правления | `DocumentParticipant{subjectType = PERSON, relation = MEETING_MEMBER}`; доступ только через явное участие, как и у всех `EXTERNAL` |
| Версия v2 создана после отказа подписанта, у v1 была подпись второго подписанта | Подпись v1 остаётся с `appliesToVersion = 1`, пометка `SUPERSEDED_BY_VERSION`; v2 требует обеих подписей |
| Проекция `DocumentParticipant` разошлась с задачами после сбоя | Фоновая сверка перестраивает проекцию из источников правды; расхождение — инцидент в аудит |

## 13.13. Что стоит вынести на комитет

| Вопрос | Варианты | Рекомендация |
|---|---|---|
| `AgendaItem` и `Protocol` как наследники `Document` | A. Наследники (единые права, версии, связи). B. Отдельные сущности со ссылкой на документ-материал | A: меньше дублирования, один поиск; цена — статусы этих типов расходятся с общим набором, что уже допускает `status` по типу |
| Материализация `DocumentParticipant` | A. Проекция, перестраиваемая по событиям. B. Вычисление на каждый запрос | A: иначе журналы ENT не фильтруются на уровне запроса; риск расхождения закрывается сверкой |
| `PowerOfAttorney` в ядре | A. Сущность ядра с проверкой при `SIGN`. B. Полностью на стороне адаптера `SignaturePort` | A с `externalRef`: ядро обязано знать, кто имел право подписать, независимо от провайдера |
| `RESTRICTED` в LITE по умолчанию | A. Доступен (чекбокс). B. Только в ENT | A: кадровые приказы есть и в компании на 30 человек |
| Ось `validity` для приказов | A. Вычисляемая из связей. B. Ручная отметка «утратил силу» | A, с ручным переопределением только у `CHIEF_REGISTRAR` с причиной |
| Доверенность персональна или на должность | A. Персональна (юридически корректно). B. На должность (удобно) | A; удобство даёт `ACTING` |

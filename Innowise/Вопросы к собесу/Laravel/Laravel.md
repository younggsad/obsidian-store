---
custom-width: 80
---
# Laravel — Middle / Senior

Конспект для собеседования · Laravel 13.x · 25 вопросов

Сначала ответь на вопрос вслух. Назови механизм, приведи пример сбоя и объясни компромисс. Затем сравни ответ с английским вариантом в конце блока. Ссылки перед ответами ведут в документацию Laravel.

- [[#Архитектура и контейнер]] · 1–5
- [[#HTTP и доступ]] · 6–9
- [[#Eloquent и база данных]] · 10–15
- [[#API и асинхронная обработка]] · 16–20
- [[#Эксплуатация и тесты]] · 21–25

# Архитектура и контейнер

## 01. Как Laravel обрабатывает запрос?

Точка входа HTTP — `public/index.php`. Composer подключает автозагрузку, `bootstrap/app.php` создаёт и настраивает приложение. HTTP Kernel запускает загрузку фреймворка, включая конфигурацию и провайдеры. Запрос проходит через глобальные middleware. Router находит маршрут, запускает его middleware и передаёт управление обработчику. Ответ проходит обратно через уже пройденные middleware.

Middleware может вернуть ответ досрочно. Например, если контроллер не вызван, а клиент получил 429, сначала проверь ограничение частоты запросов. Если запрос отсутствует в логах Laravel, проверь ещё и reverse proxy.

В обычном PHP-FPM приложение загружается заново для каждого запроса. В Octane один worker обслуживает много запросов. От этого зависит время жизни состояния в памяти.

[lifecycle](https://laravel.com/docs/13.x/lifecycle)

**Interview answer**

Laravel boots the application, runs global middleware, matches a route and executes its middleware before calling the handler. The response travels back through the pipeline. When a controller is never reached, I check where the request could have been rejected, starting with the proxy and middleware.

## 02. Как контейнер разрешает зависимости?

Dependency Injection означает, что объект получает зависимости извне. Service Container собирает граф этих объектов. Для конкретного класса контейнер может через Reflection исследовать конструктор и рекурсивно создать зависимости. Для интерфейса обычно нужно указать реализацию, для скалярного аргумента — источник значения.

```php
$this->app->bind(PaymentGateway::class, StripeGateway::class);
```

Если одна реализация нужна только определённому потребителю, применяют contextual binding через `when()->needs()->give()`. Глобальная замена затронула бы остальных потребителей.

Вызов `app(PaymentGateway::class)` внутри бизнес-метода скрывает зависимость. По конструктору проще понять требования класса и подставить тестовую реализацию.

[container](https://laravel.com/docs/13.x/container)

**Interview answer**

The container resolves concrete classes recursively using constructor type hints. I bind an interface when the container needs to choose an implementation. If that choice depends on the consumer, I use contextual binding and keep the dependency explicit in the constructor.

## 03. Чем отличаются bind, singleton и scoped?

- `bind` обычно создаёт новый объект при каждом разрешении.
- `singleton` возвращает один экземпляр в рамках контейнера. У разных процессов свои экземпляры.
- `scoped` переиспользует экземпляр внутри одного жизненного цикла. Laravel очищает такие экземпляры перед следующим запросом Octane или заданием queue worker.

Тонкая ошибка возникает, когда singleton получает scoped-объект в конструкторе и хранит ссылку. Очистка контейнера не удалит эту ссылку. Так данные предыдущего клиента могут попасть в следующий запрос. Передавай контекст в метод либо сократи время жизни зависимого сервиса.

[container](https://laravel.com/docs/13.x/container)

**Interview answer**

I choose a binding based on how long its state is valid. A singleton can outlive a request in a long-running worker. Even a scoped dependency can leak if a singleton captures it, so I pass request-specific data at call time or scope both objects.

## 04. Что делают Service Providers и Facades?

Провайдер описывает сборку приложения. В `register()` регистрируют зависимости. В `boot()` можно использовать сервисы других зарегистрированных провайдеров, например для настройки обработчиков. Попытка разрешить чужой сервис слишком рано делает результат зависимым от порядка регистрации.

Вызов `Cache::get('key')` выглядит статическим. Facade через `__callStatic` перенаправляет вызов объекту, который разрешается из контейнера. Поэтому у Laravel Facades есть поддержка подмен в тестах.

Facade удобен для короткой интеграции с фреймворком. Когда класс использует много внешних сервисов, параметры конструктора лучше показывают его связи и помогают заметить лишние обязанности.

[facades](https://laravel.com/docs/13.x/facades)

**Interview answer**

Providers register bindings and boot framework integrations. A facade is a static-looking proxy to an underlying service, which is why Laravel can mock it. I prefer constructor injection when collaborators are central to the class’s behavior.

## 05. Как разделить обязанности между Controller, Service и Repository?

Controller переводит HTTP-запрос в вызов операции и формирует ответ. Прикладная операция, которую часто называют Action или Service, координирует шаги и задаёт границу транзакции. Правило, зависящее только от состояния сущности, удобно держать рядом с ней. DTO фиксирует форму данных, но сам по себе не доказывает их корректность.

Eloquent реализует Active Record. Модель представляет запись и умеет сохранять себя. Для сложной выборки часто достаточно scope или отдельного Query Object. Repository оправдан, когда контракт скрывает значимые детали хранения или выражает устойчивую операцию предметной области.

На ревью спроси, что изменится при замене реализации. Если интерфейс возвращает Eloquent Builder, вызывающий код по-прежнему зависит от Eloquent. Такая граница может быть полезна для повторного использования запроса, но независимость от ORM она не обеспечивает.

[eloquent](https://laravel.com/docs/13.x/eloquent)

**Interview answer**

I keep HTTP concerns in the controller and put transaction boundaries in the use case. I start with Eloquent and extract a repository when it hides a meaningful persistence decision. An interface that simply mirrors the ORM adds maintenance cost without giving me much flexibility.

# HTTP и доступ

## 06. Как связаны маршрутизация, middleware и Model Binding?

Route Model Binding преобразует параметр маршрута в модель. Для `{article:slug}` поиск выполняется по slug. При отсутствии модели стандартный результат — 404. Порядок middleware важен. Если проверка использует готовую модель, binding уже должен быть выполнен.

Для `/teams/{team}/projects/{project}` два существующих ID ещё не доказывают, что проект принадлежит команде. `scopeBindings()` позволяет искать дочернюю модель через отношение родителя. Отдельно проверяют право текущего пользователя на действие.

Ограничение частоты удобно привязать к пользователю или клиенту API. Один лимит по IP может объединить множество сотрудников за общим NAT.

[routing](https://laravel.com/docs/13.x/routing)

**Interview answer**

Model binding resolves route parameters into models. For nested resources I scope the child lookup to the parent, then authorize the action against the resolved model. Those checks answer different questions about the relationship and the caller’s permissions.

## 07. Что гарантируют Form Request и validated()?

Form Request позволяет подготовить входные данные в `prepareForValidation()`, проверить разрешение через `authorize()` и описать правила в `rules()`. Ошибка валидации для запроса, ожидающего JSON, обычно даёт 422. Для обычной HTML-формы Laravel обычно возвращает redirect с ошибками в сессии.

В PATCH различай отсутствующее поле и явный `null`. Правило `sometimes` применяет остальные правила только при наличии поля. `nullable` допускает null. Для вложенного объекта перечисляй разрешённые ключи, например `'profile' => 'array:name,timezone'`, и валидируй значения отдельно.

`unique` проверяет состояние на момент SELECT. Два конкурентных запроса могут пройти проверку. Окончательную гарантию даёт уникальное ограничение БД.

[validation](https://laravel.com/docs/13.x/validation)

**Interview answer**

I use a Form Request for input preparation, authorization and validation. For partial updates I distinguish missing fields from explicit nulls and restrict nested keys. A uniqueness rule improves feedback, but the database constraint enforces uniqueness under concurrency.

## 08. Чем отличаются authentication, authorization, guard и provider?

Authentication устанавливает личность. Guard определяет, как она устанавливается в текущем запросе, например через сессию. User Provider отвечает за получение пользователя из хранилища. Это отдельное понятие от Service Provider.

Authorization определяет разрешённые действия. Gate удобно использовать для общей способности, например входа в административную панель. Policy группирует правила вокруг ресурса. Проверка роли не заменяет проверку принадлежности записи организации.

Для API отсутствие действительных учётных данных обычно даёт 401, отказ уже известному пользователю — 403. Чтобы не раскрывать существование чужого ресурса, отказ можно намеренно представить как 404. Список записей также нужно ограничивать в запросе. `viewAny` сам по себе строки не фильтрует.

[authentication](https://laravel.com/docs/13.x/authentication) · [authorization](https://laravel.com/docs/13.x/authorization)

**Interview answer**

A guard determines how a request is authenticated, and a user provider retrieves the identity. Policies decide what that identity can do. For a multi-tenant API I scope list queries to the tenant and authorize individual actions, including updates and deletes.

## 09. Как выбрать между Sanctum, сессией и OAuth?

Для собственной SPA и API с общим корневым доменом Sanctum поддерживает сессионную аутентификацию. Браузер отправляет cookie автоматически, поэтому изменяющие состояние запросы требуют защиты от CSRF. Для SPA на другом поддомене важны настройки stateful domains, cookie и запросов с credentials.

Для мобильного клиента или простого API можно выдавать персональные Bearer-токены Sanctum с ограниченными abilities. Для полноценной делегации доступа сторонним приложениям через OAuth 2.0 рассматривают Passport.

У first-party SPA метод `tokenCan()` может вернуть true по замыслу Sanctum. Доступ к конкретному объекту всё равно проверяет Policy. CORS управляет доступом браузерного JavaScript к cross-origin ответам и не устанавливает личность клиента.

[sanctum](https://laravel.com/docs/13.x/sanctum) · [csrf](https://laravel.com/docs/13.x/csrf)

**Interview answer**

For a first-party SPA I use Sanctum’s session authentication with CSRF protection. For simple API clients I can issue scoped personal access tokens. If third parties need delegated OAuth access, I consider Passport. Resource policies still apply in all three cases.

# Eloquent и база данных

## 10. Когда Eloquent выполняет SQL и откуда берётся N+1?

`$order->items()` возвращает объект отношения, на который можно добавить условия. `$order->items` возвращает загруженный результат и при необходимости запускает запрос. Результат кешируется в экземпляре модели. После изменения данных старое отношение может потребовать перезагрузки.

Если в цикле по 100 заказам обращаться к незагруженному customer, можно получить 101 запрос. `Order::with('customer')->get()` для обычного belongsTo обычно укладывается в два. Для morphTo число запросов зависит от количества типов.

Ловушка — вызвать `$order->items()->count()` в цикле после eager loading. Это новый SQL каждый раз. Если нужен только размер, возьми `withCount('items')`. В разработке `Model::preventLazyLoading()` помогает обнаруживать случайную ленивую загрузку.

[eloquent-relationships](https://laravel.com/docs/13.x/eloquent-relationships)

**Interview answer**

I distinguish the relationship method, which builds a query, from the property, which returns related data. I eager load what the response needs and use withCount for counts. I also inspect query counts because calling a relationship method inside a loop can still trigger N+1.

## 11. Как работают mass assignment, casts и model events?

`$fillable` задаёт разрешённые атрибуты для массового присваивания через `fill`, `create` и обновление экземпляра. Прямое присваивание свойства и массовый запрос через Builder обходят эту защиту. Системные поля вроде `owner_id` лучше получать из доверенного контекста.

Casts преобразуют представление значений между PHP и хранилищем, например строку статуса в Enum. `isDirty()` показывает несохранённые изменения, `wasChanged()` — изменения последнего сохранения.

`Order::where(...)->update([...])` не загружает каждую модель. События `updating` и `updated` для отдельных экземпляров не сработают. Если аудит зависит от Observer, массовая операция оставит пробел. Реши заранее, как регистрировать такие изменения.

[eloquent](https://laravel.com/docs/13.x/eloquent)

**Interview answer**

Mass assignment rules apply to specific model operations. Bulk updates bypass per-model events because no models are hydrated. If auditing is mandatory, I make sure bulk writes have an explicit audit path and test that path separately.

## 12. Как искать и исправлять медленные SQL-запросы?

Сначала раздели две причины задержки — один дорогой SQL и много дешёвых запросов. `DB::listen()` показывает отдельные запросы. `DB::whenQueryingForLongerThan()` позволяет реагировать на суммарное время запросов за запрос приложения. Не записывай чувствительные bindings в логи.

Для выборки `WHERE tenant_id = ? AND status = ? ORDER BY created_at DESC, id DESC LIMIT 50` кандидат на B-tree индекс — `(tenant_id, status, created_at, id)`. Начальные равенства сужают диапазон, оставшиеся поля поддерживают порядок. Если status часто отсутствует, этот же индекс может оказаться хуже для сортировки.

Проверь план через EXPLAIN на реалистичных данных. Смотри на количество прочитанных строк, сортировку и расхождение оценок с фактом. EXPLAIN ANALYZE исполняет запрос. Индексы занимают место и увеличивают стоимость записи.

[database](https://laravel.com/docs/13.x/database) · [queries](https://laravel.com/docs/13.x/queries)

**Interview answer**

I first separate query count from query latency. Then I inspect the execution plan and design an index around the actual filter and sort order. I verify it with representative data and measure the write overhead before keeping it.

## 13. Как обрабатывать миллионы записей и выбирать пагинацию?

`get()` материализует весь набор. `chunk()` обрабатывает порции, `lazy()` отдаёт элементы через LazyCollection поверх порций. `cursor()` гидратирует модели по одной, но не поддерживает eager loading отношений, а драйвер PDO может буферизовать исходные результаты.

Если в процессе меняется поле фильтра, OFFSET может пропустить строки. После обработки первых 100 записей со статусом pending они исчезнут из выборки. Следующий OFFSET 100 пропустит ещё 100. Используй `chunkById()` или `lazyById()` со стабильным ключом.

Для UI `paginate()` обычно считает общее количество, `simplePaginate()` обходится без него. `cursorPaginate()` продолжает выборку по значениям сортировки. Нужен однозначный порядок, например `created_at, id` без NULL. Переход на произвольную страницу по номеру теряется. Курсор не фиксирует снимок данных.

[eloquent](https://laravel.com/docs/13.x/eloquent) · [pagination](https://laravel.com/docs/13.x/pagination)

**Interview answer**

For a batch that updates its own filter, I use chunkById with a stable key to avoid skipping rows. For a large feed I prefer cursor pagination with a unique tie-breaker. The trade-off is losing direct page-number navigation and a built-in total count.

## 14. Почему одной транзакции иногда недостаточно?

`DB::transaction()` фиксирует изменения при успешном завершении callback и откатывает их при вышедшем исключении. Если поймать исключение внутри и вернуть false, Laravel увидит нормальное завершение. Транзакция действует в пределах подключения и не откатывает внешний HTTP-вызов.

Атомарность не запрещает двум запросам прочитать одинаковый остаток. Для простого списания выгодно объединить условие и изменение в один SQL. Количество должно быть заранее проверено как положительное целое.

```php
$changed = DB::table('products')
    ->where('id', $id)
    ->where('stock', '>=', $quantity)
    ->decrement('stock', $quantity);

if ($changed !== 1) {
    throw new StockUnavailable();
}
```

Если вместе со списанием создаётся заказ, оба изменения помещают в одну транзакцию. Для повторной отправки того же заказа отдельно нужна идемпотентность.

[database](https://laravel.com/docs/13.x/database) · [queries](https://laravel.com/docs/13.x/queries)

**Interview answer**

A transaction gives me atomicity, but concurrent transactions may still read the same stock level. I use a conditional update and check the affected row count. If the order and stock change must succeed together, I wrap both writes in one transaction.

## 15. Когда выбирать pessimistic или optimistic locking?

При пессимистической блокировке читают строку через `lockForUpdate()` внутри транзакции, проверяют состояние и сохраняют изменения. Конкурирующие записи могут ждать. Подходит для короткой операции с высокой вероятностью конфликта. Блокировку нельзя держать, пока пользователь заполняет форму.

Оптимистический подход хранит версию записи. Клиент присылает прочитанную версию. Сервер выполняет `UPDATE ... SET version = version + 1 WHERE id = ? AND version = ?` вместе с изменениями. Ноль обновлённых строк означает, что исходное условие уже не выполнено. Можно предложить перечитать запись. В обычном Eloquent save эта проверка автоматически не появляется.

Deadlock возникает при циклическом ожидании. Блокируй записи в одинаковом порядке, сокращай транзакции. `DB::transaction($callback, attempts: 3)` допускает повтор при распознанных конфликтах. Код callback может исполниться несколько раз.

[queries](https://laravel.com/docs/13.x/queries) · [database](https://laravel.com/docs/13.x/database)

**Interview answer**

I use pessimistic locking for short, highly contested updates. For edits that span user interaction, I use a version check and handle stale writes explicitly. To reduce deadlocks I lock rows in a consistent order and keep retried transactions free of external side effects.

# API и асинхронная обработка

## 16. Как спроектировать стабильный API на Laravel?

API Resource задаёт внешний контракт ответа. Прямой возврат модели связывает JSON с доступными атрибутами и загруженными отношениями. В Resource используй `whenLoaded('customer')`, чтобы сериализация не инициировала лишний SQL. Нужные отношения загружает вызывающий код.

Для создания ресурса обычно возвращают 201 и Location, для принятой фоновой операции — 202 и адрес проверки состояния, для успешного ответа без тела — 204. Ошибки полей удобно возвращать с 422, конфликт состояния — с 409. Для условного запроса с устаревшим If-Match подходит 412.

Для повторяемого POST храни ключ идемпотентности в контексте клиента и операции, отпечаток содержимого и результат. Уникальное ограничение защищает от одновременного создания двух операций. Повтор с другим содержимым под тем же ключом отклоняй. Для незавершённой операции явно определи ответ.

[eloquent-resources](https://laravel.com/docs/13.x/eloquent-resources)

**Interview answer**

I use API Resources to keep the response contract independent of the database schema. For retryable POST requests, I scope an idempotency key to the caller and operation, check the payload, and persist the outcome. A concurrent duplicate must not start a second operation.

## 17. Когда нужны Events, Listeners, Observers и Jobs?

Event выражает факт, например OrderPlaced. Listener реагирует на него. Один факт могут независимо обрабатывать аналитика и уведомления. Job выражает поручение, например GenerateInvoice. Observer реагирует на события жизненного цикла Eloquent и удобен, когда поведение действительно связано с сохранением модели.

Обычный listener выполняется синхронно. Для очереди listener реализует `ShouldQueue`, а фактическая асинхронность зависит от драйвера. Отправка события сама по себе не ускоряет ответ.

Критичный порядок шагов лучше сделать явным в операции. Если создание заказа невозможно без резерва товара, не прячь резерв в необязательном фоновом listener. Для реакции после фиксации данных есть `ShouldDispatchAfterCommit` у события и `ShouldQueueAfterCommit` у queued listener.

[events](https://laravel.com/docs/13.x/events) · [queues](https://laravel.com/docs/13.x/queues)

**Interview answer**

An event describes something that happened, while a job requests work. I use listeners for independent reactions and keep mandatory steps explicit in the use case. Events are synchronous by default, so I deliberately choose which listeners can run later.

## 18. Почему задание очереди может выполниться дважды?

Worker резервирует задание, выполняет его и подтверждает обработку. Если процесс остановился после внешнего эффекта, но до подтверждения, очередь может выдать задание повторно. Проектируй обработчик в расчёте на повторную доставку.

Для Redis или database `retry_after` определяет, когда зависшее зарезервированное задание снова станет доступно. Worker timeout должен быть короче с запасом. Например, HTTP timeout 10 секунд, лимит задания 45 секунд и retry_after 75 секунд, если все попытки HTTP укладываются в общий бюджет. У SQS аналогичную роль играет visibility timeout.

`tries` ограничивает попытки, `backoff` задаёт задержки. Повторяй временные сбои, отделяй постоянные ошибки. Следи за возрастом старейшего задания и failed jobs. Перед ручным повтором выясни, какой эффект уже произошёл.

[queues](https://laravel.com/docs/13.x/queues)

**Interview answer**

A worker can crash after performing a side effect but before acknowledging the job. I assume redelivery, make the handler idempotent and set the worker timeout below the reservation timeout. I monitor queue age as well as failures because a growing backlog can hide behind a low error rate.

## 19. Чем отличаются ShouldBeUnique, WithoutOverlapping и идемпотентность?

`ShouldBeUnique` пытается получить блокировку при постановке задания по его идентификатору уникальности. `ShouldBeUniqueUntilProcessing` освобождает её перед обработкой. Для распределённого запуска нужен общий cache store с поддержкой блокировок.

Job middleware `WithoutOverlapping` ограничивает одновременное выполнение по ключу. Два задания всё ещё могут пройти одно за другим. Возврат задания в очередь расходует попытки. Срок блокировки должен учитывать нормальную длительность задачи и восстановление после падения.

Идемпотентность — свойство результата. Для выставления счёта можно закрепить уникальность по order_id, а во внешний сервис отправлять стабильный ключ операции. Локальная отметка «выполнено» после HTTP-запроса оставляет окно для сбоя.

[queues](https://laravel.com/docs/13.x/queues)

**Interview answer**

A unique job limits duplicate dispatches. WithoutOverlapping serializes execution for a shared key. Neither guarantees a single business effect after a crash. I enforce that separately using a database constraint or a stable idempotency key accepted by the external provider.

## 20. Как связать транзакцию и очередь без потери события?

Если отправить Job внутри открытой транзакции, быстрый worker может не увидеть новую запись. `ProcessOrder::dispatch($id)->afterCommit()` откладывает отправку до commit. При rollback отложенная отправка отменяется. Похожее поведение можно включить через `after_commit` подключения очереди.

Остаётся окно между успешным commit и отправкой сообщения брокеру. Если процесс упал в этот момент, заказ сохранён, но сообщение потеряно. Для критичной доставки применяют Transactional Outbox.

1. В одной транзакции записать заказ и строку outbox с уникальным event ID.
2. Отдельным процессом публиковать неотправленные события и отмечать успешные.
3. На стороне получателя учитывать уже обработанные event ID.

Сбой между публикацией и отметкой создаёт дубль. Нужны повторная обработка, мониторинг старых строк и политика очистки. Для некритичного письма эта сложность может оказаться избыточной.

[queues](https://laravel.com/docs/13.x/queues)

**Interview answer**

After-commit dispatch prevents a worker from reading uncommitted data. It still leaves a crash window between the database commit and broker publication. For critical events I write an outbox record in the same transaction, publish it separately and deduplicate deliveries on the consumer side.

# Эксплуатация и тесты

## 21. Как кешировать данные и избежать cache stampede?

При cache-aside приложение читает кеш, при промахе обращается к источнику и сохраняет результат с TTL. В Laravel это удобно выразить через `Cache::remember()`. В ключ включай все измерения, меняющие результат, например tenant, язык, версию и фильтры. Персональные результаты требуют корректной изоляции.

Если популярный ключ истёк, множество запросов могут одновременно начать вычисление. Для дорогого пересчёта возьми `Cache::lock()` и повторно проверь кеш после получения блокировки. Если допустимы слегка устаревшие данные, `Cache::flexible('stats', [30, 120], $callback)` отдаёт свежий результат первые 30 секунд, затем до возраста 120 секунд может вернуть старый и отложить обновление.

Инвалидируй после commit. Даже тогда читатель со старым снимком может позже записать устаревшее значение. Когда это критично, используй версионный ключ или читай из основного хранилища. Сначала определи допустимый возраст данных.

[cache](https://laravel.com/docs/13.x/cache)

**Interview answer**

I define the acceptable staleness before choosing a cache policy. For expensive keys I use a shared lock with a second lookup, or stale-while-revalidate when stale data is acceptable. I include tenant and visibility context in cache keys and invalidate after commit.

## 22. Как делать устойчивые вызовы внешнего API?

У Laravel HTTP Client обычный ответ 4xx или 5xx по умолчанию не вызывает исключение. Проверяй `failed()` или вызывай `throw()`. Сетевой сбой может привести к ConnectionException без HTTP-ответа. Задавай `connectTimeout()` и `timeout()` с учётом общего времени операции.

Timeout после POST означает неизвестный результат. Провайдер мог принять операцию, а ответ потерялся. Перед повтором используй тот же ключ идемпотентности либо запроси состояние операции. Для временных ошибок применяй ограниченные повторы с растущей задержкой и случайным разбросом. Учитывай Retry-After при 429.

Три попытки HTTP внутри каждой из пяти попыток Job дают до 15 обращений. Ограничивай общий бюджет и передавай correlation ID. Не логируй токены и полные чувствительные payload.

[http-client](https://laravel.com/docs/13.x/http-client)

**Interview answer**

I distinguish HTTP error responses from transport failures and set explicit connection and request timeouts. A timeout after a write leaves the outcome unknown. I retry only when the operation is safe to repeat and account for retries at both the HTTP and queue layers.

## 23. Как запускать Scheduler и Octane на нескольких серверах?

Scheduler обычно запускают через `schedule:run` каждую минуту. `onOneServer()` выбирает один сервер для конкретного планового запуска. `withoutOverlapping()` предотвращает наложение нового запуска на предыдущий. Для общей координации нужен поддерживаемый общий кеш. Для нескольких вариантов одной задачи задай разные имена.

Если расписание лишь ставит Job в очередь, блокировка планировщика заканчивается после постановки. Защиту самой фоновой работы реализуют отдельно. Для ежедневного отчёта полезно закрепить уникальность по организации и отчётной дате. Учитывай часовой пояс и переходы летнего времени.

Octane держит загруженное приложение в памяти. Статические массивы могут расти между запросами, а сохранённый Request — устареть. Передавай актуальный контекст в метод. Контролируй память процесса и обновляй workers при деплое.

[scheduling](https://laravel.com/docs/13.x/scheduling) · [octane](https://laravel.com/docs/13.x/octane)

**Interview answer**

I use onOneServer to elect a scheduler instance and withoutOverlapping to prevent overlapping scheduled runs. If the task only dispatches a job, I protect the job separately. With Octane I also review static state and long-lived services for cross-request leaks.

## 24. Какие тесты действительно проверяют гарантии приложения?

Unit-тест удобен для чистого правила без загрузки Laravel. Feature-тест загружает приложение и может проверить маршрут, middleware, Policy, БД и HTTP-ответ вместе. `RefreshDatabase` помогает изолировать данные. Для блокировок и специфичного SQL используй ту же СУБД, что в production, и отдельные подключения или процессы.

`Queue::fake()` позволяет проверить факт постановки, но обработчик не запускается. Отдельно исполни Job дважды и проверь конечное состояние. `Http::fake()` имитирует ответы провайдера, `Http::preventStrayRequests()` ловит непредусмотренный сетевой вызов.

Для операции оплаты проверь четыре исхода — успех, повтор с тем же ключом, timeout с неизвестным результатом и отказ в доступе. Проверяй и отсутствие побочных эффектов после отказа. Последовательные повторы проверяют идемпотентность, но сами по себе не воспроизводят гонку.

[http-tests](https://laravel.com/docs/13.x/http-tests) · [mocking](https://laravel.com/docs/13.x/mocking)

**Interview answer**

I choose tests based on the guarantee I need. A queue fake proves dispatch, so I test the handler separately, including repeated execution. For locking behavior I use independent connections against the production database engine and assert the final state, not just the HTTP response.

## 25. Как выпускать изменения без простоя и диагностировать регрессии?

При постепенном деплое старый и новый код работают одновременно. Используй expand–migrate–contract. Сначала добавь совместимое поле. Затем выпусти код, который поддерживает старый формат и заполняет новый. Перенеси исторические данные порциями, проверь расхождения и переключи чтение. Удаляй старое поле только после вывода старых процессов и обработки старых заданий.

Проверь, какие блокировки возьмёт DDL на целевой СУБД. Обратная миграция не восстановит потерянные данные автоматически. Иногда безопаснее откатить код, оставив расширенную схему. После `config:cache` обращайся к настройкам через `config()`, а `env()` оставляй в конфигурационных файлах.

Обнови долгоживущие процессы, включая queue workers и Octane. Сравни до и после релиза долю 5xx, p95 времени ответа, время SQL и возраст очереди. p95 в 800 мс означает, что примерно 95% наблюдений уложились в 800 мс. Разбей метрики по маршрутам и версиям, чтобы среднее не скрыло локальную деградацию.

[deployment](https://laravel.com/docs/13.x/deployment) · [migrations](https://laravel.com/docs/13.x/migrations)

**Interview answer**

I deploy backward-compatible schema changes first, backfill in batches and switch reads only after verification. I remove old columns once old workers and queued payloads are gone. During rollout I compare tail latency, errors and queue age by release, with a rollback plan that keeps the schema compatible.

---
custom-width: 80
---
---
## Карта тем

|Часть|Блоки|
|---|---|
|I. Основы|0. PHP · 1. Старт и структура · 2. Жизненный цикл|
|II. HTTP|3. Маршруты · 4. Контроллеры, Request, Response · 5. Middleware · 6. Валидация · 7. Ошибки и логи|
|III. Ядро|8. Container и DI · 9. Providers · 10. Фасады и контракты · 11. Конфигурация|
|IV. Данные|12. Миграции · 13. Query Builder · 14. Eloquent · 15. Связи · 16. Eloquent: продвинутое · 17. Транзакции и блокировки · 18. Коллекции|
|V. Интерфейсы|19. Blade и фронтенд · 20. API · 21. Аутентификация · 22. Авторизация|
|VI. Асинхронность|23. Очереди · 24. События · 25. Уведомления и почта · 26. Планировщик и команды|
|VII. Инфраструктура|27. Кэш · 28. Файлы и HTTP-клиент · 29. Безопасность · 30. Производительность · 31. Деплой|
|VIII. Качество|32. Тестирование · 33. Архитектура · 34. Пакеты и экосистема · 35. System design|

---

# Часть I. Основы

## Блок 0. PHP, без которого Laravel не понять

> [!abstract] Кратко
> 
> Laravel активно использует ООП, замыкания, интерфейсы, трейты, атрибуты и рефлексию.

### 0.1. ООП

- **Класс / объект** — шаблон и экземпляр.
- **Инкапсуляция** — `public`, `protected`, `private`.
- **Наследование** — `extends`, только один родитель.
- **Интерфейс** — контракт: какие методы есть. Можно реализовать несколько.
- **Абстрактный класс** — общая реализация + обязательные методы.
- **Трейт** — переиспользование кода без наследования (`HasFactory`, `SoftDeletes`).
- **Полиморфизм** — разные реализации одного контракта.

### 0.2. Современный PHP

```php
enum TaskStatus: string
{
    case Todo = 'todo';
    case Done = 'done';
}

final class TaskData
{
    public function __construct(
        public readonly string $title,          // promotion + readonly
        public readonly ?int $assigneeId = null,
    ) {}
}

$label = match ($status) {
    TaskStatus::Todo => 'Новая',
    TaskStatus::Done => 'Готова',
};

$city = $user?->address?->city ?? 'неизвестно';   // nullsafe
$ids  = array_map(fn ($t) => $t->id, $tasks);     // стрелочная функция
```

### 0.3. Что стоит за «магией»

- **Reflection** — контейнер читает типы конструктора и создаёт зависимости.
- **Магические методы** — `__get` (атрибуты модели), `__call`, `__callStatic` (фасады, scopes).
- **Composer autoload (PSR-4)** — пространство имён соответствует папке: `App\Models\Task` → `app/Models/Task.php`.

### 0.4. Как работает PHP на сервере

Классический PHP-FPM: каждый запрос стартует с чистого состояния, после ответа память освобождается. OPcache хранит скомпилированный байткод. **Senior:** при Octane и в воркерах очередей процесс живёт долго, поэтому состояние между запросами сохраняется.

> [!question] Вопросы
> 
> **Интерфейс или абстрактный класс?**
> 
> Интерфейс — когда нужен только контракт. Абстрактный класс — когда есть общий код для наследников.
> 
> **Зачем трейты и чем они опасны?**
> 
> Дают общий код разным классам. Опасны скрытыми зависимостями и конфликтами имён.

### Теория подробно

**Типизация.** PHP динамически типизирован, но поддерживает типы параметров, возврата и свойств. С `declare(strict_types=1)` неподходящий скалярный тип не приводится, а вызывает `TypeError`.

**Замыкания.** Анонимная функция — объект `Closure`. Обычная берёт внешние переменные через `use`, стрелочная захватывает их сама по значению. Замыкания лежат в основе маршрутов, коллекций и привязок контейнера.

**Значения и ссылки.** Массивы копируются при присваивании (фактически при первом изменении, copy-on-write). Объекты передаются по идентификатору: обе переменные указывают на один объект.

**Атрибуты** — метаданные у классов и методов (`#[...]`), фреймворк читает их через Reflection.

**Генераторы** (`yield`) отдают значения по одному и не держат весь набор в памяти.

> [!question] Ещё вопросы
> 
> **self и static?**
> 
> `self` — класс, где написан код. `static` — класс, который вызвали (позднее статическое связывание). На этом работает `Task::create()`.
> 
> **== и ===?**
> 
> Первое сравнивает с приведением типов, второе — значение и тип.

### Теория: технологии блока

**Composer** — менеджер зависимостей PHP. `composer.json` задаёт допустимые версии, `composer.lock` фиксирует установленные. `install` ставит по lock-файлу, `update` пересчитывает версии. Lock-файл коммитят, чтобы у всех были одинаковые пакеты.

**PHP-FPM** — менеджер PHP-процессов за веб-сервером (Nginx). Один воркер одновременно обрабатывает один запрос, поэтому число воркеров ограничивает параллельность.

**OPcache** — хранит скомпилированный байткод в памяти, чтобы не разбирать файлы на каждый запрос. После деплоя его сбрасывают.

---

## Блок 1. Старт проекта и структура

> [!abstract] Кратко
> 
> Проект создают через Composer или инсталлятор Laravel, управляют им через Artisan.

```bash
composer create-project laravel/laravel tracker
cd tracker
php artisan serve          # локальный сервер
composer run dev           # сервер, очередь, логи и Vite вместе
```

Локальное окружение: Herd, Sail (Docker), DDEV или свой Docker Compose.

|Папка|Что внутри|
|---|---|
|`app/Http`|контроллеры, middleware, requests, resources|
|`app/Models`|модели|
|`app/Providers`|провайдеры|
|`bootstrap/app.php`|маршруты, middleware, исключения|
|`bootstrap/providers.php`|список провайдеров|
|`config/`|конфиги|
|`database/`|миграции, фабрики, сиды|
|`routes/`|`web.php`, `api.php`, `console.php`, `channels.php`|
|`resources/`|Blade, CSS, JS|
|`storage/`|логи, кэш, загруженные файлы|
|`public/`|точка входа и публичные файлы|

Начиная с Laravel 11 структура облегчённая: нет `Http/Kernel.php` и `Console/Kernel.php`, настройка идёт в `bootstrap/app.php`. В старых проектах эти файлы могут остаться.

```bash
php artisan make:model Task -a   # модель, миграция, фабрика, сид, policy, контроллер, requests
php artisan route:list
php artisan about
php artisan tinker
```

### Теория подробно

**Фреймворк и библиотека.** Библиотеку вызываете вы, фреймворк вызывает ваш код (Inversion of Control). Laravel задаёт структуру и жизненный цикл.

**Convention over configuration** — соглашения об именах (модель `Task` — таблица `tasks`) избавляют от настройки.

**Artisan** построен на Symfony Console. `make:*` создаёт файлы из шаблонов (stubs), которые можно опубликовать и изменить.

**Версии.** Мажорный релиз выходит раз в год, в нём возможны ломающие изменения. Минорные и патчи должны быть совместимы. Это semantic versioning.

> [!question] Ещё вопросы
> 
> **Что Laravel берёт из Symfony?**
> 
> Ряд компонентов: HttpFoundation, Console, Routing и другие.

### Теория: технологии блока

**Docker** — запускает приложение в контейнерах с одинаковым окружением. Образ — шаблон, контейнер — запущенный экземпляр, Compose описывает несколько сервисов. Отличие от виртуальной машины: контейнеры используют общее ядро хоста.

**Sail** — готовая обёртка Laravel над Docker Compose. **Herd** — нативное локальное окружение без Docker. **DDEV** — Docker-окружение для разных PHP-проектов.

---

## Блок 2. Жизненный цикл запроса

> [!abstract] Кратко
> 
> Самый частый вопрос на собеседовании: что происходит от запроса до ответа.

1. Веб-сервер передаёт запрос в `public/index.php`.
2. Подключается автозагрузчик Composer.
3. `bootstrap/app.php` создаёт экземпляр `Application` (он же service container).
4. HTTP Kernel выполняет bootstrappers: `.env`, конфиги, обработка ошибок, фасады.
5. У всех провайдеров вызывается `register()`, потом `boot()`.
6. Запрос проходит глобальные middleware (pipeline).
7. Router находит маршрут, выполняются middleware группы и маршрута.
8. Контейнер создаёт контроллер и подставляет зависимости.
9. Form Request проверяет права и данные.
10. Результат превращается в `Response` и идёт обратно через middleware.
11. Ответ отправляется, затем выполняются terminable middleware и `defer()`.

```php
defer(fn () => Analytics::track('task.viewed')); // после отправки ответа
```

Для консоли путь похожий: файл `artisan` → Console Kernel → команда.

> [!question] Вопросы
> 
> **Где загружается приложение и что делает Kernel?**
> 
> Приложение создаётся в `bootstrap/app.php`. Kernel загружает окружение и провайдеры и прогоняет запрос через middleware к роутеру.
> 
> **Чем отличается жизненный цикл в Octane?** (Senior)
> 
> Приложение загружается один раз и живёт в памяти, каждый запрос получает копию. Нельзя хранить запрос, пользователя и накопительные массивы в singleton и static.

### Теория подробно

**Bootstrappers** идут в порядке: переменные окружения → конфигурация → обработка исключений → фасады → регистрация провайдеров → запуск провайдеров.

**Request** — объект, собранный из глобальных массивов PHP. **Response** — статус, заголовки и тело. Оба основаны на Symfony HttpFoundation.

**Луковичная модель:** запрос идёт через слои middleware внутрь, ответ — через те же слои наружу в обратном порядке.

**Где вмешаться:** провайдер (настройка при старте), middleware (каждый запрос), событие `RequestHandled`, terminable middleware (после ответа).

> [!question] Ещё вопросы
> 
> **Почему в register нельзя читать маршруты или вызывать чужие сервисы?**
> 
> Не все провайдеры ещё зарегистрированы, порядок не гарантирует готовность.

---

# Часть II. HTTP

## Блок 3. Маршрутизация

> [!abstract] Кратко
> 
> Маршрут связывает метод и URL с действием.

```php
Route::get('/tasks', [TaskController::class, 'index'])->name('tasks.index');
Route::post('/tasks', [TaskController::class, 'store']);
Route::match(['put', 'patch'], '/tasks/{task}', [TaskController::class, 'update']);

Route::get('/users/{user}/tasks/{task?}', ...)->whereNumber('user');

Route::middleware(['auth', 'verified'])
    ->prefix('projects')
    ->name('projects.')
    ->group(function () {
        Route::resource('{project}/tasks', TaskController::class)->scoped();
    });

Route::fallback(fn () => abort(404));
```

|Метод resource|HTTP|URL|
|---|---|---|
|index|GET|`/tasks`|
|create|GET|`/tasks/create`|
|store|POST|`/tasks`|
|show|GET|`/tasks/{task}`|
|edit|GET|`/tasks/{task}/edit`|
|update|PUT/PATCH|`/tasks/{task}`|
|destroy|DELETE|`/tasks/{task}`|

### 3.1. Model Binding

- **Неявный:** тип `Task $task` и параметр `{task}`.
- **По другому полю:** `{project:slug}` или `getRouteKeyName()`.
- **Явный:** `Route::model()` / `Route::bind()`.
- **Scoped:** `/projects/{project}/tasks/{task}` — задача ищется только внутри проекта. Защищает от подмены id.

### 3.2. Дополнительно

- `throttle:api`, свои лимиты через `RateLimiter::for()`.
- Подписанные URL: `URL::temporarySignedRoute()` + middleware `signed`.
- `php artisan route:cache` ускоряет регистрацию маршрутов.

```php
RateLimiter::for('api', fn (Request $r) =>
    Limit::perMinute(60)->by($r->user()?->id ?: $r->ip()));
```

> [!question] Вопросы
> 
> **PUT и PATCH?**
> 
> PUT заменяет ресурс целиком, PATCH меняет часть. PUT идемпотентен, PATCH не обязан быть.
> 
> **Какие методы идемпотентны?**
> 
> GET, PUT, DELETE. POST — нет, поэтому для платежей используют idempotency key.

### 3.3. Теория: что такое маршрутизация

Маршрутизация — сопоставление пары «HTTP-метод + URI» с обработчиком. Все запросы приходят в `public/index.php` (**Front Controller**), а Router решает, какой код выполнить.

Маршрут состоит из метода, шаблона URI, действия (замыкание или контроллер), имени, middleware и ограничений параметров.

### 3.4. Как Router находит маршрут

1. Маршруты регистрируются при загрузке приложения в `RouteCollection`.
2. Router сравнивает метод и путь запроса с шаблонами (внутри — регулярные выражения).
3. Побеждает **первый подходящий**, поэтому `/tasks/create` объявляют раньше `/tasks/{task}`.
4. URI есть, но метод другой — **405**. URI не найден — **404**.
5. Выполняются middleware, затем bindings, затем действие.

Binding делает middleware `SubstituteBindings`, поэтому проверки прав по модели должны идти после него.

### 3.5. Файлы маршрутов

|Файл|Особенности|
|---|---|
|`routes/web.php`|группа `web`: сессия, cookies, CSRF|
|`routes/api.php`|группа `api`, префикс `/api`, без сессии|
|`routes/console.php`|консольные команды и расписание|
|`routes/channels.php`|авторизация каналов broadcasting|

Свои файлы подключают в `bootstrap/app.php` через `withRouting(then: ...)`.

### 3.6. Параметры и группы

- `{id}` — обязательный, `{id?}` — необязательный (нужно значение по умолчанию в действии).
- Ограничения: `where()`, `whereNumber()`, `whereUuid()`, глобально `Route::pattern()`.
- Группа задаёт общие prefix, name, middleware, domain, controller. Вложенные группы объединяют настройки.
- `only()` и `except()` ограничивают действия resource-маршрутов, `shallow()` убирает лишнюю вложенность URL.

### 3.7. Имена и генерация URL

`route('tasks.show', $task)` строит адрес по имени: URL можно менять, не переписывая шаблоны и редиректы. `Route::currentRouteName()` и `request()->routeIs('tasks.*')` проверяют текущий маршрут.

### 3.8. Кэш маршрутов

`php artisan route:cache` сохраняет скомпилированную коллекцию в файл, и маршруты не регистрируются заново на каждый запрос. Используют на деплое. После изменения маршрутов кэш надо пересобрать, иначе работают старые.

### 3.9. Rate limiting

Ограничивает число запросов за период. Счётчики хранятся в кэше. При превышении — **429** и заголовок `Retry-After`. При нескольких серверах кэш должен быть общим.

### 3.10. Безопасность маршрутов

- Model binding находит запись, но **не проверяет права**: нужна Policy, иначе IDOR.
- Действия, меняющие данные, не делают через GET: его могут вызвать ссылка, бот или предзагрузка.
- Подписанный URL защищает от изменения параметров, но им может воспользоваться любой, у кого есть ссылка, поэтому задают срок жизни.

> [!question] Вопросы
> 
> **Что происходит при совпадении двух маршрутов?**
> 
> Для разных шаблонов сработает объявленный первым. Маршрут с тем же методом и URI перезапишет предыдущий.
> 
> **404 или 405?**
> 
> 404 — адрес не найден. 405 — адрес есть, но метод не поддерживается.
> 
> **Как сработает PUT из HTML-формы?**
> 
> Форма умеет только GET и POST, поэтому добавляют `@method('PUT')` — скрытое поле `_method`.
> 
> **Как обработать «не найдено» при binding?**
> 
> Методом `->missing()` у маршрута или в обработчике исключений.
> 
> **`Route::resource` и `apiResource`?**
> 
> Во втором нет `create` и `edit`, потому что API не отдаёт HTML-формы.

---

## Блок 4. Контроллеры, Request, Response

> [!abstract] Кратко
> 
> Контроллер тонкий: принять, проверить, вызвать логику, ответить.

```php
class CompleteTaskController
{
    public function __invoke(Task $task, CompleteTask $action): RedirectResponse
    {
        Gate::authorize('update', $task);
        $action->handle($task);

        return back()->with('status', 'Задача закрыта');
    }
}
```

### 4.1. Request

```php
$request->input('title');
$request->integer('page', 1);
$request->boolean('archived');
$request->only(['title', 'status']);
$request->filled('search');
$request->file('avatar');
$request->bearerToken();
$request->user();
```

### 4.2. Response

```php
return view('tasks.show', ['task' => $task]);
return response()->json($data, 201);
return to_route('tasks.show', $task);
return response()->streamDownload($callback, 'report.csv');
```

**Session** хранит данные между запросами (драйверы: database, redis, file, cookie). **Flash** живёт до следующего запроса.

### Теория подробно

**Типы контроллеров** выбирают по принципу единственной ответственности: resource для CRUD, invokable для отдельного действия (`CompleteTask`).

**Источники данных запроса:** query string, тело формы, JSON, route-параметры, файлы, заголовки, cookies. `input()` объединяет query и тело, `query()` берёт только из URL.

**Content negotiation:** по заголовку `Accept` Laravel решает, отдавать JSON или HTML (`expectsJson()`).

**Сессия.** HTTP не хранит состояние. В cookie лежит идентификатор, данные — в хранилище на сервере (кроме драйвера cookie).

**PRG (Post/Redirect/Get):** после POST делают редирект, чтобы обновление страницы не отправило форму повторно.

> [!question] Ещё вопросы
> 
> **Почему контроллер должен быть тонким?**
> 
> Логику из него нельзя переиспользовать в команде или job и трудно тестировать отдельно.
> 
> **Cookie и session?**
> 
> Cookie хранится у клиента и отправляется с запросом. Сессия — данные на сервере, связанные с клиентом по id.

---

## Блок 5. Middleware

> [!abstract] Кратко
> 
> Цепочка слоёв вокруг запроса. Реализована паттерном Pipeline (Chain of Responsibility).

```php
class LogSlowRequests
{
    public function handle(Request $request, Closure $next, int $ms = 500): Response
    {
        $start = microtime(true);
        $response = $next($request);

        if ((microtime(true) - $start) * 1000 > $ms) {
            Log::warning('slow request', ['url' => $request->fullUrl()]);
        }

        return $response;
    }
}
```

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->append(AddRequestId::class);          // глобально
    $middleware->web(append: [SetLocale::class]);      // в группу
    $middleware->alias(['slow' => LogSlowRequests::class]);
})
```

- Параметры: `->middleware('slow:1000')`.
- Группа `web`: cookies, сессия, защита от CSRF, bindings. Группа `api`: без состояния.
- **Terminable**: метод `terminate()` выполняется после отправки ответа.
- **Senior:** порядок важен (сессия раньше auth, auth раньше проверки прав), есть настройка приоритета.

### Теория подробно

**Before и after.** До `$next` проверяют и меняют запрос, после — ответ (заголовки, логирование). Вернув ответ без вызова `$next`, middleware прерывает цепочку.

**Три уровня:** глобальные (все запросы), группы (`web`, `api`), отдельные маршруты.

**Terminable.** `terminate()` получает новый экземпляр класса, если middleware не зарегистрирован в контейнере как singleton.

**Что класть в middleware:** сквозные задачи — аутентификацию, локаль, арендатора, лимиты, заголовки. Бизнес-логику не кладут.

> [!question] Ещё вопросы
> 
> **Как реализован конвейер?**
> 
> Классом Pipeline: каждый слой получает запрос и замыкание следующего слоя.

---

## Блок 6. Валидация

> [!abstract] Кратко
> 
> Всё, что пришло извне, проверяется. В логику идут только `validated()` данные.

```php
class StoreTaskRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', [Task::class, $this->route('project')]);
    }

    protected function prepareForValidation(): void
    {
        $this->merge(['title' => trim((string) $this->title)]);
    }

    public function rules(): array
    {
        return [
            'title'       => ['required', 'string', 'max:255',
                Rule::unique('tasks')->where('project_id', $this->route('project')->id)],
            'status'      => [Rule::enum(TaskStatus::class)],
            'assignee_id' => ['nullable', 'exists:users,id'],
            'tags'        => ['array', 'max:5'],
            'tags.*'      => ['string', 'distinct'],
        ];
    }
}
```

- Полезные правила: `sometimes`, `required_if`, `confirmed`, `bail` (остановиться на первой ошибке поля).
- Своё правило: `php artisan make:rule` (интерфейс `ValidationRule`).
- `after()` — проверки, зависящие от нескольких полей.
- Веб: редирект + `$errors` + `old()`. JSON: 422.

> [!warning] Частые ошибки
> 
> `unique` не защищает от гонки двух запросов. **Нужен ещё уникальный индекс в БД.**

### Теория подробно

**Зачем:** целостность данных, безопасность и понятные ошибки. Проверка в браузере — удобство, а не защита.

**Порядок в Form Request:** `prepareForValidation` → `authorize` → `rules` → `after` → контроллер. Если `authorize` вернул false — 403.

**nullable, required, sometimes.** `required` — значение обязано быть непустым, `nullable` — допускает null, `sometimes` — проверять, только если поле прислали.

**Формат и бизнес-правило.** Формат проверяет Form Request. Инварианты («нельзя закрыть уже закрытую задачу») держат в доменном коде, потому что его вызывают и без HTTP.

> [!question] Ещё вопросы
> 
> **Почему validated(), а не all()?**
> 
> В `validated()` только поля, описанные правилами, лишние не попадут в модель.

---

## Блок 7. Исключения и логирование

> [!abstract] Кратко
> 
> Обработка ошибок настраивается в `bootstrap/app.php`, логи — в `config/logging.php`.

```php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(fn (TaskLocked $e, Request $r) =>
        $r->expectsJson() ? response()->json(['message' => $e->getMessage()], 409) : null);
    $exceptions->dontReport(TaskLocked::class);
})
```

- **report** — записать, **render** — показать пользователю.
- `report($e)` — записать и продолжить. `abort(403)`, `abort_if()`.
- Каналы: `stack`, `single`, `daily`, `stderr`, `slack` (на базе Monolog).
- `Context::add('trace_id', $id)` добавляет данные во все логи запроса и переносит их в jobs.
- На продакшене `APP_DEBUG=false`, ошибки собирают в Sentry, Flare и т. п.

```php
Log::error('Report failed', ['project_id' => $project->id]);
```

### Теория подробно

**Ошибка и исключение.** Оба реализуют `Throwable`. Ожидаемые ситуации (нет денег, задача закрыта) оформляют своими исключениями и превращают в понятный ответ.

**Уровни логов** (RFC 5424): emergency, alert, critical, error, warning, notice, info, debug. Канал пишет сообщения своего уровня и выше.

**Observability:** логи (что случилось), метрики (сколько и как часто), трейсы (где прошёл запрос).

**Что не писать в логи:** пароли, токены, платёжные и лишние персональные данные.

> [!question] Ещё вопросы
> 
> **Можно ли ловить все исключения и молчать?**
> 
> Нет: ошибка теряется, данные могут остаться неверными. Либо обработать осмысленно, либо `report()` и пробросить.

---

# Часть III. Ядро фреймворка

## Блок 8. Service Container и DI

> [!abstract] Кратко
> 
> Контейнер — фабрика и реестр объектов. Он строит граф зависимостей по типам. Это реализация Inversion of Control.

### 8.1. Зачем DI

Класс не создаёт зависимости сам, а получает их. Реализацию легко заменить и подменить в тесте.

```php
// плохо: жёсткая связь
$notifier = new SlackNotifier(config('services.slack.token'));

// хорошо
public function __construct(private Notifier $notifier) {}
```

### 8.2. Виды внедрения

- в конструктор — основной способ;
- в метод контроллера, `handle()` job или команды;
- вручную: `app(TaskStatService::class)` или `app()->make()`. Внутри бизнес-кода это антипаттерн (Service Locator).

### 8.3. Привязки

```php
$this->app->bind(Notifier::class, SlackNotifier::class);       // каждый раз новый
$this->app->singleton(StatService::class);                     // один на процесс
$this->app->scoped(CurrentProject::class);                     // один на запрос / job
$this->app->instance(Clock::class, $clock);                    // готовый объект

$this->app->bind(Notifier::class, fn (Application $app) =>
    new SlackNotifier($app['config']['services.slack.token']));
```

### 8.4. Продвинутое (Senior)

```php
// контекстная привязка: разным потребителям разные реализации
$this->app->when(BillingService::class)
    ->needs(Notifier::class)
    ->give(EmailNotifier::class);

// декоратор через extend
$this->app->extend(TaskRepository::class,
    fn ($repo, $app) => new CachedTaskRepository($repo, $app['cache.store']));

// теги: получить все реализации
$this->app->tag([CsvExporter::class, PdfExporter::class], 'exporters');
$this->app->tagged('exporters');
```

Атрибуты внедрения значений:

```php
public function __construct(
    #[Config('app.timezone')] string $tz,
    #[CurrentUser] User $user,
) {}
```

> [!question] Вопросы
> 
> **Как контейнер создаёт класс без привязки?**
> 
> Через Reflection читает конструктор и рекурсивно создаёт зависимости. Интерфейсы и скалярные значения так создать нельзя.
> 
> **Чем опасен singleton?**
> 
> В долгоживущем процессе он сохраняет состояние между запросами: можно отдать данные одного пользователя другому.
> 
> **DI и Service Locator?**
> 
> При DI зависимости видны в сигнатуре. Service Locator достаёт их изнутри и скрывает.

### Теория подробно

**IoC и DI.** IoC — управление созданием объектов передано фреймворку. DI — способ это сделать: зависимости передаются снаружи. Контейнер — инструмент для DI.

**Разрешение зависимости:** контейнер ищет готовый экземпляр, затем привязку или контекстную привязку, затем пробует построить класс через Reflection, рекурсивно разрешая аргументы.

**Хуки:** `resolving()` и `extend()` позволяют донастроить или обернуть объект при создании.

**Циклическая зависимость** (A требует B, B требует A) — признак ошибки проектирования: выделяют третий класс или используют события.

> [!question] Ещё вопросы
> 
> **Зачем привязывать интерфейс?**
> 
> Чтобы код зависел от контракта, а реализацию меняли в одном месте, в тестах — на fake.
> 
> **scoped и singleton?**
> 
> scoped сбрасывается между запросами и jobs в долгоживущем процессе, singleton живёт вместе с процессом.

---

## Блок 9. Service Providers

> [!abstract] Кратко
> 
> Центральное место сборки приложения и пакетов.

```php
class TrackerServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(TaskStatService::class);
    }

    public function boot(): void
    {
        Model::shouldBeStrict(! $this->app->isProduction());
        Gate::define('view-reports', fn (User $u) => $u->is_manager);
    }
}
```

- `register()` — только привязки.
- `boot()` — всё остальное: правила, гейты, макросы, маршруты пакета.
- **Deferred provider** (`DeferrableProvider` + `provides()`) загружается, только когда сервис реально нужен.
- Пакеты подключаются сами через auto-discovery в `composer.json`.

### Теория подробно

**Две фазы нужны из-за порядка:** сначала все сообщают, что они умеют создавать, потом можно безопасно пользоваться любым сервисом.

**Внедрение в boot:** метод `boot()` может принимать зависимости по типам.

**Порядок:** провайдеры фреймворка и пакетов, затем приложения из `bootstrap/providers.php`.

**Когда делать отдельный провайдер:** когда у модуля своя группа привязок и настроек. Всё в `AppServiceProvider` быстро превращается в свалку.

> [!question] Ещё вопросы
> 
> **Что делает deferred provider быстрее?**
> 
> Его не загружают, пока не запросят один из сервисов из `provides()`.

---

## Блок 10. Фасады, контракты, хелперы, макросы

> [!abstract] Кратко
> 
> Фасад — статический синтаксис для объекта из контейнера.

```php
class Cache extends Facade
{
    protected static function getFacadeAccessor(): string { return 'cache'; }
}
```

`Cache::get()` → `__callStatic` → объект `cache` из контейнера → `get()`.

|Способ|Плюс|Минус|
|---|---|---|
|Фасад|коротко, легко мокать|зависимости не видны|
|DI контракта|явно, слабая связанность|больше кода|
|Хелпер (`cache()`)|коротко|то же, что фасад|

**Контракты** — интерфейсы в `Illuminate\Contracts`. **Макросы** добавляют методы классам фреймворка:

```php
Collection::macro('toCsv', function () {
    return $this->map(fn ($r) => implode(',', $r))->implode("\n");
});
```

Нужна обычная `function`: в ней `$this` указывает на коллекцию, в стрелочной — нет.

### Теория подробно

**Facade в GoF и в Laravel.** Классический паттерн — простой интерфейс к сложной подсистеме. Фасад Laravel — статический прокси к объекту из контейнера.

**Подмена в тестах:** `shouldReceive()` ставит mock вместо объекта, `fake()` — готовую рабочую замену.

**Real-time фасады:** префикс `Facades\` перед классом делает его фасадом без отдельного объявления.

**Выбор:** в доменных классах лучше DI — зависимости видны. Разрастающийся конструктор показывает, что у класса слишком много обязанностей.

> [!question] Ещё вопросы
> 
> **Фасад — это статический метод?**
> 
> Нет. Статичен только синтаксис, вызывается метод экземпляра из контейнера.

---

## Блок 11. Конфигурация и окружение

> [!abstract] Кратко
> 
> `.env` → `config/*.php` → `config()` в коде.

```php
// config/services.php
'slack' => ['token' => env('SLACK_TOKEN')],
```

- `env()` только в конфигах: после `config:cache` файл `.env` не загружается.
- Не коммитить `.env`. Есть `php artisan env:encrypt`.
- `APP_KEY` нужен для шифрования и подписи cookie. При смене ключа старые данные не расшифруются без `APP_PREVIOUS_KEYS`.
- `app()->environment('local', 'testing')`.
- Feature flags — пакет Pennant.

### Теория подробно

**Twelve-Factor App:** конфигурация, отличающаяся между окружениями, живёт вне кода, а один и тот же код запускается везде.

**Уровни:** переменные окружения сервера, `.env`, файлы `config/`, изменение на лету `config([...])` (только на текущий процесс).

**config:cache** объединяет конфиги в один файл. Замыкания там недопустимы: файл не получится сериализовать.

**Секреты** на продакшене хранят в защищённом хранилище платформы и периодически меняют.

> [!question] Ещё вопросы
> 
> **Где хранить настройку, которую меняет администратор?**
> 
> В базе данных с кэшем, а не в `.env`.

---

# Часть IV. Данные

## Блок 12. Миграции, фабрики, сиды

> [!abstract] Кратко
> 
> Структура БД хранится в коде и версионируется.

```php
return new class extends Migration {
    public function up(): void
    {
        Schema::create('time_logs', function (Blueprint $table) {
            $table->id();
            $table->foreignId('task_id')->constrained()->cascadeOnDelete();
            $table->foreignId('user_id')->constrained()->restrictOnDelete();
            $table->unsignedInteger('minutes');
            $table->date('spent_on')->index();
            $table->timestamps();
            $table->index(['user_id', 'spent_on']);
        });
    }

    public function down(): void { Schema::dropIfExists('time_logs'); }
};
```

`migrate`, `migrate:rollback`, `migrate:status`, `migrate --pretend`, `schema:dump`.

```php
class TaskFactory extends Factory
{
    public function definition(): array
    {
        return ['title' => fake()->sentence(), 'project_id' => Project::factory()];
    }

    public function done(): static
    {
        return $this->state(['status' => 'done']);
    }
}
```

### Миграции без простоя (Senior)

Схема **expand → migrate → contract**:

1. Добавить новую колонку (nullable).
2. Выкатить код, который пишет в обе.
3. Перенести старые данные порциями (job или команда).
4. Переключить чтение.
5. Удалить старую колонку отдельным релизом.

Переименование колонки за один шаг ломает старый код во время деплоя. На больших таблицах учитывают блокировки.

### Теория подробно

**Миграции** дают одинаковую схему у всех разработчиков и на серверах. Выполненные записываются в таблицу `migrations`, запуск группируется в batch, rollback откатывает последний.

**Ограничения БД:** primary key, foreign key, unique, not null, check. Они защищают данные, даже если в коде ошибка.

**Нормализация** убирает дублирование. **Денормализация** (счётчик `tasks_count`) ускоряет чтение ценой поддержки согласованности.

**Фабрики и сиды:** фабрика описывает, как создать одну запись, сид — какой набор данных нужен.

> [!question] Ещё вопросы
> 
> **cascade, restrict, set null?**
> 
> Удалить дочерние записи, запретить удаление или обнулить ссылку.
> 
> **Всегда ли нужен down()?**
> 
> Для локальной разработки полезен. На продакшене откат с потерей данных опасен, чаще выпускают новую миграцию.

---

## Блок 13. Query Builder и SQL

> [!abstract] Кратко
> 
> Построитель запросов с биндингом параметров.

```php
DB::table('time_logs')
    ->join('tasks', 'tasks.id', '=', 'time_logs.task_id')
    ->select('tasks.project_id', DB::raw('SUM(minutes) as total'))
    ->when($from, fn ($q) => $q->where('spent_on', '>=', $from))
    ->groupBy('tasks.project_id')
    ->having('total', '>', 60)
    ->get();
```

(`having` по алиасу работает в MySQL; в PostgreSQL пишут `havingRaw('SUM(minutes) > ?', [60])`.)

- `insert`, `upsert`, `updateOrInsert`, `increment`.
- Группировка OR: `where(fn ($q) => $q->where(...)->orWhere(...))`.
- `toSql()`, `dd()`, `explain()` — отладка.

### Индексы (Senior)

- Индекс ускоряет чтение, замедляет запись.
- Составной `(user_id, spent_on)` работает для `user_id` и для `user_id + spent_on`, но не для одного `spent_on` (правило левого префикса).
- Не помогает при `LIKE '%text'` и функции над колонкой.
- Проверять через `EXPLAIN`.

### Теория подробно

**Prepared statements:** SQL и значения передаются раздельно, поэтому значение не становится частью запроса. Имена таблиц и колонок так передать нельзя.

**JOIN:** INNER — только совпавшие строки, LEFT — все из левой таблицы плюс совпадения.

**WHERE и HAVING:** WHERE фильтрует строки до группировки, HAVING — группы после.

**EXPLAIN** показывает план: полный просмотр таблицы или индекс и сколько строк ожидается.

> [!question] Ещё вопросы
> 
> **Почему большой offset медленный?**
> 
> БД всё равно читает и отбрасывает пропущенные строки. Решение — keyset (cursor) пагинация по индексу.
> 
> **Что такое покрывающий индекс?**
> 
> Индекс содержит все нужные запросу колонки, и таблицу читать не приходится.

### Теория: технологии блока

**MySQL и PostgreSQL** — реляционные СУБД с транзакциями (ACID). PostgreSQL богаче типами и индексами (JSONB, GIN, частичные), MySQL распространён и прост в эксплуатации.

**ACID:** атомарность (всё или ничего), согласованность (ограничения соблюдены), изоляция (транзакции не мешают друг другу), долговечность (после commit данные не пропадут).

**B-tree индекс** — отсортированное дерево, позволяет искать без полного просмотра таблицы.

---

## Блок 14. Eloquent: основы

> [!abstract] Кратко
> 
> Active Record: модель знает и свои данные, и как их сохранить.

```php
class Task extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = ['title', 'status', 'project_id', 'assignee_id'];

    protected function casts(): array
    {
        return [
            'status' => TaskStatus::class,
            'due_at' => 'immutable_datetime',
            'meta'   => 'array',
        ];
    }
}
```

Соглашения: таблица `tasks`, ключ `id`, `created_at` и `updated_at`.

```php
Task::create($data);
Task::firstOrCreate(['title' => $t], ['status' => 'todo']);
Task::updateOrCreate($search, $values);
Task::upsert($rows, ['external_id'], ['title', 'status']); // один запрос, без событий

$task->fill($data)->save();
$task->isDirty('status');   // изменено, не сохранено
$task->wasChanged('status'); // изменено последним save
$task->refresh();           // перечитать этот объект
$task->fresh();             // новый объект из БД
```

### Accessors и mutators

```php
protected function title(): Attribute
{
    return Attribute::make(
        get: fn (string $value) => ucfirst($value),
        set: fn (string $value) => trim($value),
    );
}
```

### Scopes

```php
#[Scope]
protected function open(Builder $query): void
{
    $query->where('status', '!=', 'done');
}

Task::open()->get();
```

Старый стиль — метод `scopeOpen()`. **Global scope** применяется ко всем запросам (например, мультиарендность), отключается `withoutGlobalScope()`.

### Теория подробно

**ORM** отображает строки таблиц на объекты. Плюсы: скорость разработки, связи, события. Минусы: скрытые запросы и расход памяти на модели.

**Жизненный цикл `save()`:** `saving` → `creating` или `updating` → запрос → `created` или `updated` → `saved`.

**Гидратация** — создание объектов моделей из строк результата.

**Casts** преобразуют значения между БД и PHP: даты, enum, массивы, зашифрованные поля, свои классы.

**Сериализация:** `toArray()` и `toJson()` учитывают `$hidden`, `$visible`, `$appends`.

> [!question] Ещё вопросы
> 
> **fillable и guarded?**
> 
> Белый список разрешённых полей или чёрный список запрещённых. Белый безопаснее.

---

## Блок 15. Связи

|Связь|Где внешний ключ|
|---|---|
|`hasOne`, `hasMany`|в дочерней таблице|
|`belongsTo`|в своей таблице|
|`belongsToMany`|в pivot-таблице|
|`hasOneThrough`, `hasManyThrough`|через промежуточную модель|
|`morphOne`, `morphMany`, `morphTo`|`*_type` + `*_id`|
|`morphToMany`, `morphedByMany`|полиморфный pivot|

```php
public function members(): BelongsToMany
{
    return $this->belongsToMany(User::class)
        ->withPivot('role')
        ->withTimestamps();
}

public function timeLogs(): HasManyThrough
{
    return $this->hasManyThrough(TimeLog::class, Task::class);
}

public function commentable(): MorphTo { return $this->morphTo(); }
```

```php
$project->members()->attach($userId, ['role' => 'dev']);
$project->members()->detach($userId);
$project->members()->sync([1, 2, 3]);           // оставить только эти
$project->members()->syncWithoutDetaching([4]);
$project->tasks()->create(['title' => 'API']);
$task->project()->associate($project)->save();
```

### Загрузка связей

```php
Project::with(['tasks.assignee', 'members:id,name'])->get();  // eager
$project->load('tasks');                                       // lazy eager
$project->loadMissing('tasks');
Project::withCount('tasks')->withSum('timeLogs', 'minutes')->get();
Project::whereHas('tasks', fn ($q) => $q->open())->get();
Project::with(['tasks' => fn ($q) => $q->latest()->limit(3)])->get();
```

`morphMap` (`Relation::enforceMorphMap`) хранит в БД короткие имена вместо имён классов.

### Теория подробно

**Типы связей в теории БД:** один к одному, один ко многим, многие ко многим (через промежуточную таблицу).

**Как работает eager loading:** первый запрос берёт родителей, второй — все связанные записи через `WHERE IN`, затем Eloquent раскладывает их по моделям. Это не JOIN.

**Полиморфные связи** гибкие, но внешний ключ на уровне БД для них не поставить.

**Pivot** с собственной логикой оформляют классом-моделью через `using()`.

> [!question] Ещё вопросы
> 
> **with() и join()?**
> 
> `with` загружает связанные модели отдельными запросами. `join` объединяет в один — нужен для фильтрации и сортировки по полю связи.

---

## Блок 16. Eloquent: продвинутое

### 16.1. N+1

`$x->relation` внутри цикла без eager loading. Защита:

```php
Model::shouldBeStrict(); // lazy loading, лишние и отсутствующие атрибуты — ошибка
```

### 16.2. Большие объёмы

|Метод|Как работает|Когда|
|---|---|---|
|`chunk`|порции через offset|только чтение|
|`chunkById`|порции по id|**изменение** записей|
|`lazy`, `lazyById`|порции, отдаёт по одной|удобный перебор|
|`cursor`|один запрос, гидрирует по одной модели|мало памяти, но без eager loading|

`chunk` при изменении колонки из `where` пропускает строки: offset сдвигается. `cursor` на MySQL всё равно буферизует результат в драйвере.

### 16.3. События модели

`retrieved, creating, created, updating, updated, saving, saved, deleting, deleted, restoring`.

Не срабатывают при массовых `update()`, `delete()`, `upsert()`, `insert()`. `saveQuietly()` отключает события.

### 16.4. Прочее

- UUID / ULID: трейты `HasUuids`, `HasUlids`.
- `Prunable` — плановое удаление старых записей (`model:prune`).
- Пагинация: `paginate` (с подсчётом total), `simplePaginate`, `cursorPaginate` (быстро на больших таблицах, без номера страницы).

> [!question] Вопросы
> 
> **Active Record и Data Mapper?** (Senior)
> 
> Eloquent (AR): объект сам сохраняет себя, быстро и удобно, но домен связан с БД. Doctrine (DM): сущности не знают о БД, сохранением занят отдельный слой.
> 
> **`has`, `whereHas`, `with`?**
> 
> Первые два фильтруют родителей по связи, `with` только загружает связь.
> 
> **`$user->posts` и `$user->posts()`?**
> 
> Первое — загруженная коллекция (кэшируется в объекте), второе — построитель запроса.

### Теория подробно

**Identity Map** в Eloquent нет: два `find(1)` дают два разных объекта и два запроса. Изменения одного не видны в другом.

**Dirty tracking:** модель хранит исходные значения и обновляет только изменённые колонки.

**Память:** каждая модель хранит атрибуты и связи. Для отчётов берут `toBase()` или `pluck()`.

**Soft Deletes:** данные можно восстановить, но unique index учитывает и «удалённые» записи, а таблица растёт.

> [!question] Ещё вопросы
> 
> **Когда не использовать Eloquent?**
> 
> Массовые изменения и тяжёлые отчёты: Query Builder или SQL быстрее.

### Теория: технологии блока

**Doctrine** — ORM по паттерну Data Mapper. Сущности — обычные объекты, `EntityManager` отслеживает изменения (Unit of Work) и записывает их при `flush()`.

---

## Блок 17. Транзакции, блокировки, конкурентность (Senior)

> [!abstract] Кратко
> 
> Два запроса могут менять одни данные одновременно. Нужны транзакции, блокировки и ограничения БД.

```php
DB::transaction(function () use ($accountId, $minutes) {
    $budget = Budget::whereKey($accountId)->lockForUpdate()->firstOrFail();

    throw_if($budget->left < $minutes, NotEnoughBudget::class);

    $budget->decrement('left', $minutes);
}, attempts: 3);   // повтор при deadlock
```

|Подход|Суть|
|---|---|
|Пессимистичная блокировка|`lockForUpdate()`, `sharedLock()` внутри транзакции|
|Оптимистичная|колонка `version`, `update ... where version = ?`|
|Атомарный запрос|`where('left', '>=', $n)->decrement(...)`|
|Распределённая|`Cache::lock('report:1', 60)->block(5, ...)`|
|Ограничение БД|unique index — последняя защита|

- Внутри транзакции не делают HTTP-запросы: блокировки держатся долго.
- Jobs и события отправляют после коммита: `afterCommit()`, `ShouldDispatchAfterCommit`.
- Уровни изоляции: Read Uncommitted, Read Committed (по умолчанию в PostgreSQL), Repeatable Read (в MySQL InnoDB), Serializable.
- **Deadlock** — две транзакции ждут друг друга. Блокировать строки в одном порядке.

### Теория подробно

**Аномалии:** dirty read (чтение незакоммиченного), non-repeatable read (строка изменилась между чтениями), phantom read (появились новые строки), lost update (одно изменение затёрло другое).

**MVCC:** БД хранит версии строк, поэтому обычное чтение не блокирует запись.

**Вложенные транзакции** в Laravel реализованы через savepoints.

**CAP:** при разрыве сети распределённая система выбирает между согласованностью и доступностью.

> [!question] Ещё вопросы
> 
> **Оптимистичная или пессимистичная блокировка?**
> 
> Оптимистичная — когда конфликты редки. Пессимистичная — когда часты и повтор дорог.
> 
> **Защищает ли транзакция от гонки сама по себе?**
> 
> Не всегда: нужны блокировка строки, атомарный запрос, ограничение или более строгий уровень изоляции.

---

## Блок 18. Коллекции

```php
collect($logs)
    ->filter(fn ($l) => $l->minutes > 0)
    ->groupBy('user_id')
    ->map(fn ($g) => $g->sum('minutes'))
    ->sortDesc()
    ->take(5);
```

Часто используют: `map, filter, reduce, pluck, keyBy, groupBy, partition, chunk, flatMap, contains, firstWhere, sortBy, unique`.

- Большинство методов возвращают новую коллекцию; `transform`, `push`, `put` меняют текущую.
- `LazyCollection` использует генераторы и экономит память.
- **Где считать:** `Task::sum('minutes')` (в БД) лучше, чем `Task::all()->sum('minutes')` (всё в памяти).

### Теория подробно

**Коллекция** — объектная обёртка над массивом с цепочками методов. Eloquent Collection наследует обычную и добавляет методы для моделей (`load`, `modelKeys`, `find`).

**Ленивость:** `LazyCollection` выполняет цепочку по элементу, когда его запрашивают.

**Higher order messages:** `$tasks->each->archive()` вызывает метод у каждого элемента.

> [!question] Ещё вопросы
> 
> **map и each?**
> 
> `map` возвращает новую коллекцию из результатов, `each` выполняет действие и возвращает исходную.
> 
> **Почему contains по коллекции может быть плох?**
> 
> Всё уже загружено в память. `exists()` в БД дешевле.

---

# Часть V. Интерфейсы

## Блок 19. Blade и фронтенд

```blade
{{-- resources/views/components/alert.blade.php --}}
@props(['type' => 'info'])
<div {{ $attributes->class(['alert', "alert-$type"]) }}>{{ $slot }}</div>

{{-- использование --}}
<x-alert type="error" class="mb-4">Ошибка</x-alert>
```

- Layouts: компоненты со слотами или `@extends` / `@section` / `@yield`.
- Директивы: `@if, @foreach, @forelse, @auth, @guest, @can, @csrf, @method, @include, @stack, @push`.
- Свои директивы: `Blade::directive()`, `Blade::if()`.
- View Composer — общие данные для шаблонов.
- **Vite** собирает CSS и JS: `@vite([...])`.

|Подход|Суть|
|---|---|
|Blade|серверный рендер|
|Livewire|интерактив на PHP, обновления по AJAX|
|Inertia|Vue/React без отдельного API|
|SPA + API|отдельный фронтенд|

**Локализация:** `__('tasks.saved')`, файлы в `lang/`, `trans_choice()` для множественного числа.

### Теория подробно

**SSR и CSR.** Серверный рендер отдаёт готовый HTML: быстрый первый показ и SEO. Клиентский рендерит в браузере: богатый интерфейс, но тяжелее старт.

**Компоненты** бывают анонимные (только шаблон) и с классом (нужна логика). Слоты передают разметку, props — данные.

**Экранирование** зависит от контекста: в JavaScript данные передают через `@js()` или `Js::from()`.

> [!question] Ещё вопросы
> 
> **Что выбрать: Blade, Livewire или Vue?**
> 
> Зависит от интерактивности и команды: простые страницы — Blade, формы и таблицы — Livewire, сложный клиент — Vue или React.

### Теория: технологии блока

**Blade** компилируется в PHP и кэшируется, поэтому почти не добавляет накладных расходов.

**Livewire** — компоненты на PHP. Действие в браузере отправляет запрос на сервер, сервер перерисовывает компонент, браузер обновляет только изменения. Плюс: не нужен отдельный API. Минус: запрос на действие.

**Inertia** — связка серверных маршрутов и Vue или React. Контроллер возвращает имя компонента и props, переходы идут без перезагрузки страницы.

**Vite** — сборщик фронтенда: в разработке быстрый сервер с горячей заменой модулей, для продакшена оптимизированные файлы.

**SPA** — одна HTML-страница, дальше интерфейс обновляется JavaScript. Минусы: тяжелее первая загрузка и SEO без серверного рендера.

---

## Блок 20. API

### 20.1. REST

- Ресурсы — существительные: `/projects/1/tasks`.
- Коды: 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500.
- Версионирование: `/api/v1`.
- Пагинация, фильтры, сортировка с белым списком полей.

### 20.2. Resources

```php
class TaskResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'       => $this->id,
            'status'   => $this->status->value,
            'assignee' => new UserResource($this->whenLoaded('assignee')),
            'spent'    => $this->whenAggregated('timeLogs', 'minutes', 'sum'),
            'secret'   => $this->when($request->user()->is_admin, $this->secret),
        ];
    }
}
```

`whenLoaded` не даёт Resource вызвать N+1. В Laravel 13 есть также встроенные JSON:API resources.

### 20.3. Надёжный API (Senior)

- **Идемпотентность:** клиент шлёт `Idempotency-Key`, сервер хранит результат и не выполняет операцию дважды.
- **Rate limiting** по пользователю и тарифу.
- **Обратная совместимость:** добавлять поля можно, удалять и менять тип — только в новой версии.
- **Документация:** OpenAPI (Scramble, L5-Swagger).
- **CORS:** настраивается в `config/cors.php`; это защита браузера, а не API.
- **Webhooks:** проверять подпись, отвечать быстро, обрабатывать в очереди, отсеивать дубли.

### Теория подробно

**Stateless:** каждый запрос несёт всё нужное для обработки, поэтому серверы можно добавлять свободно.

**Безопасные и идемпотентные методы.** Безопасный не меняет данные (GET). Идемпотентный при повторе даёт тот же результат на сервере.

**REST и GraphQL.** REST — много ресурсов и простой HTTP-кэш. GraphQL — клиент сам выбирает поля, но кэш и защита от тяжёлых запросов сложнее.

**Пагинация:** offset удобна для номеров страниц, cursor стабильна и быстра на больших списках.

> [!question] Ещё вопросы
> 
> **401 и 403?**
> 
> 401 — не аутентифицирован. 403 — известен, но прав нет.
> 
> **400 и 422?**
> 
> 400 — запрос не разобрать. 422 — формат верный, данные не прошли проверку.

### Теория: технологии блока

**REST** — архитектурный стиль: ресурсы с URL, стандартные HTTP-методы, запрос без состояния на сервере.

**JSON:API** — спецификация формата ответа: `data`, `relationships`, `included`, фильтры и пагинация по единым правилам.

**OpenAPI** — машиночитаемое описание API, из него строят документацию и клиентов. **Scramble** и **L5-Swagger** генерируют его для Laravel.

**CORS** — правило браузера: запрос с другого origin разрешён, только если сервер вернул нужные заголовки. Перед «непростым» запросом идёт preflight `OPTIONS`.

**Webhook** — сервис сам шлёт HTTP-запрос при событии. Подпись (обычно HMAC) подтверждает отправителя.

---

## Блок 21. Аутентификация

> [!abstract] Кратко
> 
> Guard — как узнать пользователя. Provider — где его найти.

```php
if (Auth::attempt($request->only('email', 'password'), $remember)) {
    $request->session()->regenerate();   // защита от session fixation
    return redirect()->intended('/dashboard');
}

Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
```

|Инструмент|Для чего|
|---|---|
|Starter kits|готовые вход, регистрация, сброс пароля|
|Fortify|backend аутентификации без интерфейса, 2FA|
|Sanctum|SPA (cookie) и простые API-токены|
|Passport|OAuth2 сервер|
|Socialite|вход через Google, GitHub и т. п.|

```php
$token = $user->createToken('mobile', ['tasks:read'])->plainTextToken;
$request->user()->tokenCan('tasks:read');
```

- Пароли: bcrypt или argon2id, только хэш.
- Подтверждение email: интерфейс `MustVerifyEmail` + middleware `verified`.

> [!question] Вопросы
> 
> **Сессии или токены?** (Senior)
> 
> Для своего SPA на том же домене — cookie-сессия (HttpOnly, защита CSRF). Для мобильных и сторонних клиентов — токены. JWT трудно отозвать, поэтому делают короткий срок жизни и refresh token.
> 
> **OAuth2 и аутентификация?**
> 
> OAuth2 — про делегирование доступа. Для входа поверх него используют OpenID Connect.

### Теория подробно

**Три понятия:** идентификация (кем назвался), аутентификация (доказал), авторизация (что можно).

**Хэширование паролей:** медленный алгоритм с солью. Соль не даёт использовать готовые таблицы, настраиваемая стоимость замедляет перебор.

**Cookie-флаги:** HttpOnly (недоступна JavaScript), Secure (только HTTPS), SameSite (ограничивает межсайтовую отправку).

**2FA:** второй фактор — обычно одноразовый код TOTP. **Passkeys** — вход по паре ключей без пароля.

> [!question] Ещё вопросы
> 
> **Почему не MD5 или SHA-256 для паролей?**
> 
> Они быстрые, перебор дешёвый. Нужны bcrypt или Argon2.

### Теория: технологии блока

**Sanctum** — для своего SPA использует cookie-сессию и CSRF, для мобильных клиентов — токены, которые хранятся в БД хэшированными и легко отзываются.

**Passport** — сервер OAuth2. Основные потоки: Authorization Code с PKCE (пользовательские приложения), Client Credentials (сервис к сервису).

**OAuth2** — пользователь даёт приложению ограниченный доступ, не передавая пароль. Роли: владелец ресурса, клиент, сервер авторизации, сервер ресурсов.

**OpenID Connect** — слой над OAuth2, добавляет ID token с данными о пользователе.

**JWT** — токен из header, payload и подписи. Подписан, но не зашифрован: секреты внутрь не кладут. Проверяется без обращения к БД, поэтому отзыв сложен.

**Socialite** реализует вход через внешних провайдеров по OAuth. **Fortify** — серверная часть входа, регистрации и 2FA без готового интерфейса.

---

## Блок 22. Авторизация

```php
class TaskPolicy
{
    public function before(User $user): ?bool
    {
        return $user->is_admin ? true : null;   // null = проверять дальше
    }

    public function update(User $user, Task $task): Response
    {
        return $user->id === $task->assignee_id
            ? Response::allow()
            : Response::deny('Это не ваша задача');
    }
}
```

Где проверять:

```php
Gate::authorize('update', $task);            // в коде
Route::put(...)->can('update', 'task');      // в маршруте
$user->can('create', Task::class);           // без экземпляра
```

- Policy находится по соглашению об именах.
- **RBAC** — права через роли (часто пакет `spatie/laravel-permission`). **ABAC** — по атрибутам пользователя и объекта (Policy).
- **Senior:** авторизовать и списки: фильтровать запрос (`where`), а не проверять каждую запись после выборки.

### Теория подробно

**Модели доступа:** ACL (права на объект), RBAC (через роли), ABAC (по атрибутам и контексту).

**Least privilege:** давать только необходимые права. **Deny by default:** не разрешено явно — запрещено.

**Gate и Policy** — один механизм: Policy группирует проверки по модели. Проверка есть в контроллере, middleware `can`, Form Request и Blade.

**404 вместо 403** иногда скрывает сам факт существования записи (`Response::denyAsNotFound()`).

> [!question] Ещё вопросы
> 
> **Права токена и Policy — одно и то же?**
> 
> Нет. Ability ограничивает, что может токен, Policy — что может пользователь над записью. Нужны обе проверки.

---

# Часть VI. Асинхронность

## Блок 23. Очереди

> [!abstract] Кратко
> 
> Медленная и ненадёжная работа уходит из запроса в воркер.

### 23.1. Job

```php
class SyncTaskToJira implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public int $tries = 5;
    public int $timeout = 30;

    public function __construct(public Task $task) {}

    public function uniqueId(): string { return (string) $this->task->id; }

    public function backoff(): array { return [10, 60, 300]; }

    public function middleware(): array
    {
        return [new WithoutOverlapping($this->task->id), new RateLimited('jira')];
    }

    public function handle(JiraClient $jira): void { $jira->sync($this->task); }

    public function failed(?Throwable $e): void { /* уведомить */ }
}
```

В очередь сериализуется только id модели; при выполнении запись читается заново.

### 23.2. Отправка

```php
SyncTaskToJira::dispatch($task)->onConnection('redis')->onQueue('high')
    ->delay(now()->addMinute())->afterCommit();

Bus::chain([new BuildReport($p), new SendReport($p)])->dispatch();

Bus::batch($jobs)->then(fn (Batch $b) => ...)->catch(...)->dispatch();
```

Для batch нужна таблица `job_batches` и трейт `Batchable`.

### 23.3. Воркеры

```bash
php artisan queue:work redis --queue=high,default --tries=3 --max-time=3600
php artisan queue:restart    # после деплоя
php artisan queue:failed
php artisan queue:retry all
```

- Воркеры держат под Supervisor или systemd.
- **Horizon** — панель и балансировка для Redis.

### 23.4. Надёжность (Senior)

- Гарантия доставки — **at-least-once**: job может выполниться повторно.
- Поэтому нужна **идемпотентность**: проверка статуса, unique index, ключ идемпотентности во внешнем API.
- `retry_after` соединения должен быть **больше** `timeout` job, иначе job запустится второй раз параллельно.
- **Outbox pattern:** событие пишется в таблицу в той же транзакции, что и данные, отдельный процесс отправляет его. Так не теряются сообщения между БД и брокером.
- Мониторить: длину очереди, время ожидания, долю ошибок.
- Разные очереди под разные приоритеты.

> [!question] Вопросы
> 
> **Воркер использует старый код после деплоя. Почему?**
> 
> Приложение уже в памяти. Нужен `queue:restart`.
> 
> **Что будет, если модель удалили до выполнения job?**
> 
> `ModelNotFoundException`. С `$deleteWhenMissingModels = true` job просто удалится.
> 
> **`sync`, `database`, `redis`?**
> 
> `sync` — сразу, для локальной отладки. `database` — просто, без отдельного сервиса. `redis` — быстрее и лучше под нагрузкой.

### Теория подробно

**Producer → broker → consumer:** приложение кладёт сообщение, хранилище держит, воркер забирает.

**Гарантии доставки:** at-most-once (может потеряться), at-least-once (может повториться), exactly-once на практике имитируют идемпотентностью.

**Exponential backoff** — растущие паузы между повторами, чтобы не добивать упавший сервис. **Jitter** — случайный разброс.

**Dead letter** — место для окончательно упавших сообщений; в Laravel это `failed_jobs`.

**Backpressure:** очередь растёт быстрее обработки — добавляют воркеры или ограничивают поток.

> [!question] Ещё вопросы
> 
> **tries и maxExceptions?**
> 
> Первое — общее число попыток, включая возвраты через `release()`. Второе — сколько раз job может упасть с исключением.

### Теория: технологии блока

**Redis** — хранилище «ключ-значение» в памяти. Типы: строки, списки, хэши, множества, sorted sets. Используют для кэша, очередей, сессий, блокировок и лимитов. Персистентность: RDB (снимки) и AOF (журнал операций).

**Amazon SQS** — управляемый облачный брокер. Сообщение после получения скрывается на visibility timeout; если его не удалили, оно вернётся.

**Supervisor** — следит за процессами воркеров и перезапускает упавшие.

**Horizon** — панель для очередей на Redis: настройка воркеров в коде, балансировка, метрики, упавшие jobs.

---

## Блок 24. События и слушатели

```php
final class TaskCompleted implements ShouldDispatchAfterCommit
{
    use Dispatchable, SerializesModels;

    public function __construct(public Task $task) {}
}

class RecalculateStats implements ShouldQueue
{
    public function handle(TaskCompleted $event): void {}
}

TaskCompleted::dispatch($task);
```

- Паттерн **Observer**.
- Слушатели обнаруживаются автоматически; `event:cache` на продакшене.
- **Observer модели** — реакция на жизненный цикл модели.
- **Broadcasting** — события в браузер по WebSocket (Reverb, Pusher) + Laravel Echo. Приватные каналы авторизуют в `routes/channels.php`.

|Выбрать|Когда|
|---|---|
|прямой вызов|действие обязательная часть операции|
|событие|побочные реакции, их может быть несколько|
|job|одна конкретная фоновая задача|
|observer|всегда при изменении модели|

> [!warning] Частые ошибки
> 
> Прятать критичную бизнес-логику в observers: поток трудно проследить, а при массовых запросах она не выполнится.

### Теория подробно

**Observer и Pub/Sub:** издатель не знает подписчиков. Это снижает связанность, но поток выполнения становится неочевидным.

**Синхронный слушатель** выполняется в том же процессе, и его ошибка ломает запрос. С `ShouldQueue` — в воркере.

**Доменное событие** называют в прошедшем времени (`TaskCompleted`) и передают в нём только нужные данные.

**Каналы broadcasting:** public, private (нужна авторизация), presence (видно участников).

> [!question] Ещё вопросы
> 
> **Гарантирован ли порядок очередных слушателей?**
> 
> Нет. Если порядок важен, используют chain или один job.

### Теория: технологии блока

**WebSocket** — постоянное двустороннее соединение: сервер может сам отправить данные. Альтернативы: polling (частые запросы) и SSE (поток только от сервера).

**Reverb** — собственный WebSocket-сервер Laravel. **Pusher** — внешний платный сервис с той же задачей. **Laravel Echo** — JavaScript-клиент для подписки на каналы.

---

## Блок 25. Уведомления и почта

```php
class TaskAssigned extends Notification implements ShouldQueue
{
    use Queueable;

    public function __construct(private Task $task) {}

    public function via(object $notifiable): array { return ['mail', 'database']; }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage)->line($this->task->title)->action('Открыть', url('/tasks/'.$this->task->id));
    }

    public function toArray(object $notifiable): array { return ['task_id' => $this->task->id]; }
}

$user->notify(new TaskAssigned($task));
Mail::to($user)->queue(new ReportMail($project));
```

**Notification** — одно сообщение в разные каналы. **Mailable** — конкретное письмо.

### Теория подробно

**Протоколы и доставка.** Письма уходят через SMTP или API провайдера. **SPF, DKIM, DMARC** — DNS-записи, подтверждающие, что письмо отправил владелец домена.

**Почему в очереди:** внешний сервис медленный и может не ответить.

**Канал database** хранит уведомления для интерфейса, есть отметка о прочтении (`markAsRead()`).

> [!question] Ещё вопросы
> 
> **Как проверить письмо локально?**
> 
> Драйвер `log` или Mailpit, в тестах `Mail::fake()`.

---

## Блок 26. Планировщик и команды

```php
class CloseStaleTasks extends Command
{
    protected $signature = 'tasks:close-stale {--days=30} {--dry-run}';
    protected $description = 'Закрыть старые задачи';

    public function handle(): int
    {
        Task::open()
            ->where('updated_at', '<', now()->subDays((int) $this->option('days')))
            ->chunkById(500, function ($tasks) {
                if (! $this->option('dry-run')) {
                    $tasks->each->update(['status' => 'done']);
                }
            });

        return self::SUCCESS;
    }
}
```

```php
Schedule::command('tasks:close-stale')
    ->daily()
    ->withoutOverlapping()
    ->onOneServer();     // при нескольких серверах, нужен общий кэш
```

Cron: `* * * * * cd /app && php artisan schedule:run`. Локально: `schedule:work`.

### Теория подробно

**Cron** запускает команды по расписанию ОС. Laravel требует одну cron-запись, а расписание хранится в коде и в git.

**Проблемы:** наложение запусков (`withoutOverlapping`), запуск на каждом сервере (`onOneServer`), долгая задача задерживает следующие (`runInBackground` или job).

**Команда** должна возвращать код результата, быть безопасной при повторном запуске и логировать итог.

> [!question] Ещё вопросы
> 
> **Что будет, если сервер был выключен в момент запуска?**
> 
> Пропущенный запуск сам не выполнится. Команда должна обрабатывать всё накопившееся, а не только «вчера».

---

# Часть VII. Инфраструктура

## Блок 27. Кэширование

```php
Cache::remember($key, now()->addMinutes(10), fn () => $expensive());
Cache::flexible($key, [60, 300], fn () => $expensive()); // отдать устаревшее и обновить в фоне
Cache::add($key, $value, 60);      // только если нет
Cache::increment('views:1');
Cache::tags(['project:1'])->flush(); // теги: redis, memcached
Cache::memo()->get($key);           // повторные чтения в рамках запроса из памяти
```

Драйверы: `redis`, `memcached`, `database`, `file`, `array` (тесты).

### Стратегии (Senior)

- **Cache-aside** — читаем из кэша, при промахе из БД и кладём.
- **Инвалидация** — по TTL, по событию изменения, версией в ключе.
- **Cache stampede** — ключ истёк, и все пошли в БД. Решения: `Cache::lock`, `flexible`, разброс TTL.
- В ключе учитывать пользователя, арендатора, локаль, иначе чужие данные.

### Теория подробно

**Уровни кэша:** браузер, CDN, обратный прокси, приложение, БД.

**Write-through** — пишем сразу в БД и кэш. **Write-behind** — сначала в кэш, в БД позже (риск потери).

**Hit ratio** — доля чтений из кэша; низкая означает, что кэш почти бесполезен.

**Атомарные блокировки** (`Cache::lock`) работают между серверами, если кэш общий. Время жизни защищает от вечной блокировки.

> [!question] Ещё вопросы
> 
> **Что самое трудное в кэше?**
> 
> Инвалидация: вовремя удалить устаревшее во всех местах.

### Теория: технологии блока

**Memcached** — простой кэш «ключ-значение» в памяти, без персистентности и сложных структур. **Redis** выбирают, когда нужны структуры данных, блокировки и очереди.

**TTL** — время жизни ключа. **Вытеснение** — удаление ключей при нехватке памяти, часто по LRU (давно не использованные).

---

## Блок 28. Файлы и HTTP-клиент

### 28.1. Storage

```php
$path = $request->file('doc')->store('docs', 's3');
Storage::disk('s3')->temporaryUrl($path, now()->addMinutes(5));
Storage::put('report.csv', $content);
```

Диски: `local`, `public` (нужен `storage:link`), `s3`. Единый API поверх Flysystem.

### 28.2. HTTP-клиент

```php
$response = Http::withToken($token)
    ->connectTimeout(3)
    ->timeout(10)
    ->retry(3, 200)
    ->post('https://jira.example/api/issue', $payload)
    ->throw();
```

- Всегда задавать таймауты.
- Повторять только идемпотентные операции.
- **Circuit breaker** (Senior): после серии ошибок временно не обращаться к сервису.
- Параллельно: `Http::pool()`.

### Теория подробно

**Локальный диск и несколько серверов:** файл окажется только на одном из них, поэтому нужно общее хранилище.

**Большие файлы:** потоковая обработка или прямая загрузка из браузера в S3 по временной ссылке, минуя PHP.

**Таймауты:** connect — установить соединение, общий — получить ответ. Без них воркеры зависают.

**Ошибки HTTP-клиента:** 4xx и 5xx сами по себе не исключения, нужен `throw()` или проверка `successful()`.

> [!question] Ещё вопросы
> 
> **Что повторять при ошибке?**
> 
> Сетевые сбои, 429 и 5xx — если операция идемпотентна. Ошибки 4xx повторять обычно бесполезно.

### Теория: технологии блока

**S3** — объектное хранилище: файлы лежат в bucket по ключам, масштабируется без дисков на сервере. Временная подписанная ссылка даёт доступ к приватному файлу на ограниченный срок.

**Flysystem** — библиотека с единым API для разных хранилищ.

**Circuit breaker** — три состояния: closed (запросы идут), open (сразу отказ), half-open (пробный запрос проверяет восстановление).

---

## Блок 29. Безопасность

|Угроза|Защита Laravel|Ошибка разработчика|
|---|---|---|
|SQL-инъекция|биндинги|переменная внутри `whereRaw`, имя колонки для `orderBy` из запроса|
|XSS|`{{ }}`|`{!! !!}`, `javascript:` в ссылке|
|CSRF|middleware + `@csrf`|исключения без нужды|
|Mass assignment|`$fillable`|`forceFill($request->all())`|
|IDOR|Policies, scoped bindings|проверка только `auth`|
|Brute force|`throttle`|нет лимита|
|Session fixation|`regenerate()`|не вызывают|
|SSRF|нет автоматической|запрос по URL от пользователя|
|Загрузка файлов|`File::types()->max()`|сохранение под именем клиента в `public`|
|Утечки|`$hidden`, Resources|`APP_DEBUG=true`|

```php
Task::whereRaw('title LIKE ?', ["%{$q}%"]);          // безопасно
$sort = in_array($r->sort, ['title', 'due_at']) ? $r->sort : 'id';
```

- Шифрование: `Crypt`, cast `encrypted`. Хэш — необратим, шифрование — обратимо.
- `composer audit` для уязвимых пакетов.
- HTTPS, secure и HttpOnly cookies, `SameSite`, настройка trusted proxies.

### Теория подробно

**XSS:** хранимый (в БД), отражённый (из запроса), DOM-based (в JavaScript). Дополнительный слой — Content Security Policy.

**CSRF:** чужой сайт заставляет браузер отправить запрос с вашей cookie. Защита — токен, SameSite и проверка источника.

**SSRF:** сервер обращается по адресу атакующего, в том числе во внутреннюю сеть. Нужен белый список адресов.

**Defense in depth:** несколько слоёв защиты. **OWASP Top 10** — список основных рисков веб-приложений.

> [!question] Ещё вопросы
> 
> **Нужен ли CSRF для API с Bearer-токеном?**
> 
> Нет, браузер не добавляет такой заголовок сам. Для cookie-аутентификации нужен.

---

## Блок 30. Производительность и масштабирование (Senior)

### 30.1. Сначала измерить

Telescope, Pulse, Debugbar, slow query log, Blackfire, APM.

```php
DB::listen(fn ($q) => $q->time > 500 && Log::warning($q->sql));
```

### 30.2. Порядок оптимизации

1. N+1, лишние колонки и строки.
2. Индексы, `EXPLAIN`.
3. Пагинация, порции.
4. Очереди.
5. Кэш.
6. Настройки: OPcache, `php artisan optimize`, `composer install --optimize-autoloader --no-dev`.
7. Octane (FrankenPHP, Swoole, RoadRunner).

### 30.3. Масштабирование

- **Вертикальное** — мощнее сервер. **Горизонтальное** — больше серверов.
- Для горизонтального приложение должно быть stateless: сессии и кэш в Redis, файлы в S3.
- **Read/write соединения:** чтение с реплик, `'sticky' => true` читает свою запись с основной в том же запросе. Учитывать лаг репликации.
- Партиционирование и шардирование — когда остальное исчерпано.

### Теория подробно

**Latency** — время одного запроса, **throughput** — запросов в секунду. **p95, p99** показывают медленные запросы, которые среднее скрывает.

**Узкие места:** CPU, память, диск и сеть, БД, внешние сервисы.

**Load balancer** распределяет запросы и убирает неработающие серверы.

**Нагрузочное тестирование** (k6, JMeter) показывает предел до того, как его найдут пользователи.

> [!question] Ещё вопросы
> 
> **Воркеров PHP-FPM много, а CPU свободен, запросы ждут. Почему?**
> 
> Вероятно, воркеры заняты ожиданием БД или внешнего API. Нужно ускорять зависимости или выносить вызовы в очередь.

### Теория: технологии блока

**Octane** держит приложение в памяти и убирает повторную загрузку фреймворка. Серверы: **FrankenPHP** (сервер приложений на базе Caddy), **RoadRunner** (написан на Go), **Swoole** (расширение PHP с корутинами). Риски: утечки памяти и общее состояние.

**Telescope** — детальный разбор запросов, SQL и jobs, в основном для разработки. **Pulse** — сводные метрики на продакшене. **Debugbar** — панель на странице. **Blackfire** — профилировщик: где тратятся время и память. **APM** — постоянный мониторинг производительности приложения.

**Репликация** — копии БД: запись в основную, чтение из реплик. **Шардирование** — данные разделены между разными серверами. **Партиционирование** — одна таблица разбита на части внутри БД.

---

## Блок 31. Деплой и эксплуатация

```bash
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan migrate --force
php artisan optimize
php artisan queue:restart
php artisan octane:reload   # если Octane
```

- Zero-downtime: новый релиз в отдельной папке, переключение symlink (Deployer, Envoyer) или rolling update контейнеров.
- `php artisan down --secret=...` — режим обслуживания.
- Права на запись: `storage/`, `bootstrap/cache/`.
- Health check: маршрут `/up`.
- Платформы: Laravel Cloud, Forge, Vapor (serverless).
- CI: тесты, статический анализ (Larastan), стиль (Pint).

### Теория подробно

**Окружения:** local, staging (копия продакшена для проверки), production.

**Стратегии выката:** rolling (по одному серверу), blue-green (две среды, переключение), canary (сначала на часть пользователей).

**Откат** кода прост, откат схемы БД — нет, поэтому миграции делают обратно совместимыми.

**Бэкапы** проверяют восстановлением, иначе неизвестно, рабочие ли они.

> [!question] Ещё вопросы
> 
> **Что сделать после деплоя?**
> 
> Перезапустить воркеры и Octane, проверить health check, следить за ошибками и метриками.

### Теория: технологии блока

**CI/CD** — CI автоматически проверяет каждое изменение, CD доставляет его на сервер.

**Zero-downtime** — новая версия готовится рядом со старой, трафик переключают после готовности. **Deployer** и **Envoyer** делают это через symlink.

**Forge** — управляет вашими серверами. **Vapor** — serverless на AWS Lambda: серверы не администрируют, но есть холодный старт и лимиты. **Laravel Cloud** — управляемая платформа от команды Laravel.

**Larastan** — статический анализ (PHPStan для Laravel): ищет ошибки без запуска кода. **Pint** — форматирует стиль. **Rector** — автоматически переписывает код при обновлениях, **Shift** — сервис обновления Laravel.

**Sentry** и **Flare** — сбор ошибок: стек, окружение, группировка, оповещения. **Monolog** — библиотека логирования с каналами и уровнями.

---

# Часть VIII. Качество и архитектура

## Блок 32. Тестирование

|Тип|Что проверяет|
|---|---|
|Unit|класс без фреймворка и БД|
|Feature|запрос через приложение|
|Browser|реальный браузер (Dusk, Pest browser)|

```php
uses(RefreshDatabase::class);

it('создаёт задачу', function () {
    Queue::fake();
    $user = User::factory()->create();
    $project = Project::factory()->hasAttached($user, ['role' => 'dev'], 'members')->create();

    $this->actingAs($user)
        ->postJson("/api/projects/{$project->id}/tasks", ['title' => 'API'])
        ->assertCreated()
        ->assertJsonPath('data.title', 'API');

    $this->assertDatabaseHas('tasks', ['title' => 'API']);
    Queue::assertPushed(SyncTaskToJira::class);
});

it('отклоняет пустой заголовок', function (string $title) {
    $this->actingAs(User::factory()->create())
        ->postJson('/api/tasks', ['title' => $title])
        ->assertJsonValidationErrors('title');
})->with(['', '   ']);
```

- Fakes: `Queue, Bus, Event, Mail, Notification, Storage, Http`.
- `$this->mock(JiraClient::class)` — подмена в контейнере.
- `Http::preventStrayRequests()`, `$this->travel(2)->days()`.
- SQLite в тестах быстрее, но ведёт себя не так, как MySQL или PostgreSQL.
- **Senior:** пирамида тестов, тестировать поведение, а не реализацию; архитектурные тесты Pest (`arch()`).

### Теория подробно

**Зачем тесты:** защита от регрессий и возможность спокойно менять код.

**Структура AAA:** Arrange (подготовить), Act (выполнить), Assert (проверить).

**RefreshDatabase** мигрирует базу и выполняет каждый тест в транзакции, которую откатывает.

**Хороший тест** быстрый, независимый и повторяемый. **Flaky** — то проходит, то падает: из-за времени, порядка, сети или случайных данных.

**Покрытие** показывает, какой код выполнялся, но не качество проверок. **TDD:** красный → зелёный → рефакторинг.

> [!question] Ещё вопросы
> 
> **Что мокать?**
> 
> Внешние системы и то, что медленно или непредсказуемо. Тестируемый класс и простые объекты не мокают.

### Теория: технологии блока

**PHPUnit** — базовый фреймворк тестов PHP, тесты в классах. **Pest** — надстройка над PHPUnit с более коротким синтаксисом. **Dusk** управляет настоящим браузером, такие тесты проверяют JavaScript, но медленные.

**Mock, stub, fake:** stub возвращает заданный ответ, mock дополнительно проверяет вызовы, fake — упрощённая рабочая замена.

---

## Блок 33. Архитектура и паттерны (Senior)

### 33.1. Где держать логику

|Слой|Ответственность|
|---|---|
|Controller|HTTP|
|Form Request|проверка ввода|
|Action / Service|сценарий|
|Model|данные, связи, простые правила|
|Job / Listener|фон и реакции|

```php
final class CompleteTask
{
    public function handle(Task $task): void
    {
        throw_if($task->isDone(), TaskAlreadyDone::class);

        DB::transaction(function () use ($task) {
            $task->update(['status' => TaskStatus::Done]);
            TaskCompleted::dispatch($task);
        });
    }
}
```

### 33.2. SOLID

- **S** — у класса одна причина для изменения.
- **O** — расширять без правки (новая реализация интерфейса).
- **L** — наследник заменяет родителя без сюрпризов.
- **I** — маленькие интерфейсы.
- **D** — зависеть от абстракций.

### 33.3. Паттерны в Laravel

|Паттерн|Где|
|---|---|
|Front Controller|`index.php`|
|Pipeline|middleware|
|Factory / Manager|`CacheManager`, фабрики|
|Strategy / Driver|драйверы кэша, очередей|
|Facade (не классический GoF)|фасады|
|Observer|события|
|Builder|Query Builder|
|Active Record|Eloquent|
|Decorator|`extend()` в контейнере|

### 33.4. Спорные подходы

- **Repository поверх Eloquent:** полезен при смене источника данных или сложных запросах; часто это лишний слой.
- **DTO:** типизированные данные между слоями.
- **Модульный монолит:** модули по доменам с явными границами.
- **DDD, CQRS:** для сложного домена; в CRUD избыточны.
- **Микросервисы:** нужны для независимых команд и масштабирования, цена — сеть, согласованность, мониторинг.

### Теория подробно

**Coupling и cohesion:** стремятся к слабой связанности между модулями и высокой связности внутри.

**DRY** — одно знание в одном месте. Преждевременное объединение похожего кода тоже вредно.

**Слоистая архитектура** разделяет HTTP, сценарии, домен и инфраструктуру. **Гексагональная:** домен в центре, внешний мир подключается через интерфейсы (ports) и адаптеры.

**Технический долг** — быстрое решение сейчас ценой более дорогих изменений потом.

> [!question] Ещё вопросы
> 
> **Service и Action?**
> 
> Service объединяет несколько связанных операций, Action выполняет один сценарий. Это соглашение команды, не правило Laravel.

### Теория: технологии блока

**DDD** — проектирование вокруг предметной области: общий язык, сущности, объекты-значения, агрегаты, ограниченные контексты.

**CQRS** — запись и чтение разделены на разные модели. Даёт гибкость чтения ценой сложности и возможной задержки данных.

**Микросервисы** — независимые сервисы со своими данными. Согласованность достигают через события и паттерн Saga (цепочка шагов с компенсациями).

---

## Блок 34. Пакеты и экосистема

|Пакет|Назначение|
|---|---|
|Sanctum / Passport|API-аутентификация|
|Horizon|очереди Redis|
|Telescope / Pulse|отладка / мониторинг|
|Scout|полнотекстовый поиск|
|Cashier|подписки Stripe, Paddle|
|Octane|долгоживущий сервер|
|Reverb|WebSocket|
|Pennant|feature flags|
|Pint|форматирование|
|Filament, Nova|админ-панели|
|Laravel AI SDK|работа с LLM, агенты, embeddings|

Свой пакет: ServiceProvider, `mergeConfigFrom`, `publishes`, `loadRoutesFrom`, `loadMigrationsFrom`, auto-discovery.

### Обновление версий (Senior)

Читать upgrade guide, иметь тесты, обновлять по одной мажорной версии, проверить совместимость пакетов, можно использовать Laravel Shift или Rector.

### Теория подробно

**Критерии выбора пакета:** поддержка и дата релизов, совместимость с версией, открытые проблемы, лицензия, качество тестов, уязвимости.

**First-party и сторонние:** официальные пакеты обычно быстрее обновляются под новые версии.

**Риск зависимости:** автор может забросить пакет. Важные интеграции прячут за своим интерфейсом.

> [!question] Ещё вопросы
> 
> **require и require-dev?**
> 
> Первое нужно в продакшене, второе только для разработки и тестов.

### Теория: технологии блока

**Scout** — синхронизирует модели с поисковым движком (Meilisearch, Algolia, Typesense). Поисковый индекс нужен, потому что `LIKE '%...%'` медленный и не учитывает релевантность.

**Cashier** — подписки, счета и webhooks платёжных систем. **Pennant** — флаги функций: включают возможность части пользователей без деплоя.

**Filament** — админ-панели на Livewire. **Nova** — платная админ-панель от команды Laravel на Vue.

**Laravel AI SDK** — единый API к разным LLM-провайдерам. **Агент** — модель с инструкциями и инструментами. **Embeddings** — числовые векторы смысла текста, по ним делают семантический поиск и RAG (найденные фрагменты добавляют в запрос к модели).

---

## Блок 35. System design и практические задачи (Senior)

**1. Отчёт по 10 млн записей времени.** Job, не HTTP-запрос. Агрегация в БД, чтение порциями, потоковая запись CSV, файл в S3, уведомление со временной ссылкой. Для частых отчётов — таблица агрегатов.

**2. Страница стала медленной.** Измерить → найти запросы → N+1 и индексы → кэш → проверить внешние вызовы. Изменение подтвердить цифрами.

**3. Двойное списание.** Idempotency key, unique index, транзакция с `lockForUpdate`, внешний вызов вне транзакции, статусы `pending → paid`.

**4. Приём 1000 webhooks в секунду.** Проверить подпись, сохранить с уникальным id события, ответить 202, обработать в очереди, масштабировать воркеры, следить за длиной очереди.

**5. Мультиарендность.** Общая БД с `tenant_id` (global scope, дешевле) или отдельная БД на клиента (изоляция, сложнее миграции). Учесть кэш, очереди, файлы.

**6. Legacy-проект на старой версии.** Сначала тесты на критичные сценарии, затем поэтапное обновление и вынос логики из толстых контроллеров.

### Теория подробно

**Порядок ответа:**

1. Уточнить требования: что должна делать система.
2. Оценить нагрузку и объём данных.
3. Нарисовать простое решение.
4. Найти узкие места.
5. Обсудить отказы: что будет, если БД, очередь или внешний сервис недоступны.
6. Назвать компромиссы и метрики.

**Функциональные требования** — что делает система, **нефункциональные** — скорость, доступность, безопасность.

> [!question] Ещё вопросы
> 
> **С чего начать, если задача непонятна?**
> 
> С вопросов о пользователях, объёмах и допустимых задержках. Решение без требований — минус на Senior-позиции.

---

## Когда технологию НЕ использовать (третий шаг ответа)

> [!abstract] Кратко
> 
> Любая технология что-то даёт и что-то стоит. Senior называет цену, условия, при которых она не окупается, и замену.

### Теория: как рассуждать о компромиссах

- **Trade-off** — выигрыш в одном ценой другого: скорость против свежести данных, гибкость против сложности.
- **Цена владения** — не только установка: мониторинг, обновления, отладка, обучение команды.
- **YAGNI** — не добавлять то, что пока не нужно. **KISS** — выбирать простое решение.
- **Преждевременная оптимизация** — усложнение до того, как измерения показали проблему.
- **Обратимость** — чем труднее отменить решение (шардирование, микросервисы), тем весомее нужны причины.

Шаблон ответа: «Не стал бы использовать X, если **условие**, потому что **цена**. Взял бы **замену**. Вернулся бы к X, когда **признак**».

### Инфраструктура и данные

|Технология|Когда не нужна и почему|Что вместо|
|---|---|---|
|Redis|один сервер и малая нагрузка: ещё один сервис, который надо сопровождать|драйверы `database`, `file`|
|Memcached|нужны очереди, структуры или сохранность данных: он этого не даёт|Redis|
|Кэш|данные часто меняются, нужны точные значения (баланс) или запрос и так быстрый: риск устаревших данных|индекс, оптимизация запроса|
|Octane|узкое место в БД или внешних API: ускорять загрузку фреймворка мало толку; код хранит состояние в static|PHP-FPM + OPcache|
|Очереди|результат нужен пользователю сразу или операция занимает миллисекунды: появляются задержка и повторы|синхронный вызов, `defer()`|
|Реплики БД|мало чтения или нельзя допустить отставание данных|индексы, кэш|
|Шардирование|данные помещаются на один сервер: сложны JOIN и транзакции между шардами|партиционирование, сервер мощнее|
|Docker|простой учебный проект, команда с ним не знакома|Herd|
|Serverless (Vapor)|постоянная ровная нагрузка, долгие задачи, WebSocket: лимиты и холодный старт|обычный сервер (Forge)|
|S3|мало файлов на одном сервере|локальный диск|

### API и аутентификация

|Технология|Когда не нужна и почему|Что вместо|
|---|---|---|
|Passport|только свой SPA или мобильное приложение: OAuth2 избыточен|Sanctum|
|JWT|нужен мгновенный отзыв доступа: токен действует до конца срока|сессии, токены в БД|
|SPA + API|админка из форм и таблиц, важен SEO: два приложения вместо одного|Blade, Livewire|
|Livewire|частые действия на клиенте, офлайн-режим: каждое действие идёт на сервер|Inertia, SPA|
|WebSocket|обновления редкие: постоянные соединения надо обслуживать|polling, SSE|
|Scout|поиск по точным полям в небольшой таблице: индекс надо синхронизировать|`where`, полнотекстовый индекс БД|

### Архитектура и код

|Подход|Когда не нужен и почему|Что вместо|
|---|---|---|
|Микросервисы|маленькая команда, неясные границы домена: сеть, согласованность, сложный деплой|модульный монолит|
|Repository|простые CRUD-запросы: дублирует Eloquent|Eloquent, scopes|
|DDD|мало бизнес-правил: много слоёв без пользы|обычный MVC и Actions|
|CQRS|чтение и запись похожи: двойные модели и задержка|одна модель|
|События|шаг обязателен и порядок важен: поток трудно проследить|прямой вызов|
|Observers|важная бизнес-логика, есть массовые запросы: они не сработают|Action|
|Интерфейс для каждого класса|реализация одна и подменять её незачем|конкретный класс, autowiring|

> [!question] Вопросы
> 
> **Проект тормозит. Добавите Redis?**
> 
> Сначала измерю. Если причина в N+1 или в отсутствии индекса, кэш только спрячет проблему. Redis добавлю для тяжёлых и часто повторяющихся чтений, где допустимы слегка устаревшие данные.
> 
> **Когда перейдёте на микросервисы?**
> 
> Когда командам нужно выпускать части независимо или одной части нужно отдельное масштабирование, а границы модулей уже понятны.
> 
> **Есть ли минус у очередей?**
> 
> Да: результат появляется позже, job может выполниться повторно, нужны воркеры и мониторинг.

---

## Блиц: частые вопросы

**Что такое Laravel?** PHP-фреймворк с MVC, контейнером зависимостей, ORM, очередями и большой экосистемой.

**Что такое CSRF-токен?** Значение из сессии, которое подтверждает, что форму отправил ваш сайт.

**`insert` и `create`?** `insert` — прямой запрос без событий и timestamps. `create` — через модель.

**`delete` и `forceDelete`?** При SoftDeletes первый помечает, второй удаляет.

**Query scope?** Переиспользуемое условие запроса.

**Job и Command?** Command запускают из консоли или по расписанию, job выполняет воркер из очереди.

**Зачем `php artisan optimize`?** Кэширует конфиги, маршруты, события и шаблоны.

**Что такое service container?** Объект, который создаёт классы и разрешает их зависимости.

---

## Вопросы об опыте (готовить свои примеры)

- Самая сложная задача и ваше решение.
- Баг на продакшене: как нашли и что изменили после.
- Оптимизация с цифрами «было / стало».
- Как проводите code review.
- Техническое решение, о котором жалеете.
- Как объясняете техдолг бизнесу.

Формат ответа: ситуация → задача → действия → результат.

---

## Laravel и Drupal

|Drupal|Laravel|
|---|---|
|Entity API|Eloquent|
|`services.yml`|Service Providers, autowiring|
|`hook_update_N()`|миграции|
|Events, hooks|Events, Observers|
|Access API|Gates, Policies|
|Queue, `hook_cron`|Jobs, Scheduler|
|Form API|Form Request + Blade|
|Twig|Blade|
|Drush|Artisan|

---

## Финальная шпаргалка

|Нужно|Используй|
|---|---|
|фильтр запроса|Middleware|
|проверить ввод|Form Request|
|проверить права|Policy|
|сценарий|Action / Service|
|подменяемая реализация|интерфейс + container|
|долгая работа|Job|
|работа по времени|Scheduler|
|побочная реакция|Event|
|защита от гонок|транзакция, lock, unique index|
|формат ответа API|Resource|
|большие объёмы|`chunkById`, `lazyById`|
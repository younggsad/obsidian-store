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
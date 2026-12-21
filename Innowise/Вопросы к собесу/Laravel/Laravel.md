---
custom-width: 80
---

---
# Laravel: конспект по теории

Конспект для изучения и подготовки к собеседованию. Версия: Laravel 13 (PHP 8.3+). Сквозной пример — трекер задач: `Project`, `Task`, `TimeLog` (как в DrupalJira).

## Карта: что за что отвечает

|Тема|За что отвечает|Ключевые понятия|
|---|---|---|
|1. Жизненный цикл и структура|путь запроса|`public/index.php`, `bootstrap/app.php`|
|2. Маршруты и контроллеры|какой код обрабатывает URL|routing, model binding|
|3. Middleware|фильтры до и после запроса|auth, throttle, CSRF|
|4. Container, DI, Providers|зависимости и сборка приложения|`bind`, `singleton`, фасады|
|5. Конфигурация|настройки окружения|`.env`, `config/`|
|6. База данных|структура и тестовые данные|миграции, сиды, фабрики|
|7. Eloquent|работа с данными|модели, связи, N+1|
|8. Валидация|проверка входных данных|Form Request|
|9. Blade|HTML|layouts, компоненты|
|10. API|данные для фронтенда|Resources, Sanctum|
|11. Auth|кто ты и что можно|guards, gates, policies|
|12. Очереди и расписание|фоновая работа|jobs, scheduler|
|13. События|слабая связанность|events, listeners, observers|
|14. Кэш и производительность|скорость|`Cache`, оптимизация|
|15. Безопасность|защита|CSRF, XSS, SQL-инъекции|
|16. Тестирование|проверка поведения|Pest, PHPUnit|

---

## Блок 1. Жизненный цикл запроса и структура

> [!abstract] Кратко Все запросы входят через `public/index.php`. Дальше создаётся приложение, загружаются провайдеры, запрос проходит middleware, попадает в маршрут и контроллер, ответ идёт обратно.

### 1.1. Путь запроса

`public/index.php` → `bootstrap/app.php` → Service Providers → глобальные middleware → Router → middleware маршрута → Controller → Response

### 1.2. Структура проекта

|Папка|Что внутри|
|---|---|
|`app/`|модели, контроллеры, сервисы, jobs, policies|
|`bootstrap/app.php`|настройка маршрутов, middleware, исключений|
|`config/`|конфигурация|
|`database/`|миграции, фабрики, сиды|
|`routes/`|`web.php`, `api.php`, `console.php`|
|`resources/`|Blade-шаблоны, CSS, JS|
|`public/`|единственная папка, доступная из веба|
|`storage/`|логи, файлы, кэш|
|`tests/`|тесты|

### 1.3. MVC

- **Model** — данные и связи.
- **View** — отображение (Blade).
- **Controller** — принимает запрос, вызывает логику, возвращает ответ.

Сложную бизнес-логику выносят в сервисы или action-классы.

### 1.4. Artisan

```bash
php artisan make:model Task -mfc   # модель, миграция, фабрика, контроллер
php artisan route:list
php artisan migrate
php artisan tinker                 # консоль приложения
```

> [!question] Вопросы **Где точка входа?**
> 
> `public/index.php`.
> 
> **Почему веб-сервер смотрит в `public/`?**
> 
> Чтобы код и `.env` не были доступны по URL.

---

## Блок 2. Маршруты и контроллеры

> [!abstract] Кратко Маршрут связывает HTTP-метод и URL с кодом. `web.php` — сессии и CSRF, `api.php` — без состояния, с префиксом `/api` (подключается командой `php artisan install:api`).

### 2.1. Маршруты

```php
Route::get('/tasks/{task}', [TaskController::class, 'show'])->name('tasks.show');

Route::middleware('auth')->prefix('admin')->group(function () {
    Route::resource('projects', ProjectController::class);
});
```

`Route::resource` создаёт 7 маршрутов: index, create, store, show, edit, update, destroy. `apiResource` — 5 (без create и edit).

### 2.2. Route Model Binding

```php
public function show(Task $task) // Laravel сам найдёт Task по id, иначе 404
{
    return view('tasks.show', compact('task'));
}
```

Другое поле: `/projects/{project:slug}`.

### 2.3. Виды контроллеров

- обычный — несколько действий;
- resource — CRUD;
- invokable — одно действие в `__invoke()`.

> [!question] Вопросы **Зачем имена маршрутов?**
> 
> `route('tasks.show', $task)` не сломается при смене URL.
> 
> **Что такое model binding?**
> 
> Автоматическая подстановка модели по параметру маршрута.

---

## Блок 3. Middleware

> [!abstract] Кратко Слой между запросом и контроллером: может пропустить, изменить или отклонить запрос.

```php
class EnsureProjectMember
{
    public function handle(Request $request, Closure $next): Response
    {
        $project = $request->route('project');
        abort_unless($project->members->contains($request->user()), 403);

        return $next($request);
    }
}
```

Регистрация в `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias(['member' => EnsureProjectMember::class]);
})
```

- Код **до** `$next()` выполняется на входе, **после** — на выходе.
- Встроенные: `auth`, `guest`, `throttle`, `verified`, `can`.

> [!question] Вопросы **Middleware или Policy?**
> 
> Middleware фильтрует запрос в целом, Policy решает, можно ли конкретное действие над конкретной моделью.

---

## Блок 4. Service Container, DI, Providers, фасады

> [!abstract] Кратко Контейнер создаёт объекты и подставляет зависимости. Провайдеры объясняют ему, как это делать.

### 4.1. Dependency Injection

```php
class TaskController
{
    public function __construct(private TaskStatService $stats) {}
}
```

Обычные классы контейнер собирает сам (autowiring). Для интерфейса нужна привязка.

### 4.2. Привязки в провайдере

```php
class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(Notifier::class, SlackNotifier::class); // новый объект каждый раз
        $this->app->singleton(TaskStatService::class);           // один объект
        // scoped() — один на запрос или job
    }

    public function boot(): void
    {
        // всё уже зарегистрировано: события, правила, настройки
    }
}
```

Свои провайдеры перечисляются в `bootstrap/providers.php`.

### 4.3. Фасады

`Cache::get('key')` выглядит как статический вызов, но на деле берёт объект из контейнера. Поэтому фасады можно подменять в тестах: `Cache::shouldReceive()`.

> [!warning] Частые ошибки
> 
> - Использовать другие сервисы в `register()` — они могут быть ещё не зарегистрированы.
> - Хранить состояние запроса в singleton (опасно при Octane и в очередях).
> - Писать `new Service()` там, где нужен DI.

> [!question] Вопросы **`register()` и `boot()`?**
> 
> Сначала у всех провайдеров вызывается `register()` (только привязки), потом `boot()`.
> 
> **`bind` и `singleton`?**
> 
> `bind` создаёт новый экземпляр при каждом получении, `singleton` — один.

---

## Блок 5. Конфигурация и окружение

> [!abstract] Кратко Секреты и отличия окружений лежат в `.env`, код читает их через `config/`.

```php
// config/services.php
'slack' => ['token' => env('SLACK_TOKEN')],

// в коде
config('services.slack.token');
```

- `.env` не коммитят, в репозитории лежит `.env.example`.
- `env()` вызывают **только в `config/`**: после `php artisan config:cache` вне конфигов он вернёт `null`.
- `APP_DEBUG=false` на продакшене.

---

## Блок 6. Миграции, сиды, фабрики

> [!abstract] Кратко Миграции — версии структуры БД в коде. Фабрики создают тестовые модели, сиды наполняют базу.

```php
Schema::create('tasks', function (Blueprint $table) {
    $table->id();
    $table->foreignId('project_id')->constrained()->cascadeOnDelete();
    $table->string('title');
    $table->string('status')->default('todo')->index();
    $table->timestamps();
});
```

```bash
php artisan migrate
php artisan migrate:rollback
php artisan migrate:fresh --seed   # удаляет ВСЕ таблицы, только локально
```

```php
Task::factory()->count(10)->for(Project::factory())->create();
```

> [!warning] Частые ошибки
> 
> - Менять уже выполненную на сервере миграцию вместо создания новой.
> - Забывать индексы на полях фильтрации.

---

## Блок 7. Eloquent ORM

> [!abstract] Кратко ORM по паттерну Active Record: модель = таблица, объект = строка.

### 7.1. Модель

```php
class Task extends Model
{
    protected $fillable = ['title', 'status', 'project_id'];

    protected function casts(): array
    {
        return ['status' => TaskStatus::class, 'due_at' => 'datetime'];
    }
}
```

`$fillable` защищает от mass assignment: пользователь не запишет лишнее поле.

### 7.2. CRUD

```php
Task::create($data);
Task::findOrFail($id);
Task::where('status', 'done')->latest()->paginate(20);
$task->update(['status' => 'done']);
$task->delete();
```

### 7.3. Связи

|Связь|Пример|
|---|---|
|`hasOne` / `hasMany`|у проекта много задач|
|`belongsTo`|задача принадлежит проекту|
|`belongsToMany`|проекты и участники (pivot-таблица)|
|`hasManyThrough`|записи времени проекта через задачи|
|`morphMany`|комментарии к разным моделям|

```php
public function tasks(): HasMany
{
    return $this->hasMany(Task::class);
}
```

`$project->tasks` — коллекция. `$project->tasks()` — построитель запроса, можно добавить условия.

### 7.4. N+1

```php
// плохо: 1 запрос за задачами + по запросу на каждый проект
foreach (Task::all() as $task) { echo $task->project->title; }

// хорошо: 2 запроса
foreach (Task::with('project')->get() as $task) { echo $task->project->title; }
```

Поймать при разработке: `Model::preventLazyLoading(! app()->isProduction());`

### 7.5. Другие возможности

- **Scopes** — повторяющиеся условия (`Task::open()`).
- **Accessors / mutators** — преобразование значения при чтении и записи.
- **Soft Deletes** — запись помечается `deleted_at`, а не удаляется.
- **`withCount`, `withSum`** — агрегаты без загрузки связей.
- **`chunkById`, `lazy`** — обработка больших объёмов порциями.
- **`DB::transaction()`** — всё или ничего.

### 7.6. Eloquent и Query Builder

Query Builder (`DB::table('tasks')`) возвращает простые объекты, без событий и связей. Он быстрее и подходит для отчётов и массовых операций.

> [!warning] Частые ошибки
> 
> - N+1.
> - `$guarded = []` вместе с `$request->all()`.
> - `Task::all()` на большой таблице.
> - Ждать событий модели при массовом `where()->update()`: они не срабатывают.

> [!question] Вопросы **Что такое N+1 и как решить?**
> 
> Лишний запрос на каждую строку. Решение — eager loading через `with()`.
> 
> **`find` и `findOrFail`?**
> 
> Первый вернёт `null`, второй выбросит исключение, что даст 404.
> 
> **Что такое mass assignment?**
> 
> Запись массива полей разом. Защита — `$fillable` и только проверенные данные.

---

## Блок 8. Валидация

> [!abstract] Кратко Входные данные проверяют до логики. Правила удобно держать в Form Request.

```php
class StoreTaskRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Task::class);
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'project_id' => ['required', 'exists:projects,id'],
        ];
    }
}

public function store(StoreTaskRequest $request)
{
    Task::create($request->validated());

    return to_route('tasks.index');
}
```

При ошибке веб-запрос получает редирект с ошибками, JSON-запрос — код 422.

---

## Блок 9. Blade

> [!abstract] Кратко Шаблонизатор Laravel, компилируется в обычный PHP.

```blade
<x-layout>
    @forelse ($tasks as $task)
        <x-task-card :task="$task" />
    @empty
        <p>Задач нет</p>
    @endforelse

    <form method="POST" action="{{ route('tasks.store') }}">
        @csrf
        <input name="title" value="{{ old('title') }}">
        @error('title') {{ $message }} @enderror
    </form>
</x-layout>
```

- `{{ }}` экранирует вывод, `{!! !!}` — нет (опасно).
- `@method('PUT')` — для PUT и DELETE из HTML-формы.
- Для интерактива часто берут Livewire или Inertia (Vue, React). Ассеты собирает Vite.

---

## Блок 10. API

> [!abstract] Кратко API возвращает JSON. Resource задаёт формат ответа, Sanctum проверяет пользователя.

```php
class TaskResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'project' => new ProjectResource($this->whenLoaded('project')),
        ];
    }
}

return TaskResource::collection(Task::with('project')->paginate());
```

|Инструмент|Когда|
|---|---|
|**Sanctum**|свой SPA (cookie) или мобильное приложение (токены)|
|**Passport**|полноценный OAuth2 для сторонних клиентов|

Коды: 200 OK, 201 создано, 204 без тела, 401 не вошёл, 403 нет прав, 404 не найдено, 422 ошибка валидации, 429 слишком много запросов.

> [!question] Вопросы **Зачем Resource, если модель сама превращается в JSON?**
> 
> Чтобы не отдать лишние поля и не привязывать API к структуре БД.

---

## Блок 11. Аутентификация и авторизация

> [!abstract] Кратко Аутентификация — кто ты. Авторизация — что тебе можно.

- **Guard** — как определить пользователя в запросе (сессия, токен).
- **Provider** — откуда его взять (обычно модель `User`).
- Готовые входы и регистрацию дают starter kits.
- Пароли хранят только как хэш: `Hash::make()`.

**Gate** — проверка без модели, **Policy** — набор проверок для модели.

```php
class TaskPolicy
{
    public function update(User $user, Task $task): bool
    {
        return $user->id === $task->assignee_id;
    }
}

Gate::authorize('update', $task); // 403, если нельзя
```

```blade
@can('update', $task) <a href="#">Изменить</a> @endcan
```

> [!warning] Частые ошибки Скрыть кнопку в шаблоне и не проверить права на сервере.

---

## Блок 12. Очереди и расписание

> [!abstract] Кратко Долгую работу (письма, отчёты, внешние API) переносят из запроса в Job.

### 12.1. Job

```php
class BuildProjectReport implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;

    public function __construct(public Project $project) {}

    public function handle(TaskStatService $stats): void
    {
        // тяжёлая работа
    }
}

BuildProjectReport::dispatch($project)->onQueue('reports');
```

- Драйверы: `database`, `redis`, `sqs`, `sync` (выполнить сразу).
- Выполняет воркер: `php artisan queue:work`. После деплоя — `queue:restart`.
- Упавшие задачи: `queue:failed`, `queue:retry`. Для мониторинга Redis — Horizon.

### 12.2. Scheduler

```php
// routes/console.php
Schedule::command('reports:daily')->dailyAt('08:00')->withoutOverlapping();
```

В cron одна строка: `* * * * * php artisan schedule:run`.

> [!question] Вопросы **Что делать, если job может выполниться дважды?**
> 
> Сделать её идемпотентной: повторный запуск не должен портить данные.
> 
> **Job зависит от записи, созданной в транзакции. Что учесть?**
> 
> Отправлять после коммита: `->afterCommit()`.

---

## Блок 13. События, слушатели, наблюдатели

> [!abstract] Кратко Событие сообщает «что-то произошло», слушатели реагируют, отправитель о них не знает.

```php
TaskCompleted::dispatch($task);

class NotifyManager implements ShouldQueue
{
    public function handle(TaskCompleted $event): void
    {
        // уведомление
    }
}
```

Слушатели из `app/Listeners` находятся автоматически.

**Observer** — класс на события одной модели (`created`, `updating`, `deleted`):

```php
#[ObservedBy(TaskObserver::class)]
class Task extends Model {}
```

Также есть **Notifications** (mail, database, Slack) и **Mailables** (письма).

---

## Блок 14. Кэш и производительность

```php
$stats = Cache::remember("project:{$project->id}:stats", 600,
    fn () => $this->stats->forProject($project));

Cache::forget("project:{$project->id}:stats"); // при изменении данных
```

Что проверять по порядку:

1. N+1 и лишние колонки в запросах.
2. Индексы в БД.
3. Пагинация и обработка порциями.
4. Тяжёлое — в очередь.
5. Кэш данных, а на деплое `php artisan optimize` (config, routes, views, events).
6. Инструменты: Telescope (разработка), Pulse (мониторинг), Octane (приложение остаётся в памяти).

---

## Блок 15. Безопасность

|Угроза|Защита|Где ошибаются|
|---|---|---|
|SQL-инъекция|Eloquent и биндинги|подстановка переменной в `whereRaw`|
|XSS|`{{ }}`|`{!! !!}` с данными пользователя|
|CSRF|`@csrf`, встроенная проверка|отключают для всех маршрутов|
|Mass assignment|`$fillable`, `validated()`|`$request->all()`|
|Чужие данные (IDOR)|Policies|проверяют только `auth`|
|Подбор пароля|`throttle`|нет лимита на логине|
|Загрузка файлов|проверка типа и размера|доверяют имени файла|

---

## Блок 16. Тестирование

> [!abstract] Кратко Используют Pest или PHPUnit. **Unit** — отдельный класс, **Feature** — запрос через всё приложение.

```php
uses(RefreshDatabase::class);

it('не даёт менять чужую задачу', function () {
    $task = Task::factory()->create();

    $this->actingAs(User::factory()->create())
        ->patch(route('tasks.update', $task), ['status' => 'done'])
        ->assertForbidden();
});
```

- Запуск: `php artisan test`.
- Подмены: `Queue::fake()`, `Mail::fake()`, `Event::fake()`, `Http::fake()`.
- Проверка БД: `assertDatabaseHas()`.

---

## Приложение. Laravel и Drupal

|В Drupal|В Laravel|Отличие|
|---|---|---|
|Entity API|Eloquent|в Laravel обычно одна модель на таблицу|
|Entity Query|Query Builder, scopes||
|Field API|миграции|поля задаются кодом, не в админке|
|`services.yml`|Service Providers|autowiring без YAML|
|`hook_update_N()`|миграции||
|Events и hooks|Events, Observers||
|Access API, permissions|Gates, Policies||
|Queue, `hook_cron`|Jobs, Scheduler||
|Form API|Form Request + Blade|форму верстают сами|
|Twig|Blade||
|Config Management|`config/` + `.env`|настройки не выгружаются из БД|
|Drush|Artisan||

---

## Шпаргалка

|Нужно|Используй|
|---|---|
|обработать URL|Route + Controller|
|отфильтровать запрос|Middleware|
|общую логику|Service + DI|
|изменить структуру БД|миграцию|
|работать с данными|Eloquent|
|проверить ввод|Form Request|
|проверить права|Policy / Gate|
|отдать JSON|API Resource|
|долгую операцию|Job|
|запуск по времени|Scheduler|
|реакцию на действие|Event / Observer|
|ускорить повторное чтение|Cache|
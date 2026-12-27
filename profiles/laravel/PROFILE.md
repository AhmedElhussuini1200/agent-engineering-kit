# Laravel Profile

Laravel-specific knowledge for the universal rules and skills.

- **What it adds:** facts and checks the universal rules and skills need, such as how to find the version, where to look, which commands exist, and known risks.
- **What it doesn't add:** workflow (that's in the skills) or rules (those are in `.asek/rules/`).
- **What it never imposes:** an architecture, package, authentication mechanism, response format or design pattern.
- **Precedence:** the project's `conventions.md` and the check commands in its `AGENTS.md` override this profile (ENG-02, VER-03).

**Read when:** the project is a Laravel application and the task touches its code, tests, data, configuration or delivery.

Checked against the official documentation for Laravel 13.x only, on 2026-12-27 (sources at the end). Laravel releases a new major version every year. Always consult the official docs for the project's **installed** major version.

## 1. Detect the version first

Before you plan or change anything:

| What | Where | Note |
|---|---|---|
| Installed Laravel version | `composer.lock` → `laravel/framework` | The exact installed version |
| Allowed range | `composer.json` → `require` | This is a constraint, not the installed version |
| Environment overview | `php artisan about` | Read-only, but it boots the app |
| PHP version | `composer.json` → `require.php`, and `php -v` | Laravel 13 needs PHP ≥ 8.3 |

- Consult the official Laravel documentation for the installed major version, selecting that version on laravel.com. Don't rely on a fixed address, because the docs' URL structure changes over time. Code copied from the docs of another major version may not apply. For example, the 13.x docs declare mass-assignable attributes with PHP attributes such as `#[Fillable]`, while older projects use the `$fillable` property.
- Record the versions in `project-overview.md`, with their source.
- Support policy: each release gets 18 months of bug fixes and 2 years of security fixes. If the installed version is past either date, list it as a risk. Upgrading is a separate task that needs approval (ENG-13).

## 2. Respect the existing structure

Map how the project is actually organized before you add code (ENG-18):

- **Structure:** `routes/`, `app/` (for example `Http/Controllers`, `Http/Requests`, `Http/Resources`, `Models`, `Policies`, `Jobs`, `Events`, `Listeners`, `Observers`), `database/` (migrations, factories, seeders), `config/`, `tests/`, and any custom `stubs/`.
- **Application bootstrapping and middleware** are set up differently across major versions. Find the project's actual location, for example `bootstrap/app.php` or HTTP kernel classes.
- **Packages in `composer.json` that shape the architecture:** module or domain packages, Livewire, Inertia, admin panels and API tooling. Follow them; don't work around them.
- **Where business logic lives:** controllers, models, services, actions, jobs or modules. Put new code where similar code already lives. Don't add a layer the project doesn't use (ENG-17).

## 3. Commands

Use only commands the project actually has, and confirm them in `composer.json` (including `scripts`), `vendor/bin/` and the CI files. Record the ones you confirm in the project's `AGENTS.md`.

| Purpose | Typical commands (confirm first) | Side effects |
|---|---|---|
| Tests | `php artisan test`, `vendor/bin/pest`, `vendor/bin/phpunit`, or a `composer` script | Can migrate or reset the **test** database. See §4 first. |
| Code style check | `./vendor/bin/pint --test` if Pint is installed | None with `--test`. Without `--test`, Pint rewrites files. Run it only on the files in scope. |
| Static analysis | Only if configured, e.g. `vendor/bin/phpstan analyse` with a `phpstan.neon*` file | None |
| Read-only inspection | `php artisan about`, `php artisan route:list`, `php artisan list` | Boot the app. `migrate:status` connects to the configured database. |
| Preview a migration | `php artisan migrate --pretend` | Prints the SQL without running it |

## 4. Test isolation (SAF-09)

Before running tests, confirm all of the following from the files. If any is unclear, ask.

- **Which database:** the `<env>` values in `phpunit.xml` (or `phpunit.xml.dist`), and `.env.testing` if it exists. During tests, `.env.testing` is used instead of `.env`. The test database must be in-memory, a disposable file, or a dedicated test database, never a development, shared or production one.
- **Database traits:**
  - `RefreshDatabase` migrates the database if needed and wraps each test in a transaction.
  - `DatabaseMigrations` and `DatabaseTruncation` fully reset the database.
  - All three are destructive if the configured database isn't isolated.
- **Cached configuration:** if `bootstrap/cache/config.php` exists, tests may run against cached production-like config. The docs say to run `php artisan config:clear` before testing. Run it only after confirming that the command targets an authorized, isolated local environment. Otherwise ask. Mention it in the evidence.
- **External services:** check that tests fake external calls (`Http::fake()`, `Http::preventStrayRequests()`, and `Queue`/`Bus`/`Event`/`Notification` fakes) or that the test environment uses local drivers. If real services could be called, ask before running.
- **Parallel testing** (`--parallel`) creates and migrates its own test database per process.

## 5. HTTP layer: routing, controllers, validation, responses

- **Routes:** follow the existing route files, naming, prefixes, versioning and middleware groups. Use `route:list` to see what exists.
- **Route model binding:** for nested resources (for example `/users/{user}/posts/{post}`), use scoped bindings (`scopeBindings()`) or an explicit ownership check. Otherwise a child that belongs to another parent can be reached.
- **Validation:** follow the project's style, whether Form Requests or inline validation.
  - A Form Request's `authorize()` returning `false` produces a 403. Don't return `true` by default unless authorization is clearly enforced elsewhere.
  - Kit recommendation: persist only validated input (`validated()`, `safe()`), not the full request.
- **Responses:** keep the project's existing response format, whether API Resources, transformers, envelopes or error shapes. Changing a response shape changes a public interface (ENG-13).
- **Rate limiting:** apply it through the project's existing limiters and `throttle` middleware, if the project uses them.

## 6. Eloquent, migrations and data integrity

- **Mass assignment:** models are protected by default. Declare fillable or guarded attributes the way the project and its Laravel version do. Never disable the protection globally to make something work.
- **N+1 queries:** eager-load relations used in loops and resources. If the project enables `Model::preventLazyLoading(...)` outside production, keep it.
- **Model events:** Eloquent model events and observers **don't fire** for mass updates or deletes done through queries. Don't rely on them there.
- **Migrations:**
  - Add a new migration for each schema change.
  - Kit practice: don't edit a migration that has already run in a shared environment.
  - `migrate:fresh` drops all tables. `migrate:refresh`, `migrate:reset` and `db:wipe` also destroy data, so they need approval (SAF-05).
  - Running migrations in production needs `--force` and per-action authorization (SAF-06).
  - For large tables or data-changing migrations, note locking risks and the migration order in the delivery notes (VER-08).
- **Transactions:**
  - Wrap related writes in `DB::transaction(...)`. Use the `attempts` argument to retry on deadlocks.
  - Jobs, events, notifications and listeners triggered inside a transaction can run before the commit, or after a rollback. Use the project's approach: the queue's `after_commit` option, `afterCommit()`, `ShouldDispatchAfterCommit`, `ShouldQueueAfterCommit` or `ShouldHandleEventsAfterCommit`.
- **Integrity and concurrency:** keep the database constraints the project uses (foreign keys, unique indexes) alongside validation. For counters, balances and stock, use the project's locking or atomic-update approach. Don't rely on read-then-write in application code.

## 7. Authentication, authorization and security

- **Authentication:** identify the mechanism in use from `composer.json` and `config/auth.php`. Possibilities include session or starter kits based on Fortify, Sanctum API tokens, Passport, or something custom. Don't introduce another one (ENG-13).
- **Authorization:** Laravel provides gates and policies, and policies cover model-specific actions. Follow the project's approach (`can` middleware, `Gate::authorize`, policies, attributes), and enforce it on every endpoint that reads or changes protected data (SAF-12).
- **Configuration:** call `env()` only inside `config/` files. After `config:cache`, calls to `env()` for `.env` variables return `null`.
- **Production settings:** `APP_DEBUG` must be `false` in production. Changing `APP_KEY` logs out every session and affects encrypted data. Never run `key:generate` on an existing environment without approval.
- **CSRF:** the `web` middleware group includes CSRF protection. Excluding a route needs approval.
- **XSS:** Blade's `{{ }}` escapes output. `{!! !!}` doesn't; never use it with user-supplied data.
- **SQL injection:** raw expressions (`DB::raw`, `whereRaw`, `selectRaw`, unprepared statements) aren't protected. Use parameter bindings and never interpolate input.
- **Secrets:** never print or commit `.env` values. `.env.example` holds variable names only (SAF-01).

## 8. Composer and Artisan

- `composer install` installs from the lock file. `composer require`, `composer remove` and `composer update` change dependencies and need approval (SAF-05, SAF-11). Never run a broad `composer update` for a narrow task.
- Use `php artisan make:*` generators so new files match the framework's and the project's stubs.
- **Artisan commands that change state need approval and a confirmed target environment (SAF-09):** `migrate*`, `db:seed`, `db:wipe`, `key:generate`, `queue:clear`/`queue:flush`, cache and optimize commands on shared environments, and `tinker`, which runs arbitrary code against the configured database.

## 9. Checking real behavior (VER-07, VER-08)

- **APIs:** use HTTP feature tests (requests plus response assertions) with fakes for external services. Use manual requests against a local server when the test sheet needs them.
- **Configuration and schema changes (VER-08):**
  - The health route (`/up`) shows the app is running, not that it's ready to serve requests.
  - For the delivery notes, the developer may need to know: whether the change depends on configuration caching (`config:cache`, `optimize`), the order of migrations, and that queue workers keep running old code until they are restarted. The developer handles delivery (SAF-19).

## 10. Common pitfalls

- Using code from a different major version's docs.
- Calling `env()` outside config files, which breaks once config is cached.
- Running Pint without `--test`, which reformats files outside the task's scope.
- Running tests against a database that isn't isolated, which can destroy data.
- Running tests with stale cached configuration.
- N+1 queries from lazy loading inside resources and loops.
- Unguarded models combined with persisting the whole request.
- Jobs or events dispatched inside a transaction before it commits.
- Relying on model events for mass updates or deletes.
- Editing migrations that already ran, or running destructive migrate commands.
- Nested routes without scoped bindings or ownership checks.
- Unescaped Blade output or raw SQL built from input.
- Running `key:generate` on an existing environment.

## Sources

The official Laravel documentation (13.x), checked 2026-12-27:

- [releases](https://laravel.com/docs/releases), [configuration](https://laravel.com/php/docs/configuration), [deployment](https://laravel.com/php/docs/deployment)
- [testing](https://laravel.com/php/docs/testing), [database testing](https://laravel.com/php/docs/database-testing), [HTTP client](https://laravel.com/php/docs/http-client/full.md)
- [migrations](https://laravel.com/php/docs/migrations), [database](https://laravel.com/php/docs/database), [raw expressions](https://laravel.com/php/docs/queries/sections/4-raw-expressions.md)
- [queues](https://laravel.com/php/docs/queues/full.md), [events](https://laravel.com/php/docs/events)
- [Eloquent conventions](https://laravel.com/php/docs/eloquent/sections/3-eloquent-model-conventions.md), [mass assignment](https://laravel.com/php/docs/eloquent/sections/6-inserting-and-updating-models.md), [model events](https://laravel.com/php/docs/eloquent/sections/12-events.md), [relationships](https://laravel.com/php/docs/eloquent-relationships/full.md)
- [validation](https://laravel.com/php/docs/validation/full.md), [routing](https://laravel.com/php/docs/routing/full.md), [authorization](https://laravel.com/php/docs/authorization/full.md), [starter kits](https://laravel.com/php/docs/starter-kits)
- [CSRF](https://laravel.com/php/docs/csrf), [Blade](https://laravel.com/php/docs/blade/full.md), [encryption](https://laravel.com/php/docs/encryption), [Pint](https://laravel.com/php/docs/pint)

Statements marked "kit practice" or "kit recommendation" are this kit's guidance, not quotes from the Laravel documentation.

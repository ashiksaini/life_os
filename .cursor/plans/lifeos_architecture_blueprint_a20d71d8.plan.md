---
name: LifeOS Architecture Blueprint
overview: Architect a "Couple's Life Manager" Flutter app using Clean Architecture (layer-first) with best-in-class libraries, 5 Cursor agent rules (one per layer + master orchestrator), GrowthBook feature flags at the router level for every feature, and a granular 14-phase implementation plan with 70+ trackable micro-tasks.
todos:
  - id: P0-agents
    content: "Phase 0: Create 5 Cursor agent rules (.cursor/rules/) -- master orchestrator, core, domain, data, presentation"
    status: pending
  - id: P1-setup
    content: "Phase 1: Project Setup -- 3 .env files (dev/sit/prod), pubspec.yaml, analysis_options.yaml, .gitignore, Android flavors, iOS schemes, 3 main entry points, VS Code launch configs"
    status: pending
  - id: P2-core
    content: "Phase 2: Core Foundation -- Flavor enum, AppConfig, 3 Envied classes, Result type, failures, exceptions, logger, usecase base, network info, DI, router, auth guard, FeatureFlagService, FeatureFlagGuard, feature flag constants"
    status: pending
  - id: P3-drift
    content: "Phase 3: Drift Database -- todos, daily_logs, timer_logs, quotes tables, AppDatabase, run build_runner"
    status: pending
  - id: P4-theme
    content: "Phase 4: Theme Engine -- ThemeExtension, masculine/feminine presets, HydratedThemeCubit"
    status: pending
  - id: P5-bootstrap
    content: "Phase 5: Bootstrap -- bootstrap.dart(Flavor), main_dev.dart, main_sit.dart, main_prod.dart, home_page shell"
    status: pending
  - id: P6-supabase
    content: "Phase 6: Supabase Setup -- SQL schema, RLS policies, enable Realtime, pg_cron archival"
    status: pending
  - id: P7-auth
    content: "Phase 7: Auth Feature -- domain (entities, contract, usecases), data (model, datasource, repo impl), presentation (bloc, login page, register page)"
    status: pending
  - id: P8-sync
    content: "Phase 8: Sync Engine -- drift is_synced queries, Supabase batch upsert, Realtime inbound sync"
    status: pending
  - id: P9-todo
    content: "Phase 9: Todo Feature -- domain, data, presentation + wire FeatureFlagGuard('todo') on route"
    status: pending
  - id: P10-daily-log
    content: "Phase 10: Daily Log Feature -- domain, data, presentation + wire FeatureFlagGuard('daily_log') on route"
    status: pending
  - id: P11-timer
    content: "Phase 11: Timer Feature -- domain, data, presentation (HydratedBloc) + wire FeatureFlagGuard('timer') on route"
    status: pending
  - id: P12-quotes-notif
    content: "Phase 12: Quotes + Notifications -- quotes CRUD, notifications + wire FeatureFlagGuard('notifications') on route"
    status: pending
  - id: P13-archive
    content: "Phase 13: Archival System -- pg_cron, Edge Function, archive viewer + wire FeatureFlagGuard('archive') on route"
    status: pending
isProject: false
---

# LifeOS -- Couple's Life Manager Architecture Blueprint

---

## Part A: Agent System (5 Cursor Rules)

Five `.cursor/rules/*.mdc` files that give the AI layer-specific context and constraints. The **master orchestrator** always applies; the four layer agents activate only when editing files in their directory.

```mermaid
graph TB
  Master["Master Orchestrator Agent<br/>(alwaysApply: true)"]

  subgraph layerAgents ["Layer Agents (file-scoped)"]
    CoreAgent["Core Agent<br/>lib/core/**/*.dart"]
    DomainAgent["Domain Agent<br/>lib/domain/**/*.dart"]
    DataAgent["Data Agent<br/>lib/data/**/*.dart"]
    PresentationAgent["Presentation Agent<br/>lib/presentation/**/*.dart"]
  end

  Master --> CoreAgent
  Master --> DomainAgent
  Master --> DataAgent
  Master --> PresentationAgent
```



### A1. Master Orchestrator Agent

**File**: `.cursor/rules/master-orchestrator.mdc`
**Scope**: `alwaysApply: true`

```
Enforces:
- Dependency rule: Presentation -> Domain <- Data. Domain depends on NOTHING external.
- CROSS-FEATURE ISOLATION: Features within data/ and presentation/ are SILOS.
  data/todo/ CANNOT import from data/timer/. presentation/todo/ CANNOT import from
  presentation/timer/. Cross-feature communication is ONLY allowed through the domain
  layer (e.g., TimerBloc can inject GetTodos usecase from domain/todo/).
  Only lib/domain/{featureA}/ may import from lib/domain/{featureB}/.
- After creating/modifying any file with @freezed, @DriftDatabase, @DriftAccessor,
  @AutoRouterConfig, @InjectableInit, or @Envied, run:
  dart run build_runner build --delete-conflicting-outputs
- New features MUST be built in order: Domain first, then Data, then Presentation.
- No import of package:supabase_flutter or package:drift in lib/domain/
- No import of package:flutter/material.dart in lib/domain/ or lib/data/
- After each phase, run: dart analyze (zero warnings required)
- All entities use @freezed. All models use @freezed + @JsonSerializable.
- All blocs use sealed classes for events and states (single file per bloc).
- UseCase pattern: one class per use case, extends UseCase<T, Params>.
- FEATURE FLAGS: Every feature route MUST have a FeatureFlagGuard with the matching
  FeatureFlags constant. The HomePage must filter nav items by FeatureFlagService.isEnabled().
  No feature should be accessible if its flag is off in GrowthBook.
- FLAVORS: 3 entry points (main_dev.dart, main_sit.dart, main_prod.dart). Each calls
  bootstrap(Flavor.dev/sit/prod). Run with: flutter run --flavor dev -t lib/main_dev.dart
```

### A2. Core Layer Agent

**File**: `.cursor/rules/core-layer.mdc`
**Scope**: `globs: lib/core/**/*.dart`

```
Owns: DI, routing, theme, sync, notifications, env, logging, database tables, error types,
      feature flags.

Key rules:
- result/result.dart: sealed Result<T> with Success<T> and Failure<T>. No external packages.
- error/failures.dart: sealed AppFailure with CacheFailure, ServerFailure, NetworkFailure.
- usecases/usecase.dart: abstract UseCase<T, Params> + NoParams class.
- config/flavor.dart: enum Flavor { dev, sit, prod }.
- config/env_dev.dart: @Envied(path: '.env.dev', obfuscate: true).
- config/env_sit.dart: @Envied(path: '.env.sit', obfuscate: true).
- config/env_prod.dart: @Envied(path: '.env.prod', obfuscate: true).
- config/app_config.dart: Holds resolved config (supabaseUrl, supabaseAnonKey,
  growthbookClientKey, flavor). Set once in bootstrap() based on Flavor enum.
- logger/: Single Talker instance. Wire TalkerBlocObserver.
- database/tables/: Every drift Table MUST include: BoolColumn get isSynced.
- database/app_database.dart: @DriftDatabase(tables: [...], daos: [...]).
- theme/: LifeOsThemeExtension, AppThemes.masculine()/feminine(), HydratedCubit<String>.
- router/: @AutoRouterConfig + AuthGuard + FeatureFlagGuard extends AutoRouteGuard.
- sync/: Query DAOs for isSynced==false, batch upsert to Supabase, mark synced.
- di/: @InjectableInit. Register AppDatabase, DAOs, datasources, repos, usecases, blocs.
- feature_flags/feature_flag_service.dart: Wraps GrowthBook SDK. init() on bootstrap.
  isEnabled(String key) -> bool. Caches flags locally.
- feature_flags/feature_flags.dart: Abstract class with static const String for every feature key.
- router/feature_flag_guard.dart: AutoRouteGuard that checks FeatureFlagService.isEnabled(key).
  Redirects to HomeRoute if flag is off.
```

### A3. Domain Layer Agent

**File**: `.cursor/rules/domain-layer.mdc`
**Scope**: `globs: lib/domain/**/*.dart`

```
ZERO external package imports allowed.
Only: dart:core, dart:async, lib/core/result/, lib/core/usecases/, lib/core/error/failures.dart.

CROSS-FEATURE COMMUNICATION HUB: Domain is the ONLY layer where features may import
from each other. domain/timer/usecases/ CAN import domain/todo/repositories/ to
access todo data. This is how cross-feature flows are wired cleanly.

- Entities: @freezed. No JSON. No toJson/fromJson. Pure domain concept.
- Repository contracts: Abstract classes. Methods return Future<Result<T>> or Stream<List<T>>.
- UseCases: One class per use case. Extends UseCase<ReturnType, ParamsType>.
  Single call() method. Params is a simple Dart class or NoParams.
  A usecase MAY depend on repository contracts from OTHER features (cross-feature).
- Naming: lib/domain/{feature}/entities/{name}.dart
         lib/domain/{feature}/repositories/{name}_repository.dart
         lib/domain/{feature}/usecases/{verb}_{noun}.dart
```

### A4. Data Layer Agent

**File**: `.cursor/rules/data-layer.mdc`
**Scope**: `globs: lib/data/**/*.dart`

```
Depends on domain (implements contracts). Never imports presentation.
CROSS-FEATURE ISOLATION: data/{featureA}/ CANNOT import from data/{featureB}/.
If a repository impl needs data from another feature, inject the OTHER feature's
domain repository contract (abstract class), never the concrete DAO or datasource.

- Models: @freezed + @JsonSerializable. @JsonKey(name: 'snake_case') for Supabase columns.
  Must have toEntity() method and static fromEntity() factory.
- DAOs (local datasource): @DriftAccessor(tables: [TableName]).
  Provide: watch*() streams, getUnsynced(), upsert(), markSynced(), delete().
- Remote datasources: Depend on SupabaseClient. Handle PostgrestException -> ServerException.
- Repository impls: Constructor(DAO, RemoteDS, NetworkInfo). Implement domain contract.
  Read from DAO streams. Write to DAO with isSynced:false. Catch exceptions -> Failure.
- Naming: lib/data/{feature}/models/{name}_model.dart
         lib/data/{feature}/datasources/{name}_dao.dart
         lib/data/{feature}/datasources/{name}_remote_datasource.dart
         lib/data/{feature}/repositories/{name}_repository_impl.dart
```

### A5. Presentation Layer Agent

**File**: `.cursor/rules/presentation-layer.mdc`
**Scope**: `globs: lib/presentation/**/*.dart`

```
Depends on domain only (via blocs injecting usecases). Never imports data layer.
CROSS-FEATURE ISOLATION: presentation/{featureA}/ CANNOT import from
presentation/{featureB}/. If a bloc needs data from another feature, inject the
OTHER feature's usecase from domain/ -- never another bloc or widget.
Exception: presentation/shared/widgets/ can be imported by any feature.

- Blocs: Events + States as sealed classes in SINGLE file. Dart 3 switch in handlers.
  Inject usecases via constructor (not repositories).
- HydratedBloc: For state surviving app kills (TimerBloc). Implement fromJson/toJson.
- Pages: @RoutePage() for auto_route. BlocProvider at page level.
  Access theme via Theme.of(context).extension<LifeOsThemeExtension>()!.
- Widgets: Stateless. Accept data via constructor. Emit via context.read<Bloc>().add(Event).
- No Supabase or drift imports.
- HomePage: Filter visible nav items by FeatureFlagService.isEnabled() so only flagged-on
  features appear in the bottom nav / dashboard grid.
```

---

## Part B: Granular Task Breakdown (14 Phases, 65 Tasks)

Each task is atomic. Listed with: task number, description, owning agent, and file deliverable.

---

### Phase 0: Agent Rules (5 tasks)

- **0.1** Create master orchestrator rule -> `.cursor/rules/master-orchestrator.mdc`
- **0.2** Create core layer rule -> `.cursor/rules/core-layer.mdc`
- **0.3** Create domain layer rule -> `.cursor/rules/domain-layer.mdc`
- **0.4** Create data layer rule -> `.cursor/rules/data-layer.mdc`
- **0.5** Create presentation layer rule -> `.cursor/rules/presentation-layer.mdc`

---

### Phase 1: Project Setup (9 tasks)

- **1.1** Create `.env.dev`, `.env.sit`, `.env.prod` with `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GROWTHBOOK_CLIENT_KEY` placeholders + add `.env.`* to `.gitignore`
- **1.2** Rewrite `[pubspec.yaml](pubspec.yaml)` with all dependencies (see Part D for full list)
- **1.3** Replace `[analysis_options.yaml](analysis_options.yaml)` with `very_good_analysis` + custom overrides
- **1.4** Configure Android flavors in `android/app/build.gradle` (dev, sit, prod with distinct applicationIdSuffix and resValue app_name)
- **1.5** Configure iOS schemes/configurations in Xcode (Dev, Sit, Prod) with distinct bundle ID suffixes
- **1.6** Create `lib/main_dev.dart` -> calls `bootstrap(Flavor.dev)`
- **1.7** Create `lib/main_sit.dart` -> calls `bootstrap(Flavor.sit)`
- **1.8** Create `lib/main_prod.dart` -> calls `bootstrap(Flavor.prod)`
- **1.9** Create `.vscode/launch.json` with 3 launch configs (Dev, SIT, Prod) + run `flutter pub get`

---

### Phase 2: Core Foundation (17 tasks)

**Flavor config (4 tasks):**

- **2.1** [Core] Create `Flavor` enum (dev, sit, prod) -> `lib/core/config/flavor.dart`
- **2.2** [Core] Create `EnvDev` with `@Envied(path: '.env.dev', obfuscate: true)` -> `lib/core/config/env_dev.dart`
- **2.3** [Core] Create `EnvSit` with `@Envied(path: '.env.sit', obfuscate: true)` -> `lib/core/config/env_sit.dart`
- **2.4** [Core] Create `EnvProd` with `@Envied(path: '.env.prod', obfuscate: true)` -> `lib/core/config/env_prod.dart`
- **2.5** [Core] Create `AppConfig` class (supabaseUrl, supabaseAnonKey, growthbookClientKey, flavor) + `resolveConfig(Flavor)` factory -> `lib/core/config/app_config.dart`

**Error handling and base classes (4 tasks):**

- **2.6** [Core] Create `sealed Result<T>` + `Success` + `Failure` -> `lib/core/result/result.dart`
- **2.7** [Core] Create `sealed AppFailure` (Cache, Server, Network subtypes) -> `lib/core/error/failures.dart`
- **2.8** [Core] Create exception classes (CacheException, ServerException) -> `lib/core/error/exceptions.dart`
- **2.9** [Core] Create `UseCase<T, Params>` base + `NoParams` -> `lib/core/usecases/usecase.dart`

**Infrastructure (5 tasks):**

- **2.10** [Core] Create `NetworkInfo` abstraction (connectivity_plus) -> `lib/core/network/network_info.dart`
- **2.11** [Core] Create talker logger + `TalkerBlocObserver` setup -> `lib/core/logger/app_logger.dart`
- **2.12** [Core] Create DI container skeleton with `@InjectableInit` -> `lib/core/di/injection_container.dart`
- **2.13** [Core] Create `@AutoRouterConfig` skeleton with initial route list -> `lib/core/router/app_router.dart`
- **2.14** [Core] Create `AuthGuard extends AutoRouteGuard` -> `lib/core/router/auth_guard.dart`

**Feature flags (3 tasks):**

- **2.15** [Core] Create `FeatureFlags` constants class (all feature key strings) -> `lib/core/feature_flags/feature_flags.dart`
- **2.16** [Core] Create `FeatureFlagService` (wraps GrowthBook SDK, init/isEnabled/dispose) -> `lib/core/feature_flags/feature_flag_service.dart`
- **2.17** [Core] Create `FeatureFlagGuard extends AutoRouteGuard` (checks flag, redirects if off) -> `lib/core/router/feature_flag_guard.dart`

---

### Phase 3: Drift Database (6 tasks)

- **3.1** [Core] Create `Todos` drift table (mirrors Supabase + `isSynced`) -> `lib/core/database/tables/todos_table.dart`
- **3.2** [Core] Create `DailyLogs` drift table -> `lib/core/database/tables/daily_logs_table.dart`
- **3.3** [Core] Create `TimerLogs` drift table -> `lib/core/database/tables/timer_logs_table.dart`
- **3.4** [Core] Create `Quotes` drift table -> `lib/core/database/tables/quotes_table.dart`
- **3.5** [Core] Create `AppDatabase` tying all tables together -> `lib/core/database/app_database.dart`
- **3.6** [Master] Run `dart run build_runner build --delete-conflicting-outputs` -> `*.g.dart` files generated

---

### Phase 4: Theme Engine (3 tasks)

- **4.1** [Core] Create `LifeOsThemeExtension` with gender-specific properties -> `lib/core/theme/theme_extensions.dart`
- **4.2** [Core] Create `AppThemes.masculine()` + `AppThemes.feminine()` -> `lib/core/theme/app_theme.dart`
- **4.3** [Core] Create `ThemeCubit extends HydratedCubit<String>` -> `lib/core/theme/theme_cubit.dart`

---

### Phase 5: Bootstrap and Main (4 tasks)

- **5.1** [Core] Create `bootstrap(Flavor)` -- resolves `AppConfig`, inits Supabase/Drift/GrowthBook/notifications/sync with flavor-specific config -> `lib/bootstrap.dart`
- **5.2** [Core] Wire `main_dev.dart`, `main_sit.dart`, `main_prod.dart` to each call `bootstrap(Flavor.dev/sit/prod)` (created in Phase 1, now wired to bootstrap)
- **5.3** [Presentation] Create `HomePage` shell with bottom nav (filters nav items by `FeatureFlagService.isEnabled()`) -> `lib/presentation/home/pages/home_page.dart`
- **5.4** [Core] Add flavor banner in debug/SIT builds (e.g., `Banner` widget showing "DEV"/"SIT" overlay) -> integrated in `LifeOsApp` widget

---

### Phase 6: Supabase Setup (4 tasks -- manual/SQL, outside Flutter)

- **6.1** Create Supabase project + run core SQL (households, users, device_tokens)
- **6.2** Run feature SQL (daily_logs, todos, timer_logs, quotes, custom_notifications)
- **6.3** Run archive SQL + pg_cron schedule + RLS policies
- **6.4** Enable Realtime on daily_logs, todos, timer_logs tables

---

### Phase 7: Auth Feature (11 tasks)

**Domain layer (4 tasks):**

- **7.1** [Domain] Create `User` entity (@freezed) -> `lib/domain/auth/entities/user.dart`
- **7.2** [Domain] Create `Household` entity (@freezed) -> `lib/domain/auth/entities/household.dart`
- **7.3** [Domain] Create `AuthRepository` abstract contract -> `lib/domain/auth/repositories/auth_repository.dart`
- **7.4** [Domain] Create `SignIn`, `SignUp`, `SignOut`, `GetCurrentUser` usecases -> `lib/domain/auth/usecases/` (4 files)

**Data layer (3 tasks):**

- **7.5** [Data] Create `UserModel` (@freezed + JSON, toEntity/fromEntity) -> `lib/data/auth/models/user_model.dart`
- **7.6** [Data] Create `AuthRemoteDataSource` (Supabase Auth + user/household inserts) -> `lib/data/auth/datasources/auth_remote_datasource.dart`
- **7.7** [Data] Create `AuthRepositoryImpl` -> `lib/data/auth/repositories/auth_repository_impl.dart`

**Presentation layer (4 tasks):**

- **7.8** [Presentation] Create `AuthBloc` (sealed events/states) -> `lib/presentation/auth/bloc/auth_bloc.dart`
- **7.9** [Presentation] Create `LoginPage` with `@RoutePage()` -> `lib/presentation/auth/pages/login_page.dart`
- **7.10** [Presentation] Create `RegisterPage` with `@RoutePage()` -> `lib/presentation/auth/pages/register_page.dart`
- **7.11** [Master] Register auth DI bindings + add routes + run `build_runner`

---

### Phase 8: Sync Engine (2 tasks)

- **8.1** [Core] Create `SyncEngine` (queries all DAOs `isSynced=false`, batch upserts, marks synced) -> `lib/core/sync/sync_engine.dart`
- **8.2** [Core] Add Supabase Realtime subscriptions for inbound sync (household-filtered)

---

### Phase 9: Todo Feature (13 tasks)

**Domain layer (6 tasks):**

- **9.1** [Domain] Create `TodoItem` entity (@freezed) -> `lib/domain/todo/entities/todo_item.dart`
- **9.2** [Domain] Create `TodoRepository` abstract contract -> `lib/domain/todo/repositories/todo_repository.dart`
- **9.3** [Domain] Create `AddTodo` usecase -> `lib/domain/todo/usecases/add_todo.dart`
- **9.4** [Domain] Create `GetTodos` usecase (returns stream) -> `lib/domain/todo/usecases/get_todos.dart`
- **9.5** [Domain] Create `ToggleTodo` usecase -> `lib/domain/todo/usecases/toggle_todo.dart`
- **9.6** [Domain] Create `DeleteTodo` usecase -> `lib/domain/todo/usecases/delete_todo.dart`

**Data layer (4 tasks):**

- **9.7** [Data] Create `TodoModel` (@freezed + JSON + toEntity/fromEntity) -> `lib/data/todo/models/todo_model.dart`
- **9.8** [Data] Create `TodoDao` (@DriftAccessor, watch/upsert/getUnsynced/markSynced) -> `lib/data/todo/datasources/todo_dao.dart`
- **9.9** [Data] Create `TodoRemoteDataSource` (Supabase CRUD) -> `lib/data/todo/datasources/todo_remote_datasource.dart`
- **9.10** [Data] Create `TodoRepositoryImpl` (offline-first pattern) -> `lib/data/todo/repositories/todo_repository_impl.dart`

**Presentation layer (3 tasks):**

- **9.11** [Presentation] Create `TodoBloc` (sealed events/states, pattern matching) -> `lib/presentation/todo/bloc/todo_bloc.dart`
- **9.12** [Presentation] Create `TodoPage` with `@RoutePage()` -> `lib/presentation/todo/pages/todo_page.dart`
- **9.13** [Presentation] Create `TodoTile` widget + register DI + add route with `FeatureFlagGuard(FeatureFlags.todo)` + run `build_runner`

---

### Phase 10: Daily Log Feature (10 tasks)

**Domain layer (4 tasks):**

- **10.1** [Domain] Create `DailyLog` entity (@freezed) -> `lib/domain/daily_log/entities/daily_log.dart`
- **10.2** [Domain] Create `DailyLogRepository` abstract contract -> `lib/domain/daily_log/repositories/daily_log_repository.dart`
- **10.3** [Domain] Create `CreateDailyLog` usecase -> `lib/domain/daily_log/usecases/create_daily_log.dart`
- **10.4** [Domain] Create `GetDailyLogs` + `DeleteDailyLog` usecases -> `lib/domain/daily_log/usecases/` (2 files)

**Data layer (4 tasks):**

- **10.5** [Data] Create `DailyLogModel` (@freezed + JSON) -> `lib/data/daily_log/models/daily_log_model.dart`
- **10.6** [Data] Create `DailyLogDao` (drift, date-based queries) -> `lib/data/daily_log/datasources/daily_log_dao.dart`
- **10.7** [Data] Create `DailyLogRemoteDataSource` (Supabase) -> `lib/data/daily_log/datasources/daily_log_remote_datasource.dart`
- **10.8** [Data] Create `DailyLogRepositoryImpl` -> `lib/data/daily_log/repositories/daily_log_repository_impl.dart`

**Presentation layer (2 tasks):**

- **10.9** [Presentation] Create `DailyLogBloc` + `DailyLogPage` + `LogEntryCard` -> bloc + page + widget
- **10.10** [Master] Register DI + add route with `FeatureFlagGuard(FeatureFlags.dailyLog)` + run `build_runner`

---

### Phase 11: Timer Feature (10 tasks)

**Domain layer (4 tasks):**

- **11.1** [Domain] Create `TimerEntry` entity (@freezed) -> `lib/domain/timer/entities/timer_entry.dart`
- **11.2** [Domain] Create `TimerRepository` abstract contract -> `lib/domain/timer/repositories/timer_repository.dart`
- **11.3** [Domain] Create `StartTimer` usecase -> `lib/domain/timer/usecases/start_timer.dart`
- **11.4** [Domain] Create `StopTimer` + `GetTimerLogs` usecases -> `lib/domain/timer/usecases/` (2 files)

**Data layer (4 tasks):**

- **11.5** [Data] Create `TimerEntryModel` (@freezed + JSON) -> `lib/data/timer/models/timer_entry_model.dart`
- **11.6** [Data] Create `TimerLogDao` (drift) -> `lib/data/timer/datasources/timer_log_dao.dart`
- **11.7** [Data] Create `TimerRemoteDataSource` (Supabase) -> `lib/data/timer/datasources/timer_remote_datasource.dart`
- **11.8** [Data] Create `TimerRepositoryImpl` -> `lib/data/timer/repositories/timer_repository_impl.dart`

**Presentation layer (2 tasks):**

- **11.9** [Presentation] Create `TimerBloc extends HydratedBloc` + `TimerPage` + `TimerDisplay` -> persisted bloc + page + widget
- **11.10** [Master] Register DI + add route with `FeatureFlagGuard(FeatureFlags.timer)` + run `build_runner`

---

### Phase 12: Quotes + Notifications (8 tasks)

**Quotes (4 tasks):**

- **12.1** [Domain] Create `Quote` entity + `QuotesRepository` contract + `GetRandomQuote`/`SyncQuotes` usecases -> `lib/domain/quotes/`
- **12.2** [Data] Create `QuoteModel` + `QuotesDao` + `QuotesRemoteDataSource` + `QuotesRepositoryImpl` -> `lib/data/quotes/`
- **12.3** Seed Supabase `quotes` table with 100+ curated quotes (SQL insert or CSV import)
- **12.4** [Master] Register quotes DI bindings

**Notifications (4 tasks):**

- **12.5** [Core] Implement `LocalNotificationService` (schedule daily Good Morning + quote) -> `lib/core/notifications/local_notification_service.dart`
- **12.6** [Core] Implement `PushNotificationService` (FCM token registration + receive handler) -> `lib/core/notifications/push_notification_service.dart`
- **12.7** Create + deploy Supabase Edge Function `send-push` (Deno, FCM HTTP v1) -> `supabase/functions/send-push/index.ts`
- **12.8** [Data + Presentation] Create `NotificationBloc` + `SendNotificationPage` + `NotificationRemoteDataSource` + DI wiring + `FeatureFlagGuard(FeatureFlags.notifications)` on route

---

### Phase 13: Archival System (4 tasks)

- **13.1** Verify archive SQL tables + pg_cron schedule are active from Phase 6
- **13.2** Create + deploy Supabase Edge Function `export-archive` (JSON to Storage) -> `supabase/functions/export-archive/index.ts`
- **13.3** [Domain] Create `ArchiveSummary` entity + `ArchiveRepository` contract + `GetArchivedData`/`ExportArchive` usecases -> `lib/domain/archive/`
- **13.4** [Data + Presentation] Create `ArchiveRemoteDataSource` + `ArchiveRepositoryImpl` + `ArchiveBloc` + `ArchivePage` (date range picker) + DI wiring + `FeatureFlagGuard(FeatureFlags.archive)` on route

---

## Part C: Architecture Reference

### C1. High-Level Architecture

```mermaid
graph TB
  subgraph presentation ["Presentation Layer"]
    Blocs["Blocs / HydratedBlocs"]
    Pages["Pages / Widgets"]
  end
  subgraph domain ["Domain Layer"]
    UseCases["UseCases"]
    Entities["Entities (freezed)"]
    RepoContracts["Repository Interfaces"]
    ResultType["sealed Result type"]
  end
  subgraph data ["Data Layer"]
    RepoImpl["Repository Implementations"]
    DriftDAOs["Local: Drift DAOs (SQLite)"]
    SupabaseDS["Remote: Supabase DataSources"]
    Models["Models (freezed + JsonSerializable)"]
  end
  subgraph coreLayer ["Core"]
    DI["DI (get_it + injectable)"]
    Theme["Theme Engine (HydratedCubit)"]
    SyncEngine["Sync Engine (drift is_synced)"]
    Router["Router (auto_route)"]
    FeatureFlags["Feature Flags (GrowthBook)"]
    Notifications["Notification Service"]
    Logger["Observability (talker)"]
    Env["Env Config (envied)"]
  end

  Pages --> Blocs
  Blocs --> UseCases
  UseCases --> RepoContracts
  UseCases --> ResultType
  RepoImpl -.->|implements| RepoContracts
  RepoImpl --> DriftDAOs
  RepoImpl --> SupabaseDS
  DriftDAOs --> Models
  SupabaseDS --> Models
  DI --> RepoImpl
  DI --> Blocs
  SyncEngine --> DriftDAOs
  SyncEngine --> SupabaseDS
  Logger --> Blocs
  Logger --> SyncEngine
  FeatureFlags --> Router
  FeatureFlags --> Pages
```



### C2. Feature Flag Gating Flow

```mermaid
graph LR
  subgraph growthbook ["GrowthBook Cloud"]
    Dashboard["Feature Dashboard"]
  end
  subgraph app ["Flutter App"]
    Bootstrap["bootstrap() init"]
    FFS["FeatureFlagService"]
    FFGuard["FeatureFlagGuard"]
    HomeNav["HomePage nav items"]
    Router["auto_route"]
  end

  Dashboard -->|"fetch flags on init"| Bootstrap
  Bootstrap --> FFS
  FFS --> FFGuard
  FFS --> HomeNav
  FFGuard -->|"flag on"| Router
  FFGuard -->|"flag off"| HomeNav
```



Each feature is gated at two points:

- **Navigation**: `HomePage` only renders nav items for features where `isEnabled()` returns true
- **Route**: `FeatureFlagGuard` on every feature route prevents direct URL/deep-link access if flag is off

GrowthBook targeting rules enable per-user visibility (e.g., `cycle_tracking` only when `gender == "female"`). Flags are fetched once on app launch and cached by the SDK.

### C3. Offline-First Sync Flow

```mermaid
sequenceDiagram
  participant UI as Bloc
  participant Repo as Repository Impl
  participant Drift as Drift SQLite
  participant Engine as Sync Engine
  participant SB as Supabase

  UI->>Repo: addTodo(item)
  Repo->>Drift: upsert(item, isSynced=false)
  Drift-->>UI: stream emits updated list

  Note over Engine: On connectivity restored
  Engine->>Drift: SELECT WHERE is_synced=false
  Engine->>SB: batch upsert
  SB-->>Engine: ack
  Engine->>Drift: UPDATE SET is_synced=true

  Note over Engine: Supabase Realtime subscription
  SB-->>Engine: INSERT/UPDATE/DELETE event
  Engine->>Drift: upsert(record, isSynced=true)
  Drift-->>UI: stream emits updated list
```



### C4. Notification System Flow

```mermaid
graph LR
  subgraph herPhone ["Her Phone"]
    LocalNotif["Local Notification Service"]
    FCMReceiver["FCM Receiver"]
    DriftQuotes["Drift Quotes Cache"]
  end
  subgraph hisPhone ["His Phone"]
    ComposeUI["Compose Message UI"]
  end
  subgraph cloud ["Cloud"]
    EdgeFn["Supabase Edge Function"]
    FCM["Firebase Cloud Messaging"]
    QuotesTable["Supabase quotes table"]
  end

  LocalNotif -->|"daily 7AM"| DriftQuotes
  ComposeUI -->|"send custom msg"| EdgeFn
  EdgeFn --> FCM
  FCM --> FCMReceiver
  QuotesTable -->|"sync"| DriftQuotes
```



### C5. Monthly Archival Flow

```mermaid
sequenceDiagram
  participant Cron as pg_cron (1st of month)
  participant Active as Active Tables
  participant Archive as Archive Tables
  participant EdgeFn as Edge Function
  participant Storage as Supabase Storage
  participant App as Flutter App

  Cron->>Active: SELECT old records
  Cron->>Archive: INSERT into archive tables
  Cron->>Active: DELETE archived records
  Cron->>EdgeFn: trigger via pg_net
  EdgeFn->>Archive: query new archives
  EdgeFn->>Storage: upload JSON

  App->>Archive: query by date range
  App->>Storage: download JSON backup
```



### C6. Key Code Patterns

**sealed Result**** (**`[lib/core/result/result.dart](lib/core/result/result.dart)`):

```dart
sealed class Result<T> {
  const Result();
}
final class Success<T> extends Result<T> {
  const Success(this.data);
  final T data;
}
final class Failure<T> extends Result<T> {
  const Failure(this.failure);
  final AppFailure failure;
}
```

**Freezed domain entity** (no serialization):

```dart
@freezed
class TodoItem with _$TodoItem {
  const factory TodoItem({
    required String id,
    required String title,
    String? description,
    required bool isCompleted,
    required bool isShared,
    String? assignedTo,
    required String createdBy,
    DateTime? dueDate,
    required DateTime createdAt,
    required DateTime updatedAt,
  }) = _TodoItem;
}
```

**Freezed data model** (with Supabase snake_case mapping):

```dart
@freezed
class TodoModel with _$TodoModel {
  const factory TodoModel({
    required String id,
    required String title,
    String? description,
    @JsonKey(name: 'is_completed') required bool isCompleted,
    @JsonKey(name: 'is_shared') required bool isShared,
    @JsonKey(name: 'assigned_to') String? assignedTo,
    @JsonKey(name: 'created_by') required String createdBy,
    @JsonKey(name: 'due_date') DateTime? dueDate,
    @JsonKey(name: 'created_at') required DateTime createdAt,
    @JsonKey(name: 'updated_at') required DateTime updatedAt,
  }) = _TodoModel;

  const TodoModel._();
  factory TodoModel.fromJson(Map<String, dynamic> json) => _$TodoModelFromJson(json);

  TodoItem toEntity() => TodoItem(
    id: id, title: title, description: description,
    isCompleted: isCompleted, isShared: isShared,
    assignedTo: assignedTo, createdBy: createdBy,
    dueDate: dueDate, createdAt: createdAt, updatedAt: updatedAt,
  );
}
```

**Drift table** (with sync tracking):

```dart
class Todos extends Table {
  TextColumn get id => text()();
  TextColumn get householdId => text().named('household_id')();
  TextColumn get title => text()();
  TextColumn get description => text().nullable()();
  BoolColumn get isCompleted => boolean().withDefault(const Constant(false)).named('is_completed')();
  BoolColumn get isShared => boolean().withDefault(const Constant(true)).named('is_shared')();
  TextColumn get assignedTo => text().nullable().named('assigned_to')();
  TextColumn get createdBy => text().named('created_by')();
  DateTimeColumn get dueDate => dateTime().nullable().named('due_date')();
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime).named('created_at')();
  DateTimeColumn get updatedAt => dateTime().withDefault(currentDateAndTime).named('updated_at')();
  BoolColumn get isSynced => boolean().withDefault(const Constant(false)).named('is_synced')();

  @override
  Set<Column> get primaryKey => {id};
}
```

**Drift DAO** (reactive streams, sync helpers):

```dart
@DriftAccessor(tables: [Todos])
class TodoDao extends DatabaseAccessor<AppDatabase> with _$TodoDaoMixin {
  TodoDao(super.db);

  Stream<List<Todo>> watchByHousehold(String householdId) =>
      (select(todos)..where((t) => t.householdId.equals(householdId))).watch();

  Future<List<Todo>> getUnsynced() =>
      (select(todos)..where((t) => t.isSynced.equals(false))).get();

  Future<void> upsert(TodosCompanion entry) =>
      into(todos).insertOnConflictUpdate(entry);

  Future<void> markSynced(String id) =>
      (update(todos)..where((t) => t.id.equals(id)))
          .write(const TodosCompanion(isSynced: Value(true)));
}
```

**Bloc with sealed events/states** (single file, Dart 3):

```dart
sealed class TodoEvent { const TodoEvent(); }
final class TodoLoadRequested extends TodoEvent { const TodoLoadRequested(); }
final class TodoToggled extends TodoEvent {
  const TodoToggled(this.id);
  final String id;
}

sealed class TodoState { const TodoState(); }
final class TodoInitial extends TodoState { const TodoInitial(); }
final class TodoLoaded extends TodoState {
  const TodoLoaded(this.items);
  final List<TodoItem> items;
}
final class TodoError extends TodoState {
  const TodoError(this.message);
  final String message;
}
```

**HydratedCubit for theme persistence**:

```dart
class ThemeCubit extends HydratedCubit<String> {
  ThemeCubit() : super('masculine');
  void setMasculine() => emit('masculine');
  void setFeminine() => emit('feminine');
  ThemeData get themeData => switch (state) {
    'feminine' => AppThemes.feminine(),
    _ => AppThemes.masculine(),
  };
  @override
  String? fromJson(Map<String, dynamic> json) => json['theme'] as String?;
  @override
  Map<String, dynamic>? toJson(String state) => {'theme': state};
}
```

**GrowthBook Feature Flags** -- three files in `lib/core/feature_flags/` and `lib/core/router/`:

```dart
// lib/core/feature_flags/feature_flags.dart
abstract class FeatureFlags {
  static const todo = 'todo';
  static const dailyLog = 'daily_log';
  static const timer = 'timer';
  static const investments = 'investments';
  static const reading = 'reading';
  static const quotes = 'quotes';
  static const cycleTracking = 'cycle_tracking';
  static const notifications = 'notifications';
  static const archive = 'archive';
}
```

```dart
// lib/core/feature_flags/feature_flag_service.dart
class FeatureFlagService {
  late final GrowthBookSDK _gb;

  Future<void> init() async {
    _gb = await GBSDKBuilderApp(
      apiKey: Env.growthbookClientKey,
      hostURL: 'https://cdn.growthbook.io',
      growthBookTrackingCallBack: (e) {},
    ).initialize();
  }

  bool isEnabled(String featureKey) => _gb.feature(featureKey).on ?? false;
}
```

```dart
// lib/core/router/feature_flag_guard.dart
class FeatureFlagGuard extends AutoRouteGuard {
  final FeatureFlagService _featureFlagService;
  final String featureKey;

  FeatureFlagGuard({
    required FeatureFlagService featureFlagService,
    required this.featureKey,
  }) : _featureFlagService = featureFlagService;

  @override
  void onNavigation(NavigationResolver resolver, StackRouter router) {
    if (_featureFlagService.isEnabled(featureKey)) {
      resolver.next();
    } else {
      resolver.redirect(const HomeRoute());
    }
  }
}
```

```dart
// In app_router.dart -- each feature route gets its guard
AutoRoute(
  page: TodoRoute.page,
  guards: [FeatureFlagGuard(featureFlagService: getIt(), featureKey: FeatureFlags.todo)],
),
AutoRoute(
  page: DailyLogRoute.page,
  guards: [FeatureFlagGuard(featureFlagService: getIt(), featureKey: FeatureFlags.dailyLog)],
),
```

```dart
// In home_page.dart -- only show nav items for enabled features
final navItems = [
  if (featureFlagService.isEnabled(FeatureFlags.todo)) ...[TodoNavItem()],
  if (featureFlagService.isEnabled(FeatureFlags.dailyLog)) ...[DailyLogNavItem()],
  if (featureFlagService.isEnabled(FeatureFlags.timer)) ...[TimerNavItem()],
];
```

**GrowthBook Cloud setup** (free tier, <1000 MAU):

- Create account at app.growthbook.io
- Create features: `todo`, `daily_log`, `timer`, `investments`, `reading`, `quotes`, `cycle_tracking`, `notifications`, `archive`
- Set all to `on` by default, toggle `off` to hide during development
- Use targeting rules to show `cycle_tracking` only when `gender == "female"`
- Client key goes in `.env.dev`, `.env.sit`, `.env.prod` as `GROWTHBOOK_CLIENT_KEY` (each flavor gets its own GrowthBook environment)

**Flavor Config** (`lib/core/config/`):

```dart
// lib/core/config/flavor.dart
enum Flavor { dev, sit, prod }
```

```dart
// lib/core/config/app_config.dart
class AppConfig {
  final String supabaseUrl;
  final String supabaseAnonKey;
  final String growthbookClientKey;
  final Flavor flavor;

  const AppConfig({
    required this.supabaseUrl,
    required this.supabaseAnonKey,
    required this.growthbookClientKey,
    required this.flavor,
  });

  bool get isDev => flavor == Flavor.dev;
  bool get isSit => flavor == Flavor.sit;
  bool get isProd => flavor == Flavor.prod;

  static AppConfig resolve(Flavor flavor) => switch (flavor) {
    Flavor.dev => AppConfig(
      supabaseUrl: EnvDev.supabaseUrl,
      supabaseAnonKey: EnvDev.supabaseAnonKey,
      growthbookClientKey: EnvDev.growthbookClientKey,
      flavor: Flavor.dev,
    ),
    Flavor.sit => AppConfig(
      supabaseUrl: EnvSit.supabaseUrl,
      supabaseAnonKey: EnvSit.supabaseAnonKey,
      growthbookClientKey: EnvSit.growthbookClientKey,
      flavor: Flavor.sit,
    ),
    Flavor.prod => AppConfig(
      supabaseUrl: EnvProd.supabaseUrl,
      supabaseAnonKey: EnvProd.supabaseAnonKey,
      growthbookClientKey: EnvProd.growthbookClientKey,
      flavor: Flavor.prod,
    ),
  };
}
```

```dart
// lib/main_dev.dart
void main() => bootstrap(Flavor.dev);

// lib/main_sit.dart
void main() => bootstrap(Flavor.sit);

// lib/main_prod.dart
void main() => bootstrap(Flavor.prod);
```

**Bootstrap sequence** (`[lib/bootstrap.dart](lib/bootstrap.dart)`):

```dart
Future<void> bootstrap(Flavor flavor) async {
  WidgetsFlutterBinding.ensureInitialized();
  final config = AppConfig.resolve(flavor);
  initLogger(enableConsoleLogs: !config.isProd);
  HydratedBloc.storage = await HydratedStorage.build(
    storageDirectory: await getApplicationDocumentsDirectory(),
  );
  await Supabase.initialize(url: config.supabaseUrl, anonKey: config.supabaseAnonKey);
  final database = AppDatabase();
  await configureDependencies(database, config);
  await getIt<FeatureFlagService>().init(); // GrowthBook (uses config.growthbookClientKey)
  await getIt<LocalNotificationService>().init();
  await getIt<PushNotificationService>().init();
  getIt<SyncEngine>().start();
  runApp(LifeOsApp(showFlavorBanner: !config.isProd));
}
```

**Launch commands**:

```bash
# Dev
flutter run --flavor dev -t lib/main_dev.dart

# SIT
flutter run --flavor sit -t lib/main_sit.dart

# Prod
flutter run --flavor prod -t lib/main_prod.dart
```

**Cross-Feature Isolation rule** -- visualized:

```mermaid
graph TB
  subgraph domainLayer ["Domain Layer (cross-feature OK)"]
    TodoDomain["domain/todo/"]
    TimerDomain["domain/timer/"]
    LogDomain["domain/daily_log/"]
  end
  subgraph dataLayer ["Data Layer (isolated silos)"]
    TodoData["data/todo/"]
    TimerData["data/timer/"]
    LogData["data/daily_log/"]
  end
  subgraph presLayer ["Presentation Layer (isolated silos)"]
    TodoPres["presentation/todo/"]
    TimerPres["presentation/timer/"]
    LogPres["presentation/daily_log/"]
  end

  TimerDomain -->|"can import"| TodoDomain
  LogDomain -->|"can import"| TodoDomain

  TodoData -->|"implements"| TodoDomain
  TimerData -->|"implements"| TimerDomain
  LogData -->|"implements"| LogDomain

  TodoPres -->|"injects usecases from"| TodoDomain
  TimerPres -->|"injects usecases from"| TimerDomain
  TimerPres -->|"can inject usecases from"| TodoDomain
  LogPres -->|"injects usecases from"| LogDomain

  TodoData -.-x|"BLOCKED"| TimerData
  TodoPres -.-x|"BLOCKED"| TimerPres
```

---

## Part D: Full Dependency List

**dependencies**: `flutter_bloc`, `hydrated_bloc`, `get_it`, `injectable`, `freezed_annotation`, `json_annotation`, `drift`, `sqlite3_flutter_libs`, `path_provider`, `path`, `dio`, `connectivity_plus`, `supabase_flutter`, `firebase_core`, `firebase_messaging`, `flutter_local_notifications`, `timezone`, `auto_route`, `google_fonts`, `uuid`, `intl`, `talker`, `talker_bloc_logger`, `talker_dio_logger`, `envied`, `growthbook_sdk_flutter`

**dev_dependencies**: `build_runner`, `freezed`, `json_serializable`, `drift_dev`, `auto_route_generator`, `injectable_generator`, `envied_generator`, `very_good_analysis`, `bloc_test`, `mocktail`

---

## Part E: Cycle Tracking Privacy -- Information Still Needed

**I need more information** to architect cycle tracking:

- Should data sync to Supabase or remain local-only (encrypted drift)?
- Is RLS sufficient or is client-side encryption needed?
- Should the feature be behind a secondary PIN/biometric lock?


---
name: P0 Agent Rules
overview: Create 5 Cursor agent rules (.cursor/rules/*.mdc) -- master orchestrator, core layer, domain layer, data layer, and presentation layer -- that enforce architecture boundaries, cross-feature isolation, and build conventions.
todos:
  - id: "0.1"
    content: Create master orchestrator rule (.cursor/rules/master-orchestrator.mdc)
    status: completed
  - id: "0.2"
    content: Create core layer rule (.cursor/rules/core-layer.mdc)
    status: completed
  - id: "0.3"
    content: Create domain layer rule (.cursor/rules/domain-layer.mdc)
    status: completed
  - id: "0.4"
    content: Create data layer rule (.cursor/rules/data-layer.mdc)
    status: completed
  - id: "0.5"
    content: Create presentation layer rule (.cursor/rules/presentation-layer.mdc)
    status: completed
isProject: false
---

# Phase 0: Agent Rules

**Prerequisite**: None (first phase)
**Deliverables**: 5 `.cursor/rules/*.mdc` files

---

## Tasks

- **0.1** Create master orchestrator rule -> `.cursor/rules/master-orchestrator.mdc` (`alwaysApply: true`)
  - Dependency rule: Presentation -> Domain <- Data
  - Cross-feature isolation: data/ and presentation/ are silos; only domain/ allows cross-feature imports
  - Enforce build_runner after code-gen annotations
  - Feature build order: Domain first, then Data, then Presentation
  - Import bans: no supabase/drift in domain, no material in domain/data
  - Feature flags: every route MUST have FeatureFlagGuard
  - Flavors: 3 entry points (main_dev, main_sit, main_prod)
- **0.2** Create core layer rule -> `.cursor/rules/core-layer.mdc` (`globs: lib/core/**/*.dart`)
  - Owns: DI, routing, theme, sync, notifications, env, logging, database tables, error types, feature flags
  - All drift tables MUST include `isSynced` column
  - Env uses 3 `@Envied` classes (dev/sit/prod)
  - Router: `@AutoRouterConfig` + `AuthGuard` + `FeatureFlagGuard`
- **0.3** Create domain layer rule -> `.cursor/rules/domain-layer.mdc` (`globs: lib/domain/**/*.dart`)
  - ZERO external package imports
  - Only imports: dart:core, dart:async, lib/core/result/, lib/core/usecases/, lib/core/error/
  - Cross-feature communication hub: domain/{featureA}/ MAY import domain/{featureB}/
  - Entities: @freezed, no JSON. Repos: abstract, return Result/Stream. UseCases: one per class.
- **0.4** Create data layer rule -> `.cursor/rules/data-layer.mdc` (`globs: lib/data/**/*.dart`)
  - CROSS-FEATURE ISOLATION: data/{featureA}/ CANNOT import data/{featureB}/
  - Models: @freezed + @JsonSerializable + @JsonKey(name: 'snake_case')
  - DAOs: @DriftAccessor with watch/upsert/getUnsynced/markSynced
  - Repo impls: offline-first (write to DAO isSynced:false, catch -> Failure)
- **0.5** Create presentation layer rule -> `.cursor/rules/presentation-layer.mdc` (`globs: lib/presentation/**/*.dart`)
  - CROSS-FEATURE ISOLATION: presentation/{featureA}/ CANNOT import presentation/{featureB}/
  - Exception: presentation/shared/widgets/ can be imported by any feature
  - Blocs: sealed events/states in single file, inject usecases not repos
  - Pages: @RoutePage(), BlocProvider at page level, theme via extension
  - HomePage: filter nav items by FeatureFlagService.isEnabled()


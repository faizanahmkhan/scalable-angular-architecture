# Angular Architecture Guide

This document outlines the scalable Angular architecture used across the application. It is a starting point for organizing features, store logic, components, and view models. Update and expand as needed.

## 1. Feature Modules
- Each feature has its own directory under `src/app/features` (or root of workspace during early scaffolding).
- A feature directory typically contains:
  - **store/**: NgRx or other state management artifacts.
  - **components/**: Presentation components and containers.
  - **services/**: Injectable services specific to the feature.
  - **models/**: Interfaces and types used by the feature.

Example structure for a sample `foo-feature`:
```
foo-feature/
├── store/
│   ├── foo.actions.ts
│   ├── foo.effects.ts
│   ├── foo.reducer.ts
│   ├── foo.selectors.ts
│   └── foo.state.ts
└── component/
    ├── foo.component.ts
    ├── foo.component.html
    ├── foo.component.scss
    ├── foo.component.spec.ts
    ├── foo.viewmodel.ts        # viewmodel class or interface
    └── foo.viewmodel.spec.ts   # tests for viewmodel
```

## 2. Store Layer (NgRx)
- **Actions** define events that describe what happened.
- **Reducers** handle state transitions based on actions.
- **Selectors** provide reusable queries into the state.
- **Effects** handle side effects such as HTTP requests.
- **State** describes the shape of the slice.

Keep files small and focused; one action/reducer file per feature slice.

## 3. Component Layer
- Follow the smart/dumb component pattern when appropriate.
- Place component-specific view logic in a `ViewModel` class.
- Always accompany components and viewmodels with spec files for testing.

## 4. Naming Conventions
- Feature names should be kebab-case and descriptive (e.g., `foo-feature`).
- Files inside a feature should be prefixed with the feature name (e.g., `foo.actions.ts`).
- Components should follow Angular style guide naming conventions (`FooComponent`).

## 5. Further Reading
- [Angular Style Guide](https://angular.io/guide/styleguide)
- [NgRx Docs](https://ngrx.io/guide/store)

---

_Update this document as the project evolves._

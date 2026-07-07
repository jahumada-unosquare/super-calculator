# Super Calculator

## Project overview
A beginner-friendly calculator web app built for teaching Angular. It supports the
four basic arithmetic operations plus sign toggle, percent, and a light/dark theme
switch. Originally three methods were left empty as student exercises (see below).

## Tech stack
- Angular 19 (standalone components, no NgModule)
- TypeScript 5.7
- Karma + Jasmine for unit tests

## How to run
- Install: `npm install`
- Dev server: `npm start` → http://localhost:4200
- Tests: `npm test` (runs `ng test` via Karma/Jasmine)
- Production build: `npm run build` → output in `dist/`

> Requires Node 18.x or 20.x. Angular 19 does not support Node 22+.

## Project structure
```
src/
└── app/
    ├── app.component.ts    ← component logic + all state and button handlers
    ├── app.component.html  ← template (button grid + display + theme toggle)
    ├── app.component.css   ← scoped styles, incl. light-mode overrides
    └── app.component.spec.ts ← unit tests (Karma/Jasmine)
requirements.md             ← the student task list (3 parts)
```
All app logic lives in a single component, `AppComponent`. State is held in plain
class fields (`display`, `firstOperand`, `operator`, `waitingForSecondOperand`,
`isLightMode`). The private `calculate()` helper runs the pending operation.

## Exercises
The repo is a teaching scaffold. Three methods in `app.component.ts` were shipped
empty as student exercises, with step-by-step hints in the comments:
- `pressToggleSign()` — flip the sign of the displayed number (`+/-` button)
- `pressPercent()` — divide the displayed number by 100 (`%` button)
- `toggleTheme()` — flip `isLightMode` to switch light/dark theme

`app.component.spec.ts` also had tests stubbed with `pending(...)` for students to
complete. Full task descriptions are in `requirements.md`.

## Coding conventions
- Standalone components only — no NgModule.
- Heavy explanatory comments: this is a teaching codebase, keep comments beginner-friendly.
- Display values are stored as strings; convert with `parseFloat` for math, back with `.toString()`.
- Guard edge cases explicitly (division by zero → `0`, avoid `-0` on sign toggle).
- CSS is scoped per component; light theme is layered via `.light` class overrides.

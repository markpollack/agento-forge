# Coding Practices for TypeScript Frontends

How we **write** TypeScript in our frontends: React UIs, Phaser games, and clients of a Spring, Quarkus or Micronaut
backend. Its sibling, [`typescript-frontend-quality.md`](typescript-frontend-quality.md), says how the code is **built
and checked** (pins, strict `tsc`, lint and complexity, coverage floor, Playwright). This guide says what the code
should look like when those gates are green. It plays the part that null safety, code smells and API design play in
[`java-library-quality.md`](java-library-quality.md).

> **This is the canonical TypeScript coding-practice guide; edit it here.** Written 2026-12-05 from the research KB
> `/home/mark/projects/typescript-stack-kb/`: its finding `findings/typescript-coding-practices-2026-12-05.md` (62
> practices, each with sources, versions and an authority label) and the first-hand probe
> `findings/h6-typed-lint-and-flags-probe-2026-12-05.md` (the typed presets and four compiler flags run on Bored Ball
> v2 `ab43f17` and the ACP claims desk `b21f768`). Numbers like **(10.4)** point to the finding's rows.

**What counts as a rule here.** A rule has a `docs` basis (official documentation or release notes for a named
version) or a `first-hand` basis (we ran it or read it in our own code). Advice that only practitioners give (Google's
style guide, Effective TypeScript, Total TypeScript) appears as **Consider**, not as a rule.

**Nothing here is a gate.** The gates live in `typescript-frontend-quality.md` and change only with a falsified proof
and the Owner's yes. This guide recommends lint rules; projects adopt them by choice.

**Versions matter.** Checked at TypeScript 5.8–6.0, typescript-eslint 8.70–8.74, ESLint 10, React 19, Phaser 3.90.0,
Zod 4, Vitest 5, user-event 14, MSW 2. Re-check a rule before carrying it across a major version.

---

## Principles

1. **Make wrong states unrepresentable.** Unions with a tag, readonly data and exhaustive switches let the compiler
   carry the design. Bored Ball v2's rules are the model: pure functions over `readonly` data and discriminated unions,
   no `any`, no `enum`.
2. **A type is a claim; a schema is a check.** `as T`, `axios.get<T>`, `JSON.parse(x) as T` and a generic
   `call<T>()` helper assert and check nothing. No lint preset reports them. Data from outside our build is parsed.
3. **Read the overrides, not the preset name.** The claims desk runs `recommendedTypeChecked` with 24 type-aware
   rules switched off by its generator (JHipster 9.4.0); re-enabled, they report 246 findings at its HTTP and stream
   boundaries.
4. **Tools carry type discipline; review carries design.** On our code, `strict` plus the typed presets enforce 17 of
   60 practices, about ten added rules bring it to 28; the other half (where to validate, where state lives,
   dependency direction, scene lifecycle) is review. Write the review half down; do not pretend a linter holds it.
5. **Pure core, thin shell.** Rules, scoring, motion and stream folding are plain functions with unit tests; React
   components and Phaser scenes wire them up.
6. **Clean up what you start**: listeners, streams, requests, games. Every subscription has its unsubscribe in the same
   place.

---

## 1. Types

- **`strict`, with no opt-outs** (10.1). TypeScript 6 makes it the default, but an explicit `false` still wins.
- **Extra flags** (10.7, 10.10, 10.11, 12.4):

  ```jsonc
  // tsconfig.json additions, TypeScript 5.8+ (erasableSyntaxOnly needs 5.8)
  "erasableSyntaxOnly": true,        // no enum, namespace with code, parameter properties, import =
  "verbatimModuleSyntax": true,      // type-only imports must say `import type`
  "noImplicitOverride": true,        // Phaser scenes and React error boundaries extend classes
  "noUncheckedIndexedAccess": true   // on for new code; optional for game code (see below)
  ```

  First-hand cost on our code: `noImplicitOverride` 1 line (BB2) and 3 (desk); `noUncheckedIndexedAccess` 1
  production line in BB2 (a modulo index) and 6 in the desk, all already guarded, so 0 defects found. On game code
  with arrays of tiles and frames, it is the Steward's choice.
- **Not yet**: `exactOptionalPropertyTypes`. On the desk it cost 7 lines plus 9 errors inside Redux Toolkit 2.12 and
  react-bootstrap declarations, and caught nothing (10.12).
- **Discriminated unions** for any value with several shapes: actions, events, phases, stream items. Not one
  interface with optional fields (10.2).
- **Exhaustive switches.** End a `switch` over a union with a `never` check, or pass the narrowed remainder to a
  function typed for it (as Bored Ball v2's `applyAction` does), so a new variant is a compile error (10.3).
- **`unknown`, never `any`**; narrow with `typeof`, `in` and `instanceof` (10.4).
- **No unchecked claims.** Annotate (`const x: T = {…}`) instead of `{…} as T`; narrow instead of `!`. A remaining cast
  carries a comment that says why it is true (10.5).
- **`satisfies`** for config and lookup tables; **`as const`** for literal data (10.6).
- **No `enum`, `namespace` or parameter properties**: string-literal unions or `as const` objects instead (10.7).
- **`readonly` data and functions that return new values** for domain state (10.8).
- **Consider**: branded IDs (`string & { readonly __brand: 'ClaimId' }`) where mixing two kinds of ID has bitten (10.9).

## 2. Boundaries and errors

- **Parse what crosses a trust boundary** (11.1–11.4). Agent streams (SSE, NDJSON), local storage, files, and any
  payload an agent or user wrote go through a **Zod 4** schema; the type comes from the schema (`z.infer`), never a
  hand-written twin.

  ```ts
  // Zod 4, TypeScript 5.5+ strict
  const SessionUpdate = z.object({ kind: z.literal('message'), text: z.string() }) /* … a union of kinds */;
  type SessionUpdate = z.infer<typeof SessionUpdate>;

  for (const line of lines) {
    const parsed = SessionUpdate.safeParse(JSON.parse(line));  // JSON.parse yields any: parse it at once
    if (!parsed.success) { report(parsed.error); continue; }   // a bad line is data, not a crash
    apply(parsed.data);
  }
  ```

- **Our own backend**: the types generated from its OpenAPI document are the contract; add a schema only where the
  payload is agent- or user-authored. Never write a `call<T>()` helper that returns `as Promise<T>`.
- **`safeParse`** at stream and storage boundaries; `parse` where a failure is a programming error.
- **Catch as `unknown`** (already the type under `strict`) and narrow: `instanceof Error`, or a duck-typed reader such
  as the desk's `http-error.ts`, which also survives `vi.mock('axios')` automocks (11.5).
- **Throw only `Error`s**, wrapping causes with `new Error(message, { cause })` (11.6).
- **Promises**: await, return or `.catch` every promise; mark deliberate fire-and-forget with `void`; no async function
  where a `void` callback is expected (JSX handlers, `forEach`, Phaser listeners) unless it catches everything; `await`
  only thenables (11.8–11.10).
- **Cancel what you start**: give `fetch` and stream readers an `AbortSignal` and abort it in cleanup. A `cancelled`
  flag ignores the result but leaves the request and the stream running (11.11).
- **Consider**: expected failures as values (a tagged union, or Zod's `safeParse` result) rather than exceptions
  (11.7).

## 3. Structure

- **Dependency direction is a rule** (12.1): game rules never import Phaser; UI never imports the transport directly;
  React and Phaser meet only through a typed contract module that both import.
- **Functions and plain objects by default**; classes where a framework needs one (Phaser scenes and game objects, a
  React error boundary) or for a small stateful helper; no static-only classes (12.5).
- **`import type` / `export type`** for type-only imports (enforced by `verbatimModuleSyntax`) (12.4).
- **Consider**: feature folders rather than folders by kind (12.2); named exports only (12.3); no `export let`
  (12.6); no barrel files inside an app (12.7).

## 4. React

- **Render is pure**: no side effects; no mutation of props, state, hook arguments or globals; no `setState` during
  render; hooks only at the top level (13.1).
- **No `ref.current` reads or writes during render**, except lazy initialisation (13.2).
- **Derived values are computed during render**, never copied into state from an Effect; reset a subtree with `key`
  (13.3).
- **Event-caused logic goes in the handler**: POSTs, notifications, telling a parent (13.4).
- **Effects synchronise with something outside React** (the Phaser game, a stream, a subscription) and always clean
  up; external stores go through `useSyncExternalStore` (13.5).
- **Server state lives in a query cache**, not in hand-written effects or a hand-rolled Redux slice. Both the Redux
  style guide (RTK Query) and TanStack Query say so. Which library is a project decision; client state stays local
  and is lifted only as far as needed (13.7).
- **Streaming agent output**: parse each event (§2), fold events into view state with a pure, unit-tested function,
  render from that, abort on unmount (13.10).
- **Minimal state; semantic, labelled elements; develop under `<StrictMode>`** (13.9, 13.11, 13.12).
- **React Compiler** (stable; React 17–19): for new code, let it memoise and keep `useMemo`/`useCallback` as escape
  hatches; leave existing manual memoisation when adopting it. Its Vite 8 set-up is not yet proven here (13.8).
- React-to-Phaser mounting, the event bus and the StrictMode double mount:
  `~/tuvium/projects/tuvium-knowledge/game-dev/phaser/react-integration.md`.

## 5. Phaser (3.90)

- **Thin scenes, plain rule modules** that take and return plain values (14.1).
- **Clean up on events, never in a `shutdown()` method** (14.2). Phaser 3.90.0 calls only `init`, `preload`, `create`
  and `update` on a scene. `game.destroy()` (a React unmount) emits **only `DESTROY`**, one frame later. So:

  ```ts
  // Phaser 3.90.0
  create() {
    const unbind = bindControls(this, (action) => this.dispatch(action)); // returns its own unbind
    const cleanUp = () => { unbind(); /* bus.off(...), window.removeEventListener(...) */ };
    this.events.once(Phaser.Scenes.Events.SHUTDOWN, cleanUp);   // scene.stop / scene.start of another scene
    this.events.once(Phaser.Scenes.Events.DESTROY, cleanUp);    // game.destroy(), i.e. React unmount
  }
  ```

- **Remove every listener you add to an emitter the scene does not own** (`game.events`, `registry`, keyboard,
  `window`, a module bus) with the same `(event, fn, context)`; never `off(event)` alone (14.3).
- **Per-run state in `init`/`create`**, and pass data on every `scene.start` (14.4).
- **Fixed simulation tick** for anything replayed or tested: accumulate `delta`, clamp it, step a fixed `dt`; with
  Arcade, `physics.disableUpdate()` and `world.singleStep()` per tick, `arcade.fps` equal to the tick rate (14.5).
  Inputs are queued as typed actions and applied and recorded at the tick (14.6); randomness is seeded (14.7).
- **Typed bus, narrow handles**: a key-to-payload event map with typed `emit`/`on` wrappers; React holds an interface
  of the scene's commands, not a cast to the scene class (14.8).
- **Pools**: after `group.get()`, handle `null` and call `setActive(true).setVisible(true)` (14.9).
- **Do not inherit a template's `strictPropertyInitialization: false`**; use `!:` on fields assigned in `create()`
  (14.10). The official Phaser templates now target Phaser 4.0.0 and their React template's lint and type check are
  inert: do not take 3.90 practice from them (14.11).

## 6. Test code

- **Query as a user does**: `getByRole(…, { name })` first, then label, then text; `getByTestId` last (15.1).
- **`user-event` 14**, not `fireEvent`: `const user = userEvent.setup()` before `render`, then `await user.click(…)`
  (15.2). `findBy*` over `waitFor(() => getBy*)`; `queryBy*` only to assert absence (15.3).
- **Mock the network, not the HTTP module**: MSW handlers, shared between tests and development (15.4).
- **Pure modules get plain unit tests named by requirement**; scenes and pages get a few browser tests (15.5).
- **Deterministic replays** for game behaviour: record actions with ticks, replay twice in fresh contexts, compare
  traces (15.6).
- **Drive time explicitly**: fake timers in unit tests, a tick-advancing test handle for the game, never fixed sleeps
  (15.7). The test handle is dev-only (15.9).
- **Typed fixtures and builders**, not `{…} as any` (15.8).

---

## Recommended lint set-up

```ts
// eslint.config.ts: ESLint 10, typescript-eslint 8.7x, eslint-plugin-react-hooks 7.x
// (7.0.1 read first-hand: configs.flat.recommended is a flat config with the 17 lints react.dev lists;
//  configs.recommended is the legacy shape. 7.1.1 was npm `latest` on 2026-12-05.)
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  {
    files: ['src/**/*.{ts,tsx}'],
    extends: [
      tseslint.configs.strictTypeChecked,
      tseslint.configs.stylisticTypeChecked,
      reactHooks.configs.flat.recommended,
    ],
    languageOptions: { parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname } },
    rules: {
      '@typescript-eslint/switch-exhaustiveness-check': ['error', { considerDefaultExhaustiveForUnions: false }],
      '@typescript-eslint/consistent-type-assertions': ['error', { assertionStyle: 'as', objectLiteralTypeAssertions: 'never' }],
      '@typescript-eslint/only-throw-error': ['error', { allowThrowingAny: false, allowThrowingUnknown: false }],
      // plus the complexity rules from typescript-frontend-quality.md §3
    },
  },
);
```

- **Measured cost** (2026-12-05): Bored Ball v2 9 production findings, all style or false positives; the claims desk
  409, 246 of them the `no-unsafe-*` family at its boundaries. Neither had a live defect among those sampled; the
  rules' value is that `any` and floating promises cannot come back in.
- **Pin typescript-eslint exactly** when the strict configs gate a build: the strict presets may change in minor
  releases.
- **An `'off'` needs a reason in a comment**; prefer a local disable with a reason over a global `off`. On existing
  code, use bulk suppressions as in `typescript-frontend-quality.md` §3.
- Rules outside these presets that the review half leans on: `eslint-plugin-testing-library` and `eslint-plugin-import`
  (`no-default-export`, `no-mutable-exports`) are **Consider** until their rule lists are checked.

---

## Checklist Summary

| # | Area | Practice | Enforced by |
|---|------|----------|-------------|
| 1 | Types | `strict`, no opt-outs; `erasableSyntaxOnly`, `verbatimModuleSyntax`, `noImplicitOverride`, `noUncheckedIndexedAccess` | Compiler |
| 2 | Types | No `any`; nothing flows out of `any` | `no-explicit-any`, `no-unsafe-*` (preset) |
| 3 | Types | No unchecked casts or `!` | `consistent-type-assertions`, `no-non-null-assertion` (preset) + review |
| 4 | Types | Discriminated unions; exhaustive switches | `switch-exhaustiveness-check` (add) + review |
| 5 | Boundaries | Schema-parse agent streams, storage, files, untrusted payloads; generated types for our API | Review |
| 6 | Errors | Catch `unknown` and narrow; throw only `Error`s | `strict`; `only-throw-error` (preset) |
| 7 | Async | No floating or misused promises; abort what you start | `no-floating-promises`, `no-misused-promises` (preset) + review |
| 8 | Structure | Rules never import Phaser; UI never imports the transport | Review (dependency-cruiser untried) |
| 9 | React | Pure render; no refs in render; no derived state in Effects; full deps | `eslint-plugin-react-hooks` `recommended` (add) |
| 10 | React | Server state in a query cache; Effects only for external systems | Review |
| 11 | Phaser | Clean up on `SHUTDOWN` **and** `DESTROY`; remove foreign listeners | Review + an unmount/restart test |
| 12 | Phaser | Fixed tick, queued actions, seeded randomness | A replay test |
| 13 | Tests | Role queries, `user-event` 14, MSW at the network edge, typed fixtures | Review (lint plugins to verify) |

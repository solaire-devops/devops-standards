# React Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/react.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | React web applications and shared UI packages |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [typescript.md](./typescript.md), [web-frontend.md](./web-frontend.md), [testing.md](./testing.md) |

## Purpose

Rules for building readable, accessible, and testable React applications. They assume a current React release with function components and hooks, TypeScript, and a modern bundler.

## Libraries and decisions

Choices such as a data-fetching library, a global state library, a form library, a CSS framework, and a component library are team decisions. Don't add one inside a feature pull request. Record the choice in a decision record first. The rules below work **without** those libraries and say what changes when one is adopted.

## Components

- **Function components only.** No classes, except an error boundary where React still requires one.
- **Declare with `function`** and export by name: `export function UsersAdmin() { ... }`. Don't use `React.FC`.
- **One exported component per file**, in a file named after it (`UsersAdmin.tsx`). Small private helper components may live beside it. A fast-refresh lint rule warns otherwise **[automated]**.
- **Props.** A named `interface <Component>Props`, destructured in the signature. Keep props few and specific. If a component needs more than about six, it's doing too much, or it needs a grouped object.
- **Current React conventions.** In React 19 and later, `ref` is a normal prop (no `forwardRef` in new code), and context is rendered directly (`<Context value={...}>`, no `.Provider`).
- **Children and composition over configuration.** Prefer `children` and slots to a matrix of boolean props (`isPrimary`, `isLarge`, `isGhost`).
- **Presentation vs behavior.** Keep fetching and state transitions in a hook or a parent. Keep the rendering component a function of its props.
- **Size.** A component body plus markup stays within the [limits](./general.md#complexity-and-size). Extract a child component when a block has its own state, its own name, or is repeated.
- **No logic in JSX.** Compute values before `return`. Conditional rendering uses early returns, `&&` with a boolean (never a number), or a small component. No nested ternaries.
- **Keys** are stable ids, never array indexes for lists that can reorder or change.
- **Components are pure.** Same props and state, same output. No mutation of props, and no `Date.now()` or `Math.random()` during render.
- Every component handles loading, empty, error, and "not allowed" states.

## Hooks

- Custom hooks are named `useThing`, live in a `kebab-case.ts` file (`use-error-message.ts`), and do one job.
- Call hooks at the top level only. The `react-hooks` lint rules are on **[automated]**. Follow the lint output, and never disable `react-hooks/*` without a written reason.
- A hook that returns more than three or four values returns an object, not a tuple.
- Context is for genuinely cross-cutting, rarely changing values, such as the signed-in session. Split context by concern. Expose it through a hook that throws when the provider is missing. Don't put server collections in context.

## State

- **Keep state minimal and local.** Store the smallest independent facts. Derive everything else during render. Never copy props into state to "keep a copy".
- **Lift state only as high as needed.** Prefer composition (passing children) to prop drilling through many layers.
- **Model related state as one value**, such as a discriminated union, not several booleans that can contradict each other.
- Use `useReducer` once three or more transitions touch the same state.
- **Server data is a cache of the API**, not application state. Don't mirror it into context or global stores by hand. If a data-fetching library is adopted, it owns that data. Use consistent query keys, such as `[feature, resource, params]`.
- Never store secrets, tokens, or personal data in `localStorage` or `sessionStorage`. The session is an HTTP-only cookie managed by the API.
- **The URL is state too.** Filters, tabs, and selected ids that a user may want to bookmark or share belong in the URL.

## Effects

Effects synchronize a component with something **outside** React: the network, timers, subscriptions, the DOM. They aren't for computing values or reacting to clicks.

- Don't use an effect to derive state, to reset state on a prop change (use a `key`), or to run logic that belongs in an event handler.
- List every dependency. Don't silence the exhaustive-deps rule. Restructure instead: move the function inside, extract it, or use a ref for a non-reactive value.
- **Every effect that starts something returns a cleanup** that stops it. Effects that fetch MUST ignore or abort stale results. Prefer an `AbortController` and pass its signal to `fetch`.
- Effects MUST be safe to run twice. Strict Mode mounts, unmounts, and remounts in development on purpose. A double fetch or a leaked listener is a bug.
- Fire-and-forget calls inside effects use `void` explicitly.

## Data fetching and API access

- Components never call `fetch` directly. HTTP lives in `<feature>-api` modules built on one shared `request()` wrapper, typed with the shared contract types. Paths are constants. Path segments are `encodeURIComponent`-ed. Query strings use `URLSearchParams`.
- Use same-origin relative URLs where the app and API share an origin. No hard-coded absolute API hosts. Take the base URL from configuration.
- Turn request errors into user-readable messages with one shared helper. Never show raw server text. Show the correlation id where it helps support.
- Mutations disable their trigger while pending, handle conflicts (`409`, stale `version`) with a clear "reload and retry" path, and refresh the affected data afterward.
- When a view can be opened for several ids quickly, discard responses that arrive out of order.
- **Authorization is the API's job.** Hiding a button because the user lacks a permission is a courtesy. The API enforces it every time.

## Forms

- Inputs are controlled (`value` and `onChange`), or read once from `FormData` in the submit handler. Don't mix both on one field.
- Every control has a visible `<label>` bound by `htmlFor` or nesting. Required, invalid, and help text are programmatically associated (`aria-describedby`, `aria-invalid`).
- Validate with the **same schemas the API uses**, imported from the shared contract, so the rules can't drift. Client validation is for speed. The server result is the truth, and its field errors are shown next to the fields.
- Prevent double submit. Keep what the user typed after a failed submit.
- Submit with `<form onSubmit>` (or a React 19 `action`), so Enter works. Use `useActionState` and `useOptimistic` where they simplify a pending or optimistic flow. Don't rewrite working forms only to use them.

## Performance

- Write straightforward code first. **Don't add `useMemo`, `useCallback`, or `memo` by default.** Add them where a profiler shows a problem, or where referential stability is needed (a dependency array, a memoized child). If the React Compiler is adopted, remove manual memoization it makes redundant.
- Paginate large lists in the API. Virtualize only if a list truly must render hundreds of rows.
- Split code by route with `lazy` and `Suspense` once the bundle size warrants it **[target]**. Wrap route-level trees in an error boundary **[target]**.
- Never block the main thread with heavy work during render. Move it to the API or a worker.
- Size, compress, and lazy-load images and assets that are off-screen.

## Accessibility

Target **WCAG 2.2 AA**. These are requirements, not polish. The full rules are in [web-frontend.md](./web-frontend.md#accessibility). In React specifically:

- Use semantic elements (`button`, `a`, `nav`, `main`, `table` with `th scope`). No `div` or `span` with `onClick`.
- Move focus into a dialog or panel when it opens and back to the trigger when it closes. Escape closes dialogs.
- Announce async results and errors with a live region (`role="status"`, `role="alert"`).
- Write tests that find elements by role and label. That doubles as an accessibility check.
- Add `eslint-plugin-jsx-a11y` and an automated axe check **[target]**.

## Styling

- Use design tokens (custom properties for color, spacing, and type), not hard-coded colors or magic spacing values. See [web-frontend.md](./web-frontend.md#css).
- Choose one styling approach per application and record it in a decision record. Don't mix approaches inside a component.
- With plain CSS, use a block-element-modifier naming pattern in `kebab-case`, one block per component, no styling by element or ID selectors in feature CSS, and no `!important`.
- Use inline `style` only for values computed at runtime.
- Lay out with CSS Grid and Flexbox. Design mobile first.
- Support light and dark themes only through tokens, not per-component overrides.
- When a CSS framework or component library is adopted, it replaces this section.

## Security in the browser

- Never use `dangerouslySetInnerHTML`. If rich text is ever required, sanitize it with a vetted library and review it as a security change.
- Don't build URLs, HTML, or CSS from user input without encoding.
- No personal data in URLs, console output, error text, analytics events, or storage. Use ids.
- Treat all API data as untrusted for rendering. React escapes text. Keep it that way.
- External links that open a new tab use `rel="noopener noreferrer"`.

## Testing

See [testing.md](./testing.md#component-tests). In short: test behavior through the rendered UI with Testing Library and `userEvent`, find elements by role or label, mock the HTTP boundary (not your own components), and cover loading, error, empty, and permission states. Component tests live next to the component as `<Component>.test.tsx`.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |

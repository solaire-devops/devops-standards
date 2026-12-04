# Web Front-End Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/web-frontend.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Plain JavaScript, CSS, and HTML, and the accessibility rules for every web UI, including React applications |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [react.md](./react.md), [security.md](./security.md) |

## Purpose

Rules for browser code that doesn't use a framework, and the accessibility, performance, and security rules that hold for every web UI. Framework-specific rules are in [react.md](./react.md).

Linting and formatting for these file types are recommended, not assumed. Where a repository has no tooling yet, a reviewer checks each rule. See the [tooling](#recommended-tooling) section.

## JavaScript

### Language and style

- Write modern JavaScript that current evergreen browsers run without transpiling, unless the repository has a build step. Don't use a syntax a supported browser lacks.
- Formatting follows [general.md](./general.md#formatting): 2 spaces, single quotes, semicolons, LF. A repository that already uses another style keeps it until a formatter is adopted. A function you rewrite is reformatted.
- Use `const` by default and `let` when a binding is reassigned. **Never `var`.**
- Compare with `===` and `!==`. Use `==` only to test `null` and `undefined` together, and say so in a comment.
- Always use braces for multi-line blocks. A one-line guard such as `if (!timestamp) return '-';` is fine.
- Prefer `for...of`, `map`, `filter`, and `some` over index loops when you don't need the index. Prefer template literals over string concatenation.
- Prefer optional chaining and nullish coalescing (`user?.role ?? 'viewer'`) over chains of `&&`.
- Avoid deep callback nesting. Use `async` and `await`, and handle rejection.

### Naming

See [general.md](./general.md#naming). In short: `camelCase` for functions and variables, `PascalCase` for classes, `UPPER_SNAKE_CASE` for constant lookup tables, and `is`, `has`, or `can` prefixes for booleans. Name event handlers for what they do (`onAcknowledgeClick`), not for the event alone.

### Structure and the shared global scope

Classic scripts share one global scope. Every top-level `function`, `const`, and `let` is visible to every other script, and a duplicate name silently overrides or throws. Where scripts are loaded this way:

- **MUST NOT** declare a top-level name that already exists in another file. Search before adding one.
- Put shared helpers in one shared file only. Page files expose the minimum a page needs and keep everything else inside a function or a block.
- Prefix or namespace page-private helpers (`opsRenderQueue`, or a single `const Ops = { ... }` object) so they can't collide.
- Keep one page stream per file. Don't reach into another page's state.
- Keep state in as few variables as possible, and update the DOM from it in one place, rather than reading state back from the DOM.
- Respect the [complexity limits](./general.md#complexity-and-size). Rendering functions that build many rows are the usual offenders. Split row building from table assembly.
- Prefer ES modules (`<script type="module">`) for new work, which removes the shared-scope problem.

### HTML injection

Data from outside the page is hostile: alerts, notes, names, and anything from an API.

- **MUST NOT** assign untrusted data to `innerHTML`, `outerHTML`, or `insertAdjacentHTML`, or build markup by concatenating it. Use `textContent`, `createElement`, and `setAttribute`.
- When markup is truly needed, escape every interpolated value with one shared escape helper, and test it.
- Don't add a new `innerHTML` assignment without saying in the pull request which values are interpolated and how each is escaped.
- Never set `href` or `src` from data without checking the scheme (`https:` or a relative path). Never use `javascript:` URLs, `eval`, `new Function`, or string-form `setTimeout`.
- Neutralize spreadsheet formulas in CSV exports. Any new export goes through one shared helper. See [security.md](./security.md#files-and-csv).
- Don't put secrets, tokens, or personal data in `localStorage`, URLs, or console output. The session is a cookie managed by the server.

### Network calls

- Use `fetch` through one small wrapper, so error handling, the redirect on `401`, and JSON parsing live in one place.
- **Always check `response.ok`**, handle network failure, and turn both into a visible message. A failed call MUST NOT leave a page frozen on a spinner or silently empty.
- Show explicit loading, success, and error states, and an empty state for every list.
- Debounce input-driven requests, cancel stale ones with `AbortController`, and never poll faster than the data changes. Stop polling when the tab is hidden.
- Treat the server as the source of truth for authorization. Hiding controls is a convenience. The API enforces access.

### Dates and numbers

- The API sends UTC. Convert only for display, with one shared formatter. Don't parse dates with ad hoc string slicing.
- Format numbers and currency with `Intl.NumberFormat`, not manual rounding.

### Security and privacy

- Don't log personal data or tokens with `console.log`. Remove debugging output before committing.
- Don't add third-party scripts, fonts, or analytics without review. If a library is truly needed, vendor a pinned copy and record its version and license, or install it through the package manager with a lockfile.
- Use `addEventListener` instead of inline `onclick=` attributes. It keeps handlers out of the markup and lets a stricter Content Security Policy be adopted.

## CSS

- **2 spaces, one declaration per line, one selector per line, lowercase hex or, better, tokens.**
- **Use design tokens, not literals.** Colors, fonts, spacing, radii, and shadows come from custom properties defined in one theme file (`var(--color-page)`, `var(--font-sans)`). A page stylesheet MUST NOT define a second palette. Add a token before you hard-code a value twice.
- **Naming.** `kebab-case` classes that describe what the thing is (`alert-card`, `tier-badge`), not how it looks (`red-text`) or where it sits (`left-column`). Use one consistent block-and-modifier pattern within a component, for example `tier-badge` and `tier-badge--restrict`.
- **File ownership.** Shared building blocks go in a shared components stylesheet. Layout and page-specific rules go in that page's stylesheet. Don't style another page's classes.
- **Specificity.** Select by class. Don't select by ID, don't chain more than three selectors, and don't use `!important` without a comment that says what it overrides and why.
- **Units.** Use `rem` for type and spacing so user font settings apply. Use `px` only for borders and hairlines. Use unitless line heights. Don't set a fixed `px` height on text containers.
- **Layout.** Use flexbox and grid. No floats for layout. Design mobile first and widen with `min-width` media queries.
- **Motion.** Keep animation short, and turn it off under `prefers-reduced-motion: reduce`. Don't bypass the global rule.
- **Focus.** Never remove an outline without replacing it with a visible `:focus-visible` style of at least 3:1 contrast.
- **Color is never the only signal.** Pair color with an icon and a label for any status, such as a risk tier.
- Support a dark theme only through a deliberate token design.
- Remove unused rules when you remove the markup that used them.

## HTML

- Use semantic elements: `header`, `nav`, `main`, `section`, `button`, `table` with `th` and `scope`, and `label` tied to its `input` with `for`. A clickable `div` or `span` is wrong. Use a `button` or an `a`.
- One `h1` per page, and headings in order without skipping levels.
- Lowercase tags and attribute names, double-quoted attribute values, `lang` on `html`, and a viewport meta tag.
- Every image has an `alt` (empty for decoration). Every form control has an accessible name. Every icon-only button has an `aria-label`.
- Use ARIA only when no native element does the job, and never to contradict the native role. Open dialogs through one shared helper that handles focus, Tab, and Escape, or use the native `<dialog>` element.
- Static pages and partials contain no inline `<script>` or `style` attributes in new code, and no data.
- Version asset URLs (a query string or a content hash) so a deploy busts the cache.

## Accessibility

The target is **WCAG 2.2 level AA**. These are requirements, not polish.

- Everything works with a keyboard alone, in a logical tab order, with a visible focus indicator. No keyboard traps. Escape closes dialogs. Focus moves into a dialog when it opens and returns to the trigger when it closes.
- Text contrast is at least 4.5:1 (3:1 for large text and UI components). Never use color alone to convey meaning.
- Touch targets are at least 24 by 24 CSS pixels.
- Announce dynamic updates that matter, such as a new alert, with an `aria-live` region of the right politeness (`role="status"`, `role="alert"`).
- Zoom to 200% and a 320 px viewport MUST NOT hide content or force two-dimensional scrolling for text.
- Data tables keep header associations. Don't build tables out of `div`s.
- Respect `prefers-reduced-motion`.
- Run an automated accessibility scan (axe) plus keyboard, layout, and state checks in CI. If it reports but isn't yet a required check, reviewers are the gate until it is **[target]**.
- A UI change includes the browser test run. A new screen includes a screenshot in the pull request.

## Performance

- Keep pages light. No unbounded lists: paginate or window long tables. No work in a render loop that can happen once.
- Batch DOM writes: build a fragment and append once.
- Load scripts with `defer` or as modules. Don't add blocking scripts to `<head>`.
- Compress and size images, and lazy-load those off-screen.

## Recommended tooling

Add these in CI only, with pinned versions. The application keeps its own deployment model, with or without a build step **[target]**.

| Tool | Purpose | Settings that match these standards |
| --- | --- | --- |
| Prettier | Format JavaScript, CSS, HTML | `tabWidth: 2`, `printWidth: 100`, `singleQuote: true`, `semi: true` |
| ESLint (flat config) | Correctness and style | `eqeqeq`, `no-var`, `prefer-const`, `no-eval`, `no-implied-eval`, `complexity`, `max-lines-per-function`, `max-params`, `max-depth`, and an unsanitized-HTML rule such as `no-unsanitized` |
| Stylelint | CSS correctness and conventions | Disallow `!important` and ID selectors, a `selector-class-pattern` for kebab-case, and no hex colors outside the theme file |
| axe | Accessibility scan | WCAG 2.2 A and AA rule sets |

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |

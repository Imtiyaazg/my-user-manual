Status: draft

# Plan: Redesign this user manual

Slug: `redesign-this-user-manual`
Inputs: `spec.md` (Status: approved) and `design.md` (Status: draft, used as written; see A1). Read-only background: `brief.md`.
Target: `index.html`, a single static file with no build step and no test runner.

## 1. Summary

Build the test-run-report reskin in the six slices from design §12. There are seven build items, then a verification pass and a documentation reconcile.

- Every build item edits the same file, `index.html`, so they run **one after another**. Nothing in Build runs in parallel except WI-9 and WI-8 (§5).
- Each build item has to leave the page working and pass the content check (design §11 check 2) before the next item starts.
- Test allocation: the repo has no test tooling, and adding a runner would break R9.6 and the no-new-dependency rule. So every test is either a manual DevTools check or a console snippet the SDET runs and records.
- I wrote the test allocation myself from design §11. I did not dispatch the SDET for it.

## 2. Assumptions (conservative readings of open details)

- **A1.** `design.md` is still `Status: draft`. The plan follows it exactly. If Build has to depart from it, the builder reports the change, and WI-9 records it in `design.md`. No builder may widen scope.
- **A2.** There is no `.github/factory/pack.md`, so there are no pack "Green" commands. The gates in §6 are my proposal. They use only `grep`, `python3` and `curl`, which are already on the machine, and add nothing to the repo.
- **A3.** Test evidence goes in a new file, `docs/specs/redesign-this-user-manual/test-evidence.md`, owned by the SDET. It is an evidence file, not a handoff contract file.
- **A4.** R6.2 ("never covers content") means "never hides readable content at rest, and text can scroll clear of it", as in design §13. The bar stays in. The requester can drop it at gate B.
- **A5.** The Lucide `<script>` does **not** get `defer`. Existing load behaviour stays as it is (design §13).
- **A6.** The pass colour is the green ramp (`--run-pass` and the pill tokens). A swap to Teal is not planned.
- **A7.** The theme toggle's accessible name becomes "Dark mode" and `title="Toggle dark mode"` stays (design §7.2). This is not a visible-text change under R1.
- **A8.** The version badge stays "v1.1 · updated 20 Jul 2026" (spec Q3). There is no `describe()` sub-label (Q1). JetBrains Mono is removed from `--font-mono` entirely, not kept as a local-only first choice (Q5).
- **A9.** The possible theme flash before first paint stays out of scope. `apply` does not move into the head script.
- **A10.** Running axe with `npx @axe-core/cli` is optional and only done once. It is never added to the repo. If it isn't available, the DevTools Lighthouse Accessibility audit plus the axe DevTools extension are enough.
- **A11.** No work item waits for the human. Anything left open goes into the gate B summary through `status.md`.

## 3. Work items

Every item names one owner, its files, what it depends on, and its done criterion. Builders must not touch any content string. Watch these characters when moving markup: `’`, `&middot;`, the en dashes in "08:30 – 17:30", and `&amp;`.

### WI-1 Baseline capture (SDET)
- **Files:** creates `docs/specs/redesign-this-user-manual/test-evidence.md`. `index.html` is read only and stays **unmodified**.
- **Depends on:** nothing. Must finish before any edit to `index.html`.
- **Work:**
  - Serve the page with `python3 -m http.server 8000` and record these against the current page, in Chrome DevTools:
    - Lighthouse Accessibility score in light and dark themes.
    - axe violations in both themes.
    - Network panel origins.
    - Load time (DOMContentLoaded and load, median of 3 runs).
    - Heading outline.
  - Record the exact output of the design §11 check 2 snippet (the content string), and also:
    - the list of `strong` texts
    - the avatar `alt` and `title`
    - `<title>`
    - every `<meta>` (name/property and content)
    - the favicon `href`
    - both console messages
  - Record the 360 px `scrollWidth`, the known failures from spec "Context and evidence", and the existing contrast of the dislike markers.
- **Done when:** `test-evidence.md` has a "Baseline" section with every value above, each captured verbatim, plus the browser and version used.

### WI-2 Clean-up and inline-style extraction (UX/UI Designer) — slice 1
- **Files:** `index.html`
- **Depends on:** WI-1
- **Work:**
  - Delete the "global stylesheet entry point" comment and all 8 `@import "./tokens/*.css"` lines (R8.1).
  - Set `--font-mono` to `ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace` and update its comment (R8.2, Q5).
  - Move the repeated inline `style=""` blocks into named classes in `<style>` with the same computed values: `.hero`, `.suite`, `.callout`, `.tag`, `.chips`, `.split` (still 2 columns for now), and so on (design §4).
  - No visual change is intended.
- **Done when:**
  - The content-check string is identical to the WI-1 baseline.
  - `grep -n "@import" index.html` and `grep -in "jetbrains" index.html` return nothing.
  - A side-by-side screenshot at 1280 px in both themes shows no visible difference from the baseline.
  - The builder reports any deviation from design.md.

### WI-3 Responsive layout, accessibility markup and motion gating (UX/UI Designer) — slice 2
- **Files:** `index.html` (markup and CSS only, no script logic)
- **Depends on:** WI-2
- **Work:**
  - **`.split` layout:** 1 column by default and 2 columns at `min-width:640px` (R7.2).
  - **`max-width:640px` rules** from design §9 (R7.1, R7.3):
    - padding on `.page`, `.hero` and `.suite`
    - 64 px avatar
    - h1 `clamp(26px, 7vw, 34px)`
    - overflow guards and chip wrapping
  - **Version badge:** move it out of `position:absolute` into the hero top row (`.hero__runbar`, which holds only the badge for now) and delete its old media rule (S4).
  - **Avatar:** wrap the `<img>` in `<button type="button" class="avatar-btn" id="avatarEgg">`. Move the id to the button. The image keeps its `alt` and `title` (R5.1, R1.3).
  - **Theme toggle markup:** `type="button" aria-label="Dark mode" aria-pressed="false" title="Toggle dark mode"`, with the glyph in `<span class="theme-toggle__glyph" aria-hidden="true">` (design §7.2).
  - **Focus:** a global `:focus-visible` ring using `--focus-ring`, and a hero override using `--focus-ring-on-hero`. Define both tokens in this item (R5.3).
  - **Motion gating:** move every animation and transition inside `@media (prefers-reduced-motion: no-preference)`. This includes `livepulse` and `.theme-toggle:hover` scale (R4.1).
  - Keep the existing reduced-motion behaviour: hover lift off, spinner static at .35, climber `display:none` (R4.2).
- **Done when:**
  - The content check is identical to the baseline.
  - At 360 px in both themes, `document.documentElement.scrollWidth === 360`.
  - Outside work sits above My dislikes below 640 px and beside it at 640 px and wider.
  - With reduced motion emulated, the dot does not pulse and the toggle does not scale on hover.
  - Tab reaches the avatar and the toggle with a visible ring.
  - Mouse clicks on the avatar still trigger the climber after 5 clicks within 3 s.

### WI-4 Theme script: pressed state and validation (Architect)
- **Files:** `index.html` (only the theme and egg script at the end of `<body>`)
- **Depends on:** WI-3
- **Work:**
  - `apply(t)` sets `aria-pressed` to `String(t === 'dark')` and writes the glyph with `textContent` (☼ or ☽) instead of `innerHTML`.
  - A saved `localStorage('theme')` value is used only if it is exactly `'dark'` or `'light'`. Anything else falls back to `prefers-color-scheme` (design §7.2).
  - The egg listener stays unchanged on `#avatarEgg`, which is now the button (design §7.3).
  - Both console messages stay byte-identical.
- **Done when:**
  - In all three cases, `aria-pressed` is correct on load and after each toggle:
    - saved `dark`
    - saved `light`
    - nothing saved, with dark and with light system preference
  - A saved value of `"x"` falls back to the system preference.
  - `grep -n "innerHTML" index.html` finds no theme glyph write.
  - Reloading restores the saved theme.
  - Enter pressed 5 times on the avatar within 3 s shows one climber.
  - The console messages match the WI-1 baseline.

### WI-5 Static report look, final state only (UX/UI Designer) — slice 3
- **Files:** `index.html` (markup and CSS)
- **Depends on:** WI-4
- **Work:**
  - **Tokens:** add the run-report token block for `:root` and `html[data-theme="dark"]` from design §6.1. `--live` becomes a token. No colour may be defined in only one theme (R2.6).
  - **Hero:** add `.run-summary` to `.hero__runbar`. It carries `data-deco aria-hidden="true"` and its text is exactly "5 suites · passed", static (R2.4, R2.5, R3.6).
  - **Suites:** each of the 5 sections becomes `section.suite` with:
    - `aria-labelledby` pointing at its h2's new id
    - a `.suite__head` holding the existing emoji span, the unchanged h2, and `.pill` with RUNNING and PASS states in one grid cell (`data-deco aria-hidden="true"`)
    - the left status strip
  - **Markers:**
    - Lists become `ul.checks > li.check`, each with an empty `span.mark` carrying `data-deco aria-hidden="true"`.
    - Use `mark--pass` in Where & when, Communication and What you can expect.
    - Use `mark--guard` in My dislikes.
    - This replaces the coloured dots and the Lucide `check` and `x` icons (R2.2, Q4).
  - **Outside work:** pill and strip only, with the paragraph and 6 `.tag` chips unchanged (R2.3).
  - **Spinner:** `.still-loading` stays inline in Communication item 4 (R9.3).
  - **Documenting comment:** add the `data-deco` comment near the top of `<body>` (R1.4).
  - **Final state is the CSS default.** No JavaScript is involved.
- **Done when:**
  - The content check (with `[data-deco]` removed) is identical to the baseline.
  - The `strong` list, alt/title, `<title>` and meta tags are unchanged.
  - The outline is one h1 followed by five h2s, in order.
  - With JavaScript disabled, all 5 cards show PASS. The 15 list items in the three tick sections show ticks, and the 4 in My dislikes show guard markers.
  - Text measured in both themes meets 4.5:1. The pill and marker graphics meet 3:1. The builder records the measured ratios in its report.

### WI-6 Run engine: reveal animation and safety net (Architect) — slice 4
- **Files:** `index.html` (head arm script, run-engine script as the first script at the end of `<body>`, and the stagger and pending CSS)
- **Depends on:** WI-5
- **Work:**
  - **Head arm script, before `<style>`, inside `try/catch`:**
    - Add `run-armed` only when `IntersectionObserver` exists and motion is allowed.
    - On `DOMContentLoaded`, remove `run-armed` if `data-run-ready` is missing.
  - **Pending and stagger CSS:** only under `@media screen and (prefers-reduced-motion: no-preference)` with `.run-armed`, as in design §7.1:
    - 200 ms transitions
    - `--i * 120ms` stagger
    - pill delay `--n * 120ms + 100ms`
  - **Run engine:**
    - Set `--i` on each marker and `--n` on each suite.
    - Observe with `rootMargin:'0px 0px -10% 0px'`.
    - When a suite enters view, unobserve it and then set `data-run="done"`.
    - Set `data-run-ready` at the end. In `catch`, remove `run-armed`.
  - **Text untouched:** no rule may animate text, content opacity, position or layout (R3.3).
- **Done when:**
  - **S1:** the first card finishes within 1.5 s of load.
  - **S2:** Communication ticks its 7 markers in order and finishes within 1.5 s, and scrolling back up and down does not replay it.
  - No marker transition lasts longer than 300 ms (Performance panel).
  - **S3:** under reduced motion, everything is PASS on load.
  - **S7:** each of these leaves every card in its final PASS state:
    - `IntersectionObserver` deleted before load
    - a `throw` injected into the run engine
    - JavaScript disabled
  - Pending markers are dashed neutral rings, not crosses and not red.
  - The content check still passes.

### WI-7 Run-progress bar (Architect) — slice 5
- **Files:** `index.html`
- **Depends on:** WI-6
- **Work:**
  - **Markup:** `<div class="run-progress" data-deco aria-hidden="true">` as the first child of `<body>`.
  - **CSS:**
    - 3 px, fixed to the top, `scaleX(var(--p,0))`
    - `pointer-events:none`
    - no transition
    - hidden unless `html.run-ready-progress` is set
  - **Script:** a passive scroll and resize listener with rAF throttling. It sets `--p`, clamped to 0–1. It does not depend on `run-armed` (R4.3, R6).
- **Done when:**
  - The bar goes from 0 at the top to full at the bottom.
  - It works the same under reduced motion, with no easing.
  - It is absent with JavaScript disabled.
  - It cannot be clicked and is absent from the accessibility tree.
  - At rest it hides no text at 360 px or 1280 px.
  - The content check still passes.

### WI-8 Full verification pass (SDET) — slice 6
- **Files:** `docs/specs/redesign-this-user-manual/test-evidence.md`. `index.html` is read only.
- **Depends on:** WI-7
- **Work:** run design §11 checks 2–11 and scenarios S1–S8 (§4) in Chrome, in both themes. Compare each result with the WI-1 baseline.
- **Done when:**
  - `test-evidence.md` has a "Verification" section with a pass or fail line and evidence for every scenario S1–S8 and every requirement row in §4b.
  - Lighthouse Accessibility is ≥ baseline in both themes.
  - There are no new axe violations.
  - The network origins are only `fonts.googleapis.com`, `fonts.gstatic.com` and `unpkg.com`, with no mono font requested.
  - Load time is within about 10% of the baseline.
  - Each failure is reported with the owning WI so it can go back to that builder.

### WI-9 Reconcile design.md with the build (Documentation Engineer)
- **Files:** `docs/specs/redesign-this-user-manual/design.md`
- **Depends on:** WI-2 to WI-7 reports. It can run in parallel with WI-8 because the files don't overlap.
- **Work:** add an "As built" section that lists every deviation the builders reported, or "None". Change nothing else in the file.
- **Done when:** `design.md` contains the "As built" section and each reported deviation is listed with its WI number.

## 4. Coverage

### 4a. Scenarios → work items → test layer

| Scenario | Built by | Test layer | Verified in |
| --- | --- | --- | --- |
| S1 First read on desktop | WI-5, WI-6 | Manual browser: Performance panel timing, default motion, light theme | WI-6, WI-8 |
| S2 Scrolling, no replay, bar advances | WI-6, WI-7 | Manual browser: scroll test plus Performance panel | WI-6, WI-7, WI-8 |
| S3 Reduced motion | WI-3, WI-6 | Manual browser: DevTools Rendering, emulate reduce | WI-3, WI-6, WI-8 |
| S4 Phone at 360 px | WI-3, WI-5 | Manual browser: device toolbar plus `scrollWidth` console check, both themes | WI-3, WI-8 |
| S5 Keyboard user | WI-3, WI-4 | Manual browser: keyboard only, plus a VoiceOver or NVDA announcement check | WI-3, WI-4, WI-8 |
| S6 Dark theme with system preference | WI-4, WI-5 | Manual browser: emulate dark with nothing saved, plus a contrast checker | WI-4, WI-5, WI-8 |
| S7 Script failure | WI-5 (CSS default), WI-6 (safety net) | Manual browser: JavaScript off, IO deleted, injected throw, unpkg blocked | WI-6, WI-8 |
| S8 Content check | WI-2, WI-5 | Console snippet (design §11 check 2) compared with the WI-1 baseline | Every build WI, WI-8 |

### 4b. Requirements → work items

| Req | Work items | Check (in WI-8) |
| --- | --- | --- |
| R1.1–R1.4 Content preserved, `data-deco` marker | WI-2, WI-5 | Content snippet, `strong`, alt/title, meta, console messages |
| R2.1–R2.6 Report look, token-only colours | WI-5 | Visual check in both themes, token audit (no single-theme literal) |
| R3.1–R3.6 Reveal animation | WI-6 (R3.6 in WI-5) | Performance timing, no replay, fallback |
| R4.1–R4.3 Reduced motion | WI-3, WI-6, WI-7 | Rendering emulation |
| R5.1–R5.5 Accessibility | WI-3, WI-4, WI-5 | Keyboard, screen reader, contrast, outline, axe |
| R6.1–R6.2 Progress bar | WI-7 | Scroll check, accessibility tree |
| R7.1–R7.3 Responsive | WI-3 | 360 px and 640 px checks |
| R8.1–R8.2 Clean-up | WI-2 | grep, Network panel |
| R9.1–R9.6 Existing behaviour kept | WI-3, WI-4 (all WIs for R9.6) | Theme persistence, egg, spinner, badge, Lucide icons, still one file with no build step |

## 5. Order and parallelism

WI-1 → WI-2 → WI-3 → WI-4 → WI-5 → WI-6 → WI-7 → WI-8. WI-9 runs alongside WI-8.

- Every item from WI-2 to WI-7 edits `index.html`, so none of them run in parallel.
- WI-8 and WI-9 write different files, so they may run in parallel.
- If WI-8 finds a failure, the failing evidence goes to the owning WI's builder. After the fix, WI-8 is re-run. This counts toward the loop limit for stages 7–9 (two loops).

## 6. Proposed gates (no pack, so these are my proposal; see A2)

Foreman runs each command from the repo root and records it:

1. `grep -c "@import" index.html` returns `0`.
2. `grep -ic "jetbrains" index.html` returns `0`.
3. `grep -c "data-deco" index.html` is at least 25 (1 summary, 5 pills, 19 markers, 1 bar = 26).
4. `grep -oE "https?://[a-z0-9.-]+" index.html | sort -u` shows no origins beyond those in the WI-1 baseline. Expected network origins are `fonts.googleapis.com`, `fonts.gstatic.com` and `unpkg.com`; the meta and OG tags may list others.
5. `python3 -m http.server 8000` serves the page, and `curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/` returns `200`.
6. WI-8's `test-evidence.md` records S8 and all of S1–S7 as passing.

## 7. Risks carried to review and gate B

- R6.2 interpretation (A4), green versus Teal (A6), and the toggle name change (A7) are listed for the gate B summary.
- **Safety-net timing:** if the run engine fails **and** unpkg hangs, off-screen cards may show RUNNING until unpkg times out. Text stays readable. This is accepted per A5.
- **Follow-ups, not in scope:** SRI hash on the unpkg script, the Lucide polling loop retrying forever, CSP, the theme flash, and the `og:image` placeholder.

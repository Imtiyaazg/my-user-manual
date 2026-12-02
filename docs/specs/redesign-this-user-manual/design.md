Status: draft

# Design: Redesign this user manual

Source: `docs/specs/redesign-this-user-manual/spec.md` (approved). The brief is in the same folder.

## 1. Summary

We restyle `index.html` as a **test-run report**. Copy stays exactly as it is. The page gets these changes:

- **Hero:** a static run summary, "✓ 5 suites · passed". The living-doc badge moves into a top row of the hero, next to the summary.
- **Section cards:** each of the 5 sections becomes a suite card. Each card has a left status strip and a status pill (RUNNING, then PASS) beside its h2.
- **List markers:** the 19 list markers become CSS-drawn pass ticks. My dislikes uses neutral guard crosses instead.
- **Reveal animation:** when a card first enters view, its markers tick from pending to passed, top to bottom, and then the pill flips to PASS. This runs once, finishes in under 1.5 s, and never moves text.
- **Progress bar:** a 3 px decorative bar at the top of the viewport tracks scroll.
- **Fixes:** narrow-screen layout, reduced-motion gaps (`livepulse` and the toggle hover scale), keyboard access to the avatar egg, `aria-pressed` on the theme toggle, the dead `@import`, and the JetBrains Mono reference that is never loaded.

The page stays one hand-editable HTML file. It has no build step and needs no new requests or dependencies.

**Key decision: final state is the default (progressive enhancement).** With no JavaScript, the CSS already shows every card as PASS with ticks. The pending look appears only when three conditions all hold:
1. A tiny `<head>` script has added `html.run-armed`.
2. The browser supports IntersectionObserver.
3. Motion is allowed.

A safety check removes `run-armed` if the main script never reports ready. This meets R3.5, R4.1 and S7 without timers on the reading path.

## 2. Inputs, constraints and assumptions

- **Repo facts:**
  - There is no AGENTS.md, `.github/factory/pack.md` or `handoffs.md`, so there is no pack capability boundary and no overlays to apply. Section headings in this file are my own choice, since there is no handoff contract to follow.
  - The repo holds only `index.html`, `og-photo.jpg` and `docs/`.
- **Stack:** static HTML with inline CSS and JS. External resources are Lucide 0.469.0 from unpkg and Google Fonts (Lexend, Lora). We keep this stack. Adding a framework, build step or test runner would break R9.6 and isn't needed for one page.
- **Hosting assumption:** a static host, probably GitHub Pages, which can't set response headers. This is unverified.
- **Backend:** none. No data is stored except `localStorage('theme')`.
- **Spec answers applied:**
  - Q1: only the R2.4 labels are added.
  - Q2: Kuat tokens, Lexend and Lora stay, and Tech Blue stays as the hero colour.
  - Q3: the version and date stay the same.
  - Q4: dislikes use guard markers with a PASS pill.
  - Q5: a system monospace stack, nothing fetched.
  - Q6: the progress bar is included.

## 3. Server entry points

**None are added or changed.** The page has no backend, forms, API calls or auth, so identity, ownership and expected-state checks don't apply.

The only client-side state is the theme preference in `localStorage`. Section 7.2 describes how it is validated.

## 4. File structure (single file, top to bottom)

1. `<head>`
   - Keep as today: meta, title, OG/Twitter tags, `robots noindex`, favicon, the Google Fonts link and preconnect.
   - **New:** an inline "arm" script of about 6 lines (§7.1), placed before `<style>`.
   - `<style>`:
     - Kuat tokens, unchanged except that `--font-mono` drops JetBrains Mono.
     - **Delete** the "global stylesheet entry point" comment and all 8 `@import` lines (R8.1).
     - The existing page rules are reorganised into a component section (§5).
     - A new `/* Run report tokens */` block with `:root` and `html[data-theme="dark"]` values (§6).
     - All motion lives inside `@media (prefers-reduced-motion: no-preference)` blocks (§8).
2. `<body>`
   - `.run-progress` (decorative bar)
   - `.page > .stack`, containing:
     - `header.hero`
     - 3 `section.suite`
     - `div.split` holding the 2 remaining `section.suite`
3. Scripts at the end of `<body>`, in this order:
   1. The **run engine and progress bar** inline script (new). It goes first so it doesn't wait on unpkg.
   2. The unpkg Lucide script and the `createIcons` poll (unchanged).
   3. The theme toggle `<button>`, then the theme and egg script (amended, §7.2 and §7.3), with both console messages byte-identical.

**Inline styles move to classes.** The spec allows this (Risks section), and Plan should do it. It removes about 40 repeated `style=""` blocks, which makes the file easier to edit by hand (R9.6). Font sizes, weights, radii, spacing and colours keep today's values unless this document says otherwise. That way the change reads as a reskin rather than a new layout.

### Decorative marker (R1.4)

- Every element added only for the test-report theme carries **`data-deco`**.
- Every such element that contains text or glyphs also carries **`aria-hidden="true"`**.
- An HTML comment near the top of `<body>` documents this: `<!-- Decorative test-report extras carry data-deco; remove them to compare content (spec R1.4). -->`

The `data-deco` elements are:
- the run summary
- each suite pill
- the progress bar

The CSS-drawn markers are empty `<span aria-hidden="true">` elements. They hold no text, so they also carry `data-deco` for consistency.

## 5. Markup design

### 5.1 Hero (`header.hero`)

```html
<header class="hero">
  <div class="hero__runbar">
    <span class="run-summary" data-deco aria-hidden="true"><span class="run-summary__tick"></span>5 suites · passed</span>
    <span class="version-badge"><span class="dot"></span>Living doc &middot; v1.1 &middot; updated 20 Jul 2026</span>
  </div>
  <div class="hero__id">
    <button type="button" class="avatar-btn" id="avatarEgg">
      <img src="data:…(unchanged)" alt="Imtiyaaz" title="Sometimes I climb things. Click enough and you'll see." class="avatar">
    </button>
    <div class="hero__names"> eyebrow span / h1 / p (unchanged text and <strong>) </div>
  </div>
  <p class="tagline">…unchanged…</p>
  <div class="chips"> 3 chips, Lucide <i> icons unchanged </div>
</header>
```

- **Run bar:** `display:flex; flex-wrap:wrap; justify-content:space-between; gap:8px 12px`. The badge is no longer `position:absolute`, and its old `@media(max-width:640px)` rule is deleted. On a 360 px screen the badge wraps under the summary but still sits above the hero content (S4).
- **Run summary:**
  - Set in `--font-mono` at 12.5 px, weight 500, colour `rgba(255,255,255,.85)`. This is the badge's existing value, and the hero stays dark in both themes.
  - The tick is a 14 px circle filled with `--live`, containing a CSS check mark.
  - The text is static, "passed" from first paint (R3.6). It is not animated.
- **Avatar:**
  - The `<img>` is wrapped in a native `<button>`. Enter and Space then fire one `click` each with no extra key handling (R5.1).
  - The accessible name comes from the image alt: "Imtiyaaz".
  - The `id="avatarEgg"` moves to the button, so the existing listener code works as is. The image keeps its alt and title (R1.3).
  - Button reset: `padding:0; border:0; background:none; border-radius:50%; cursor:pointer`.
- **Strong colour:** the `<strong>` in "Most people just call me **Imti**" keeps white text through a class.

### 5.2 Suite card (applies to all 5 sections)

```html
<section class="suite" aria-labelledby="s-where">
  <div class="suite__head">
    <span class="suite__emoji" aria-hidden="true">⏰</span>
    <h2 id="s-where">Where &amp; when I work</h2>
    <span class="pill" data-deco aria-hidden="true">
      <span class="pill__state pill__state--run">RUNNING</span>
      <span class="pill__state pill__state--pass">PASS</span>
    </span>
  </div>
  <ul class="checks">
    <li class="check"><span class="mark mark--pass" data-deco aria-hidden="true"></span><span>…unchanged text…</span></li>
    …
  </ul>
  <div class="callout">…unchanged…</div>
</section>
```

- **Accessible names:** `aria-labelledby` gives each section an accessible name, so screen readers list it as a region. Heading text and levels don't change (R5.5).
- **Pill:**
  - Both labels sit in one grid cell (`display:inline-grid; > * {grid-area:1/1}`). Only one is visible at a time, using `visibility`. The pill is always as wide as "RUNNING", so the flip causes no layout shift (CLS).
  - Each state also has a CSS icon (§6.2), so state never depends on colour alone (R2.4).
  - The head row uses `flex-wrap:wrap` and the pill uses `margin-left:auto`. On narrow cards the pill drops to its own line instead of squeezing the h2.
- **Markers by section:**
  - Where & when, Communication, and What you can expect use `mark--pass`. This replaces the coloured dots and Lucide `check` icons (R2.2).
  - My dislikes uses `mark--guard`, which replaces the Lucide `x` icons.
  - The markers no longer depend on unpkg loading.
- **Outside work:** no list and no markers. It keeps the pill and strip only. The paragraph and the 6 tags are unchanged (R2.3). The tags keep their current Ember styling as class `.tag`.
- **Spinner:** the `.still-loading` spinner stays inline, exactly where it is now (R9.3).
- **Two-up layout:** `div.split` replaces the inline `grid-template-columns:1fr 1fr` (§9).

## 6. Visual system and tokens

### 6.1 New tokens (R2.6)

Every new colour is a token. Its light value is set in the new `:root` block. Its dark value either:
- comes from a ramp token that `html[data-theme="dark"]` already overrides (marked "auto"), or
- is set explicitly in the dark block.

No colour appears in only one theme.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--run-pass` | `var(--green-700)` #15803d | `var(--green-400)` #4ade80 | tick fill, strip when passed |
| `--run-ink` | `var(--card-bg)` #fff | auto, `--card-bg` #1A242E | check stroke drawn on the fill |
| `--run-pending` | `var(--slate-500)` #64748b | `var(--slate-400)` → #8195A6 | dashed pending ring, pending strip |
| `--run-guard` | `var(--slate-600)` #475569 | `var(--slate-700)` → #C4D0DA | guard ring and cross |
| `--pill-pass-bg` / `-fg` / `-border` | green-50 / green-800 / green-200 | green-950 / green-300 / green-800 | PASS pill |
| `--pill-run-fg` | `var(--slate-600)` | `var(--slate-700)` → #C4D0DA | RUNNING text and icon (dashed border uses `--run-pending`) |
| `--live` | #7BD88F (existing literal, now a token) | #7BD88F | badge dot, hero summary tick (hero is dark in both themes) |
| `--run-progress` | `var(--ee-blue-500)` | auto → #6FA8DC | progress bar |
| `--focus-ring` | `var(--ee-blue-600)` #1378ae | auto → #7FB3E0 | `:focus-visible` outline |
| `--focus-ring-on-hero` | `#fff` | `#fff` | focus on the avatar button inside the hero |

**Why green:** the green ramp is already a Kuat semantic status ramp in the file. Green also matches the console's "✓ All tests passing" colour. EE Blue and Teal remain the brand accents.

**Contrast targets** (Build must measure these; the figures below are estimates):
- **Text against its background, at least 4.5:1:**
  - green-800 on green-50: about 6.9
  - green-300 on green-950: about 11
  - slate-600 on white: about 7.5
  - #C4D0DA on #1A242E: about 10
- **Marker graphics against the card, at least 3:1:**
  - green-700 on white: about 5.0
  - green-400 on #1A242E: about 9
  - slate-500 on white: about 4.8
  - #8195A6 on #1A242E: about 5
  - slate-600 on white: about 7.5
- **The check stroke inside each fill:**
  - white on green-700: about 5.0
  - #1A242E on green-400: about 9

The old dislikes marker colour (slate-400 on white, about 2.6:1) fails 3:1. That is why `--run-guard` is darker.

### 6.2 Marker and pill drawings (CSS only, no new assets)

- **`.mark`** is an 18 × 18 px circle with `flex:none; margin-top:3px`, aligned to the first line of 16 px text at line-height 1.55.
  - **Pass (final):** `background:var(--run-pass); border:2px solid var(--run-pass)`. A `::after` check (a rotated L, 2 px stroke) is drawn in `var(--run-ink)`.
  - **Pending:** `background:transparent; border:2px dashed var(--run-pending)`. The check `::after` has `opacity:0; transform:scale(.6)`. It is neutral and clearly not a cross (R3.4).
  - **Guard (final):** `background:transparent; border:2px solid var(--run-guard)`. A `::before` and `::after` cross (two 2 px bars, ±45°) is drawn in `var(--run-guard)`. This is a negative assertion with no fill, so it reads as quieter than the ticks. It has no red and no "fail" wording (Q4). Its pending state is the same dashed ring.
- **`.pill`:**
  - Font: `--font-mono`, 12 px, weight 600, letter-spacing .08em, radius full, padding 3px 10px, 1 px border.
  - **PASS:** pass tokens, with a leading 10 px CSS check icon.
  - **RUNNING:** `--pill-run-fg` text, a dashed `--run-pending` border, a `--card-bg` background, and a leading 8 px dashed ring icon.
- **Strip:** `.suite` gets `border-left:4px solid var(--run-pass)`, which becomes `var(--run-pending)` while pending. Its other borders stay 1 px `var(--border)`.
- **`--font-mono` value:** `ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace`. Update the comment that says "JetBrains Mono code" to match (R8.2, Q5).

### 6.3 Focus (R5.3)

- Global rule: `:focus-visible { outline:3px solid var(--focus-ring); outline-offset:3px; }`
- Avatar button: `.hero :focus-visible { outline-color:var(--focus-ring-on-hero) }`. White on #22567c or #24425E is above 7:1.
- Theme toggle: it sits on the page background, and the ring clears 3:1 in both themes (#1378ae on #f1f5f9 is about 4.4, #7FB3E0 on #0F171E is about 8).

## 7. Behaviour

### 7.1 Run engine (R3)

**State model:** each `.suite` is either *final* (no attribute, the default) or *pending → done*. Pending styling applies only under all of these conditions:

```css
@media screen and (prefers-reduced-motion: no-preference) {
  .run-armed .suite:not([data-run="done"]) { /* strip pending, pill RUNNING */ }
  .run-armed .suite:not([data-run="done"]) .mark { /* dashed pending ring, glyph hidden */ }
  .run-armed .suite .mark, .run-armed .suite .mark::after, .run-armed .suite .mark::before {
    transition: border-color 200ms ease-out, background-color 200ms ease-out, opacity 200ms ease-out, transform 200ms ease-out;
    transition-delay: calc(var(--i, 0) * 120ms);
  }
  .run-armed .suite .pill__state, .run-armed .suite { transition-delay: calc(var(--n, 0) * 120ms + 100ms); }
}
```

The `screen` condition keeps print output in the final state.

**Head "arm" script (in `<head>`, before `<style>`):**
1. If `'IntersectionObserver' in window` and `matchMedia('(prefers-reduced-motion: no-preference)').matches`, add `run-armed` to `<html>`.
2. Register a `DOMContentLoaded` listener. If `<html>` lacks `data-run-ready` by then, remove `run-armed`. This is the safety net for S7: if the main script failed to parse or threw, every card falls back to final.
3. Wrap everything in `try/catch`.

Running before first paint avoids a PASS → RUNNING → PASS flash on cards that are in view at load.

**Main run engine (first script at the end of `<body>`):**
1. If `<html>` doesn't have `run-armed`, return.
2. Inside `try`:
   - Create `IntersectionObserver(cb, { rootMargin: '0px 0px -10% 0px', threshold: 0 })`.
   - For each `.suite`:
     - set `--i` = index on each `.mark`
     - set `--n` = marker count on the suite (0 for Outside work)
     - call `observe` on the suite
   - Then set `data-run-ready` on `<html>`.
3. In `catch`, remove `run-armed` and return.
4. **Callback:** for each intersecting entry, call `unobserve(target)` and then set `target.dataset.run = 'done'`. CSS handles the stagger. Unobserving guarantees one run per load (R3.1, S2).
5. Cards already in view at load get the observer's first callback straight away, so they animate right after load (R3.1, S1).

**Timing check against R3.2:**
- Each marker transition takes 200 ms, which is under the 300 ms limit.
- Communication is the longest case, with 7 markers. Its last marker starts at 720 ms and ends at 920 ms. The pill flips at 940 ms. Everything is done by about 1.14 s, under the 1.5 s limit.

**Text is never touched (R3.3).** The engine only changes `data-run`. No rule animates text, opacity of content, position or layout.

### 7.2 Theme toggle (R5.2, R9.1)

- **Markup:** `<button class="theme-toggle" id="themeToggle" type="button" aria-label="Dark mode" aria-pressed="false" title="Toggle dark mode"><span class="theme-toggle__glyph" aria-hidden="true">☽</span></button>`
  - Screen readers announce it as "Dark mode, toggle button, pressed / not pressed", and the name never changes.
- **`apply(t)` changes:**
  - Sets `aria-pressed` to `t === 'dark'`.
  - Sets the glyph with `textContent` (☼ or ☽) instead of `innerHTML`.
  - Everything else is unchanged: `data-theme`, the `.dark` class, and saving to `localStorage`.
- **Validation:** a saved value is used only if it is exactly `'dark'` or `'light'`. Anything else falls back to `prefers-color-scheme`. This is the only untrusted input on the page.
- **Not changed:** the theme flash before this end-of-body script runs is out of scope per the spec. A follow-up could move `apply` into the head arm script.

### 7.3 Climber egg (R5.1, R9.2)

- The listener is unchanged. It is now attached to the button, so mouse clicks and keyboard activations each count once toward 5 clicks in a rolling 3 s window, with one climber at a time.
- Under reduced motion, the existing `display:none` rule stays.

### 7.4 Progress bar (R6)

- **Markup:** `<div class="run-progress" data-deco aria-hidden="true"></div>`, the first child of `<body>`.
- **Style:**
  - `position:fixed; top:0; left:0; right:0; height:3px; background:var(--run-progress); transform-origin:0 50%; transform:scaleX(var(--p,0)); pointer-events:none; z-index:40`.
  - It is hidden unless `html.run-ready-progress` is set. Without JavaScript it simply doesn't appear.
- **Script** (in the run-engine script, independent of `run-armed` so it also works under reduced motion per R4.3):
  - A passive `scroll` and `resize` listener schedules one `requestAnimationFrame`.
  - The frame sets `--p = scrollY / (scrollHeight − innerHeight)`, clamped to the range 0–1.
  - It has no CSS transition, so there is no easing under any motion setting.
- **"Never covers content":** the bar is 3 px over the page's 56 px top padding at rest. Text scrolls clear of it. This is my reading of R6.2; Build should confirm it visually.

## 8. Motion and reduced motion (R4)

**Approach:** every animation and transition lives inside `@media (prefers-reduced-motion: no-preference)`. Nothing moves by default.

| Item | Default motion | Reduced motion |
| --- | --- | --- |
| `livepulse` badge dot | pulses | static, full opacity (**fixes a gap**) |
| `.theme-toggle:hover` scale(1.06) | scales | no scale (**fixes a gap**) |
| `section.suite:hover` lift | lifts | none (kept) |
| `.still-loading` spinner | spins | static at opacity .35 (kept) |
| `.climber-egg` | climbs | `display:none` (kept) |
| Run reveal | runs | never armed: final state |
| Progress bar | tracks scroll | tracks scroll, no transition |

## 9. Responsive layout (R7)

- **`.split`:** `display:grid; gap:20px; grid-template-columns:1fr`, then `@media (min-width:640px){ grid-template-columns:1fr 1fr }` (R7.2, S4).
- **`@media (max-width:640px)`:**
  - `.page` padding becomes 32px 14px 96px. The extra bottom space lets the last text scroll clear of the fixed toggle (R7.3).
  - `.hero` padding becomes 28px 22px.
  - `.suite` padding becomes 22px 20px.
  - The avatar shrinks to 64 px.
  - The h1 uses `font-size:clamp(26px, 7vw, 34px)`.
- **Overflow guards:**
  - `.hero__names` and `.check > span:last-child` get `min-width:0; overflow-wrap:anywhere`.
  - Chips wrap.
- **Expected result at 360 px:** content width is about 332 px, so nothing overflows (R7.1).

## 10. Security, privacy, performance

- **Security:**
  - No input reaches the DOM except the theme value, which is validated against an allow-list (§7.2).
  - The glyph is written with `textContent`, so `innerHTML` is no longer used.
  - No secrets, cookies, forms or `.env` are involved.
  - Not changed, but flagged as follow-ups:
    - the unpkg script has no Subresource Integrity (`integrity`) hash
    - the Lucide polling loop retries forever if unpkg fails
    - GitHub Pages can't send a CSP header, and a meta CSP would need `'unsafe-inline'`
- **Privacy:** no analytics, cookies or new third parties. `localStorage` holds only the theme choice, as before.
- **Performance:**
  - No new requests (R8.2).
  - Two small inline scripts of about 1.5 KB in total.
  - The pill uses a fixed-width grid and the markers are a fixed 18 px, so the run never shifts layout (CLS 0).
  - The scroll handler is rAF-throttled and passive, so INP is unaffected.
  - The large base64 avatar stays (out of scope).

## 11. Verification plan

The repo has no test tooling, and adding a runner would break R9.6 and the no-new-dependency rule. Verification is therefore manual plus documented console snippets. **Build must capture the baselines before editing** (spec Success measures).

1. **Baseline (on the unmodified file):**
   - Run Lighthouse Accessibility and axe (DevTools) in light and dark themes.
   - Save the content string from check 2.
   - Note the Network panel origins.
2. **R1.1 / S8 content check (light theme, both versions):**

   ```js
   (b=>{b.querySelectorAll('[data-deco],script,style').forEach(n=>n.remove());return b.textContent.replace(/\s+/g,' ').trim()})(document.body.cloneNode(true))
   ```

   - The two strings must be identical.
   - Also compare `[...document.querySelectorAll('strong')].map(s=>s.textContent)`, the avatar `alt` and `title`, `<title>`, and the meta tags.
   - **Watch for character drift when moving markup:** the curly `’` in "if it’s not an option" and in the console messages, `&middot;`, the en dashes in "08:30 – 17:30", and `&amp;`. These must survive byte for byte.
3. **R5.5:** the heading outline is one h1 then five h2s (axe or the accessibility tree).
4. **S1 and S2:** with default motion, cards tick in order and finish within 1.5 s (DevTools Performance or a slow-motion animation). Scrolling back up and down again does not replay anything. The bar advances.
5. **S3:** emulate `prefers-reduced-motion: reduce` in DevTools Rendering. Everything shows PASS, the dot is static, and hover does nothing.
6. **S4:** at 360 × 740 in both themes, `document.documentElement.scrollWidth === 360`, the cards stack, and the badge sits above the hero content.
7. **S5:** Tab reaches the avatar and the toggle with a visible ring. Enter ×5 within 3 s shows the climber. Space on the toggle switches the theme, and VoiceOver or NVDA announces "pressed".
8. **S6:** with no saved theme and dark emulated, the toggle reports `aria-pressed="true"`. Check contrast of the pills, markers and summary.
9. **S7:**
   - Block `unpkg.com`: markers and pills still render (they're CSS) and only chip and callout icons are lost.
   - Rename `IntersectionObserver` before load, or inject `throw` into the run-engine script: all cards show final PASS.
10. **R8:** the Network panel shows only `fonts.googleapis.com`, `fonts.gstatic.com` and `unpkg.com`, with no mono font. No `@import` remains.
11. Lighthouse Accessibility is no worse than the baseline, and load time is about the same.

## 12. Slices for Plan and Build

Each slice should leave the page working and pass check 2.

1. **Baseline and clean-up:** capture the baselines, delete the `@import` block, fix `--font-mono`, and move inline styles to classes with identical rendering.
2. **Responsive and accessibility fixes:** `.split` breakpoint, narrow padding, avatar button, toggle `aria-pressed` with validation, focus ring, and gating all motion behind `no-preference`.
3. **Static report look:** tokens, suite strip, pills, CSS markers (pass and guard), hero run bar and summary. All final-state, with no JavaScript.
4. **Run engine:** the head arm script, the observer, the stagger CSS and the safety fallback.
5. **Progress bar.**
6. **Full verification pass** (§11) in both themes.

## 13. Risks and open points

- **Interpretation of R6.2:** a fixed 3 px bar does pass over content while scrolling. I treat "never covers content" as "never hides readable content". If the requester disagrees, the bar can be dropped at gate B with no other impact.
- **Safety net timing:** the S7 safety net runs on `DOMContentLoaded`, which waits for the parser-blocking unpkg script. If the run engine fails *and* unpkg hangs, off-screen cards could show RUNNING until unpkg times out. Text stays fully readable throughout. Adding `defer` to the Lucide script would remove this, but it changes existing load behaviour, so it is left for the requester to decide.
- **Green as the pass colour:** green sits beside the EE Blue and Teal brand colours. It comes from Kuat's status ramp, but the requester may prefer Teal for pass. That is a one-token swap (`--run-pass` and the pill tokens), which Build can make at gate B.
- **Toggle name change:** the toggle's accessible name changes from "Toggle dark mode" to "Dark mode" so that "pressed" reads naturally. This is not visible text, and the `title` is kept.
- **Not applied:** the pack overlays and the server entry-point checklist, because no pack exists and the page has no server.

## 14. Commands

- **Run locally:** `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000/`. Opening `index.html` directly from disk also works.
- **Migrate:** nothing to migrate (no data store).
- **Test:** follow §11 in Chrome DevTools:
  - Lighthouse panel: Accessibility.
  - Rendering panel: emulate `prefers-color-scheme` and `prefers-reduced-motion`.
  - Device toolbar: 360 px.
  - Optional, run once without adding to the repo: `npx @axe-core/cli http://localhost:8000/`.

## 15. As built

These are the deviations the builders reported (plan A1, WI-9). The environment had no browser or shell, so every builder checked their work only by reading the source. **Browser verification of every WI is deferred to WI-8** (see `test-evidence.md`).

### WI-1 Baseline capture (SDET)

This is a deviation from the plan, not the design. The browser baseline was **not** captured because the environment had no browser or shell. That baseline covers Lighthouse, axe, network origins, load times, the 360 px `scrollWidth`, the check 2 snippet output in a browser, and the console messages as displayed. The values that can be read from source are recorded in `test-evidence.md`. The unmodified original remains at commit `5f281d3778` for a later baseline run.

### WI-2 Clean-up and inline-style extraction (UX/UI Designer)

1. Removed the `box-shadow` from `section:hover` and from the dark-theme `section:hover` rule. With the inline styles gone, those rules would have added a hover shadow that never showed before. The hover lift is kept.
2. Added more classes than §4 names: `.page`, `.stack`, `.bullet*`, `.icon-mark*`, `.suite--tight` and `.tags`. WI-5 later removed the `.bullet` and `.icon-mark` classes.

### WI-3 Responsive layout, accessibility markup and motion gating (UX/UI Designer)

1. While the badge was the only item in `.hero__runbar`, it sat at the top left. WI-5's run summary then took the left side and pushed the badge to the right.
2. Small extras:
   - `align-items:center` on the run bar
   - `display:inline-flex`, `color:inherit` and `font:inherit` on `.avatar-btn`
   - `display:block` on `.avatar`
   - `flex:none` on the badge dot
   - `.theme-toggle__glyph{display:block; line-height:1}`
   - a redundant `.chips{flex-wrap:wrap}` in the 640 px block

### WI-4 Theme script: pressed state and validation (Architect)

No deviations from the design. Minor additions:
- The glyph lookup has an `if (glyph)` guard, so a missing span skips the write.
- The glyphs are written as `\u` escapes.

Note: `apply()` still saves the theme on every call, including on load (existing behaviour). An invalid saved value is therefore overwritten on first load.

### WI-5 Static report look (UX/UI Designer)

1. The design doesn't specify the colour of the check mark in the hero tick. It uses `--tech-blue-500`, the hero background.
2. The pill's padding, border and radius sit on each `.pill__state` instead of on `.pill`, so the RUNNING state keeps its own dashed border. The look and size are the same.

### WI-6 Run engine (Architect)

1. `border-style` was added to the marker transitions with `transition-behavior: allow-discrete`, so each ring turns from dashed to solid on its own delay. In browsers without `allow-discrete` (before Chrome 117, Safari 17.4 and Firefox 129), all rings in a card turn solid at once. This is cosmetic only.
2. The pill uses a 0 s `visibility` transition with the delay, and the suite transition is written as longhands. As a result, the pill waits for the delay and the hover lift doesn't pick up the strip's delay.
3. Extra guards:
   - a `matchMedia` existence check in the head script
   - the callback falls back to `intersectionRatio > 0` when `isIntersecting` is missing

The §13 safety-net timing risk is still open. It is accepted under plan A5.

### WI-7 Run-progress bar (Architect)

Minor additions only:
1. `display:block` applies only under `@media screen`, so the bar doesn't appear in print.
2. `transition:none` is set explicitly.
3. If `requestAnimationFrame` is missing, frames fall back to `setTimeout(16)`.
4. `--p` is written to 4 decimal places.
5. A page that can't scroll counts as complete (`--p = 1`).

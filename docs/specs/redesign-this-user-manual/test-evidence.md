# Test evidence: Redesign this user manual

Owner: SDET. This file holds evidence only; it is not a handoff contract (plan A3).

## Baseline (WI-1)

**Status: INCOMPLETE. The WI-1 done criterion is not met.**

### Capture conditions and blocker

- **Page under test:** `index.html` as it stands at branch base `5f281d3778`. This item did not modify it.
- **Browser and version:** none. No browser was launched.
- **Blocker:** this SDET run had no command execution. The first probe, `python3 --version`, was rejected with `"python3 --version" is not allowed in this run. Allowed: none`. That means none of these could run: `python3 -m http.server 8000`, Chrome, DevTools, Lighthouse or `npx @axe-core/cli`. No web or browser tool was available either.
- **What follows:** two kinds of entry.
  - **NOT CAPTURED:** needs a running browser. The value is left blank on purpose, and nothing is estimated.
  - **SOURCE:** read or decoded directly from the `index.html` markup, with no browser involved. These are exact for static markup, but they are not browser captures. They must be confirmed in Chrome when the baseline is re-run.
- **How to recover:** WI-2 will change `index.html`, so the browser baseline must be taken from the unmodified file at commit `5f281d3778`. Check it out into a separate directory, serve it with `python3 -m http.server 8001`, and run every NOT CAPTURED step below against it. Do this before or alongside WI-2, never against an edited file.

### Browser-measured values: NOT CAPTURED

| Item | Light theme | Dark theme | Reason |
| --- | --- | --- | --- |
| Lighthouse Accessibility score | NOT CAPTURED | NOT CAPTURED | No browser or Lighthouse available (command execution disallowed) |
| axe violations | NOT CAPTURED | NOT CAPTURED | `npx @axe-core/cli` disallowed; no DevTools |
| Network panel origins (observed) | NOT CAPTURED | — | No browser |
| DOMContentLoaded, median of 3 | NOT CAPTURED | — | No browser |
| load, median of 3 | NOT CAPTURED | — | No browser |
| `document.documentElement.scrollWidth` at 360 px | NOT CAPTURED | NOT CAPTURED | No browser; cannot be derived from source |
| Design §11 check 2 snippet output (browser run) | NOT CAPTURED | — | No browser; see the source derivation below |
| Console messages as rendered | NOT CAPTURED | — | No browser; see the source literals below |

### External origins in the markup (SOURCE, not observed network traffic)

- **Requested by the page:**
  - `https://fonts.googleapis.com`, as a preconnect and as the stylesheet `https://fonts.googleapis.com/css2?family=Lexend:wght@300;400;500;600;700&family=Lora:ital@1&display=swap`
  - `https://unpkg.com/lucide@0.469.0`, as a script
- **Expected but only visible in the Network panel:** `fonts.gstatic.com`, which serves the font files referenced by the Google CSS. It is not confirmed here.
- **Present in markup but not fetched by the page:**
  - the `og:image` URL `https://YOUR-USERNAME.github.io/...`
  - the SVG namespace `http://www.w3.org/2000/svg` inside the favicon data URI

### Heading outline (SOURCE)

No script adds or removes headings, so the markup gives the outline:

1. h1 "Hi, I'm Imtiyaaz"
2. h2 "Where & when I work"
3. h2 "Communication"
4. h2 "What you can expect from me"
5. h2 "Outside work"
6. h2 "My dislikes"

This is one h1 followed by five h2s. It still needs confirming in the accessibility tree.

### `<title>` (SOURCE)

```
Working with me — Imti
```

### Every `<meta>` (SOURCE, in document order)

| # | name / property / attribute | content |
| - | --- | --- |
| 1 | `charset` | `utf-8` |
| 2 | name `viewport` | `width=device-width, initial-scale=1` |
| 3 | property `og:title` | `Working with Imti` |
| 4 | property `og:description` | `A short guide to how I work, how I communicate, and how we'll get the best out of working together.` |
| 5 | property `og:type` | `website` |
| 6 | property `og:image` | `https://YOUR-USERNAME.github.io/my-user-manual/og-photo.jpg` |
| 7 | name `twitter:card` | `summary` |
| 8 | name `robots` | `noindex` |

### Favicon href (SOURCE)

The attribute value as authored. The parser decodes `&#129495;` to 🧗, so `getAttribute('href')` returns it with the 🧗 decoded:

```
data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><rect width=%22100%22 height=%22100%22 rx=%2220%22 fill=%22%2322567c%22/><text y=%2272%22 x=%2250%22 text-anchor=%22middle%22 font-size=%2260%22>&#129495;</text></svg>
```

### Avatar alt and title (SOURCE)

- alt: `Imtiyaaz`
- title: `Sometimes I climb things. Click enough and you'll see.`

### `strong` texts (SOURCE)

These are the expected results of `[...document.querySelectorAll('strong')].map(s=>s.textContent)`, in document order:

```
["Imti", "Cape Town, South Africa", "08:30 – 17:30 (SAST)", "Please don't schedule over my lunch break.", "Get straight to the point.", "prefer video on"]
```

### Console messages (SOURCE: JavaScript string literals as written, then decoded)

1. **Literal:** `'%c\u2713 All tests passing'`, with style `'color:#22a06b; font-weight:bold; font-size:14px;'`
   - **Decoded text:** `✓ All tests passing`
2. **Literal:** `'%cNice instincts, opening the console. You\u2019d fit right in.\nFound a bug on this page? Tell me, I\u2019m a QE, I can take it. \u2014 Imti\n\nPS: my avatar has a grip strength of 5 clicks.'`, with style `'color:#8aa0aa; font-size:12px;'`
   - **Decoded text** (the line breaks are real newlines):

```
Nice instincts, opening the console. You’d fit right in.
Found a bug on this page? Tell me, I’m a QE, I can take it. — Imti

PS: my avatar has a grip strength of 5 clicks.
```

### Design §11 check 2 content string (SOURCE derivation, NOT a browser capture)

I derived this by hand from the markup. It assumes:

- the light theme, so the toggle text is `☽` (U+263D);
- Lucide `<svg>` icons that contain no text;
- no climber element in the page;
- HTML comments, `script` and `style` excluded.

Because it is hand-derived, it is **not authoritative**. Replace it with the browser output from commit `5f281d3778` before using it as the R1.1/S8 baseline. Emoji code points, including any variation selectors, were not checked byte by byte.

```
Living doc · v1.1 · updated 20 Jul 2026 Working with me Hi, I'm Imtiyaaz Most people just call me Imti. A short guide to how I work, how I communicate, and how we'll get the best out of working together. Cape Town, South Africa 08:30 – 17:30 SAST Quality Engineering ⏰ Where & when I work Based in Cape Town, South Africa. Core hours are 08:30 – 17:30 (SAST). My day starts at 06:30 with a school run, then the gym until 08:15. I'm at my desk by 08:30, catching up on messages over breakfast, with deep work starting at 09:00. I'm offline by 17:30, that's dinner and family time. I don't check Slack / email / Teams outside working hours unless it's planned and temporary (e.g. a critical go-live). Please don't schedule over my lunch break. I take an hour to fetch my kid from school. The slot varies by day and is always on my calendar. Being the last one in the schoolyard, wondering if Dad forgot, is not a great feeling. 💬 Communication Get straight to the point. Greeting plus what you need, all in one message. No "hi… [waits]", please. I've been told my expression is very serious. I promise I'm not! Always happy to jump on a 1:1 call, work or non-work. I prefer video on (talking to a profile picture feels odd), but no stress if it’s not an option for you. In chats and long discussions I often go quiet to think. That's not disinterest, my contribution is still loading. For the same reason, surprise questions in large meetings aren't where I shine. A quick heads-up and I'll come prepared. Meetings I'm expected to actively participate in should have an agenda. Feedback is welcome. 1:1s or DM works best. 🤝 What you can expect from me Direct, honest answers. I'll tell you what I think, not what's comfortable. Considered responses over fast ones. If I say "let me think about it", I will come back to you. I'll flag early if something is at risk, rather than surprise you late. 🧗 Outside work You'll find me rock climbing (City Rock or outdoors), mountain biking, trail running, hiking, freediving / snorkelling, kickboxing, gaming, reading (hardcopy books) or travelling. Happy to talk about any of these, for far longer than you'd like. Rock climbing Mountain biking Trail running Freediving Kickboxing Reading 👎 My dislikes Being micromanaged. Being interrupted constantly, especially mid-answer to a question I was asked. Performative listening: waiting for your turn to speak instead of actually hearing me out. Being patronised or treated condescendingly. ☽
```

Note: the emoji spans have `aria-hidden` but are not removed by the snippet, so they appear in the string. The theme-toggle glyph also appears. Both versions of the page must be compared in the same theme.

### Known failures from spec "Context and evidence" (SOURCE, confirmed in current markup)

1. The hobbies/dislikes wrapper has inline `grid-template-columns:1fr 1fr` and no breakpoint, so it stays two columns at every width.
2. The only width media query is `@media(max-width:640px){.version-badge{...}}`.
3. The `livepulse` animation on `.version-badge .dot` is outside both `prefers-reduced-motion: reduce` blocks.
4. `.theme-toggle:hover{transform:scale(1.06);}` is outside the reduced-motion rules.
5. The avatar is `<img id="avatarEgg">` with a `click` listener only. It has no `tabindex` and no key handling, so a keyboard cannot reach it.
6. The theme toggle:
   - has a fixed `aria-label="Toggle dark mode"`, no `aria-pressed`, and no `type` attribute;
   - swaps its glyph with `innerHTML` (`&#9788;` or `&#9789;`).
7. `@import "./tokens/*.css"` (8 lines) comes after other rules, so browsers ignore it. Its comment says it is the "global stylesheet entry point".
8. `--font-mono` is `"JetBrains Mono", ui-monospace, "SF Mono", Menlo, monospace`, but the Google Fonts link loads only Lexend and Lora.
9. **Additional observation, not a spec item:** a saved `localStorage('theme')` value is applied without validation (`apply(saved || ...)`).

The rendering effect of items 1–4 (horizontal overflow at 360 px, animation running under emulated reduced motion) was **not observed in a browser**.

### My dislikes marker contrast (computed from token values, not measured on rendered pixels)

These use the WCAG 2.x relative-luminance formula. The marker is a Lucide `x` icon whose stroke is `currentColor` = `var(--slate-400)`, on a section background of `var(--card-bg)`.

| Theme | Marker | Background | Ratio | 3:1 non-text |
| --- | --- | --- | --- | --- |
| Light | `#94a3b8` | `#ffffff` | 2.56:1 | Fails |
| Dark | `#8195A6` | `#1A242E` | 5.08:1 | Passes |

Anti-aliasing of the 2 px stroke was not measured. A contrast checker in DevTools should confirm both figures.

## Verification (WI-8)

**Status: STATIC VERIFICATION ONLY. 0 FAIL after fix loop 1 (R5.4b re-checked 2026-12-02). All browser checks NOT VERIFIED.**

### Conditions

- **Page under test:** the current `index.html` in this worktree, after WI-2 to WI-7. It is read only and was not modified.
- **Browser:** none was launched.
- **Blocker (same as WI-1):** this run has no command execution. The first probe, `git --version`, was rejected with `"git --version" is not allowed in this run. Allowed: none`. Because of that, none of these could run:
  - checking out `5f281d3778`
  - `python3 -m http.server`
  - Chrome, DevTools, Lighthouse or `npx @axe-core/cli`
- **WI-1 baseline:** the browser values are still NOT CAPTURED. This run could not fill them in.
- **Method:** I read `index.html` in full and ran workspace regex searches over it. I computed contrast ratios with the WCAG 2.x relative-luminance formula from the token hex values. These are exact for the declared colours, but they are not measurements of rendered pixels.
- **Verdicts used:**
  - **PASS (source):** the markup, CSS or script satisfies the criterion as written.
  - **FAIL:** the source contradicts the criterion. Each FAIL names a line or selector and the owning WI.
  - **NOT VERIFIED:** needs a browser, or the baseline source at `5f281d3778`. No value is estimated.
  - **n/a:** the criterion is fully decided by source, so no browser step is needed.

### Static checks requested by the dispatch

| # | Check | Result | Evidence |
| - | --- | --- | --- |
| 1 | No `@import` | PASS (source) | Searching for `@import` matched nothing in `index.html`. |
| 2 | No JetBrains Mono | PASS (source) | Searching for `jetbrains` (case-insensitive) matched nothing. `--font-mono` is `ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace`. |
| 3 | No inline `style=""` attributes | PASS (source) | The only match for `style="` is the CSS comment on line 616. Script `style.setProperty` calls (`--i`, `--n`, `--p`) set custom properties at runtime and are not markup. |
| 4 | `data-deco` element count = 26 | PASS (source) | 1 bar (line 763), 1 summary (770), 5 pills (794, 814, 832, 848, 865) and 19 marks (797–801, 817–823, 835–837, 868–871). The comment on line 762 also contains the string, so `grep -c` would return 27 lines. |
| 5 | Every `data-deco` element has `aria-hidden` | PASS (source) | All 26 carry `aria-hidden="true"`. The summary tick span is a child of the hidden summary. |
| 6 | One h1, then five h2s in order | PASS (source) | h1 "Hi, I'm Imtiyaaz", then h2 `#s-where`, `#s-comms`, `#s-expect`, `#s-outside`, `#s-dislikes`. The text and order are the same as the baseline outline. |
| 7 | The 6 `strong` texts | PASS (source) | "Imti", "Cape Town, South Africa", "08:30 – 17:30 (SAST)", "Please don't schedule over my lunch break.", "Get straight to the point.", "prefer video on". Same order as the baseline. |
| 8 | Avatar `alt` and `title` | PASS (source) | `alt="Imtiyaaz"`, `title="Sometimes I climb things. Click enough and you'll see."`. Both are on the `<img>` inside `button#avatarEgg`. |
| 9 | `<title>` | PASS (source) | `Working with me — Imti` |
| 10 | Meta tags | PASS (source) | All 8 have the same name/property and content, in the same relative order as the baseline table. The OG and robots tags now come after `</style>` (lines 753–758). |
| 11 | Favicon | PASS (source) | Line 759 is byte-identical to the baseline `href`. |
| 12 | Console messages | PASS (source) | Both `console.log` literals and style strings are identical to the baseline literals. |
| 13 | All motion inside `no-preference` | PASS (source) | `livepulse` (540–543), toggle hover scale (607), section transition and hover lift, `stillload`, `climb` (688–699), and the run reveal (710–740, `screen and (prefers-reduced-motion: no-preference)`). The only transition outside these blocks is `transition:none` on `.run-progress` (684). |
| 14 | No colour literal defined in only one theme | NOT VERIFIED | See R2.6b. The new run-report tokens pass. The dark-only rule `html[data-theme="dark"] .theme-toggle{ background:#2E4157; border:2px solid #E2A33C; color:#F5CE6E }` can't be shown to pre-date Build without the `5f281d3778` source. |
| 15 | External origins limited to the baseline set | PASS (source) | `fonts.googleapis.com` (7, 8), `unpkg.com/lucide@0.469.0` (940), the og:image placeholder (756), and the SVG namespace inside the favicon (759). This is the same set as the WI-1 SOURCE list, with nothing new. |
| 16 | No `innerHTML` theme glyph write | PASS (source) | `innerHTML` doesn't appear anywhere in `index.html`. `apply()` uses `glyph.textContent = t === 'dark' ? '\u263C' : '\u263D'`. |
| 17 | Text-node comparison (design §11 check 2) | PASS (source) | Removing `[data-deco]`, `script` and `style` and collapsing whitespace gives exactly the WI-1 SOURCE string, in the light theme with toggle glyph ☽. Characters checked: `&middot;` kept in the badge, en dashes in the chip and `strong`, the curly `’` in "it’s", `&amp;` in the h2, `…` in "hi… [waits]", and the emoji spans ⏰ 💬 🤝 🧗 👎. Emoji variation selectors were not checked byte by byte. |

### Scenarios S1–S8

| Scenario | Source | Browser | Evidence |
| --- | --- | --- | --- |
| S1 First read on desktop | PASS (source) | NOT VERIFIED | The summary text "5 suites · passed" is static (770), and no rule in the run block targets `.run-summary`. The head arm script (line 15) adds `run-armed` before first paint. The observer's initial callback marks in-view suites `done`. Where & when has 5 markers: the last starts at 480 ms and ends at 680 ms, and the pill flips at 700 ms (< 1.5 s). Not done: Performance timing in the light theme. Note: the hero h1 contrast FAIL (R5.4b) applies to this scenario's light theme. |
| S2 Scrolling down the page | PASS (source) | NOT VERIFIED | The callback calls `io.unobserve(e.target)` before `dataset.run = 'done'`, so the run can't replay. `--i` = DOM index 0–6 on the 7 Communication markers. The last ends at 920 ms and the pill flips at 940 ms. The bar uses a passive `scroll` listener with rAF. Not done: scroll test, no-replay check, bar advancing. |
| S3 Reduced motion | PASS (source) | NOT VERIFIED | `run-armed` is added only if `prefers-reduced-motion: no-preference` matches (line 15), and the pending CSS is gated by the same media query (710). The dot pulse (540–543), toggle scale (607) and hover lift (688–699) are all gated. The reduce block (701–704) keeps the spinner at .35 and sets the climber to `display:none`. Not done: DevTools Rendering emulation. |
| S4 Phone at 360 px | PASS (source) | NOT VERIFIED | `.split` is `grid-template-columns:1fr`, with `1fr 1fr` only at `min-width:640px`. The `max-width:640px` block sets padding, a 64 px avatar, the h1 `clamp`, and `overflow-wrap:anywhere` on names and list text. `.hero__runbar` (the badge) is the first child of `header.hero` and isn't absolutely positioned. Not done: `scrollWidth === 360` in both themes, and the visual order. |
| S5 Keyboard user | PASS (source) | NOT VERIFIED | Avatar is `<button type="button" class="avatar-btn" id="avatarEgg">`, so Enter and Space each fire one native click. The toggle is a `<button type="button" aria-label="Dark mode" aria-pressed>`. Focus styles: `:focus-visible{outline:3px solid var(--focus-ring)}` and `.hero :focus-visible{outline-color:var(--focus-ring-on-hero)}`. The climber is hidden under reduce. Not done: Tab order, visible ring, Enter ×5, and the VoiceOver/NVDA "pressed" announcement. |
| S6 Dark theme | PASS (source) | NOT VERIFIED | With nothing saved (or an invalid value), `apply(matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light')` sets `aria-pressed="true"`. Computed dark ratios are under R5.4a. Not done: dark emulation, and rendered contrast of the pills, ticks, guards and summary. |
| S7 Script failure | PASS (source) | NOT VERIFIED | Four fallback paths: (1) JavaScript off: no `run-armed`, so the CSS default is the final PASS state and the bar stays `display:none`. (2) `IntersectionObserver` missing: the arm script doesn't add `run-armed`. (3) A throw in the run engine: `catch` removes `run-armed`. (4) A parse failure in the engine: `data-run-ready` is never set, so the `DOMContentLoaded` handler removes `run-armed`. The markers and pills are pure CSS, so blocking unpkg loses only the chip and callout icons. Not done: all four browser runs. |
| S8 Content check | PASS (source) | NOT VERIFIED | See static check 17. Not done: running the snippet in a browser on both `5f281d3778` and the current file. The WI-1 string is hand-derived, so it isn't authoritative. |

### Requirements (plan §4b rows, by sub-requirement)

| Req | Source | Browser | Evidence |
| --- | --- | --- | --- |
| R1.1 Visible text unchanged | PASS (source) | NOT VERIFIED | Static checks 7 and 17. |
| R1.2 Section order | PASS (source) | n/a | Hero, Where & when, Communication, What you can expect, then `.split` holding Outside work and My dislikes. |
| R1.3 alt/title, `<title>`, meta, favicon, console | PASS (source) | n/a | Static checks 8–12. |
| R1.4 Shared decorative marker | PASS (source) | n/a | The comment on line 762 documents `data-deco`. All 26 decorative elements carry it (static checks 4 and 5). |
| R2.1 Suite cards with pill beside h2 | PASS (source) | NOT VERIFIED | 5 × `section.suite` with `aria-labelledby` pointing at the h2 ids. `.pill` is in `.suite__head` after the h2, and the h2 text and level are unchanged. Not done: visual check in both themes. |
| R2.2 Pass ticks and guard markers, not announced | PASS (source) | NOT VERIFIED | 15 `mark--pass` and 4 `mark--guard`, all empty and `aria-hidden`. The remaining Lucide icons are `map-pin`, `clock`, `badge-check` and `heart`; the list `check` and `x` icons are gone. Not done: visual check. |
| R2.3 Outside work pill only | PASS (source) | n/a | `#s-outside` has a pill but no `ul`. The paragraph and the 6 `.tag` chips are unchanged. |
| R2.4 Only the permitted labels, mono, hidden | PASS (source) | n/a | The only added text is RUNNING, PASS and "5 suites · passed". `.pill` and `.run-summary` use `var(--font-mono)`, and all are `aria-hidden`. Each state has an icon: a CSS check for PASS and a dashed ring for RUNNING. |
| R2.5 Hero items stay | PASS (source) | n/a | Badge, `.dot`, 3 chips, avatar, eyebrow, h1, aka line and tagline are all present in `header.hero`. |
| R2.6a New run-report tokens in both themes | PASS (source) | n/a | `--run-pass`, `--run-ink`, `--run-pending`, `--run-guard`, `--pill-pass-*`, `--pill-run-fg`, `--live` and `--run-progress` are each set in both `:root` and `html[data-theme="dark"]`. `--focus-ring` resolves through `--ee-blue-600`, which the dark block overrides. Observation: `--focus-ring-on-hero:#fff` is declared only in `:root`. The dark theme inherits it, so the value is the same in both themes (matches design §6.1), but it's not literally declared in both blocks as R2.6 states. Reviewer's call. |
| R2.6b No dark-only hard-coded colour added | NOT VERIFIED | n/a | The dark-only literals in `html[data-theme="dark"] .theme-toggle` (`#2E4157`, `#E2A33C`, `#F5CE6E`) and the dark token block may pre-date Build. No WI report says it added them. Checking needs `git show 5f281d3778:index.html`, which this run couldn't execute. |
| R3.1 Once per section, in order, in-view on load | PASS (source) | NOT VERIFIED | `unobserve` before `data-run`. The stagger is `--i * 120ms` in DOM order. The pill delay is `--n * 120ms + 100ms`, which lands after the last marker ends at `n*120 + 80` ms. |
| R3.2 ≤ 1.5 s per section, ≤ 300 ms per marker | PASS (source) | NOT VERIFIED | `transition-duration:200ms`. The worst case is Communication: 940 ms pill flip and 200 ms strip, finishing at about 1.14 s after the observer fires. Not done: Performance panel. |
| R3.3 Text never moves, hides or fades | PASS (source) | NOT VERIFIED | The run block (710–740) changes only `.mark` and its pseudo-elements, `.pill__state` visibility, and the suite's `border-left-color`. Both pill states share one grid cell, so there's no layout shift. The existing hover lift moves the whole card, but R4.2 keeps it and it isn't part of the reveal. Not done: visual and CLS check. |
| R3.4 Pending is neutral, not a cross | PASS (source) | n/a | Pending marker: `background-color:transparent; border-style:dashed; border-color:var(--run-pending)` (slate). The `::before` and `::after` glyphs are `opacity:0`, which hides the guard cross too. No red token is used. |
| R3.5 Fallback to final state | PASS (source) | NOT VERIFIED | See S7. |
| R3.6 Hero summary "passed" from load | PASS (source) | n/a | Static text at line 770, and no pending rule targets it. |
| R4.1 Nothing moves under reduce; all PASS | PASS (source) | NOT VERIFIED | See S3 and static check 13. |
| R4.2 Existing reduced-motion behaviour kept | PASS (source) | NOT VERIFIED | The hover lift is only under `no-preference`. The reduce block keeps the spinner at `.35` and the climber at `display:none`. |
| R4.3 Bar tracks scroll with no easing | PASS (source) | NOT VERIFIED | `.run-progress{transition:none}` (684). The bar script runs outside `runEngine` and doesn't check `run-armed`. |
| R5.1 Avatar keyboard egg, name includes Imtiyaaz | PASS (source) | NOT VERIFIED | Native `<button>` wrapping an `<img alt="Imtiyaaz">`, so the accessible name is "Imtiyaaz". The click listener is attached to `#avatarEgg`, which is the button. |
| R5.2 Toggle exposes pressed state | PASS (source) | NOT VERIFIED | Constant `aria-label="Dark mode"`. `apply()` sets `aria-pressed` to `String(t === 'dark')` on load and on every click. A saved value is used only if it is exactly `dark` or `light`. Not done: screen reader announcement. |
| R5.3 Focus ring ≥ 3:1 in both themes | PASS (source) | NOT VERIFIED | Computed ratios: light `#1378ae` on `#f1f5f9` 4.44 and on `#fff` 4.85; dark `#7FB3E0` on `#0F171E` 8.18 and on `#1A242E` 7.06; `#fff` on hero `#22567c` 7.8 and on `#24425E` 10.4. Not done: whether the ring is visible on screen. |
| R5.4a Contrast of new pills, labels and markers | PASS (source) | NOT VERIFIED | Computed (light / dark): PASS pill text 6.83 / ≈10.6; RUNNING text 7.58 / ≈10; run summary 6.16 / ≈8.0; pass marker 5.01 / ≈9; check stroke in the fill 5.01 / ≈9; guard 7.58 / ≈10; pending ring 4.76 / 5.08; hero summary tick 4.48 / 5.98. These agree with the WI-5 builder's figures. Not done: rendered-pixel measurement. |
| R5.4b Existing hero h1 contrast, light theme | PASS (source), fix loop 1 | NOT VERIFIED | **Re-check 2026-12-02:** `.hero__title` now sets `color:#fff` (line 626). That gives 7.81:1 on light hero `#22567c` and 10.42:1 on dark hero `#24425E`. Every other hero text element also passes; see "Re-check (fix loop 1)". **Original finding (superseded):** `.hero__title` set no colour. The Kuat base rule `h1, h2, h3, h4, h5, h6 { color: var(--foreground) }` beats inheritance from `.hero{color:#fff}`. In the light theme `--foreground` is `var(--slate-950)` = `#020617`, so the h1 "Hi, I'm Imtiyaaz" is `#020617` on hero `#22567c`: **2.58:1**, below the 3:1 minimum for large text (34 px). The dark theme is fine, because `--foreground` is `#E8EDF2` there. **Owner: WI-2**, which created `.hero__title` when extracting inline styles. I couldn't check whether the original inline h1 style had `color:#fff` (it would be a WI-2 regression) or not (a pre-existing defect that still fails R5.4). Proposed fix for the builder: add `color:#fff` (or `inherit`) to `.hero__title`. This needs a browser confirmation after the fix. |
| R5.5 One h1, then five h2s | PASS (source) | NOT VERIFIED | Static check 6. Not done: accessibility tree or axe. |
| R6.1 Bar fills 0→100% with scroll | PASS (source) | NOT VERIFIED | `p = scrollY / (scrollHeight − innerHeight)`, clamped to 0–1 with NaN mapped to 0. A page that can't scroll gives 1. Drawn with `transform:scaleX(var(--p,0))`, `transform-origin:0 50%`. |
| R6.2 No text, hidden from AT, not interactive, never covers content | PASS (source) | NOT VERIFIED | Empty `div`, `aria-hidden="true"`, `pointer-events:none`, 3 px tall at z-index 40. At rest it sits over the top padding: 56 px, or 32 px at ≤ 640 px (A4). Not done: visual check at 360 and 1280 px, and the accessibility tree. |
| R7.1 No horizontal scroll at 360 px | PASS (source) | NOT VERIFIED | The rules are present (S4). Not done: `scrollWidth` in both themes. |
| R7.2 Stack below 640 px | PASS (source) | NOT VERIFIED | `.split` breakpoint. Outside work comes first in the DOM, so it sits above My dislikes. |
| R7.3 Toggle doesn't trap text at 360 px | PASS (source) | NOT VERIFIED | `.page` bottom padding is 96 px at ≤ 640 px, more than the toggle's 66 px footprint (`bottom:22px` + 44 px). |
| R8.1 `@import` block removed | PASS (source) | n/a | Static check 1. The "global stylesheet entry point" comment is also gone. |
| R8.2 No new requests or origins | PASS (source) | NOT VERIFIED | Static checks 2 and 15. No `@font-face`, and the Google Fonts URL is unchanged. Not done: Network panel. |
| R9.1 Theme saved and restored, system fallback | PASS (source) | NOT VERIFIED | Saved to `localStorage`, and a reload applies a valid saved value. Observation: `apply()` also saves on load (existing behaviour), so after the first visit the page follows the saved value rather than the system preference. Clear `localStorage` before any "nothing saved" check. |
| R9.2 Egg unchanged for mouse | PASS (source) | NOT VERIFIED | Same counter: a 3 s rolling reset, 5 clicks, one climber at a time, removed after 6.5 s. Comparing the listener byte for byte with `5f281d3778` needs git. |
| R9.3 Spinner after "still loading" | PASS (source) | n/a | `.still-loading` is inline at the end of Communication item 4. |
| R9.4 Badge and live dot kept | PASS (source) | n/a | `.version-badge` and `.dot` are in `.hero__runbar`. |
| R9.5 Lucide icons render | PASS (source) | NOT VERIFIED | The script is unchanged (940), and the poll script and the 4 `data-lucide` icons are still present. Not done: icons rendering. |
| R9.6 One hand-editable file, no build | PASS (source) | n/a | The repo root still holds only `index.html`, `og-photo.jpg` and `docs/`. No tooling was added. |

### Success measures (browser)

| Measure | Result | Reason |
| --- | --- | --- |
| Lighthouse Accessibility ≥ baseline, both themes | NOT VERIFIED | No browser, and the baseline was never captured. Expect a contrast finding on the light-theme h1 (R5.4b). |
| axe: no new violations | NOT VERIFIED | `npx @axe-core/cli` isn't allowed and there's no DevTools. The baseline was not captured. |
| Network origins only `fonts.googleapis.com`, `fonts.gstatic.com`, `unpkg.com`; no mono font | NOT VERIFIED | No browser. The markup-level check passes (static check 15). |
| Load time within ~10% of baseline | NOT VERIFIED | No browser. The baseline was not captured. |

### Re-check (fix loop 1), 2026-12-02

**Trigger:** FAIL R5.4b (owner WI-2). The UX/UI Designer added `color:#fff` to `.hero__title`. This was a CSS-only change.

**Conditions:** the same as the main run. No browser or shell was available, and `index.html` was read only. I read the file in full again and recomputed the ratios by hand with the WCAG 2.x relative-luminance formula. For translucent colours, I composited each fill in sRGB over the colour beneath it, the way browsers do. These figures are exact for the declared colours, but they are not measurements of rendered pixels.

**Result: R5.4b PASS (source).** The browser measurement stays NOT VERIFIED.

#### 1. Cascade: `.hero__title` resolves to `#fff` in both themes

- Line 626 reads `.hero__title{ margin:0; font-size:34px; font-weight:600; letter-spacing:-1px; line-height:1.1; color:#fff; }`.
- The competing rule is the Kuat base rule `h1, h2, h3, h4, h5, h6 { color: var(--foreground) }` at line 406. Its specificity is (0,0,1), lower than the class selector's (0,1,0), and it also comes earlier in the file. The class wins either way.
- The only other `.hero__title` rule is at line 748, inside `@media (max-width:640px)`. It sets only `font-size:clamp(26px, 7vw, 34px)`.
- No `html[data-theme="dark"]` or `.dark` rule targets `h1` or `.hero__title`. Those blocks only redefine custom properties, and `#fff` is a literal, so no theme override can reach it.
- No `!important` declaration appears in the file.
- In both themes, the h1 `color` is a literal `#fff` and the hero background is `var(--tech-blue-500)`, which is `#22567c` in light and `#24425E` in dark.

#### 2. Recomputed ratios for every text element in `header.hero`

Thresholds: 4.5:1 for normal text and 3:1 for large text (24 px or more, or 18.66 px or more in bold), plus 3:1 for non-text graphics.

| Element | Foreground (light / dark) | Background (light / dark) | Size class | Light | Dark | Builder | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| h1 `.hero__title` | `#fff` / `#fff` | `#22567c` / `#24425E` | Large: 34 px at 600, `clamp(26px…)` at ≤ 640 px, never below 24 px | 7.81 | 10.42 | 7.81 / 10.42 | PASS |
| `.eyebrow` | `--tech-blue-100`: `#bdcfdc` / `#9FB8CC` | hero | Normal: 12 px at 600 | 4.88 | 5.06 | 4.88 / 5.06 | PASS, smallest margin in the hero |
| `.hero__aka` | `--tech-blue-100`: `#bdcfdc` / `#9FB8CC` | hero | Normal: 17 px | 4.88 | 5.06 | 4.88 / 5.06 | PASS |
| `.hero__aka strong` | `#fff` | hero | Normal: 17 px at 600 | 7.81 | 10.42 | 7.81 / 10.42 | PASS |
| `.tagline` | `--tech-blue-50`: `#e8eef3` / `#C9D8E4` | hero | Normal: 18 px regular italic | 6.67 | 7.16 | 6.67 / 7.16 | PASS |
| `.run-summary` text | `rgba(255,255,255,.85)`, composited to ≈`#DEE6EB` / ≈`#DEE3E7` | hero | Normal: 12.5 px at 500 | 6.16 | 8.04 | 6.17 / 8.04 | PASS. The 0.01 light-theme difference is rounding in the composite. |
| `.version-badge` text | `rgba(255,255,255,.85)` over the badge fill, ≈`#E1E8ED` / ≈`#E1E5E9` | `rgba(255,255,255,.10)` over hero, ≈`#386789` / ≈`#3A556E` | Normal: 12.5 px at 500 | 4.90 | 6.17 | 4.90 / 6.17 | PASS |
| `.chip` text (3 chips) | `#fff`, inherited from `.hero` because `span` gets no base heading rule | `rgba(255,255,255,.12)` over hero, ≈`#3D6A8C` / ≈`#3E5971` | Normal: 13.5 px at 500 | 5.76 | 7.33 | 5.76 / 7.33 | PASS |
| Chip Lucide icons (non-text) | stroke `currentColor` = `#fff` | chip fill | 3:1 | 5.76 | 7.33 | — | PASS |
| `.run-summary__tick` (non-text) | — | — | 3:1 | 4.48 | 5.98 | — | PASS, already under R5.4a and unchanged |

The avatar, the `.dot` and the hidden tick glyph carry no text. The theme toggle is fixed to the viewport and sits outside `header.hero`. All my figures match the builder's figures to within 0.01.

#### 3. Content and markup unaffected

- The change is a single declaration inside `<style>`. Static check 17 strips `style`, so CSS cannot change its output.
- The hero markup is unchanged in the source I read. Line 777 is `<h1 class="hero__title">Hi, I'm Imtiyaaz</h1>`. The eyebrow, aka line with `<strong>Imti</strong>`, tagline, badge, run summary and 3 chips all still match the WI-1 SOURCE string and static checks 6–8 and 17.
- Limit: without git I could not diff the file against its state before the fix. Instead I re-read the whole file and compared it against the strings recorded above.
- S8 and R1.1 stay PASS (source). Their browser lines stay NOT VERIFIED.

#### 4. Side effect and stale notes

- **Side effect:** the dark-theme h1 changes from `#E8EDF2` to `#fff`, and its contrast rises from about 9.0 to 10.42:1. This fits design §5.1 (the hero stays dark in both themes, and white text is used for the hero `strong`). It does not affect R2.6b, because the literal applies in both themes and is not a dark-only colour.
- **Superseded notes:** the R5.4b remark in the S1 row and the "expect a contrast finding" remark in the Lighthouse success measure were written before the fix. They no longer apply.
- **No longer needed:** the R5.4b provenance question in "Still needed" item 11 (WI-2 regression or pre-existing defect) no longer affects the verdict.

**Still NOT VERIFIED:** rendered-pixel contrast of the hero in Chrome DevTools, in both themes and at 360 px and 1280 px. This includes the eyebrow and aka line at 4.88:1, which have the smallest margin.

### Tally

*Updated 2026-12-02 after fix loop 1. The previous figures were PASS 61, FAIL 1 (R5.4b) and NOT VERIFIED 39.*

- **PASS:** 62 (16 static checks, 8 scenario source lines, 38 requirement source lines)
- **FAIL:** 0
- **NOT VERIFIED:** 39 (1 static check, 8 scenario browser lines, 1 requirement source line (R2.6b), 25 requirement browser lines including R5.4b, 4 success measures)

### Still needed in a browser (Chrome, both themes)

1. WI-1 baseline on `5f281d3778`, served separately (for example on port 8001): Lighthouse, axe, origins, DOMContentLoaded and load times, the check 2 string, and `scrollWidth` at 360 px.
2. S1 and S2 timing in the Performance panel, the no-replay check, and the bar advancing.
3. S3 with reduced motion emulated.
4. S4: `scrollWidth === 360` and the stacking order.
5. S5: keyboard pass and the VoiceOver or NVDA announcement.
6. S6: dark emulation with `localStorage` cleared, plus rendered contrast.
7. S7: JavaScript off, `IntersectionObserver` deleted, an injected throw, and unpkg blocked.
8. S8: the snippet run on both versions.
9. R6.2 at rest and the accessibility tree.
10. Lighthouse, axe, Network and load time against the baseline.
11. A `git show 5f281d3778:index.html` diff for R2.6b, R5.4b provenance and the R9.2 listener.

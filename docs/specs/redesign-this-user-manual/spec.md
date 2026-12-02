Status: approved

# Spec: Redesign this user manual

## Summary

Restyle the single-page "Working with me" manual (`index.html`) as a **test-run report**, following Option A in the brief:

- The hero becomes a run summary.
- Each content section becomes a test-suite card with a status pill.
- List markers become pass ticks. They change once from "pending" to "passed" when the section first scrolls into view.

Every content string stays word for word. The redesign also fixes five problems already on the page: the narrow-screen layout, gaps in reduced-motion support, keyboard access, the dead `@import` block, and the unloaded mono font.

**Business outcome.** The requester (Imti, Quality Engineering) is happy to share a page that reflects their QA identity. Colleagues can still read it quickly on any device, in either theme, with any input method.

## Context and evidence

- **No AGENTS.md, `.github/factory/pack.md` or `.github/factory/handoffs.md` exist.** The repo root holds only `index.html`, `og-photo.jpg` and `docs/`. With no pack, there are no listed absent capabilities to check against. This spec follows the brief's section order, and the scenarios use plain Given/When/Then because there is no user-journey source to copy.
- **I checked the brief's claims in `index.html`. All of them hold:**
  - Inline `grid-template-columns:1fr 1fr` on the hobbies/dislikes wrapper, with no breakpoint (line ~672).
  - The only width media query is for `.version-badge` (line 533).
  - The `livepulse` animation on `.version-badge .dot` is outside both `prefers-reduced-motion` blocks (lines 528–532 vs 578–580 and 589).
  - The avatar is an `<img id="avatarEgg">` with only a click listener. It has no tabindex and no key handling.
  - The theme toggle has a fixed `aria-label="Toggle dark mode"`, no `aria-pressed`, and only swaps the ☽/☼ glyph.
  - `@import "./tokens/*.css"` sits at lines 515–522, after other rules, so browsers ignore it.
  - `--font-mono` names JetBrains Mono (line 275), but the Google Fonts link loads only Lexend and Lora.
- **New finding not in the brief:** `.theme-toggle:hover{transform:scale(1.06)}` is also outside the reduced-motion rules.
- **Content inventory (frozen):**
  - **Hero:**
    - Version badge "Living doc · v1.1 · updated 20 Jul 2026".
    - Eyebrow "Working with me", the h1 "Hi, I'm Imtiyaaz", "Most people just call me Imti."
    - Lora italic tagline.
    - Chips "Cape Town, South Africa", "08:30 – 17:30 SAST", "Quality Engineering".
    - Avatar with alt "Imtiyaaz" and title "Sometimes I climb things. Click enough and you'll see."
  - **Where & when I work:** 5 list items and the lunch-break callout.
  - **Communication:** 7 list items. The 4th contains the `.still-loading` spinner.
  - **What you can expect from me:** 3 list items.
  - **Outside work:** 1 paragraph and 6 chips. There is no list.
  - **My dislikes:** 4 list items.
  - **Total:** 5 content sections and 19 list items.
- **Behaviour to keep:**
  - **Theme handling:** the toggle saves to `localStorage('theme')` and falls back to `prefers-color-scheme`. Dark mode works by overriding tokens under `html[data-theme="dark"]`.
  - **Climber egg:** 5 clicks within a 3-second rolling window, with a single climber at a time. It is hidden under reduced motion.
  - **Two console messages:** "✓ All tests passing" and the bug-report invitation.
  - **Head:** favicon SVG data URI, OG and Twitter meta tags, and `robots noindex`.
  - **External resources:** Lucide 0.469.0 from unpkg and Google Fonts.
- **Unverified:**
  - Hosting (assumed to be a static site, probably GitHub Pages).
  - Real reader devices.
  - Current Lighthouse or axe scores. No baseline has been taken yet, and the Build stage must take one before changing anything (see Success measures).

## Users

- **Reader:** a colleague or new teammate opening a shared link on desktop or phone, in light or dark theme. They may use a keyboard or screen reader, or have reduced motion turned on.
- **Owner/maintainer:** the requester, who edits one HTML file by hand.
- No admins, support staff or other actors exist.

## Scope

**In scope**
- Visual redesign of `index.html` only, using the existing Kuat tokens in both themes.
- Run-summary hero, suite cards with status pills, and pass-tick markers.
- A one-time reveal animation for each section.
- A decorative run-progress bar.
- Fixes for the five problems listed in the brief, plus the toggle hover scale.

**Out of scope**
- Any copy, order or fact changes, including the version number and date (see Q3).
- Fixing the `og:image` placeholder, replacing the avatar or slimming its base64 data.
- Analytics, a build step, a framework, or splitting into multiple files.
- New third-party requests.
- The possible light-theme flash before the theme script runs (unverified, existing behaviour).

## Open questions (answered on the requester's behalf for gate A)

1. **May headings or labels gain QA wording, or must every visible string stay exactly as today?**
   **Proposed answer:** Allow only the fixed set of decorative labels in R2.4. Leave every existing string and every h1/h2 untouched. Do not add the `describe("…")` sub-label.
   *Reason:* a small, listed set gives the QA identity without touching the content the requester froze. A `describe()` line would repeat each heading and add clutter.

2. **Should Equal Experts / Kuat branding stay the base look?**
   **Proposed answer:** Yes. New styles build on the existing Kuat tokens, Lexend and Lora, and keep Tech Blue as the hero colour.
   *Reason:* the tokens are already in the file, dark mode depends on them, and nothing in the request asks to drop the brand.

3. **Should the version badge move to v1.2 with a new "updated" date when this ships?**
   **Proposed answer:** No. Keep "v1.1 · updated 20 Jul 2026" exactly as it is. The requester can change it by hand at gate B if they want to.
   *Reason:* the brief freezes content and lists the version and date as out of scope unless the requester asks.

4. **Should "My dislikes" get its own visual treatment?**
   **Proposed answer:** Yes. Its items use a "guard" marker: a neutral cross, styled like a negative assertion, in the same visual family as the pass ticks. Its suite pill still shows a passing state. There is no red "failed" or "expected to fail" wording.
   *Reason:* the page already marks dislikes with a slate-400 ✕. A guard style keeps that meaning, and failure styling could read as hostile.

5. **Monospace: load JetBrains Mono or not?** *(new)*
   **Proposed answer:** Don't load it. Decorative labels use a system monospace stack, and JetBrains Mono is removed from `--font-mono` (or left as a local-only first choice, never fetched).
   *Reason:* the brief forbids new external dependencies, and system mono is enough for short labels.

6. **Include the scroll "run progress" bar?** *(new)*
   **Proposed answer:** Yes, as a Should. It is a thin bar with no text, decorative and hidden from assistive technology.
   *Reason:* it adds a clear "test run" feel at almost no reading cost. It can be dropped at gate B without affecting anything else.

## Requirements and acceptance criteria

Priority uses MoSCoW. "Proposed" means new behaviour; "Keep" means existing behaviour that must not regress.

### R1 Content preserved (Must, Keep)

1. With every decorative element from R2.4 removed, the visible text of the page after the redesign matches the current page character for character. This covers:
   - The hero, all 5 section headings, all 19 list items, the callout, the Outside-work paragraph and the 6 chips.
   - Text emphasis: `<strong>` stays on the same phrases.
2. Section order is unchanged: Hero → Where & when I work → Communication → What you can expect from me → Outside work → My dislikes.
3. The avatar alt ("Imtiyaaz") and title text, the `<title>`, all meta tags, the favicon and both console messages are unchanged.
4. Every decorative label added by the redesign can be found by one shared, documented marker, so the R1.1 comparison can be repeated.

### R2 Test-report presentation (Must, Proposed)

1. **Suite cards:** each of the 5 content sections is shown as a test-suite card with a status pill next to its heading. The heading text and its h2 level do not change.
2. **Markers:**
   - In Where & when, Communication and What you can expect, the current dot or check markers become pass-tick markers.
   - In My dislikes, the markers become guard markers (Q4).
   - Markers are decorative and are not announced by screen readers.
3. **Outside work:** this section has no list, so it shows only the suite-level pill. Its paragraph and chips keep their content. The chips may be restyled.
4. **Permitted decorative labels.** Only these may be added. All are hidden from assistive technology and set in the system monospace stack (Q5):
   - Each section's status pill: "PASS" when final and "RUNNING" while pending. The pill also uses colour and an icon, so state never relies on colour alone.
   - A hero run summary: "5 suites · passed".
5. **Hero:** the existing badge, live dot, chips, avatar and copy all stay visible in the hero.
6. **Colours:** new colours come from existing Kuat tokens, or from new tokens defined for both `:root` and `html[data-theme="dark"]`. No new hard-coded colour may appear in only one theme.

### R3 Reveal animation (Must, Proposed)

1. **Trigger:** when a section first enters the viewport, its markers change from pending to final, one after another, top to bottom. Then its pill changes from RUNNING to PASS.
   - This happens at most once per section per page load. Scrolling away and back does not replay it.
   - Sections already in view on load animate straight after load.
2. **Pacing:** each section's sequence finishes within 1.5 s of the section entering view. No single marker transition lasts longer than 300 ms.
3. **Text never moves or hides:** all text is fully visible and readable from first paint. Text never fades, types out, slides or reflows. Only markers, pills and the hero summary animate.
4. **Pending state:** pending markers must not look like failures. They are neutral (not red) and clearly different from a cross.
5. **Fallback:** if JavaScript fails or the in-view detection is unavailable, every section shows its final state (PASS and ticks).
6. **Hero summary:** the run summary reads "passed" from page load. It does not count down or wait for scrolling.

### R4 Reduced motion (Must)

1. With `prefers-reduced-motion: reduce`:
   - No element moves, scales, rotates, pulses or fades. This includes the `livepulse` dot, which becomes static, and the theme-toggle hover scale. Today neither is covered.
   - Every section shows its final PASS state on load.
2. Existing reduced-motion behaviour is kept:
   - Section hover lift is off.
   - The spinner is static at reduced opacity.
   - The climber egg does not appear.
3. Under reduced motion, the progress bar (R6) may still reflect scroll position, but without any transition easing.

### R5 Accessibility (Must)

1. **Avatar egg:**
   - The avatar can be reached with Tab and triggered with Enter or Space.
   - Each activation counts as one click toward the existing rule (5 clicks within the 3-second rolling window).
   - Its accessible name includes "Imtiyaaz".
   - Mouse behaviour is unchanged.
2. **Theme toggle:**
   - It exposes its state: `aria-pressed` is true when dark mode is on.
   - Its accessible name stays constant and describes dark mode.
   - The state is correct on load (saved choice or system preference) and after each toggle.
3. **Focus:** every interactive element shows a visible focus indicator with at least 3:1 contrast in both themes.
4. **Contrast:**
   - Text meets WCAG AA: 4.5:1 for normal text and 3:1 for large text, in both themes. This includes the new pills and labels.
   - Pill and marker graphics meet 3:1 against their background.
5. **Headings:** the outline stays one h1 followed by five h2s, in order.

### R6 Run-progress bar (Should, Proposed)

1. A thin bar fixed to the top edge of the page fills from 0% to 100% as the reader scrolls from top to bottom.
2. It has no text, is hidden from assistive technology, cannot be interacted with, and never covers content.

### R7 Responsive layout (Must)

1. At a 360px-wide viewport, the page has no horizontal scrolling in either theme, and all content shows as a single column.
2. Below 640px wide (the page's existing breakpoint), Outside work and My dislikes stack vertically. At 640px and wider they may sit side by side.
3. At 360px, the theme toggle does not cover the end of any text that can't be scrolled clear of it.

### R8 Clean-up (Must)

1. The dead `@import "./tokens/*.css"` block and its comment are removed. Rendering stays the same apart from the intended redesign.
2. The page makes no network request for JetBrains Mono or any other new font, script or stylesheet. External origins stay limited to unpkg (Lucide 0.469.0) and Google Fonts (Lexend and Lora).

### R9 Existing behaviour kept (Must, Keep)

1. **Theme toggle:** it switches themes and saves the choice, and a reload restores it. With nothing saved, the page follows `prefers-color-scheme`.
2. **Climber egg:** it works exactly as before for mouse users.
3. **Spinner:** it still follows "my contribution is still loading".
4. **Living-doc badge:** the badge and its live dot are kept.
5. **Lucide icons:** they still render, including the hero chip and callout icons.
6. **The file stays maintainable:** it remains one hand-editable HTML file with no build step.

## Scenarios

**S1. First read on desktop**
- **Given** a reader with default motion settings opens the page in light theme,
- **when** the page loads,
- **then** all text is readable at once, the hero shows "5 suites · passed", and the "Where & when I work" card runs its ticks and shows PASS within 1.5 s.

**S2. Scrolling down the page**
- **Given** a reader is scrolling down,
- **when** "Communication" enters view,
- **then** its 7 markers tick in order, its pill turns PASS and the progress bar advances.
- **When** they scroll back up and down again,
- **then** nothing replays.

**S3. Reduced motion**
- **Given** the operating system has reduce motion turned on,
- **when** the page loads,
- **then** every section already shows PASS with final markers, the live dot is static, and nothing moves on hover or scroll.

**S4. Phone**
- **Given** a 360px-wide viewport,
- **when** the reader scrolls the whole page,
- **then** there is no horizontal scroll, Outside work appears above My dislikes in one column, and the badge sits above the hero content.

**S5. Keyboard user**
- **Given** a keyboard-only reader,
- **when** they Tab through the page,
- **then** focus visibly reaches the avatar and the theme toggle.
- **When** they press Enter 5 times on the avatar within 3 s,
- **then** the climber appears (unless reduced motion is on).
- **When** they press Space on the toggle,
- **then** the theme switches and a screen reader announces the new pressed state.

**S6. Dark theme**
- **Given** the reader's system prefers dark and no theme is saved,
- **when** the page loads,
- **then** the dark theme applies, the toggle reports pressed, and all pills, ticks, guard markers and labels meet the contrast rules in R5.4.

**S7. Script failure**
- **Given** the inline script or in-view detection fails,
- **when** the page renders,
- **then** every section shows PASS with final markers and all content is readable.

**S8. Content check**
- **Given** the shipped page and the current page,
- **when** the elements carrying the decorative marker (R1.4) are removed and the visible text is compared,
- **then** the two match exactly.

## Success measures

- **Main measure:** the requester approves the design at gate B as "better" and "QA-related".
- **R1.1 content comparison** passes. This is the content-unchanged check.
- **No new accessibility failures:**
  - Lighthouse or axe accessibility results are no worse than a baseline taken on the current page before Build changes anything.
  - Contrast passes in both themes.
- **Reduced motion and responsiveness:** S3 and S4 pass in a browser with reduced motion and at 360px.
- **Load:** the network panel shows no new origins (R8.2), and load time on the same machine is about the same as before.

## Risks and trade-offs

- **Distracting animation.** Mitigated by R3: run once, 1.5 s cap, text never animated, and a reduced-motion fallback.
- **Tone of dislikes.** Mitigated by Q4: guard style, with no failure wording or red.
- **Dark-mode regressions.** Mitigated by R2.6 (token-only colours) and by checking S6 in both themes.
- **Inline-style sprawl.** Most layout is currently in inline `style=""` attributes. The redesign may move styling into the `<style>` block to make it manageable. That is an implementation choice for Design and Plan, and it must keep R9.6.
- **Hidden decorative labels.** Hiding them from assistive technology means screen-reader users don't get the "test run" flavour. This is accepted, so that their reading experience stays exactly as it is today.

## Dependencies

None outside the file. The existing external resources (Lucide 0.469.0 from unpkg, Google Fonts) remain as they are today.

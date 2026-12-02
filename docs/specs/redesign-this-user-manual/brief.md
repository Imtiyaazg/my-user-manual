Status: draft

# Brief: Redesign this user manual

## Recommendation

Restyle the existing "Working with me" page as a **test-run report**. Each content section appears as a passing test suite. A short, one-time "test run" animation plays as each section scrolls into view. Copy, section order, dark mode and the existing easter eggs all stay as they are.

The redesign also fixes four problems already on the page: the layout on narrow screens, motion that ignores the reduced-motion setting, keyboard access, and dead CSS. "Better design" should not come at the cost of readability.

- **Priority:** low effort, low risk. This is a single static page with no backend and no dependants.
- **Intended outcome:** the requester (Imti, Quality Engineering) feels the page reflects their QA identity and is pleased to share it. Colleagues can still read the page quickly on any device and in either theme.
- **Content is frozen.** The requester said "I'm happy with the content". Every visible sentence, list item, chip and callout stays word for word. Any new QA-flavoured labels are proposed **decorative extras** that need the requester's approval (see Open questions).

## Problem and decision

- **Problem:** the requester thinks the design "could be better" and wants it to feel related to their QA role, possibly with animation. No specific complaint about the current look was given.
- **Decision for the Spec stage and human gate A:** which visual idea to build (see Options), and how far QA wording may go in headings and labels without counting as a content change.
- **Users:**
  - **Primary reader:** colleagues and new teammates reading a personal "how to work with me" guide, probably from a shared link (desktop or phone).
  - **Owner and maintainer:** the requester, who edits one HTML file by hand.
  - There are no admins, support staff or other actors.

## Evidence: current behaviour

There is no AGENTS.md, `.github/factory/pack.md` or `.github/factory/handoffs.md` in the repo. The repo root contains only `index.html`, `og-photo.jpg` and `docs/`. Everything below comes from `index.html`.

- **Structure:** one static HTML file. Inline `<style>` holds Kuat design tokens (EE Blue, Tech Blue, Transform Teal, Equal Ember; Lexend and Lora fonts), but most layout is inline `style=""` attributes. There is no build step and there are no tests. Icons come from `unpkg.com/lucide@0.469.0` and fonts from Google Fonts.
- **Content sections:**
  - Hero: avatar, name, tagline, chips for location, hours and "Quality Engineering", and a version badge.
  - Where & when I work, including the lunch-break callout.
  - Communication.
  - What you can expect from me.
  - Outside work (with hobby chips) and My dislikes, shown side by side.
- **QA touches that already exist** (keep all of them):
  - Badge reading "Living doc · v1.1 · updated 20 Jul 2026" with a pulsing "live" dot (`livepulse`).
  - A spinner after "my contribution is still loading" (`.still-loading`).
  - A console message, "✓ All tests passing", plus an invitation to report bugs.
  - Clicking the avatar 5 times sends a climber emoji up the screen (`.climber-egg`).
  - Sections lift slightly on hover.
- **Dark mode:** a toggle stores the choice in `localStorage` and falls back to `prefers-color-scheme`. It overrides the tokens under `html[data-theme="dark"]`.
- **Problems found that the redesign should fix:**
  1. **Narrow screens:** the hobbies/dislikes pair uses inline `grid-template-columns:1fr 1fr` with no breakpoint, so it stays two columns on phones. The only media query on the page is for `.version-badge`.
  2. **Reduced motion:** the `livepulse` animation on the badge dot is not covered by the `prefers-reduced-motion` rules. Sections, the spinner and the climber are covered.
  3. **Keyboard access:** the avatar easter egg is a clickable `<img>`, so keyboard users can't reach it. The theme toggle doesn't announce its state (no `aria-pressed`, and the label never changes).
  4. **Dead CSS:** an `@import "./tokens/*.css"` block sits partway down the stylesheet. Browsers ignore `@import` there, and those files don't exist.
  5. **Unused font:** `--font-mono` names JetBrains Mono, but that font is never loaded. This matters if the new design uses monospace.
- **Outside this brief, but noted:** `og:image` points to a placeholder, `https://YOUR-USERNAME.github.io/...`. The page is set to `robots noindex`. The avatar is a large base64 image written into the file.

## Assumptions (unverified)

- The page is hosted as a static site, probably GitHub Pages (based on the `og:image` URL pattern), and shared by link.
- Equal Experts / Kuat branding should stay. The new design is a layer on top of the Kuat tokens, not a replacement.
- It should stay a single file that the requester can edit by hand, with no framework or build step.
- There is no analytics and none is wanted.

## Options

| Option | Summary | Pros | Cons |
| --- | --- | --- | --- |
| **A. Test-run report (recommended)** | Hero becomes a run summary (e.g. "5 suites · passing"). Each section is a card shaped like a test suite, with a status pill and pass ticks on list items. When a section scrolls into view, its ticks turn from pending to passed once, in order. Optional thin "run progress" bar showing how far you've scrolled. | Clearly QA-flavoured. Builds on existing touches (live badge, console "All tests passing"). Every item stays easy to read. Small and reversible. | The suite labels add decorative wording, which needs approval. The animation has to stay subtle. |
| B. Polish only | Fix the five problems above and tidy spacing and type. No new theme. | Lowest risk and effort. | Doesn't answer "related to QA… come up with something good". |
| C. Terminal / CLI theme | Monospace "console" look, with content typed out as test output. | Strong identity. | Typing animations slow reading and hide content. Monospace prose is harder to read. Drifts from Kuat branding. More rework of how content is shown. |
| D. Do nothing | Keep the current page. | No effort. | Ignores the request, and the narrow-screen and accessibility problems remain. |

## Proposed scope (Option A)

**In scope**
- Visual redesign of `index.html` only, using the existing Kuat tokens in both light and dark themes.
- Test-report styling: run-summary hero, suite-style section headers with a status pill, and pass-tick markers on list items in place of the current dots, checks and crosses.
  - How to style "My dislikes" (for example, as guarded or "must not happen" checks) is a design choice. The section heading text itself does not change.
- Optional decorative extras that need approval: a `describe()`-style sub-label per section, and a scroll-progress bar presented as test-run progress.
- Animation that runs once per section on entering view. It must not block reading: all text is visible immediately, and only the ticks and status change.
- With reduced motion turned on, there is no movement and everything appears in its final "passed" state.
- Fix the five problems: responsive single-column layout on narrow screens, reduced-motion coverage for every animation, keyboard-reachable easter egg and theme-toggle state, removal of the dead `@import`, and a consistent font choice (load the mono font or don't use it).
- Keep everything else working: the theme toggle and stored preference, the climber easter egg, the "still loading" spinner, the console messages, the favicon and the meta tags.

**Out of scope**
- Any change to the copy, section order or facts, including the version number and the "updated" date unless the requester asks.
- Fixing the `og:image` URL, adding analytics or a build pipeline, splitting the file into multiple files, or replacing the avatar.

## Success measures

There is no analytics and there are no baselines, so this brief doesn't set numeric targets. Each measure below says how it would be checked.

- **Main measure:** the requester approves the design at human gate B as "better" and "QA-related".
- **Content unchanged:** the visible text before and after matches exactly, or differs only by additions the requester approved.
- **Accessibility:**
  - No new accessibility failures compared with the current page. Proposed check: run Lighthouse or axe on the current page first to get a baseline, then compare.
  - Text contrast meets WCAG AA in both themes.
  - Every interactive element works by keyboard.
- **Motion:** with `prefers-reduced-motion: reduce`, nothing animates and all content is fully visible.
- **Responsive:** no horizontal scrolling and a single-column layout at 360px width. Two-column layouts appear only where there is room.
- **Performance:** no new third-party scripts. The page should load about as fast as it does now (compare before and after on the same machine).

## Risks and trade-offs

- **Too much animation:** it could distract from short, practical content. Keep it brief, run once, and leave text visible.
- **QA labels changing meaning:** labels like "expected to fail" on dislikes could change the tone. That's why they need approval.
- **Dark-mode regressions:** dark mode works by redefining the shared tokens (e.g. `--slate-800`, `--slate-900`). New styles must use the same tokens, or dark-mode contrast could break.
- **Existing outside dependencies:** the page already depends on unpkg (Lucide) and Google Fonts. Don't add more.

## Open questions for the requester (human gate A)

1. Can headings or labels gain QA wording (e.g. a `describe("Communication")` sub-label, a "5 suites passing" summary), or must every visible string be exactly as today?
2. Should Equal Experts / Kuat branding stay the base look? (This brief assumes yes.)
3. Should the version badge move to v1.2 and the "updated" date change when this ships, or stay as they are?
4. Should "My dislikes" get its own visual treatment, or the same tick style as the other sections?

## Notes for the next stages

- **Spec:** turn the scope above into acceptance criteria. Include the content-unchanged check, reduced-motion behaviour, the 360px layout, keyboard access, and checks in both themes.
- **Design:** start from the Kuat tokens already in the file. Avoid new fonts unless they are loaded properly.

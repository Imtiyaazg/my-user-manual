Status: draft

# Design: Create an engaging software testing animation for the user manual

- Slug: `8-create-an-engaging-software-testing-animation`
- Stage: Design
- Source spec: `docs/specs/8-create-an-engaging-software-testing-animation/spec.md` (Status: approved)
- Source brief: `docs/specs/8-create-an-engaging-software-testing-animation/brief.md` (Status: draft)
- Repository rules: `AGENTS.md`, `.github/factory/pack.md`, and `.github/factory/handoffs.md` are absent from the workspace, so no pack overlays or handoff contract applied. This file follows the spec's section structure and the Architect's standards.

## 1. Summary

Add one silent, captioned explainer video (about 75 seconds, 1280×720) to `index.html`. It covers why software is tested, an everyday analogy, and the six-step test cycle (plan, write checks, run, find issues, fix, re-check). The video is served from the same origin and is never downloaded until a reader presses play. A visible transcript and a WebVTT caption track carry the same words, generated from one script. The new section is pure HTML and CSS in the page's existing inline-style pattern, with no JavaScript, no new dependency, no server code, and no analytics.

Chosen approach: a self-hosted MP4 and WebM pair with a poster frame, a caption track, and a transcript. This is option 2 from the brief.

## 2. Evidence (verified in the repository)

- The root contains `index.html`, `og-photo.jpg`, and `docs/specs/` only. There is no build tool, package manifest, test runner, CI, server code, or media folder.
- `index.html` is a single self-contained page (about 700 lines). It uses inline `style` attributes on most elements, a `<style>` block with Kuat design tokens (`--tech-blue-500`, `--ee-blue-600`, `--card-bg`, `--border`, `--slate-*`, `--equal-ember-*`), and light/dark themes via `html[data-theme]`.
- Fonts load from Google Fonts (Lexend, Lora). Lucide icons load from unpkg. Both are existing third-party requests that this design does not change.
- The page is `<meta name="robots" content="noindex">`. It has no analytics, cookies, or tracking code.
- The page has existing reduced-motion rules (`section{transition:none}`, `.still-loading` animation off, `.climber-egg{display:none}`) at roughly lines 578 to 589.
- Sections follow one pattern: a `<section>` with `background:var(--card-bg,#fff)`, `border:1px solid var(--border)`, `border-radius:14px`, `padding:30px 32px`, `box-shadow:var(--shadow-xs)`, a heading row with an emoji or icon, and a `<ul>` list.
- The page has no server, so there are no server entry points, identity checks, ownership checks, or state transitions in this change.
- The page's "All tests passing" console text is decorative and is not evidence of tests.

## 3. Assumptions

- A1. "The user manual" is this repository's `index.html`. This is unconfirmed. Spec Q1 is the gate for it.
- A2. The video is silent, with all spoken-equivalent content as on-screen text and a caption track. The spec allows either approach. Narration would add an audio track, a second caption need, and autoplay concerns, so this design chooses silence. See Open question 1.
- A3. Hosting on GitHub Pages (or whatever serves `index.html`) serves `.mp4`, `.webm`, `.vtt`, and `.webp` with correct MIME types. Build must confirm this.
- A4. The video itself cannot follow the page's light or dark theme. It uses one fixed frame that works on both themes (see section 7).

## 4. Architecture and key decisions

| Decision | Choice | Reason |
|---|---|---|
| Format | MP4 (H.264, `yuv420p`, `+faststart`) plus WebM (VP9). No audio track. | Two formats cover all current browsers. Silence avoids autoplay and audio-caption complexity. |
| Source of truth | One script file, `script.md`, in the spec folder. The VTT and transcript are generated from it by hand, then checked against each other. | Satisfies spec AC10.2 (every claim traces to the script) and AC4.4 (captions match transcript). |
| Hosting | Same-origin files in `media/` at the repo root. No CDN, no external host. | No new third-party request, no privacy change, and the file budget stays visible in git. |
| Loading | `<video preload="none">` with a `poster`. | Spec AC3.4. The video downloads only after play. |
| Autoplay | None. The video never autoplays, in any mode. | Satisfies AC5.1 without a media-query branch. Reduced motion then needs no special path. |
| Captions | `<track kind="captions" srclang="en" label="English" src="media/…vtt">` with no `default` attribute. | Readers turn captions on with the native control. The browser's own caption preference is honoured. |
| Transcript | Visible on the page, directly under the player, in an ordered list for the six steps. | Readable without playing. Covers the diagram for screen readers (AC7.3). |
| Section placement | New `<section>` after "What you can expect from me" and before the two-up grid. | Keeps the existing content order. Final placement is Open question 2. |
| Styling | Inline styles that match the existing section pattern, plus a small `<style>` addition for the player and focus ring. | Matches the file's convention. No new CSS framework. |
| JavaScript | None added. | No script means no new failure modes. Existing theme and icon scripts are untouched. |

## 5. Files to change or add

Modified:

- `index.html`
  - Add one `<section>` for "How software testing works" (see section 6).
  - Add a few CSS rules to the existing `<style>` block: `.testing-video` (width 100%, height auto, border-radius 11px, background set to the fixed frame colour) and a `:focus-visible` outline for the transcript anchor and player controls, using a token colour.
  - Change nothing else in existing sections.

Added (media, built by the Build stage):

- `media/software-testing.mp4`
- `media/software-testing.webm`
- `media/software-testing-poster.webp` (first frame, a still of the title card)
- `media/software-testing.en.vtt` (captions)

Added (spec folder, for reference and review):

- `docs/specs/8-create-an-engaging-software-testing-animation/script.md` (the single script, scene by scene, with on-screen text and timing)

Not added: no `package.json`, no test framework, no build pipeline, no `.env.example` entries. The feature needs no secrets and no runtime configuration.

## 6. Page integration (index.html)

Section structure (inline-style pattern, same as the other sections):

- `<section aria-labelledby="testing-heading">` with the existing card styling.
- Heading row: an icon in an `aria-hidden` span plus `<h2 id="testing-heading">How software testing works</h2>`.
- One short paragraph (the visible summary, about 2 sentences, not a transcript copy). It says what the video shows and how long it runs (about 75 seconds).
- The player:

```html
<video class="testing-video" controls preload="none"
  poster="media/software-testing-poster.webp"
  playsinline
  aria-labelledby="testing-heading"
  aria-describedby="testing-summary"
  width="1280" height="720">
  <source src="media/software-testing.webm" type="video/webm">
  <source src="media/software-testing.mp4" type="video/mp4">
  <track kind="captions" srclang="en" label="English" src="media/software-testing.en.vtt">
  <p>Your browser can't play this video. <a href="#testing-transcript">Read the transcript instead</a>.</p>
</video>
```

- A transcript block below the player with `id="testing-transcript"` and a visible `<h3>` "Transcript". It is a plain-text version of the script, grouped by scene, with the six steps as an `<ol>`.
- No `muted`, `autoplay`, or `loop` attributes. The video is not looped, to keep it calm and to avoid repeated flashing.

Accessibility of the embed:

- Native controls (play, pause, seek, captions, volume) are keyboard operable in current browsers. Build verifies this manually (section 10).
- The `<video>` has an accessible name through `aria-labelledby`, and a description through `aria-describedby` pointing at the visible summary.
- The fallback text inside `<video>` links to the transcript, so a browser without video support still gets the content.

## 7. Media specification

- Duration: 70 to 85 seconds (target 75). Spec limit: 60 to 90.
- Resolution and frame rate: 1280×720, 30 fps.
- Audio: none. Do not add an audio track.
- File size: MP4 target at most 4 MB, WebM target at most 3 MB. Hard cap 8 MB per spec AC3.3. Build must report actual sizes; any file over 8 MB is a failed check.
- Encoding guidance (non-binding, Build chooses): H.264 High profile, CRF about 23, `-pix_fmt yuv420p`, `-movflags +faststart`. VP9 two-pass or CRF about 33 for WebM.
- Pacing and flashing:
  - No content changes more than three times per second. In practice, scene cuts are at least 0.8 seconds apart, and motion uses eases of at least 0.4 seconds.
  - No high-contrast alternating frames or rapid strobe. No red and green flashing.
  - Each step label stays on screen for at least 6 seconds, which is long enough to read at normal speed.
- Scene timing (proposed, detail in `script.md`):

| Time | Scene | On-screen text |
|---|---|---|
| 0:00–0:10 | Why test | "Why do we test software?" and one-line purpose |
| 0:10–0:20 | Everyday analogy | Checking a recipe or a bridge before use |
| 0:20–1:12 | Test cycle | Six steps, one at a time: Plan, Write checks, Run, Find issues, Fix, Re-check |
| 1:12–1:15 | Recap | The loop repeats; testing keeps software trustworthy |

- Visual style: a fixed frame using `--tech-blue-500` (#22567c) as the background with white and `--tech-blue-50` text. Accent colours from the light palette (`--ee-blue-600`, `--transform-teal-500`). The fixed frame has contrast of at least 4.5:1 for all text on both page themes. Measure with a contrast checker in Verify.
- Fonts: Lexend if available in the encoded frame. Do not rely on the page's web font for video text; render the text into the video, so the look does not depend on the page.
- Text in the video is also in the VTT and the transcript. No text appears only in the image.

## 8. Captions, transcript, and content

- One script (`script.md`) is the only source. The VTT cues and the transcript paragraphs are written from it.
- VTT rules: one cue per on-screen statement; cue text at most 2 lines; cue timing matches the scene table; no cue overlaps.
- The transcript uses the same wording as the captions, grouped by scene, with headings matching the scene names.
- Content rules (spec R1, R2, R10):
  - State testing purpose in plain terms: testing checks that software does what people expect, and finds problems before users do.
  - No product claims, statistics, customer results, or invented numbers.
  - No legal or compliance claims.
  - Qualified tester review before publication (AC10.1). The review is a gate in Verify, not a build step.

## 9. Security, privacy, and performance

Security:

- No server entry points are added or changed. There is no identity check, ownership check, or state transition in this design. Record: none.
- No user input is accepted. No forms, no query strings, no `postMessage`.
- No secrets or API keys. No client-side keys.
- All media is same-origin, so no new cross-origin requests and no new CSP-style risk. The existing third-party requests are not changed.
- Files are static. Their names are fixed and do not include user input.

Privacy:

- No analytics, no cookies, no local storage, no tracking pixels, and no third-party embeds.
- Spec Q5 says no analytics unless the human asks. This design adds none.
- The existing page has no consent banner, and this change does not need one, because it adds no cookies or tracking. If analytics is requested later, consent handling is a new design item.
- No account deletion path is needed: the page stores no user data.

Performance:

- Initial page weight: the HTML adds about 4 to 6 KB of markup and text. The poster is WebP at most 150 KB. The video, captions, and the VTT are not fetched until play (`preload="none"`).
- The poster is below the hero and does not affect the hero's LCP. Build verifies that LCP and CLS on the page are not worse after the change (targets: LCP under 2.5 s, CLS under 0.1). The new section sets explicit `width` and `height` on the video so CLS stays low.
- Caching: media files use default static-file caching. If a media file changes after publication, rename it (for example `software-testing-v2.mp4`) rather than relying on cache invalidation. Build records the file names.
- INP is unaffected because the change adds no script.

Observability:

- No logs or error tracking are added. The page has no runtime code to log from.
- Playback errors are visible to the reader as the fallback text and the transcript link. Build checks this by pointing the `<source>` at a missing file in a local test and confirming the fallback shows (and then reverts the test change).

## 10. Testing and verification

The repo has no test runner, so the standards' unit and e2e requirements cannot be met with existing tooling. This design does not add a test framework. It is an explicit, justified deviation: the change is static HTML and media with no domain logic or state transitions, so a framework would add dependencies the scope does not need. Verification is a manual checklist, plus optional one-off tools run outside the repo and not committed.

Required checks (Build and Verify):

1. HTML validity: the page validates with no new errors. Check the new section and the `<video>` markup.
2. Load: the page loads with no JavaScript errors in the browser console. The network panel shows no video, VTT, or poster request on first load.
3. Play: press play. The video, captions, and controls work. The file requested matches the browser's supported format.
4. Captions: turn captions on through the native control. The VTT text matches the transcript, cue by cue. A reviewer other than the author checks this (AC4.4).
5. Keyboard: Tab to the player, play, pause, seek, and turn captions on and off using the keyboard alone. Tab to the transcript link. Focus is visible throughout.
6. Screen reader: the player has an accessible name and description. The transcript reads in order. The six steps are an ordered list.
7. Reduced motion: set `prefers-reduced-motion: reduce` in the browser. Confirm the video does not autoplay (it never does), the poster is shown, and the section still reads correctly. Confirm the existing rules still apply.
8. Themes: check the new section and the player in light and dark themes. The video frame and the card border are readable in both.
9. Contrast: check the video frame's text colours against their backgrounds with a contrast checker (target at least 4.5:1). Also check the transcript text and the new heading against the page background in both themes.
10. Flashing: review the video frame by frame or with a flash analyser (target at most 3 flashes per second). Record the result.
11. Size and timing: report the file sizes and duration of each media file. Confirm the duration is 60 to 90 seconds and each file is at most 8 MB.
12. Broken media: point the source at a missing file in a local test. Confirm the fallback text and transcript link are shown. Revert.
13. Performance: run Lighthouse on the page before and after (targets as in section 9). Record both results.
14. Content review: qualified tester signs off on the script before publication (AC10.1).

Optional one-off tools (not committed): an accessibility scanner (for example, axe) run in a browser on the page, and a link checker for the transcript anchor.

Commands: none are needed to run the page; open `index.html` in a browser, or serve the folder with any static server (for example `python3 -m http.server` from the repo root) to test media paths. Build records the exact command it used.

## 11. Dependencies

- New runtime dependencies: none.
- New repository tooling: none.
- Production-only tools (not committed): a video encoder (for example ffmpeg) and an animation tool of the team's choice. Build records the versions used in its report.

## 12. Risks and follow-ups

- Scope risk (highest): "the user manual" may not be this page. Mitigation: Spec Q1 is confirmed at gate A before Build. If the manual is elsewhere, stop and move the design.
- Accessibility risk: captions or transcript missing or inaccurate fails the brief. Mitigation: checks 4 and 6, and AC4.4 independent review.
- Asset weight: binaries in git grow the repo. Mitigation: size caps, and a rename rule for updates. Consider moving media to a release asset or external host later if updates are frequent.
- Video cannot follow theme: the fixed frame may look out of place in dark mode. Mitigation: a frame with its own background and a border (check 8). Accept this trade-off.
- Hover lift: the existing `section:hover` lift also applies to the new section. This is consistent with the page, and reduced motion already disables it. Accepted.
- Third-party requests on the page (Google Fonts, unpkg): pre-existing, unchanged, and outside this item. Noted for a later privacy review.
- No test automation: all checks are manual and will need repeating on each media change. Follow-up: if the page grows, add a minimal browser check. Not added now.
- Content accuracy: general statements about testing need qualified review (AC10.1).
- Captions "on by default": the page cannot force captions on. Readers who want them turn them on with the native control or their browser setting. This differs from a literal reading of AC4.3 and should be accepted at gate.
- Deploy: `noindex` is kept (spec AC9.3). No sitemap or structured data is added, because the page is not indexed.

## 13. Open questions (for the human at gate)

1. Narration or silent? This design uses silence with on-screen text and captions. If narration is wanted, the design changes: an audio track, a caption track covering speech, and a re-check of the file budget.
2. Placement: this design places the section after "What you can expect from me" and before the two-up grid. Is the bottom of the page preferred? Which section is "the relevant section" (Spec Q1)?
3. Confirm that `index.html` is the user manual (Spec Q1). Build does not start until this is confirmed.
4. Confirm the file size caps (MP4 4 MB target, WebM 3 MB target, 8 MB hard cap).
5. Confirm there is no analytics (Spec Q5).
6. Confirm the qualified tester and the sign-off owner (Spec Q6), and whether a target date exists. None is assumed here.
7. Accept the manual-only test approach (section 10) in place of an automated test framework, or ask for one.

## 14. Handoff to Build

- Write `script.md` first, get it reviewed, then produce the VTT and transcript from it. Do not write captions or transcript text that is not in the script.
- Produce media in the sizes and formats in section 7, and report actual sizes and durations.
- Edit `index.html` only in the places named in sections 5 and 6. Do not change existing section content, scripts, or the `noindex` setting.
- Run the checks in section 10 and record results in the Build report. Do not mark done until the human confirms Open questions 1 to 3.
- Do not add dependencies, test tooling, analytics, or secrets.

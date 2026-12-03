Status: draft

# Plan: Create an engaging software testing animation for the user manual

- Slug: `8-create-an-engaging-software-testing-animation`
- Stage: Plan
- Source spec: `docs/specs/8-create-an-engaging-software-testing-animation/spec.md` (Status: approved)
- Source design: `docs/specs/8-create-an-engaging-software-testing-animation/design.md` (Status: draft)
- Test allocation: SDET, dispatched at Plan (read-only). Its table is folded into section 5.
- Repository rules: `AGENTS.md`, `.github/factory/pack.md`, and `.github/factory/handoffs.md` are not present in the workspace, so no pack gates, high-risk table, or handoff contract were applied.

## 1. Summary

Build one silent, captioned explainer video (about 75 seconds, 1280×720) and embed it in a new "How software testing works" section on `index.html`. The section also carries a visible summary and a full transcript. The work splits into five items: script, media, captions, page embed, and verification. The media and caption items touch disjoint files, so they run in parallel after the script. The page embed follows both. Verification runs last.

## 2. Inputs read

- Spec sections 1 to 9, including requirements R1 to R10 and acceptance criteria AC1.1 to AC10.2.
- Design sections 1 to 14. The design's fixed decisions are used as written, except where section 3 of this plan records a conservative reading.
- `index.html` has no Given/When/Then scenarios. The spec's scenarios are its acceptance criteria. Each AC is mapped below to one work item and one test layer.

## 3. Assumptions and resolved open questions

The human's answers so far are final. Where a detail is still open, this plan takes the most conservative reading. Build does not wait for any human answer.

- **A1 (spec Q1, design Q3). "User manual" is `index.html`.** Gate A approved the spec, which accepted this proposed answer. Build proceeds on that basis. If the human redirects at gate B, the change is reworked there.
- **A2 (design Q1). Silent video.** No audio track. All speech-equivalent content is on-screen text, captions, and transcript. Narration is not planned.
- **A3 (design Q2). Placement.** The new section goes after "What you can expect from me" and before the two-up grid. Existing content order is unchanged.
- **A4 (design Q4, spec AC3.3). File caps.** MP4 target 4 MB, WebM target 3 MB, hard cap 8 MB per file. A file over 8 MB fails the check.
- **A5 (design Q5, spec Q5). No analytics.** No tracking, cookies, or storage is added.
- **A6 (spec AC4.3 conflict). Captions not forced on.** The track has no `default` attribute. Browsers cannot be forced to show captions, and the most conservative reading respects the reader's own setting. AC4.3 is recorded as partially met, and the deviation is reported at gate B.
- **A7 (spec AC3.4 conflict). Poster allowed.** AC3.4 is read as applying to the video and caption files. A static first frame is required by AC5.2, so a WebP poster of at most 150 KB is allowed. It is the only still that AC5.2 can use. This reading is recorded here for the reviewer.
- **A8 (spec AC4.2 "next to" vs design "below"). Transcript below the player.** This is the closest reading that keeps the transcript in the same section. Recorded as a minor deviation.
- **A9 (design Q6, spec Q6). Owner and date.** No target date is assumed. Content sign-off is not a Build item (see section 7).
- **A10 (design section 14). "Do not mark done until the human confirms Open questions 1 to 3."** This conflicts with the rule that Plan must not wait on the human. Build proceeds under A1 to A3. The unconfirmed items are reported at gate B.
- **A11. Fixed video frame.** The video does not follow the page theme. It uses one fixed frame that meets 4.5:1 contrast in both themes (design section 7).
- **A12. Lexend is rendered into the video frame.** The font is embedded as pixels, so no web font is loaded by the video. Build must confirm that the font's licence allows this (SIL OFL is assumed; Build records the licence used).
- **A13. Observability Engineer is not dispatched.** The design adds no logs and no runtime code, so there is nothing to instrument. Recorded as skipped.
- **A14. No server entry points.** The design adds none, so there are no identity, ownership, or state checks to plan. This is recorded as none.

## 4. Work items

Each work item has one owner agent from the allowed Build list, a file list, dependencies, and a done criterion.

| ID | Owner | Depends on | Files (writes) | Done criterion |
|---|---|---|---|---|
| W1 Script | Documentation Engineer | none | `docs/specs/8-create-an-engaging-software-testing-animation/script.md` | Scene-by-scene script exists with the scene table times from design section 7 (0:00–0:10, 0:10–0:20, 0:20–1:12, 1:12–1:15). It contains the purpose statement, the everyday analogy (generic, no statistics), the six steps in order (Plan, Write checks, Run, Find issues, Fix, Re-check), and the recap. Every on-screen text line is listed. No product claims, statistics, or compliance statements appear. |
| W2 Media | UX/UI Designer | W1 | `media/software-testing.mp4`, `media/software-testing.webm`, `media/software-testing-poster.webp` | Both video files exist, 1280×720, 30 fps, no audio track, duration 60 to 90 seconds (target 70 to 85), MP4 at most 8 MB (target 4 MB), WebM at most 8 MB (target 3 MB). The poster is WebP at most 150 KB and shows the title card. The video uses the fixed frame and step labels from the script. Each step label stays on screen for at least 6 seconds. Scene cuts are at least 0.8 seconds apart, and motion eases are at least 0.4 seconds. Build reports actual sizes, durations, encoder versions, and the Lexend licence used. |
| W3 Captions | Documentation Engineer | W1 | `media/software-testing.en.vtt` | One cue per on-screen statement and spoken-equivalent line in W1. Cue timing matches the scene table. Each cue is at most 2 lines and no cues overlap. The label cues for each step last at least 6 seconds. Text matches the script wording exactly. |
| W4 Page embed | UX/UI Designer | W1, W2, W3 | `index.html` | One new `<section aria-labelledby="testing-heading">` placed after "What you can expect from me" and before the two-up grid, using the existing section styling. It contains the icon and `<h2 id="testing-heading">`, a visible summary of about two sentences, the `<video>` element exactly as in design section 6 (`controls`, `preload="none"`, `poster`, `playsinline`, both `<source>` entries, the `<track>`, and the fallback link), and a transcript block (`id="testing-transcript"`, `<h3>` "Transcript") grouped by scene, with the six steps as an `<ol>`. Added CSS covers `.testing-video` and `:focus-visible` only. No `muted`, `autoplay`, or `loop`. No existing section content, script, or `noindex` change. |
| W5 Verification | SDET | W2, W3, W4 | none (read-only; reports results to foreman) | Every check in section 5 is run and has a recorded result with evidence, or a recorded blocker. This includes media probes, the transcript and VTT parity check, the diff check on `index.html`, the keyboard, reduced-motion, theme, and broken-media browser checks, the contrast and flash measurements, and the independent check of captions against the transcript. |

Parallelism: W2 and W3 have disjoint file lists and both depend only on W1, so they run in parallel. W3 uses the scene timings fixed in W1 and the design. W5 confirms that the VTT timing matches the produced video. W4 waits for W2 and W3.

Observability Engineer: not dispatched (A13). Documentation Engineer edits to handoff files: none are needed. The workspace has no handoff contract files.

Blockers handling: if an encoder or animation tool is unavailable to a builder, that item reports `blocked` with the tool name. Foreman does not substitute a different format or owner without recording it. No work item waits for a human answer.

## 5. Test allocation (SDET) and coverage

The repo has no test runner, CI, or build tooling. The design's decision to use manual and media checks, rather than add a framework, is kept. SDET's allocation, reconciled with the design, follows. Each AC is one row with one layer and one method.

| AC | Layer | Method | Work item |
|---|---|---|---|
| AC1.1 | Static text/parity | Transcript opening states purpose in plain language, no product claims or numbers | W1, W5 |
| AC1.2 | Human (residual) | Reader comprehension check, 3 of 5 readers. Not a Build item (section 7) | Residual R1 |
| AC2.1 | Static text/parity | Six steps in order in script, VTT, and transcript `<ol>` | W1, W3, W4, W5 |
| AC2.2 | Static text/parity | On-screen labels match transcript wording | W1, W3, W5 |
| AC3.1 | Manual browser | MP4 and WebM play on current desktop and mobile browsers; record which source each used | W5 |
| AC3.2 | Media probe | ffprobe duration 60 to 90 seconds | W2, W5 |
| AC3.3 | Media probe | File sizes at most 8 MB (targets 4 and 3 MB) | W2, W5 |
| AC3.4 | Manual browser | First load shows no MP4, WebM, or VTT request; `preload="none"` present; poster per A7 | W4, W5 |
| AC4.1 | Static parity | Every spoken-equivalent and on-screen line has a VTT cue | W3, W5 |
| AC4.2 | Manual browser | Transcript visible and readable with the video unplayed (below the player per A8) | W4, W5 |
| AC4.3 | Manual browser | Native captions control present and reachable; default-on not met (A6) | W4, W5 |
| AC4.4 | Independent review | SDET (not the VTT author) checks VTT against transcript and video | W5 |
| AC5.1 | Manual browser | With reduced motion emulated, no autoplay, no motion without user action | W5 |
| AC5.2 | Manual browser | Same mode shows poster, visible summary, and transcript | W5 |
| AC5.3 | Static diff | Existing reduced-motion rules unchanged in `index.html` | W4, W5 |
| AC6.1 | Flash analysis | Flash analyser or frame review: at most 3 flashes per second; tool run outside the repo | W2, W5 |
| AC6.2 | Static timing plus human (partial) | Each step label cue at least 6 seconds. Readability at normal speed is not verifiable in the repo; see R1 | W3, W5 |
| AC7.1 | Manual browser | Keyboard alone: play, pause, seek, captions; focus visible throughout | W5 |
| AC7.2 | Manual browser (screen reader) | Accessible name present, transcript reads in order, steps are an ordered list | W5 |
| AC7.3 | Static parity | Meaning of each visual repeated in transcript text | W1, W4, W5 |
| AC8.1 | Static diff | New section uses existing tokens and font stack; in-video fonts not checkable here (A12) | W4, W5 |
| AC8.2 | Manual browser | Side by side with an existing section: radius 14px, padding, shadow, spacing | W4, W5 |
| AC8.3 | Contrast measurement | Video frame text, transcript text, and new heading, both themes, at least 4.5:1 | W2, W4, W5 |
| AC9.1 | Static diff | Only the new section and added CSS rules changed in `index.html` | W4, W5 |
| AC9.2 | Manual browser | No JavaScript errors in the console on load | W4, W5 |
| AC9.3 | Static grep | `<meta name="robots" content="noindex">` unchanged | W4, W5 |
| AC10.1 | Human (residual) | Qualified tester signs off the script. Not a Build item (section 7) | Residual R2 |
| AC10.2 | Static parity | Every claim in transcript and VTT traces to a sentence in `script.md` | W1, W3, W5 |

Design checks not tied to an AC, which W5 also runs: HTML validity of the new section (design check 1), network and first-load check (check 2), broken-media fallback test with the source reverted afterwards (check 12), and Lighthouse before and after on LCP under 2.5 s and CLS under 0.1 (check 13).

## 6. Gates (green checks)

Foreman runs these, after Build, and records each command and outcome in `status.md`. If a tool is not installed, the check is recorded as `blocked` with the reason. It is not silently skipped. Commands below are proposals for the foreman. Build records exact commands it used.

1. `ffprobe -v error -show_entries format=duration -of csv=p=0 media/software-testing.mp4` and the same for `.webm`. Pass: 60 to 90 seconds each.
2. `wc -c media/software-testing.mp4 media/software-testing.webm media/software-testing-poster.webp`. Pass: MP4 and WebM at most 8,388,608 bytes each (targets 4 MB and 3 MB are advisory); poster at most 150 KB.
3. `ffprobe -v error -select_streams a -show_entries stream=codec_type -of csv=p=0 media/software-testing.mp4` (and `.webm`). Pass: no output (no audio stream).
4. `ffprobe -v error -show_entries stream=width,height,r_frame_rate -of csv=p=0 media/software-testing.mp4`. Pass: 1280,720 and 30 fps.
5. `grep -c 'name="robots" content="noindex"' index.html`. Pass: 1.
6. `grep -n -E 'autoplay|muted|loop' index.html` restricted to the new section. Pass: no matches inside the video element.
7. `grep -n 'preload="none"' index.html`. Pass: at least one match on the video element.
8. `git status --short` and `git diff --stat`. Pass: changed paths are limited to the file list in section 4 (plus `docs/specs/8-create-an-engaging-software-testing-animation/` artifacts).
9. Parity check (SDET, W5): VTT cue text and transcript text compared to `script.md`. Pass: zero unmatched lines in either direction.
10. JavaScript console check on the page after load (W5, AC9.2). Pass: zero errors attributable to this change.

Any failing gate goes to the owning builder with the output, then re-runs. Loop limit: two loops for stages 7 to 9 (spec and pipeline rule).

## 7. Residuals outside the Build plan

These cannot be done by a dispatched agent and are not work items. Each is reported at gate B and is not a blocker for Build.

- **R1. Reader comprehension (AC1.2, part of AC6.2).** Needs about five real readers who have not seen the brief. The result sets the comprehension baseline (spec section 6). Owner: the human.
- **R2. Qualified tester sign-off on the script (AC10.1).** The reviewer is not named in the spec, and no agent qualifies as a human tester. Owner: the human. The independent caption check (AC4.4) is still done by SDET in W5.
- **R3. Deviations recorded for gate B.** AC4.3 default-on not met (A6), AC4.2 placement below rather than beside (A8), the poster reading (A7), and the fixed video frame not following the theme (A11).
- **R4. Design open questions 1 to 3 remain unconfirmed by the human** (A10). They are restated at gate B for confirmation.

## 8. Review plan (Stage 9)

- The pack's high-risk table is absent, so no reviewer is mandated.
- Recommended, dispatched in parallel after Build and Gates: the Architect reviews the `index.html` diff against design sections 5 and 6, and SDET reviews the accessibility checks in section 5 against the results. Findings are copied verbatim into `review.md`.
- P0 and P1 findings return to Build. Loop limit applies.

## 9. Ship notes

- Production release is not part of this plan. Gate B and stage 11 decide it.
- No migrations, no server changes, no secrets, no dependencies, and no analytics are introduced.
- Rollback is a revert of the `index.html` section and the `media/` files. The `noindex` setting is untouched.
- Media files use new names if they change after publication (for example `software-testing-v2.mp4`), per design section 9.

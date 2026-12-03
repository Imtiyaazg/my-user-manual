Status: draft

# Review: Create an engaging software testing animation for the user manual

Loop 7 (2 automatic, then passes you granted). Each reviewer's findings, verbatim. A reply without "Verdict: pass" counts as changes needed.

## Grumpy Reviewer

Verdict: changes needed

I did not edit anything. My tools are read-only, so the requested fixes have to be made by Build. What follows is what the workspace shows right now.

**Findings**

1. **P1. The animation and the page embed do not exist, but Build is marked done.**
   - Evidence: [media/](../../../media/) contains only [software-testing.en.vtt](../../../media/software-testing.en.vtt). The MP4, WebM, and poster from [design.md §5](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) are absent. A workspace search finds no `<video>`, `testing-heading`, `testing-transcript`, or `software-testing` reference in [index.html](../../../index.html). The diff does not touch `index.html`. [status.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/status.md) marks Build "done" with an empty artifact column.
   - Impact: no reader can play anything, and there is no on-page transcript. Spec R3, R4, R5, and R9 are unmet. The acceptance criterion "a completed animation is available" fails.
   - Fix: Build produces `media/software-testing.mp4` and `.webm` (1280×720, 30 fps, no audio, 60–90 s, each under 8 MB) and a WebP poster of at most 150 KB. Then add the section to `index.html` as in [design.md §6](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md): `<video controls preload="none">` with no `autoplay`, `muted`, or `loop`, both `<source>` entries, the `<track>`, the fallback link, and the `#testing-transcript` block. Set Build back to "in progress" until those exist.
   - Regression check: one `<video>` in `index.html` with `preload="none"`; `#testing-transcript` resolves; the three media files exist and pass the [plan.md §6](../../../docs/specs/8-create-an-engaging-software-testing-animation/plan.md) probes.
   - Confidence: reproduced (directory listing and search).

2. **P2. Status overstates progress.**
   - Evidence: [status.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/status.md) lists Build and Gates as "done". Its own Gate results section says "None run".
   - Fix: record Build as in progress and Gates as not run, with the reason, until the work exists and the checks have run.
   - Confidence: reproduced.

3. **P2. The host page is unconfirmed, and gates A and B are auto-passed.**
   - Evidence: [index.html](../../../index.html) is the personal "Working with me — Imti" guide with `noindex` at line 596. [design.md §14](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) says Build does not proceed until the human confirms open questions 1 to 3. [plan.md A10](../../../docs/specs/8-create-an-engaging-software-testing-animation/plan.md) overrides that rule. [status.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/status.md) auto-passes both gates.
   - Impact: a product explainer could be placed on a personal page on an assumption nobody has confirmed.
   - Fix: a human confirms the host page and section before the embed is merged. An automatic pass is not confirmation.
   - Confidence: strongly supported by the documents.

4. **P2. Two acceptance deviations are unapproved.**
   - AC4.3 asks for captions on by default for readers who want them. The planned `<track>` has no `default` attribute ([design.md §4](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md)). This is a partial miss that nobody has accepted.
   - AC4.2 asks for the transcript "next to the player". [design.md §6](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) and [plan.md A8](../../../docs/specs/8-create-an-engaging-software-testing-animation/plan.md) put it below.
   - Fix: list both as explicit deviations for the human to decide, or change the design to match the spec.
   - Confidence: strongly supported by the documents.

5. **P3. Notes disagree with the files.**
   - [review.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/review.md) describes a 25-cue VTT with duplicate cues. The current [VTT](../../../media/software-testing.en.vtt) has 10 cues, from 00:00 to 01:15.
   - [script.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/script.md) (around line 198) says the VTT "already uses the section 6 timings", which conflicts with its own §8 note.
   - Fix: correct the stale notes, and re-check each prior finding against the files before the next loop.

**Questions (unverified, not findings)**
- I have not checked every cue's wording against `script.md`. The stated wording divergence (design "a recipe or a bridge" and "keeps software trustworthy" against the VTT's "keeps software on track") is a gate decision for the human.
- Lexend's licence and version for the rendered frame are not recorded (plan A12).

**Scope and checks**
- Reviewed: `media/` listing, the spec folder listing, a workspace search for embed and media markers and `noindex`, `status.md`, `spec.md`, and the VTT.
- Not run: media probes (duration, size, audio stream, frame rate), browser, keyboard, screen-reader, and reduced-motion checks, themes and contrast, flash analysis, Lighthouse, the broken-media fallback, and transcript-to-caption parity. None can run until the media and the embed exist.
- Human residuals not assessed: qualified-tester sign-off (AC10.1) and reader comprehension (AC1.2).

**Verdict:** changes needed. Finding 1 is open at P1: the deliverable and the page embed are missing, and the status file says otherwise. Fix that first, then take the host page and the two deviations to the human.

## Security Engineer

Verdict: changes needed

I could not make the fixes: this review agent is read-only, so nothing in the workspace was changed. The P1 is open because the deliverable does not exist. The verification I ran is listed at the end.

**Findings**

1. **P1. The animation, the embed, and the transcript are missing, but Build is marked done.**
   - Evidence: [media/](../../../media/) contains only [software-testing.en.vtt](../../../media/software-testing.en.vtt). The MP4, WebM, and poster named in [design.md §5](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) are absent. A workspace search for `<video`, `testing-heading`, `testing-transcript`, and `software-testing` finds no match in [index.html](../../../index.html). The `index.html` diff is absent, and [status.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/status.md) lists Build as done with an empty artifact column.
   - Impact: no reader can play the animation or read a transcript on the page. Spec R3 (playable format), R4 (on-page transcript), R5 (reduced-motion still), and R9 (integration) are unmet.
   - Fix: build W2 (MP4 and WebM at 1280×720, 30 fps, no audio, 60–90 s, each at most 8 MB; WebP poster at most 150 KB). Build W4: add the section to `index.html` as in [design.md §6](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md), with `<video controls preload="none">`, no `autoplay`, `muted`, or `loop`, both `<source>` entries, the `<track>`, the fallback link, and a `#testing-transcript` block. Reset Build to in progress until these exist.
   - Regression check: exactly one `<video>` in `index.html` with `preload="none"`, `#testing-transcript` resolves, and the media files pass [plan.md §6](../../../docs/specs/8-create-an-engaging-software-testing-animation/plan.md) gates 1 to 4.

2. **P2. Status overstates progress.**
   - Evidence: [status.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/status.md) marks Build and Gates "done", while its own Gate results section says "None run".
   - Fix: mark Build as in progress and Gates as not run or blocked, with the reason, until the checks have actually run.

3. **P2. The host page is unconfirmed, and gates A and B are auto-passed.**
   - Evidence: [index.html](../../../index.html) is the personal "Working with me — Imti" guide and carries `noindex`. [spec.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/spec.md) Q1 and [design.md §13](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) (items 1 to 3) remain open. [plan.md A10](../../../docs/specs/8-create-an-engaging-software-testing-animation/plan.md) proceeds without them.
   - Impact: a product explainer could be merged into a personal page on an assumption nobody has confirmed.
   - Fix: the human confirms the host page and section at gate B before the embed is merged. An automatic pass is not confirmation.

4. **P2. Two acceptance deviations are not approved.**
   - Evidence: spec AC4.3 asks for captions on by default. The planned `<track>` in [design.md §6](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) has no `default` attribute. Spec AC4.2 asks for the transcript "next to the player", but design §6 and plan A8 place it below.
   - Fix: record both as explicit deviations for the human at gate B, or change the design to match the spec.

5. **P3. Caption wording differs from the design, which breaks the spec's traceability rule.**
   - Evidence: the closing cue in [media/software-testing.en.vtt](../../../media/software-testing.en.vtt) line 44 reads "Testing keeps software on track." [design.md §7](../../../docs/specs/8-create-an-engaging-software-testing-animation/design.md) specifies "testing keeps software trustworthy". The spec's AC10.2 requires each factual statement to trace to the script.
   - Fix: the human picks one wording at gate B, then the design, script, VTT, and transcript are aligned to it.

6. **P3. Review notes are stale.**
   - Evidence: [review.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/review.md) cites a 25-cue VTT with duplicate cues. The current VTT has 10 cues, from 00:00 to 01:15. [script.md](../../../docs/specs/8-create-an-engaging-software-testing-animation/script.md) carries a note about old timings that conflicts with its own §8.
   - Fix: remove the stale caption findings and re-check each prior finding against the current files before the next loop.

7. **P3. Font licence is not recorded.**
   - Evidence: [plan.md A12](../../../docs/specs/8-create-an-engaging-software-testing-animation/plan.md) says Lexend is rendered into the video frame, and the licence used is not recorded anywhere in the workspace.
   - Fix: Build records the font version and licence in its report.

**Security**

I found no security issue in what exists. The diff adds static text, no server code, no forms or user input, no scripts, no cookies, and no third-party requests. This is a result for the current files only. It is not a certification that the feature is safe, and the media and embed have not been reviewed because they do not exist.

**Checks run (read-only)**

- Listed `media/`.
- Searched the workspace for the video and transcript markers and for `software-testing`. Only the VTT, the spec folder, and the review files matched, and nothing matched in `index.html`.
- Read `status.md`, `spec.md`, and the full VTT.
- Not run: media probes, the browser, keyboard, reduced-motion, theme and contrast checks, flash analysis, Lighthouse, the broken-media fallback test, and transcript-to-caption parity. None can run until the media and embed exist.
- Human residuals not assessed: qualified-tester sign-off (AC10.1) and reader comprehension (AC1.2).

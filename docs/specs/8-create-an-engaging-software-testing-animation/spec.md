Status: approved

# Spec: Create an engaging software testing animation for the user manual

- Slug: `8-create-an-engaging-software-testing-animation`
- Stage: Spec
- Source brief: `docs/specs/8-create-an-engaging-software-testing-animation/brief.md` (Status: draft)
- Repository rules: `AGENTS.md`, `.github/factory/pack.md`, and `.github/factory/handoffs.md` are absent from the workspace, so no pack overlays or handoff contracts were applied. The section layout below follows the brief's own structure.

## 1. Summary

Produce one short (about 60 to 90 seconds), captioned explainer animation that tells a non-specialist reader why software is tested and walks through the basic test cycle. Embed it on the repository's only page, `index.html`, in a new section, with a visible text summary and a full transcript beside it. The animation must respect reduced-motion settings and must not flash.

Business outcome: readers can say in plain language why software is tested and roughly what the steps are.

## 2. Evidence (verified in the repository)

- The workspace root contains `index.html`, `og-photo.jpg`, and `docs/`. There is no other HTML page, no product code, no test files, no test runner, and no CI configuration.
- `index.html` is titled "Working with me — Imti" and is a personal how-I-work guide. Its sections are "Where & when I work", "Communication", "What you can expect from me", "Outside work", and "My dislikes" (`index.html` lines around 626 to 693). It contains no software-testing or product-usage content.
- The page is marked `<meta name="robots" content="noindex">` (`index.html` line 596).
- The page uses inline styles and a token-based design system with light and dark themes via `data-theme` (`index.html` around lines 536 to 573 and 715 to 720). Fonts and colours are set in the page styles.
- The page already honours `prefers-reduced-motion` and disables section hover transitions and the spinner and climber animations (`index.html` lines 578 to 589). The new animation should follow the same pattern.
- The page embeds its avatar as base64. No video, animated, or caption asset exists, and no media pipeline exists.
- The inline console text "All tests passing" is decorative. It is not evidence of tested behaviour.

Unverified assumptions:

- That "the user manual" means this repository's `index.html`. The repository name is `my-user-manual`, but its only content is the personal guide. No software user manual was found.
- That the audience is non-specialist readers such as colleagues, clients, or stakeholders. No audience research exists.
- That a video file (MP4 or WebM) or an animated SVG is acceptable. No format has been specified.
- That no analytics or reader feedback exists. None was found.

## 3. Scope

In scope:

1. A single explainer animation of about 60 to 90 seconds covering:
   - why testing matters, in terms of value to the reader;
   - the basic cycle: plan, write checks, run, find issues, fix, re-check;
   - one everyday analogy (for example, checking a recipe or a bridge before use). The analogy must be a generic illustration and must not claim product statistics.
2. Visuals that use the page's existing palette and fonts in both light and dark themes.
3. Calm pacing, with no more than three flashes per second and no rapidly alternating high-contrast content.
4. Captions as a WebVTT track, plus a written transcript on the page.
5. Embedding in `index.html` in a new section titled along the lines of "How software testing works", with a short visible summary and a link or anchor to the transcript. The new section is the only change to existing page structure.
6. Reduced-motion behaviour: when `prefers-reduced-motion: reduce` is set, the animation does not autoplay. A static first frame with a caption and the transcript is shown instead. Standard player controls remain available.
7. Keyboard-operable controls (play, pause, captions toggle) and a text alternative for the visuals.

Out of scope:

- Product-specific testing claims, statistics, or customer results. None are supplied, and none may be invented.
- Changes to the existing content of the "Working with me" sections, beyond adding the new section.
- A help centre, search, navigation changes, or a new site structure.
- Legal, regulatory, or formal accessibility-compliance assertions. Any such claim needs qualified review.
- Analytics or tracking, unless the human asks for it (see Open question 5).

## 4. Requirements and acceptance criteria

Each requirement is proposed behaviour. None is implemented yet.

**R1. Purpose and value.** The animation states, in its first 15 seconds, why software is tested.
- AC1.1: The transcript's opening section states the purpose of testing in plain language, without product claims.
- AC1.2: A reviewer who has not seen the brief can state the purpose after one viewing.

**R2. Test-cycle explanation.** The animation shows the steps: plan, write checks, run, find issues, fix, re-check.
- AC2.1: All six steps appear in the visuals and in the transcript, in that order.
- AC2.2: Each step has an on-screen label that matches the transcript wording.

**R3. Format and delivery.** The output is a web-playable file that the page can embed.
- AC3.1: An MP4 (H.264) file and a WebM file are provided, or an animated SVG if the human chooses that format. Each plays in current desktop and mobile browsers.
- AC3.2: The duration is between 60 and 90 seconds.
- AC3.3: The file size target is proposed at no more than 8 MB per video. Design confirms or changes this value before Build.
- AC3.4: The asset is stored in the repository, or linked from a hosted location, as Design decides. The page must not load the asset on first paint for readers who have not pressed play (use `preload="none"` or equivalent).

**R4. Captions and transcript.**
- AC4.1: A WebVTT caption file covers all spoken content and all on-screen text.
- AC4.2: A full transcript appears on the page, next to the player, and is readable without playing the video.
- AC4.3: Captions are on by default for readers who have set their preferences to show them, and the captions toggle is reachable by keyboard.
- AC4.4: A reviewer other than the author checks captions against the transcript and the video.

**R5. Reduced motion.**
- AC5.1: With `prefers-reduced-motion: reduce`, the video does not autoplay and no motion plays without a user action.
- AC5.2: In that mode, a static first frame, a visible text summary, and the transcript are shown.
- AC5.3: The page's existing reduced-motion rules remain in effect.

**R6. Flashing and pacing.**
- AC6.1: No content flashes more than three times per second.
- AC6.2: Each on-screen step stays visible long enough to read its label at normal reading speed. Design sets the timing and records it in the spec of the build.

**R7. Keyboard and screen-reader access.**
- AC7.1: Play, pause, and captions controls are reachable and operable by keyboard alone.
- AC7.2: The player has an accessible name, and the transcript is reachable by keyboard and screen reader.
- AC7.3: Visuals that carry meaning (for example, a diagram of the cycle) have a text alternative in the transcript or an alt text.

**R8. Visual style.**
- AC8.1: The animation uses the page's existing colour tokens and fonts in light and dark themes.
- AC8.2: The embedded player and new section match the page's existing section styling (border radius, shadow, spacing).
- AC8.3: The new section is readable and the player renders correctly in both light and dark theme.

**R9. Page integration.**
- AC9.1: The new section appears in `index.html` without changing existing section content.
- AC9.2: The page still loads with no JavaScript errors in the browser console.
- AC9.3: The page's `noindex` setting is not changed unless the human asks for it.

**R10. Content accuracy.**
- AC10.1: The testing explanation is reviewed by a qualified tester before publication.
- AC10.2: Every factual statement in the script traces to a sentence in the approved script document.

## 5. Open questions with proposed answers

Each answer is proposed on the human's behalf for review at gate A. Approving this spec accepts them.

**Q1. Which page or repository is "the user manual," and which section should host the animation?**

Proposed answer: Host it on `index.html` in a new section, because that is the only page in this repository. Confirm at gate A that the user manual is this repository. If the manual is elsewhere, pause Design and move the work there.

Reason: the brief finds no software user manual in the repository, and `index.html` is the only page to embed into.

**Q2. Who is the audience, and is there reader feedback or research?**

Proposed answer: The audience is non-specialist readers: colleagues, clients, and stakeholders who open the page. No prior research exists, so the comprehension check in section 6 serves as the baseline.

Reason: the brief names these readers and the page is a personal guide with no audience data.

**Q3. Preferred format and delivery, file size, and length?**

Proposed answer: Provide MP4 (H.264) and WebM video, with a WebVTT caption file. Target 60 to 90 seconds and no more than 8 MB per video. Use `preload="none"`.

Reason: these are the most widely supported web formats, and the target size protects a single-file page that is currently light. The file size is a proposed target for Design to confirm.

**Q4. Is a transcript enough, or are burned-in captions also required?**

Proposed answer: Provide a WebVTT caption track and a full on-page transcript. Do not burn captions into the video.

Reason: a toggleable caption track is more accessible than burned-in text, and the transcript covers readers who cannot play the video.

**Q5. Is analytics wanted for completion or comprehension, given `noindex`?**

Proposed answer: No analytics or tracking. Measure comprehension with a short reader check, and measure completion through the reader check, not page tracking.

Reason: the page has no analytics today, is marked `noindex`, and is a personal page, so adding tracking would be a privacy change the human has not requested.

**Q6. Who owns content review and sign-off, and what is the target date?**

Proposed answer: The human (the page's author) signs off. A qualified tester reviews the testing explanation (AC10.1). No target date is set in this spec, and none should be assumed.

Reason: the brief does not name an owner or date, and the page's author is the named content owner.

## 6. Success and guardrail measures

Outcome measures (proposed, targets to be set after baseline):

- Comprehension: after viewing, at least 3 of 5 readers (a small check, stated as a proposal) can describe the purpose of testing and name the cycle steps in their own words. Baseline is unknown, so the first check sets the reference.
- Completion: the share of viewers who reach the end. Measured only if the human approves analytics. Otherwise, not measured.

Guardrails (required):

- No flashing above three flashes per second.
- Captions and transcript cover every spoken and on-screen claim.
- Keyboard and reduced-motion behaviour work as in R5 and R7.
- The page loads without a noticeable slowdown. Design sets the threshold; the proposed rule is that the page does not download the video until play is pressed.
- The embed renders correctly in light and dark themes.

## 7. Risks and dependencies

- Scope risk: the "user manual" may be elsewhere. Mitigation: Q1 confirmation at gate A before Design.
- Accessibility risk: missing captions or transcript fails the brief. Mitigation: AC4.4 review by someone other than the author.
- Asset weight risk: a large video could slow the page. Mitigation: size target in AC3.3 and `preload="none"`.
- Tooling risk: no build, test, or CI exists, so checks of the embed and accessibility are manual unless tooling is added. Mitigation: a manual check list in Build and Verify.
- Content risk: testing explanations must be accurate for general readers. Mitigation: AC10.1 review.
- Brand risk: the animation must match the page's palette and fonts. Mitigation: R8.
- Dependency: a production source (animation tool or animator) and an approved script. Neither exists yet.

## 8. Exclusions

- No product claims, statistics, or customer results.
- No change to the existing "Working with me" content beyond the new section.
- No analytics or tracking without a new decision.
- No legal, regulatory, or accessibility-compliance assertions.
- No new pages, navigation, or search.

## 9. Priority

1. R1 and R2 (the content must explain purpose and the cycle).
2. R4 and R5 (captions, transcript, reduced motion).
3. R3 and R9 (format, embed, page integration).
4. R7 and R8 (keyboard access and visual fit).
5. R10 (content review before publication).

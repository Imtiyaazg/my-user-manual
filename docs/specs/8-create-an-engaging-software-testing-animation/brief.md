Status: draft

# Brief: Create an engaging software testing animation for the user manual

- Slug: `8-create-an-engaging-software-testing-animation`
- Stage: Brief
- Sources read: repository root listing, `index.html` (the only page), `docs/specs/8-create-an-engaging-software-testing-animation/status.md`

## Summary

Recommendation: produce one short, captioned, looping-free explainer animation (about 60 to 90 seconds, with a static caption track and transcript) that walks a non-specialist reader through what software testing is for and the basic test cycle. Embed it in the page that serves as the manual, with a text alternative beside it. Before Design, confirm which page is the "relevant section," because the repository does not contain a user manual as such (see Evidence and Open questions).

## Problem and users

- Problem: readers of the user manual may not understand what testing does for them or how the process works, so the value of quality work is hard to see.
- Affected users: non-specialist readers of the manual, including colleagues, clients, and stakeholders who will see the page. The item does not name a specific audience or market; this is an assumption to confirm.
- Desired outcome: after watching and reading, a reader can explain in plain language why software is tested and roughly what the steps are.
- Decision to be made: whether to build the animation at all, and if so, its length, format, and placement.

## Evidence

Existing behaviour (from repository sources):

- The repository root contains `index.html` and `og-photo.jpg`, plus `docs/specs/` (this work item's status file only). There is no `AGENTS.md`, `.github/factory/pack.md`, or `.github/factory/handoffs.md`, so no repository rules or pack overlays were available to apply. This brief follows the stage instructions as given.
- `index.html` is a single self-contained page titled "Working with me — Imti". It is a personal how-I-work guide (location and hours, communication preferences, outside-work interests, dislikes), not a software user manual. It has no test, product-usage, or help content.
- The page is `noindex`. It uses inline styles and a Kuat-based design token set (Lexend and Lora fonts, brand colours, radius and shadow scales, light and dark themes via `data-theme`). Any animation should follow these tokens to match the page's visual style.
- The page already honours `prefers-reduced-motion` (it disables section hover transitions and the spinner and climber animations). The animation should do the same.
- The page embeds its avatar as a base64 image, so the repository has no existing media pipeline for video or animation. No video, animation, or caption asset exists yet.
- The page's inline console messages state "All tests passing". No test files, test runner, or CI configuration exists in the repository, so this is decorative text, not evidence of tested behaviour.

Assumptions and gaps (not verified):

- That "the user manual" refers to this repository's page. The repository is named `my-user-manual`, but its only content is the "Working with me" guide. A user manual for a software product is not present.
- That the audience is non-specialist. No audience research exists in the repository.
- That an animation file (for example an MP4 or WebM, or an animated SVG) is an acceptable deliverable. The format is not specified.
- No analytics, usage data, or feedback exists, so no baseline is available.

## Scope (proposed)

In scope:

1. A short explainer (about 60 to 90 seconds) covering: why testing matters; the basic cycle (plan, write checks, run, find issues, fix, re-check); and a simple example from everyday life.
2. Approachable visuals in the page's palette and type, with calm pacing and no flashing (no content above three flashes per second).
3. Burned-in or separate captions (for example WebVTT) and a written transcript on the page.
4. Embedding on the relevant page with a visible text summary and a link to the transcript. Keep it under a reasonable file size (target to be set in Design).
5. Respect for reduced motion: a static first frame or a still image with the transcript when reduced motion is set, and player controls available.

Out of scope (proposed, to confirm):

- Product-specific testing claims or statistics. None are supplied, and none should be invented.
- Building a full help centre, search, or new navigation.
- Changes to the existing content of the "Working with me" page beyond placing the embed.
- Legal, accessibility-compliance, or regulatory assertions. Any compliance claim needs qualified review.

## Options

1. Status quo: no animation; the page remains as it is. Lowest effort, but the testing message is not addressed. Remains a valid choice if the page is not meant to explain testing.
2. Short captioned animated explainer embedded on the page (recommended). Matches the request; moderate effort; needs a production source and an asset.
3. Static infographic with captions. Simpler to maintain and more accessible by default; less engaging than the request asks for.
4. Interactive walkthrough. More engaging but higher build and maintenance cost, and harder to make accessible. Not recommended for this scope.

Trade-off: option 2 meets the brief with a single asset, but it adds a binary to a repository that currently holds only HTML. Option 3 is a fallback if the animation cannot meet the accessibility bar in time.

## Success and guardrail measures

Proposed, with no values invented:

- Comprehension: share of readers who can describe the test cycle after viewing. Baseline unknown; establish with a short reader check (for example, three to five readers, or a quiz on the transcript). Target to be set after baseline.
- Engagement: completion rate of the animation. Source unknown; the page has no analytics. Decide whether analytics is wanted before adding any tracking, given the page's privacy posture.
- Guardrails: no flashing above three flashes per second; captions and transcript present for every spoken or visual claim; works with reduced motion and keyboard controls; page load not materially slower (threshold to be set in Design); no broken embed in light or dark theme.

## Risks and dependencies

- Scope ambiguity: the "user manual" may be a different repository or page. Building in the wrong place is the largest risk.
- Accessibility: animation without captions or a transcript fails the brief. Captions must be checked by someone other than the author.
- Asset weight: a video or large animated file could slow a single-file page. Consider hosting the asset separately or linking to it.
- Tooling: no build, test, or CI setup exists in the repository, so validation of the embed and the accessibility checks will be manual unless tooling is added.
- Content accuracy: testing explanations must be correct for the general reader. Review by a qualified tester is recommended.
- Brand: the animation should match the page's Kuat palette and fonts; the person named on the page is the author of the content.

## Open questions (decisions needed)

1. Which page or repository is "the user manual," and which section should host the animation? The current page is a personal "Working with me" guide.
2. Who is the audience (for example, colleagues, clients, end users), and is any reader feedback or research available?
3. Preferred format and delivery: video file, animated SVG, or hosted link? Maximum file size and length?
4. Is a transcript on the page enough, or are burned-in captions also required?
5. Is analytics wanted for completion or comprehension, given the page is marked `noindex`?
6. Who owns the content review and sign-off, and is there a target date? (Not known; do not assume.)

## Handoff notes for Spec

- Confirm the hosting page and section before writing acceptance tests against it.
- Define the reduced-motion and caption behaviour as testable requirements.
- Record the open questions above as decisions for Human gate A.

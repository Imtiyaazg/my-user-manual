Status: draft

# Review: Redesign this user manual

Loop 0 of 2. Each reviewer's findings, verbatim. A reply without "Verdict: pass" counts as changes needed.

## Grumpy Reviewer

Verdict: pass

# Review: redesign-this-user-manual

**No P0, P1 or P2 defects in the reviewed scope.** There are two P3 findings, two open questions, and one major validation gap: nothing has been checked in a browser yet.

The build follows `spec.md` and `design.md` closely:
- **Final state is the default.** With no JavaScript, every card shows PASS. Pending styles appear only on screen, only when motion is allowed, and only after the head script adds `run-armed`.
- **Fallbacks.** If the run engine throws, its `catch` removes `run-armed`. If it never runs, a safety check on `DOMContentLoaded` removes it.
- **One run per section.** The observer stops watching a section before marking it done, so nothing replays.
- **Reduced motion.** Every animation and transition sits inside a `no-preference` block.
- **Theme toggle.** The saved theme is checked against `dark` and `light` only, and the glyph is written with `textContent`. Nothing on the page writes `innerHTML`.

## Findings

### P3: Switching theme replays the stagger as a slow colour change
- **Where:** `index.html` ~L725–740, in the run-reveal block. Affects the theme toggle when motion is allowed.
- **What happens:** the transition rules on `.mark`, `.mark::before/::after` and `.suite` have no condition on the pending-to-done switch. Toggling the theme changes `--run-pass`, `--run-guard` and the other run tokens, so every marker changes colour on its own delay (up to 720 ms). Each card's left strip waits up to about 940 ms more before it starts.
- **Effect:** after each toggle, part of the reveal plays again as a delayed colour change. That loosely conflicts with "runs once" in R3.1. The text is not affected.
- **Confidence:** strongly supported by the code, not reproduced.
- **Fix:** apply the transition rules only for the switch to done. One option is to have the engine add a `data-run="running"` attribute and remove it after the longest delay. Another is to add a short-lived `theme-switching` class during `apply()` that sets `transition:none`.
- **Regression check:** with default motion, scroll to the bottom and toggle the theme. Every marker and strip should change colour immediately.

### P3: Documentation drift between the fix loop and the status file
- **Where:** `docs/specs/redesign-this-user-manual/status.md` ("Loops used: 0 of 2") and `docs/specs/redesign-this-user-manual/test-evidence.md` ("Re-check (fix loop 1)").
- **What happens:** the status file says no fix loops were used, but the evidence records one: `color:#fff` was added to `.hero__title` (`index.html` ~L626). The design's "As built" section doesn't mention that change either.
- **Fix:** Foreman should record the loop in the status file, and the change should get one line in the "As built" section.

## Questions (unverified, not findings)

1. **Badge wrapping at 360 px.** The space for the hero run bar is about 288 px. My estimate for the badge text "Living doc · v1.1 · updated 20 Jul 2026" is about 315 px. The badge should shrink and wrap onto two lines rather than overflow, but a two-line badge with a fully rounded border may look poor. This needs a check at 360 px.
2. **Dark-only colours on the theme toggle.** The `html[data-theme="dark"] .theme-toggle` rule uses `#2E4157`, `#E2A33C` and `#F5CE6E`, which exist only in the dark theme. I couldn't read base commit `5f281d3778` to confirm they are older than this build. If Build added them, they break R2.6.

## Validation gaps (these block confidence, not code)

- **No browser check has been run.** There is no Lighthouse or axe baseline, so the "no worse than baseline" requirement can't be judged. S1–S8 are all NOT VERIFIED in a browser, along with 39 items in total. The content-check baseline string was written by hand from the markup, not captured from a browser.
- **The plan's own gate is not met.** Gate 6 requires `test-evidence.md` to record S1–S7 as passing in a browser, and it doesn't.
- **Before shipping,** whoever approves gate B needs to run test-evidence.md's "Still needed in a browser" list. The most important items are:
  - S8 on both versions of the page;
  - S7 failure injection;
  - S4 `scrollWidth` at 360 px;
  - the screen-reader check of the toggle's pressed state (S5).

## Scope and checks

- **Reviewed:** `index.html` in full (markup, CSS cascade and the three scripts) against `spec.md` and `design.md`, plus the reported deviations, `test-evidence.md` and `status.md`.
- **Checks run:** none. My tools are read-only, and no browser or shell was available.
- **Not reviewed:** how the page renders, real timing and contrast measured on screen, the original file at `5f281d3778`, and `brief.md` and `plan.md` beyond the diff.
- **Not applicable:** server entry points, authorisation, persistence and privacy. The page is static, its only stored value is the theme choice, and there is no AGENTS.md or pack file to apply.
- **Already known, unchanged and accepted in the plan:** no integrity hash on the unpkg script, the Lucide loading check that retries forever, the theme saved on first load (so the page stops following the system setting after the first visit), and the `og:image` placeholder.

Nothing in the code blocks approval. What's missing is proof that it works in a browser: the evidence so far comes from reading the source, and none of the checks has run in a browser.

## Security Engineer

Verdict: pass

I found no P0, P1 or P2 security issues in this change. The page has no backend, forms, login or user accounts, and no money changes hands. Access control, account takeover, payment and server-side injection checks don't apply. I found three low-severity (P3) items. One existed before this change, and none blocks the review.

## What I checked
- **The only untrusted input is the saved theme in browser storage.** It was used unchecked before. Now only `'dark'` or `'light'` is accepted ([index.html:954-955](index.html#L954-L955)). Even before, the value only reached `setAttribute('data-theme', …)`, so it couldn't run code.
- **No unsafe ways of writing to the page remain.** I searched for `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval` and `new Function`, and none appear in `index.html`.
  - The theme icon is written with `textContent` ([index.html:952](index.html#L952)), as is the climber emoji ([index.html:965](index.html#L965)).
  - The run engine and progress bar only write fixed values or numbers: `dataset.run = 'done'`, `--i`, `--n` and `--p` ([index.html:878-937](index.html#L878-L937)).
  - The new script in `<head>` only adds or removes a class and has no inputs ([index.html:9-20](index.html#L9-L20)).
- **No new outside services.** The page still loads only Google Fonts and `unpkg.com/lucide@0.469.0`. Moving the new script ahead of the unpkg script doesn't change what that script is trusted with. Nothing is stored except the theme, and nothing new is collected.

## Findings

**P3: the Lucide script from unpkg has no integrity check (existed before this change).**
- **Evidence:** [index.html:940](index.html#L940) has no `integrity` or `crossorigin` attribute.
- **Risk:** if unpkg were compromised, its script would run with full control of this page. Today the page has no sessions, stored secrets or forms, so the impact is mostly defacement or a phishing look-alike under the requester's GitHub Pages address.
- **Status:** design §10 and plan §7 already list this as out-of-scope follow-up work.
- **Fix:** add `integrity="sha384-…"` (the hash of the pinned 0.469.0 file) and `crossorigin="anonymous"`. Then check that the icons still render, and that a wrong hash stops the icons from loading without breaking the page.

**P3: the `docs/` folder may be published along with the page.**
- **Evidence:** this change adds `docs/specs/redesign-this-user-manual/*.md`, including `status.md` (run number, model, budget).
- **Risk:** if GitHub Pages publishes the repository root, which is assumed but not confirmed, these internal notes are reachable at `/docs/specs/...`. They hold no secrets, and the personal details in them (school run, child pickup) already appear on the page, so this is only low-value information exposure.
- **Fix:** before shipping, confirm whether that's acceptable. Otherwise publish from a dedicated folder or branch, or exclude `docs/`.

**P3: the Lucide loading loop retries forever if unpkg fails (existed before this change; resource use only).**
- **Evidence:** the `setTimeout(tick, 60)` loop at [index.html:942](index.html#L942).
- **Risk:** no security impact. If unpkg never loads, the loop keeps running every 60 ms with no limit.
- **Fix:** stop after about 100 tries. The plan already lists this as a follow-up.

## Scope, checks and gaps
- **Reviewed:** the brief, spec, design, plan, status and test evidence; both inline scripts at the end of `<body>`; the `<head>` script; the head meta tags; the hero markup; and a file-wide search for unsafe page writes, storage use and event listeners.
- **Checks run:** reading the code and searching it only. I ran nothing and probed nothing.
- **Not applicable:** login, sessions, access control, file uploads, server-side request forgery, payments and rate limits.
- **Not reviewed:** the CSS in roughly lines 40–750, and the section markup in lines 800–870 beyond what the searches covered. They are presentation only, and the searches found no scripts or links to outside sites in them.
- **Still unconfirmed:**
  - Where the page is actually hosted and which folder is published, which settles the `docs/` exposure finding.
  - Whether a Content Security Policy is possible. Design §10 notes that GitHub Pages can't send one as a response header, and a `<meta>` version would need `'unsafe-inline'`.

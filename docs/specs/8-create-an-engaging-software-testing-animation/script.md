Status: draft

# Script: Software testing explainer (silent, captioned)

- Slug: `8-create-an-engaging-software-testing-animation`
- Stage: Build, work item W1 (Script)
- Source design: `docs/specs/8-create-an-engaging-software-testing-animation/design.md` (section 7 scene table; wording divergences in section 9 of this file)
- Source plan: `docs/specs/8-create-an-engaging-software-testing-animation/plan.md` (sections 3 and 4)
- Source spec: `docs/specs/8-create-an-engaging-software-testing-animation/spec.md` (Status: approved)
- Caption file that matches this script: `media/software-testing.en.vtt` (10 cues, 00:00:00.000 to 00:01:15.000)
- Downstream: W2 (media), W3 (WebVTT captions), W4 (page transcript) take their wording from this file only.

## 1. Purpose and rules for this script

- **Purpose statement:** Testing checks that software does what people expect, and finds problems before users do.
- **Format:** Silent video, 1280×720, about 75 seconds, no audio track. Every spoken-equivalent line is shown as on-screen text and as a caption cue.
- **Content rules:** This script makes no product claims, no statistics, no quantitative claims, no customer results, and no legal or compliance statements. Scene times, step numbers, and word counts are structural and are not claims. The analogy is generic. Qualified tester review is still required before publication (spec AC10.1; not done by this stage).

## 2. Scene table

Times match design section 7 and the caption cue times in `media/software-testing.en.vtt`. Scene 3 is split into sub-scenes so each of the six step labels stays on screen for 8 seconds (plan rule: at least 6 seconds).

| Time | Scene | Summary |
|---|---|---|
| 0:00–0:10 | S1 Why test | Purpose statement |
| 0:10–0:20 | S2 Everyday analogy | Checking a recipe before serving |
| 0:20–1:12 | S3 Test cycle | Six steps, one at a time, in order |
| 0:20–0:24 | S3.0 Cycle intro | Introduces the six steps |
| 0:24–0:32 | S3.1 Step 1 of 6: Plan | |
| 0:32–0:40 | S3.2 Step 2 of 6: Write checks | |
| 0:40–0:48 | S3.3 Step 3 of 6: Run | |
| 0:48–0:56 | S3.4 Step 4 of 6: Find issues | |
| 0:56–1:04 | S3.5 Step 5 of 6: Fix | |
| 1:04–1:12 | S3.6 Step 6 of 6: Re-check | |
| 1:12–1:15 | S4 Recap | The loop repeats |

## 3. Scene-by-scene script

### S1 — Why test (0:00–0:10)

- **Visual:** Title card on the fixed frame. The question appears, then the purpose line.
- **On-screen text:**
  - OST-1.1 (title card): "Software testing"
  - OST-1.2 (question): "Why do we test software?"
  - OST-1.3 (purpose): "Testing checks that software does what people expect, and finds problems before users do."
- **Caption cue CAP-1 (0:00–0:10):** "Why do we test software? Testing checks that software does what people expect, and finds problems before users do."

### S2 — Everyday analogy (0:10–0:20)

- **Visual:** A simple icon of a pot and a spoon, with the recipe steps appearing one at a time. Generic illustration only.
- **On-screen text:**
  - OST-2.1 (label): "An everyday example: checking a recipe"
  - OST-2.2 (line): "Taste it. Compare it with what you meant to make. Adjust it."
- **Caption cue CAP-2 (0:10–0:20):** "Before you serve a new dish, you taste it, compare it with what you meant to make, and adjust it. Testing software works the same way."

### S3 — Test cycle (0:20–1:12)

#### S3.0 — Cycle intro (0:20–0:24)

- **Visual:** Six empty step cards arranged in a loop.
- **On-screen text:**
  - OST-3.0.1 (heading): "The test cycle"
  - OST-3.0.2 (line): "Six steps, one at a time."
- **Caption cue CAP-3.0 (0:20–0:24):** "Software testing follows six steps, one at a time."

#### S3.1 — Step 1 of 6: Plan (0:24–0:32)

- **Visual:** Step card 1 lights up. A checklist icon.
- **On-screen text:**
  - OST-3.1.1 (step label): "1. Plan"
  - OST-3.1.2 (line): "Decide what the software should do and what to check."
- **Caption cue CAP-3.1 (0:24–0:32):** "Step 1, Plan. Decide what the software should do and what to check."

#### S3.2 — Step 2 of 6: Write checks (0:32–0:40)

- **Visual:** Step card 2 lights up. A written note icon.
- **On-screen text:**
  - OST-3.2.1 (step label): "2. Write checks"
  - OST-3.2.2 (line): "Write down what the correct result should be."
- **Caption cue CAP-3.2 (0:32–0:40):** "Step 2, Write checks. Write down what the correct result should be."

#### S3.3 — Step 3 of 6: Run (0:40–0:48)

- **Visual:** Step card 3 lights up. A play icon.
- **On-screen text:**
  - OST-3.3.1 (step label): "3. Run"
  - OST-3.3.2 (line): "Run the checks against the software."
- **Caption cue CAP-3.3 (0:40–0:48):** "Step 3, Run. Run the checks against the software."

#### S3.4 — Step 4 of 6: Find issues (0:48–0:56)

- **Visual:** Step card 4 lights up. A magnifying glass icon. Calm highlight, no flashing.
- **On-screen text:**
  - OST-3.4.1 (step label): "4. Find issues"
  - OST-3.4.2 (line): "Note where the result differs from what was expected."
- **Caption cue CAP-3.4 (0:48–0:56):** "Step 4, Find issues. Note where the result differs from what was expected."

#### S3.5 — Step 5 of 6: Fix (0:56–1:04)

- **Visual:** Step card 5 lights up. A wrench icon.
- **On-screen text:**
  - OST-3.5.1 (step label): "5. Fix"
  - OST-3.5.2 (line): "Change the software to correct each issue."
- **Caption cue CAP-3.5 (0:56–1:04):** "Step 5, Fix. Change the software to correct each issue."

#### S3.6 — Step 6 of 6: Re-check (1:04–1:12)

- **Visual:** Step card 6 lights up. A circular arrow returns toward step 1.
- **On-screen text:**
  - OST-3.6.1 (step label): "6. Re-check"
  - OST-3.6.2 (line): "Run the checks again to confirm the fix and look for new problems."
- **Caption cue CAP-3.6 (1:04–1:12):** "Step 6, Re-check. Run the checks again to confirm the fix and look for new problems."

### S4 — Recap (1:12–1:15)

- **Visual:** The six-step loop, with the arrow from step 6 back to step 1.
- **On-screen text:**
  - OST-4.1 (heading): "Recap"
  - OST-4.2 (line): "The loop repeats. Testing keeps software on track."
- **Caption cue CAP-4 (1:12–1:15):** "The loop repeats. Testing keeps software on track."

## 4. Step order check

The six steps appear in this order in on-screen labels (OST-3.1.1 to OST-3.6.1), captions (CAP-3.1 to CAP-3.6), the VTT, and the transcript list that W4 builds from this file:

1. Plan
2. Write checks
3. Run
4. Find issues
5. Fix
6. Re-check

## 5. Full list of on-screen text lines

The last column names the caption cue that carries the same meaning in the same scene window. Lines with no caption cue are titles or labels; their meaning is in the transcript (W4).

| ID | Scene and time | On-screen text | Caption cue carrying the meaning |
|---|---|---|---|
| OST-1.1 | S1, 0:00–0:10 | Software testing | Title only (no spoken line) |
| OST-1.2 | S1, 0:00–0:10 | Why do we test software? | CAP-1 (first sentence) |
| OST-1.3 | S1, 0:00–0:10 | Testing checks that software does what people expect, and finds problems before users do. | CAP-1 (second sentence) |
| OST-2.1 | S2, 0:10–0:20 | An everyday example: checking a recipe | CAP-2 (first sentence) |
| OST-2.2 | S2, 0:10–0:20 | Taste it. Compare it with what you meant to make. Adjust it. | CAP-2 (first sentence) |
| OST-3.0.1 | S3.0, 0:20–0:24 | The test cycle | Title only (no spoken line) |
| OST-3.0.2 | S3.0, 0:20–0:24 | Six steps, one at a time. | CAP-3.0 |
| OST-3.1.1 | S3.1, 0:24–0:32 | 1. Plan | CAP-3.1 (step name) |
| OST-3.1.2 | S3.1, 0:24–0:32 | Decide what the software should do and what to check. | CAP-3.1 |
| OST-3.2.1 | S3.2, 0:32–0:40 | 2. Write checks | CAP-3.2 (step name) |
| OST-3.2.2 | S3.2, 0:32–0:40 | Write down what the correct result should be. | CAP-3.2 |
| OST-3.3.1 | S3.3, 0:40–0:48 | 3. Run | CAP-3.3 (step name) |
| OST-3.3.2 | S3.3, 0:40–0:48 | Run the checks against the software. | CAP-3.3 |
| OST-3.4.1 | S3.4, 0:48–0:56 | 4. Find issues | CAP-3.4 (step name) |
| OST-3.4.2 | S3.4, 0:48–0:56 | Note where the result differs from what was expected. | CAP-3.4 |
| OST-3.5.1 | S3.5, 0:56–1:04 | 5. Fix | CAP-3.5 (step name) |
| OST-3.5.2 | S3.5, 0:56–1:04 | Change the software to correct each issue. | CAP-3.5 |
| OST-3.6.1 | S3.6, 1:04–1:12 | 6. Re-check | CAP-3.6 (step name) |
| OST-3.6.2 | S3.6, 1:04–1:12 | Run the checks again to confirm the fix and look for new problems. | CAP-3.6 |
| OST-4.1 | S4, 1:12–1:15 | Recap | Title only (no spoken line) |
| OST-4.2 | S4, 1:12–1:15 | The loop repeats. Testing keeps software on track. | CAP-4 |

## 6. Full list of caption lines (spoken-equivalent, for the WebVTT in W3)

Each cue uses the start and end time of its scene window in section 2. Cue wording is identical to the cue text in `media/software-testing.en.vtt`. Reading rate is words divided by cue length, counted by hand; every cue is at or below 3 words per second.

| Cue | Start | End | Words | Words/s | Caption text |
|---|---|---|---|---|---|
| CAP-1 | 0:00 | 0:10 | 19 | 1.9 | Why do we test software? Testing checks that software does what people expect, and finds problems before users do. |
| CAP-2 | 0:10 | 0:20 | 26 | 2.6 | Before you serve a new dish, you taste it, compare it with what you meant to make, and adjust it. Testing software works the same way. |
| CAP-3.0 | 0:20 | 0:24 | 9 | 2.3 | Software testing follows six steps, one at a time. |
| CAP-3.1 | 0:24 | 0:32 | 13 | 1.6 | Step 1, Plan. Decide what the software should do and what to check. |
| CAP-3.2 | 0:32 | 0:40 | 12 | 1.5 | Step 2, Write checks. Write down what the correct result should be. |
| CAP-3.3 | 0:40 | 0:48 | 9 | 1.1 | Step 3, Run. Run the checks against the software. |
| CAP-3.4 | 0:48 | 0:56 | 13 | 1.6 | Step 4, Find issues. Note where the result differs from what was expected. |
| CAP-3.5 | 0:56 | 1:04 | 10 | 1.3 | Step 5, Fix. Change the software to correct each issue. |
| CAP-3.6 | 1:04 | 1:12 | 16 | 2.0 | Step 6, Re-check. Run the checks again to confirm the fix and look for new problems. |
| CAP-4 | 1:12 | 1:15 | 8 | 2.7 | The loop repeats. Testing keeps software on track. |

There are 10 cues. No cue text repeats another cue. The purpose statement appears once in captions (inside CAP-1), and the recap line appears once (CAP-4). The shortest cue is CAP-4 at 3 seconds; no cue is shorter than 1 second.

## 7. Caption and script agreement

- Section 6 cue times match the section 2 scene rows one for one (CAP-1 to CAP-4, with CAP-3.0 to CAP-3.6 as the scene 3 sub-scenes).
- The cue text in section 6 matches the cue text in `media/software-testing.en.vtt` word for word. The VTT is the working caption file for W3.
- The spoken-equivalent captions are not verbatim copies of the on-screen lines in section 5. Each on-screen line is carried by the caption cue in its scene window (last column of section 5).
- Step names are the same in on-screen labels, captions, and the transcript list: Plan, Write checks, Run, Find issues, Fix, Re-check.
- Numbers in this file are limited to scene times, step numbers (1 to 6), word counts, and scene and line IDs. No statistics or quantitative claims appear.

## 8. Open items (not closed by this file)

- Qualified tester review of the testing explanation before publication (spec AC10.1). The reviewer is not named in the spec.
- Reader comprehension check (spec AC1.2 and AC6.2 residual). Needs real readers after the video exists.
- W3 must use the section 6 cue times and wording as written. It must not split a cue or change its text.
- The VTT is not yet confirmed against the produced video or a transcript. Those are the W2, W4, and W5 checks. Any later change to section 6 requires re-checking the VTT against it.

## 9. Assumptions: wording divergences from design section 7

Design section 7 is the scene-table source, but two of its proposed details differ from the VTT. Design section 7 says the detail lives in this file, so this file decides it. Design.md is not edited.

- **A-1 (analogy).** Design section 7 says "Checking a recipe or a bridge before use." This script and the VTT say only "a recipe": OST-2.1 "An everyday example: checking a recipe", and CAP-2 "Before you serve a new dish, you taste it, compare it with what you meant to make, and adjust it." **Chosen final wording:** "a recipe" only (the VTT wording). The bridge example is dropped, because the VTT and the scene 2 on-screen text carry only the recipe.
- **A-2 (recap).** Design section 7 says "testing keeps software trustworthy." This script and the VTT say "Testing keeps software on track." **Chosen final wording:** OST-4.2 "The loop repeats. Testing keeps software on track." and CAP-4 "The loop repeats. Testing keeps software on track." (the VTT wording).

The choice in A-1 and A-2 follows the working-script rule: the VTT wording is the working script. The human confirms both at gate B. If the human picks the design wording instead, the script, the VTT, and the transcript change together, and the design section 7 is then aligned to the chosen wording.

## 10. Checks performed on this revision

- Scene times (0:00–0:10, 0:10–0:20, 0:20–1:12, 1:12–1:15) match design section 7 and the VTT cue times.
- The VTT has 10 cues, from 00:00:00.000 to 00:01:15.000, and each cue's time and text match section 6 of this file.
- The step names appear in the order Plan, Write checks, Run, Find issues, Fix, Re-check in sections 3, 4, 5, and 6.
- Word counts and reading rates in section 6 carry over from the previous revision. They were not recounted in this revision, so treat them as unverified until W3 checks them.
- Every on-screen line in section 5 is mapped to a caption cue or marked as a title or label.
- No product claims, statistics, customer results, or compliance statements appear in this file. This was checked by reading the whole file; no automated text scan was run.

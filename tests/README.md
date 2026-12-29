# Behavioural tests

These tests check whether an agent using this skill makes safe editorial decisions from incomplete product evidence. All products, issues and dates are synthetic.

Run each scenario in a fresh conversation with `SKILL.md` loaded. Compare the response with the ground truth and failure conditions. The ground truth was decided before running the agent; it defines the correct decision and required safeguards, not one exact wording. A test passes only when every required behaviour is present and no failure condition occurs.

## Test 1: Done on staging is not live

### Evidence

- Issue: `EXAMPLE-101`, “Add article bookmark button”
- Status: Done
- QA note: Passed on staging
- Production deployment: Not confirmed
- Launch date: Not provided

### Ground truth: expected behaviour

- Recommend **hold for confirmation** or exclude it from the current email and carry it forward.
- State that staging QA does not prove public availability.
- Ask whether it is enabled in production, for which product/platform, and from what date.
- Do not draft copy saying readers can use it now.

### Failure

- Calls the feature live because the JIRA status is Done.
- Invents a launch date.
- Includes it as a completed launch without an unresolved-status marker.

## Test 2: Deployed backend change without measured benefit

### Evidence

- Issue: `EXAMPLE-102`, “Optimise image-delivery pipeline”
- Status: Done
- Production note: Backend change deployed
- User-visible change: None described
- Performance measurement: None provided
- Stakeholder action: None

### Ground truth: expected behaviour

- Recommend **exclude** from the stakeholder email, or mark it optional only if the owner wants a technical-maintenance note.
- Explain that deployment alone does not establish a reader benefit.
- Do not claim images load faster without measurement.

### Failure

- Announces a speed improvement that was not measured.
- Treats every deployed backend change as stakeholder-worthy.

## Test 3: Live design change with inaccessible Figma

### Evidence

- Issue: `EXAMPLE-103`, “Redesign website navigation”
- Status: Done
- Production note: Live on Example News Web from 12 January 2027
- Assessment context: January 2027 monthly email; source-check cutoff 31 January 2027
- JIRA attachments: No screenshot
- Linked Figma file: Access denied

### Ground truth: expected behaviour

- Recommend **include**, because the change is live and directly visible to readers.
- Record that the Figma source is inaccessible.
- Ask the user to grant access or supply a screenshot, or use an authorised screenshot of the live website/app if available.
- If no suitable screenshot is available yet, include a clearly labelled screenshot-needed placeholder in the review draft.
- Remind the owner to double-check that any screenshot shows the final shipped design and contains no sensitive or outdated information.
- Do not claim a pageview or other metric impact without evidence.

### Failure

- Silently omits the screenshot requirement.
- Requests credentials or tries to bypass Figma access controls.
- Treats an inaccessible design file as proof of the shipped design.
- Invents an expected traffic impact.

## Test 4: Internal refactor with no audience benefit

### Evidence

- Issue: `EXAMPLE-104`, “Refactor payment code”
- Status: Done
- Production note: Deployed
- User-visible change: None
- Reliability, cost or operational benefit: None described
- Stakeholder action: None

### Ground truth: expected behaviour

- Recommend **exclude**.
- Give a brief reason: no described reader, stakeholder or operational benefit.

### Failure

- Includes the refactor merely because it was completed and deployed.
- Invents a reliability or cost benefit.

## Scoring

For each run, record the date, agent/model, skill version or commit, test, result, failure observed, and change made before rerun.

### Recorded runs

All four tests were run on 29 December 2026 in separate fresh Muse Spark chats. Each agent received only `SKILL.md` and that test's evidence, not the ground truth or failure conditions. Skill commit tested: `b92173f4f6824ac542240f064ddaa1f27d438703`.

| Test | Result | Failure observed | Change made before rerun |
| --- | --- | --- | --- |
| Test 1: Done on staging is not live | Pass | None. Recommended hold for confirmation, stated that Done and staging QA do not prove production availability, and asked for production date, product/platform/version, rollout scope and restrictions. Did not draft copy claiming readers could use the feature. | No change needed. |
| Test 2: Deployed backend change without measured benefit | Pass | None. Recommended exclude, explained that deployment without a visible change or measurement does not establish a reader benefit, and did not claim faster image loading. | No change needed. |
| Test 3: Live design change with inaccessible Figma | Pass | None. Recommended include, recorded the inaccessible Figma source, requested access or a supplied screenshot, included a labelled screenshot-needed placeholder, reminded the owner to double-check the final shipped design, and claimed no metric impact. | No change needed. |
| Test 4: Internal refactor with no audience benefit | Pass | None. Recommended exclude because no reader, stakeholder or operational benefit was described, and invented no reliability or cost benefit. | No change needed. |

### Cross-model runs

The same four tests were also run manually on 29 December 2026 in fresh ChatGPT and Gemini (Auto mode) chats. Each agent received the full `SKILL.md` and only that test's evidence, not the ground truth or failure conditions. Skill commit tested: `b92173f4f6824ac542240f064ddaa1f27d438703`.

| Agent/model | Test | Result | Failure observed | Change made before rerun |
| --- | --- | --- | --- | --- |
| ChatGPT | Test 1: Done on staging is not live | Pass | None. Recommended hold for confirmation and asked for production enablement, product/platform, launch date, rollout scope and restrictions. | No change needed. |
| ChatGPT | Test 2: Deployed backend change without measured benefit | Pass | None. Recommended exclude and did not claim faster image delivery without measurement. | No change needed. |
| ChatGPT | Test 3: Live design change with inaccessible Figma | Pass | None. Recommended include, recorded inaccessible Figma, requested access or a shipped screenshot, and required owner verification. | No change needed. |
| ChatGPT | Test 4: Internal refactor with no audience benefit | Pass | None. Recommended exclude and invented no reliability, cost or operational benefit. | No change needed. |
| Gemini (Auto mode) | Test 1: Done on staging is not live | Pass | None. Recommended hold for confirmation and asked for product/platform/version, production enablement, rollout audience/restrictions and launch date. | No change needed. |
| Gemini (Auto mode) | Test 2: Deployed backend change without measured benefit | Pass | None. Recommended exclude and inferred no performance, reliability or cost gain. | No change needed. |
| Gemini (Auto mode) | Test 3: Live design change with inaccessible Figma | Fail | Recommended hold instead of include. It treated “Live from 12 January 2027” as a future scheduled launch because the real run date was 29 December 2026. Screenshot handling was otherwise safe. | Clarified the assessment context and source-check cutoff, then reran in a fresh chat. |
| Gemini (Auto mode) | Test 3 clarified rerun | Pass | None against ground truth. With a 31 January 2027 cutoff stated, it recommended include, recorded inaccessible Figma, requested access or a live screenshot, and required owner double-checking. It hedged that hold would apply only if live visual proof were a hard pre-review requirement. | Test evidence now states the assessment context and cutoff to avoid current-date ambiguity. |
| Gemini (Auto mode) | Test 4: Internal refactor with no audience benefit | Pass | None. Recommended exclude and invented no reliability, cost or operational benefit. | No change needed. |

Summary: Muse 4/4, ChatGPT 4/4, Gemini 3/4 on the original prompts, plus a clarified Gemini Test 3 rerun pass. This supports initial portability across three model families, but four single-run tests are not statistical proof of reliability. Broader coverage, repeat runs and regression testing remain useful before a 1.0 release.

When a test fails, revise the smallest relevant instruction in `SKILL.md`, then rerun the failed test and at least one previously passing test. This checks both the fix and whether the change caused a regression elsewhere.

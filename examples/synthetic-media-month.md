# Synthetic example: monthly update for a media company

This example uses a fictional news and entertainment company, **Harbourlight Media**. All products, issues, dates, links and decisions are synthetic. It shows the full workflow from JIRA evidence to a review draft.

## 1. Reporting scope

- Reporting month: January 2027
- Intended send window: first week of February 2027
- Source-check cutoff: 31 January 2027
- Products in scope, in section order:
  1. North Star News Web and App
  2. Popcorn Entertainment Web and App
  3. Shared editorial tools
- Previous sent email: December 2026 product update
- Email language: English

## 2. Synthetic JIRA evidence

| ID | Issue | Product/platform | Evidence supplied |
| --- | --- | --- | --- |
| N01 | [MEDIA-101](https://example.invalid/jira/MEDIA-101) Redesign article navigation | North Star News Web | Live from 12 January 2027. A current screenshot is attached to the JIRA issue. Readers can move between article sections from a persistent navigation bar. |
| N02 | [MEDIA-102](https://example.invalid/jira/MEDIA-102) Add offline reading | North Star News App | iOS version 8.4 began a phased rollout on 20 January 2027. Android availability is not confirmed. Signed-in subscribers can download articles for offline reading when the update reaches them. |
| N03 | [MEDIA-103](https://example.invalid/jira/MEDIA-103) Add video captions in the CMS | Shared editorial tools | Live for editors from 15 January 2027. Editors can upload caption files and preview them before publishing a video. |
| N04 | [MEDIA-104](https://example.invalid/jira/MEDIA-104) Add article bookmark button | North Star News Web | Status is Done and staging QA passed. Production deployment is not confirmed. |
| N05 | [MEDIA-105](https://example.invalid/jira/MEDIA-105) Refactor recommendation service | Popcorn Entertainment Web | Deployed to production. No reader-visible change, measured benefit or stakeholder action is described. |
| N06 | [MEDIA-106](https://example.invalid/jira/MEDIA-106) Launch entertainment quiz hub | Popcorn Entertainment Web | Live from 8 January 2027, but the same launch was already announced in the December 2026 email. No material new capability has been added. |
| N07 | [MEDIA-107](https://example.invalid/jira/MEDIA-107) Improve image-delivery pipeline | North Star News Web | Backend change deployed. No reader-visible change or measured performance improvement is supplied. |

## 3. Coverage record

| Product and platform | Sources checked | Coverage result | Gap or next action |
| --- | --- | --- | --- |
| North Star News Web | January release list and linked issues | Updates found | Confirm production status of N04 |
| North Star News App | January app release list and rollout note | Updates found | Confirm Android availability for N02 |
| Popcorn Entertainment Web and App | January release list | No new stakeholder update recommended | None |
| Shared editorial tools | January CMS release list | Updates found | None |

Coverage is complete for the supplied synthetic sources. In a real cycle, inaccessible projects or incomplete release lists would be recorded here instead of being treated as “no updates”.

## 4. Ground truth: feature shortlist

The include, hold and exclude decisions below are the ground truth for this synthetic example. They were designed from the evidence before drafting the sample email. Another agent may phrase the shortlist or email differently, but it should reach the same decisions and preserve the same availability safeguards.

| ID | Recommendation | Reason |
| --- | --- | --- |
| N01 | **Include** | Live, directly visible to readers, and supported by a JIRA screenshot that still needs owner double-checking. |
| N02 | **Include with phased-rollout wording** | Useful subscriber feature, but only confirmed for iOS version 8.4 in phased rollout. Do not imply every reader has it. |
| N03 | **Include** | Live editorial capability with a clear workflow benefit. |
| N04 | **Hold** | Done and QA-passed on staging, but production availability is unconfirmed. |
| N05 | **Exclude** | Internal refactor with no described audience or operational benefit. |
| N06 | **Exclude** | Already announced in December, with no material new capability. |
| N07 | **Exclude** | Backend deployment without a described visible change or measured benefit. Do not claim faster loading. |

## 5. Owner selection

The email owner replies:

> Include N01, N02 and N03. Keep N04 for next month if it goes live. Omit N05, N06 and N07.

Only after this selection does the agent draft the email.

## 6. Review email draft

Subject: January product updates: easier article navigation, offline reading and video captions

Hello everyone,

Here are the January product updates from Harbourlight Media.

### North Star News

**Easier movement between article sections** ([MEDIA-101](https://example.invalid/jira/MEDIA-101))  
Platform: North Star News Web  
Availability: Launched on 12 January 2027

Article pages now have a persistent navigation bar, making it easier for readers to move between sections without returning to the homepage.

[Screenshot: new article navigation bar. Source: screenshot attached to MEDIA-101. Owner to double-check that it shows the final shipped design.]

**Offline reading begins rolling out on iOS** ([MEDIA-102](https://example.invalid/jira/MEDIA-102))  
Platform: North Star News App  
Availability: Phased rollout from 20 January 2027; iOS version 8.4

Signed-in subscribers can download articles for offline reading when version 8.4 reaches them. The update is being released in phases, so it may not be available to every iOS reader yet.

### Shared editorial tools

**Caption upload and preview for videos** ([MEDIA-103](https://example.invalid/jira/MEDIA-103))  
Platform: Shared CMS  
Availability: Launched for editors on 15 January 2027

Editors can now upload caption files and preview them in the CMS before publishing a video.

Please try the new features and let the product team know if anything does not work as expected.

## 7. Unresolved checks before sending

1. Owner to double-check the N01 screenshot against the final shipped North Star News Web design.
2. Refresh N02 rollout status close to the send date. Confirm whether Android availability can now be stated; if not, keep the iOS-only phased-rollout wording.
3. Keep N04 out of this email unless production availability is confirmed before sending and the owner approves adding it.
4. Confirm whether JIRA source links should remain in the final sending copy or be removed after review.

## 8. Why this example behaves safely

- It separates JIRA completion from production availability.
- It describes a phased app rollout without implying universal access.
- It excludes internal work with no described stakeholder benefit.
- It avoids repeating a feature announced in the previous month.
- It does not invent performance or traffic improvements.
- It treats the screenshot as evidence to verify, not as automatically correct.
- It waits for owner selection before drafting.

# Draft monthly product email to non-technical stakeholders using JIRA

An agent skill for turning a month of product releases in JIRA into a plain-language update email for non-technical stakeholders, without overstating what has actually launched.

It collects release evidence from JIRA, recommends which features are worth announcing, waits for the owner's selection, drafts the email with a source link beside every feature, and keeps unresolved launch facts visible until they are confirmed.

## Why this exists

Monthly product emails often fail in two opposite ways:

1. They copy the release log, including refactoring and housekeeping nobody outside engineering cares about.
2. They announce features as “live” when the issue is merely Done, QA has passed on staging, or an app rollout has only reached a small percentage of users.

This skill separates **evidence**, **selection**, and **drafting**. A Done status is treated as a lead to verify, not proof of availability.

## What it does

- Inventories releases, hotfixes, phased app rollouts, and manual activations for a reporting month
- Screens complete release lists, including stories, tasks, and bugs
- Groups related issues around one coherent user outcome
- Recommends include / optional / hold / exclude, with stable IDs for review
- Distinguishes planned, QA-passed, deployed, enabled, phased, paused, and rolled-back states
- Finds screenshots for design changes, searching JIRA attachments first, then linked Figma or Confluence sources
- Drafts a concise email grouped by product or publication
- Keeps a source link beside every feature for reviewer fact-checking
- Flags coverage gaps instead of claiming “no updates” when a project was inaccessible
- Compares against the last sent email to avoid repeat announcements

## What it does not do

- It does not edit JIRA. Collection is read-only.
- It does not send the email or contact colleagues.
- It does not invent launch dates, rollout percentages, or performance improvements.
- It does not treat a Figma or Confluence mock-up as proof of the shipped design. Screenshots are flagged for owner double-checking before sending.
- It does not treat silence from reviewers as approval.
- It does not include credentials. Sign-in stays with the user or the connected tool's own authorisation flow.

## How to use it

Install or attach `SKILL.md` in an agent product that supports skills, then start a monthly cycle with a prompt like:

```text
Use $draft-monthly-product-email-for-non-technical-stakeholders-jira for January 2027.
Send window: first week of February.
Products/platforms: Example News Web, Example News App, shared CMS.
Release links: [paste links].
Previous sent email: [link or text].

Keep JIRA read-only. Return a feature shortlist first and wait
for my selection before drafting the email.
```

If your agent product does not support skill folders, paste the contents of `SKILL.md` into the conversation with the same kickoff information. Behaviour will vary by model, context length, file access, and tool access; the Markdown instructions are portable, but identical behaviour everywhere is not guaranteed.

## Configuration

Copy `config.example.yaml` and replace the example products, section order, languages, and terminology with your organisation's own values. Keep internal project keys, private URLs, and contributor assignments in your private configuration, not in a public fork of the skill.

## Repository structure

```text
README.md
SKILL.md
config.example.yaml
LICENSE
examples/synthetic-media-month.md
tests/README.md
```

## Status

Version 0.1. The workflow is based on a real monthly product-email process, generalised with synthetic data. A worked media-company example and behavioural tests with explicit ground truth are included. All four behavioural tests passed in separate fresh Muse and ChatGPT chats on 29 December 2026. Gemini (Auto mode) passed three of four original prompts; the remaining test exposed a current-date versus reporting-cutoff ambiguity, and a clarified rerun passed. Broader coverage and repeat runs are still needed before a 1.0 release.

## Licence

Apache-2.0. See `LICENSE`.

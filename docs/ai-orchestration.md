# AI Orchestration

AI is used across research, development and reporting, but under a fixed rule: it proposes and implements, a human decides and deploys.

## Where AI Is Used

| Activity | What AI does | What stays human |
| --- | --- | --- |
| Daily reporting | Reads collected reports and writes a digest per bot | Reading and judging the digest |
| Backlog | Proposes changes with evidence | Approving or rejecting each item |
| Development | Implements approved items on a branch, with tests | Pull-request review and merge |
| Research | Replays data, evaluates strategy ideas, explains results | Deciding what to test and what to retire |
| Documentation | Keeps bot guides and strategy records current | Final review |

## The Daily Digest

A scheduled task runs after the report collector each morning. For each bot, the digest covers:

- Process health and data freshness
- Opportunity and trade counts, with exits grouped by reason
- The most interesting markets of the day
- The best trade of the day, profitable or not, and why it did or did not make money
- Recommended changes when nothing meaningful happened, so a quiet day still produces direction

## Backlog Items

Every proposal must state:

- The current setting or behaviour
- The proposed change
- The expected result
- Why that specific value or approach was chosen

Only the engineer can change an item's status. Rejected items stay in the backlog with the reason, so the same idea is not proposed again without new evidence.

## Development Workflow

1. The engineer picks an approved backlog item.
2. Claude Code works in the dev copy on a dedicated branch. It cannot read secrets, reach the database or push to `main`.
3. For larger changes, the session stops after an investigation phase and waits for approval before writing code.
4. A pull request is opened and reviewed by the engineer.
5. After merge, the run copy pulls `main` and the bot is restarted. The change is recorded in the deploy log.

![Operations loop](images/operations-loop.svg)

## Reusable Procedures

Repeated work is captured as written procedures that AI can follow, for example onboarding a new bot into the fleet structure (private repository, run and dev copies, documentation, reporting and digest) or retiring a bot cleanly.

## What AI Does Not Do

- Hold or read wallet keys, API keys or other secrets
- Send transactions or place orders
- Merge pull requests or deploy to a running bot
- Change capital limits or live trading settings without an approved backlog item

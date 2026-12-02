# Architecture

This document describes the system at a level that explains the engineering decisions without exposing any strategy, parameter or infrastructure detail.

![High-level architecture](images/architecture.svg)

## Layers

| Layer | Responsibility |
| --- | --- |
| Human technical oversight | Architecture, approvals, merges, capital and deployment decisions |
| AI orchestration | Report analysis, backlog proposals, code changes on branches, documentation |
| Trading bots | Market observation, opportunity detection, simulation and execution |
| External markets | EVM L2s, DEXs, perp venues and market data providers |

## Repository Layout

- **One private repository per bot.** Each bot is versioned, reviewed and deployed on its own. Collaborators can be given access to a single bot without seeing the others.
- **A fleet control repository.** Holds the cross-bot material: digest instructions, per-bot backlogs, deploy logs and daily digests.
- **Per-bot strategy records.** Each bot keeps a document describing how its active strategies work, and a separate record of retired strategies with the reason each was retired.

## Runtime Layout

- **Run copy.** The copy a bot runs from. It stays on `main` and only changes by pulling reviewed code. It is the only place where secrets exist.
- **Dev copy.** The copy AI tooling works in. It has no secrets and no route to the running process.
- **Shared database.** Bots write market, opportunity and trade records to PostgreSQL in Docker, bound to localhost only.
- **Hosts.** Bots run on a local workstation or on a cloud host when latency to a venue matters.

## Data Flow

1. Bots observe markets and write records to the database.
2. A scheduled report collector extracts status and daily reports into files. It uses no AI.
3. A scheduled AI task reads those files and writes the daily digest and backlog proposals.
4. The engineer approves or rejects proposals.
5. Approved changes are implemented on a branch in the dev copy and opened as a pull request.
6. After review and merge, the run copy pulls `main`, the bot restarts and the deploy log is updated.

![Operations loop](images/operations-loop.svg)

## Why This Shape

- AI output is only ever a proposal or a pull request. Nothing it produces reaches a running bot without a human merge.
- Reporting is decoupled from AI. The collector is plain scripting, so it is cheap, deterministic and keeps AI away from the database.
- Bots are independent. A failing or retired bot can be stopped and archived without touching the others.

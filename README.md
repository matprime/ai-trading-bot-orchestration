# AI Trading Bot Orchestration

**AI-assisted engineering, blockchain research and automated trading infrastructure**

<p align="center">
  <img src="docs/images/architecture.svg" alt="High-level architecture: human oversight, AI orchestration layer, private trading bots, external markets" width="540">
</p>

## Project Overview

An independently developed ecosystem for AI-assisted development, monitoring and continuous improvement of proprietary blockchain trading systems.

The project combines AI-assisted software engineering, distributed bot operations and quantitative market research across multiple EVM L2s and perp venues.

Its objective is an engineering environment where AI does the repetitive analysis and implementation work, while every decision that changes a running system stays with a human engineer.

## Core Capabilities

- AI-assisted development with Claude Code in a sandboxed, least-privilege setup
- Multi-chain market monitoring and data collection
- Shadow execution: strategies run on live market data with simulated orders before any capital is used
- Scheduled reporting pipeline feeding a daily AI-written digest per bot
- Evidence-based backlog: every proposed change states the current setting, the expected result and the rationale
- Human approval gate and pull-request review before any change reaches a running bot
- Explicit viability criteria, with unprofitable strategies retired and documented

## Operations Loop

The loop that runs every day across the fleet. Amber steps are human decisions.

<p align="center">
  <img src="docs/images/operations-loop.svg" alt="Daily operations loop: bots, database, report collector, AI digest, backlog, human approval, Claude Code branch, pull request, deploy" width="540">
</p>

## Strategy Lifecycle

```mermaid
flowchart TD
    A[Market Data Collection] --> B[AI-Assisted Research and Analysis]
    B --> C[Strategy Hypothesis]
    C --> D[Implementation and Code Review]
    D --> E[Backtesting and Shadow Execution]
    E --> F{Human Approval}
    F -->|approved| G[Deployment and Monitoring]
    F -->|rejected| C
    G --> H[Continuous Improvement]
    H -->|feedback loop| B
    G -->|fails viability criteria| R[Retired and documented]
```

## Design Principles

- **AI never holds keys.** Bots sign and send their own transactions. AI tooling cannot read secrets or wallet keys.
- **Separate run and dev copies.** Bots run from a copy that changes only by pulling reviewed code. AI works in a separate copy on branches.
- **Least privilege.** The AI coding environment is sandboxed, has no direct database or network access, and cannot push to main.
- **Evidence before capital.** New strategies run in shadow mode first. A strategy that does not meet its viability criteria is retired, with the reason recorded.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | Components, repository layout and data flow |
| [AI Orchestration](docs/ai-orchestration.md) | How AI is used in research, development and reporting |
| [Research Workflow](docs/research-workflow.md) | Hypothesis, shadow testing, viability criteria and retirement |
| [Security](docs/security.md) | Isolation, secrets handling and access control |

## My Role

**System Architect and Lead Engineer (solo project)**

- Designed the system architecture and engineering workflows.
- Built the AI-assisted development, reporting and review process.
- Designed the multi-chain data collection and analytics infrastructure.
- Defined the strategy validation methodology and viability criteria.
- Own every deployment decision and operational review.

## Technology Stack

Blockchain and DeFi · EVM L2s · Perp venues · Node.js · PostgreSQL · Docker · Claude Code · GitHub · Cloud and dedicated hosts

## Intellectual Property and Confidentiality

This repository is a public technical portfolio and architectural overview only.

Bot source code, trading algorithms, execution logic, datasets, market intelligence and research results are kept in private repositories because of their commercial value.

No proprietary strategies, credentials, server configurations or confidential data are disclosed here.

## Project Status

Active research and development. Strategies are added, tested in shadow mode, run live with small capital once validated, and retired when they fail their viability criteria.

# Security

The security model assumes that AI tooling will occasionally do the wrong thing, and makes sure that the wrong thing cannot touch funds, secrets or a running bot.

## Principles

- **Least privilege by default.** Every component gets only the access its job requires.
- **Humans hold the keys.** Wallet keys and API credentials exist only in the run copy of each bot and are never visible to AI tooling.
- **Separation of duties.** AI writes code. Humans review, merge and deploy.

## AI Development Environment

Claude Code runs under a locked-down configuration:

- Sandboxed shell commands that can write only inside the working folder
- No direct network access from commands
- Secret files, SSH keys and legacy folders unreadable
- Commands require approval unless explicitly allowed for unattended tasks
- Pushes to `main` denied
- External tool integrations disabled, which also keeps context small

The configuration was verified with self-tests that attempt to read blocked files through several routes.

## Secrets

- Secrets live only in local environment files in the run copy and are excluded from version control.
- Example configuration files are scrubbed before any commit.
- Repositories are checked for secrets before their first push.
- Any credential exposed by mistake is revoked and replaced, not just removed.

## Infrastructure

- The database is bound to localhost only.
- Cloud hosts are accessed through the provider's console with role-based access rather than open SSH.
- Each bot lives in its own private repository, so access can be granted per bot.

## Live Execution Safeguards

- Live trading is enabled per bot and per market, starting with a single market.
- Hard caps on position size and on losses from failed transactions.
- A pre-flight check runs before a live bot starts.

## This Repository

This public repository was created from scratch with no shared history, so no commit from a private repository can leak through it.

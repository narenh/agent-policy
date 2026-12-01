# Project tiers

Shared policy for every coding agent working for Naren (Claude Code, OpenCode, any
other). This file is the single source of truth. Don't keep a private copy of it;
if it needs to change, edit it here and push.

Each project declares its tier with one line in its own `AGENTS.md` (or
`CLAUDE.md`):

    Project tier: 1

If a project has no tier line, ask Naren once, then add the line.

The tier sets the bar for **both** building and reviewing. A builder doesn't
gold-plate a tier 1 tool, and a reviewer doesn't demand tier 3 rigor from one.

## Tiers

| Tier | What it is | Build and review for | Skip |
|---|---|---|---|
| **1: Personal tool** | Mainly Naren, used occasionally. A failure is an annoyance and easy to redo. | The main use path works. Everything in the safety floor. | Test coverage, test suites beyond what protects a safety-floor path, edge-case polish, UX nits, multiple review rounds. |
| **2: Home infrastructure** | Others in the house depend on it, or it runs core services (DNS, DHCP, backups, UPS, Home Assistant). | Realistic paths are correct. Failures are safe and recoverable. Tests for risky logic. | UI polish, rare edge cases, coverage targets. |
| **3: Shipping app** | Outside users, money, or their data. | Everything: tests and coverage, edge cases, UX, accessibility, a security review. | Nothing. |

## Safety floor (every tier)

Always check for these and always report them, whatever the tier:

- Data loss, or anything destructive without a way back.
- Security exposure: auth bypass, an unintended internet-facing surface, injection.
- Breaking other infrastructure (e.g. locking Naren out of the router, corrupting
  DHCP reservations, taking a host down).
- Secrets in code, logs, commits or output.

## How reviews work

- Review the whole feature once at the project's tier, not just the newest diff.
  Report every finding at or above the bar in that one pass. Findings below the
  bar are left out, not listed as "nice to have".
- Don't give conditional approvals ("approved once X is fixed"). Approve or don't.
- Re-reviews check the fixes and anything they broke, and nothing new below the bar.

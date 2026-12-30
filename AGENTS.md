# genesis builder guide

When stuck, uncertain, or recovering from context loss, reread the canonical PRD (or the governing mission or specification if no PRD exists), confirm the intended outcome and acceptance criteria, then continue within the approved scope.

## What this is

Investigate physical inventions through modeling, falsification and reproducible evidence.

## Read first

[README.md](README.md) · [STATE.md](STATE.md) · [MISSION.md](MISSION.md) · [MEMORY.md](MEMORY.md)

[VISION.md](docs/VISION.md) · [RESEARCH_CHARTER.md](docs/RESEARCH_CHARTER.md) · [GENESIS-001.md](missions/GENESIS-001.md)

## Product rules

Identify a result that would reject the hypothesis before modeling. Reserve validation claims for evidence that meets the research charter.

## Verify

From the repository root, check Markdown changes with `git diff --check`. Review research claims against the charter separately.

## Safety

- Production deploys need the owner's go-ahead.
- Tests never touch production or retained data.
- No secrets, credentials or customer data in Git or logs.
- Paid providers stay within their configured spend caps.
- No destructive data actions or history rewrites without the owner's go-ahead.

## Working practice

Finish the authorized outcome and measure the simplest baseline first. If results stall, revisit assumptions and retain failed evidence. Keep independent checks separate and update [status](STATE.md), [mission](MISSION.md) and [lessons](MEMORY.md) when their evidence changes.

# GTM-GSD

**GSD-grade discipline for getting users and paying customers.** A phase-gated, artifact-producing marketing & sales workflow for software engineers who are skilled with AI and clueless about marketing — tuned for open-source / protocol-level projects.

Plain markdown. No harness lock-in. No model lock-in. Works with any capable LLM that can read files and follow instructions; degrades gracefully to copy-paste into a chat window.

## Why this exists

Engineers have GSD-grade process for code (phases, artifacts, quality gates, subagents) and zero process for the part that decides whether a project lives. A survey of ~25 existing AI marketing systems (Aug 2026) found three gaps nothing covers:

1. **No traction-milestone spine** — everything organizes by channel/discipline; nothing says "your exit gate is 10 activated users."
2. **No reality gates** — nothing verifies against signups/analytics/payments before advancing.
3. **No OSS/dev-native funnel** — everything assumes SaaS landing pages and email lists, not READMEs, relays, and Show HN.

GTM-GSD is those three gaps, filled.

## The system in one picture

```
Phase 0  POSITIONING    → POSITIONING.md      gate: every claim evidence-backed, alternatives honest
Phase 1  VALIDATION     → COMMITMENTS.md      gate: ≥5 Mom-Test conversations → ≥3 commitments
Phase 2  FRONT DOOR     → FRONTDOOR-AUDIT.md  gate: a stranger reaches hello-world in <5 min
Phase 3  FIRST USERS    → GTM-STATE.md        gate: 10 ACTIVATED users in one atomic network
Phase 4  FIRST REVENUE  → OFFER.md            gate: ≥1 cleared payment (sats or fiat)
Phase 5  CHANNEL ENGINE → CHANNEL-TEST.md ×N  gate: 1 channel with known cost-per-activated-user
```

Every phase: agent does ~80–95% (research, drafting, lists, tracking, auditing); the human does a short list of things only a human may do (hold 5 conversations, post under their own name, approve sends, take the money).

Three standing rules enforced everywhere (see `SYSTEM.md`):
- **Reality gates** — phases exit on observable outcomes declared in advance, never on artifact completion.
- **Verifier separation** — the agent that produced an artifact never judges it (`skills/audit-gate.md` runs in a fresh session/agent).
- **Provenance** — no invented numbers, ever. Unverifiable claims are gate failures.

## Install

The system is a directory of markdown. "Installing" means: get `SYSTEM.md` into your agent's system context and let it read the rest on demand.

| Harness | How |
|---|---|
| **Claude Code** | Copy `gtm-gsd/` into the project. Add one line to `CLAUDE.md`: `For marketing/GTM work, read gtm-gsd/SYSTEM.md first and follow it.` Optionally symlink `skills/` entries into `.claude/skills/` (each file works as a skill body). |
| **Cursor / Codex / any repo-reading agent** | Copy the directory into the repo; point rules/AGENTS.md at `SYSTEM.md` the same way. |
| **Hermes-style agent (SOUL.md + skill library)** | Append `SYSTEM.md` to the agent's SOUL; drop `skills/*.md` into its skill library; put `templates/` where the agent keeps working files. |
| **OpenCLAW / gateway agent teams** | `SYSTEM.md` is the team's system prompt; assign `skills/audit-gate.md` to a *different* agent than the one doing the phase work (the separation is the point). |
| **Raw LLM API / chat (any model)** | Concatenate `SYSTEM.md` + `WORKFLOW.md` + the current phase skill into the system prompt. Keep `GTM-STATE.md` as a pasted document the model updates each session. Everything fits in any 32k+ context. |

Model guidance: written for frontier-class models but contains no model-specific syntax. Weaker models: run one phase per session and lean harder on the templates.

## Quickstart

1. Copy `templates/GTM-STATE.md` to your project root as `GTM-STATE.md`; fill in the header block (5 minutes).
2. Tell your agent: *"Read gtm-gsd/SYSTEM.md and GTM-STATE.md. Run the current phase."*
3. The agent routes to the right phase skill, produces the artifacts, and stops at every human-action checkpoint and approval gate.
4. Exit a phase only when `skills/audit-gate.md` — run fresh — says SHIP.

## Layout

```
SYSTEM.md                     the soul: identity, hard rules, state machine, style contract
WORKFLOW.md                   the 6 phases in detail: entry/exit gates, loops, weekly cadence
skills/
  00-positioning.md           Dunford-style positioning pipeline → POSITIONING.md
  01-validation.md            Mom-Test conversation protocol → COMMITMENTS.md
  02-front-door.md            mechanical discoverability/runnability audit + fixes
  03-first-users.md           atomic network, flintstoning, launch sequencing
  04-first-revenue.md         offer design, pricing, founder-sales funnel math
  05-channel-engine.md        Bullseye loop: brainstorm → rank → test 3 → focus
  audit-gate.md               the verifier: E/C/O verdicts, SHIP/FIX/BLOCK — run separately
  channels-freedom-tech.md    Nostr/Bitcoin-native channel deck (swap for your ecosystem)
templates/                    skeletons for every artifact the phases produce
```

## Provenance

Methodology distilled from: April Dunford (positioning), Rob Fitzpatrick (The Mom Test), Weinberg/Mares (Traction/Bullseye), Pete Kazanjy (Founding Sales), YC/Gustaf Alströmer (funnel math), Sean Ellis (experiment loop), Brian Balfour (channel-model fit), Andrew Chen (The Cold Start Problem), the public GTM handbooks and histories of PostHog, Plausible, and Supabase, and the verdict/gate design of Kai Marketing OS ([cgallic/kai-cmo-harness](https://github.com/cgallic/kai-cmo-harness)).

License: MIT.

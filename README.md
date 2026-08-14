# GTM

**GSD-grade discipline for getting users and paying customers.** A phase-gated, artifact-producing marketing & sales workflow for software engineers who are skilled with AI and clueless about marketing — tuned for open-source / protocol-level projects.

Plain markdown. No harness lock-in. No model lock-in. Works with any capable LLM that can read files and follow instructions; degrades gracefully to copy-paste into a chat window.

## Why this exists

Engineers have GSD-grade process for code (phases, artifacts, quality gates, subagents) and zero process for the part that decides whether a project lives. A survey of ~25 existing AI marketing systems (Aug 2026) found three gaps nothing covers:

1. **No traction-milestone spine** — everything organizes by channel/discipline; nothing says "your exit gate is 10 activated users."
2. **No reality gates** — nothing verifies against signups/analytics/payments before advancing.
3. **No OSS/dev-native funnel** — everything assumes SaaS landing pages and email lists, not READMEs, relays, and Show HN.

GTM is those three gaps, filled.

## What it can do, in plain terms

GTM is a step-by-step playbook your AI assistant follows to take a software project from "nobody uses this" to "people pay for this." It can:

1. **Find the right words for your project** — mines your code, docs, and community for evidence, then writes what it is, who it's for, and what it replaces, in language those people instantly get. Hype words are banned; every claim needs a source.
2. **Check that anyone actually wants it, before you waste months** — prepares five short casual conversations for you and scores the results honestly: only people giving time, reputation, or money count. Compliments count as failure.
3. **Fix your front door** — verifies a stranger can understand and try the project in 5 minutes (link previews, README, license, install steps) and drafts the fixes.
4. **Get your first 10 real users** — picks one small, tight community instead of "the whole internet," prepares personal invites and launch posts in that community's own voice, and scripts your one-on-one onboardings.
5. **Get your first paying customer** — designs what to charge for (never the free protocol itself: hosting, support, convenience), sets a price, builds the outreach list, and writes the sales-call script. You follow the script; the math it tracks makes silence feel like statistics, not rejection.
6. **Find the one channel that keeps working** — runs small, cheap experiments and measures what each new user actually cost.

Two rails run through everything: the AI **never publishes, sends, or spends without your explicit OK**, and a second, independent auditor agent must sign off on each phase's *real-world results* before the next phase unlocks. You do the few genuinely human hours (conversations, demos, posting as yourself); the AI does the other ~80–90%.

## The system in one picture

![GTM workflow — six reality-gated phases](assets/gtm-workflow.svg)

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

The system is a directory of markdown. "Installing" means: get the directory into your project and point your agent at `SYSTEM.md`.

**Fastest path — paste this into any capable agent session opened at your project root:**

```
Install GTM from https://github.com/JeroenOnNostr/gtm :
1. Run: git clone --depth 1 https://github.com/JeroenOnNostr/gtm.git gtm && rm -rf gtm/.git
2. Run: mkdir -p .gtm && cp gtm/templates/GTM-STATE.md .gtm/GTM-STATE.md
3. If this project's repo is public, add `.gtm/` to .gitignore (it will hold real
   names, verbatim quotes, and sales-pipeline data that must not be published).
4. Read gtm/SYSTEM.md, then fill the header block of .gtm/GTM-STATE.md by
   interviewing me.
5. Finish by telling me the current phase and my next moves.
```

Step 1 vendors GTM into the project (MIT — committing it is fine). A different directory name or location works too; just use that path in every prompt below.

Per-harness wiring:

| Harness | How |
|---|---|
| **Claude Code** | Add one line to the project's `CLAUDE.md`: `For marketing/GTM work, read gtm/SYSTEM.md first and follow it.` That is all that's required — the agent loads phase skills by path. (Optional: wrap a phase skill as a native slash-skill by creating `.claude/skills/gtm-<name>/SKILL.md` with a `description:` frontmatter whose body says "Read and follow gtm/skills/<name>.md" — a bare symlinked `.md` will NOT register as a skill.) |
| **Cursor / Codex / any repo-reading agent** | Copy the directory into the repo; point rules/AGENTS.md at `SYSTEM.md` the same way. |
| **Hermes-style agent (SOUL.md + skill library)** | Append `SYSTEM.md` to the agent's SOUL; drop `skills/*.md` into its skill library; put `templates/` where the agent keeps working files. |
| **OpenCLAW / gateway agent teams** | `SYSTEM.md` is the team's system prompt; assign `skills/audit-gate.md` to a *different* agent than the one doing the phase work (the separation is the point). |
| **Raw LLM API / chat (any model)** | Concatenate `SYSTEM.md` + `WORKFLOW.md` + the current phase skill into the system prompt. Keep `GTM-STATE.md` as a pasted document the model updates each session. Everything fits in any 32k+ context. |

Model guidance: written for frontier-class models but contains no model-specific syntax. Weaker models: run one phase per session and lean harder on the templates.

## Quickstart: the three prompts

After install, everything runs on three prompts. All phase artifacts accumulate in `.gtm/` — one portable folder holding the whole GTM history, plus a generated `CANVAS.html` one-page overview.

**1. Work session** — the default; run it whenever you have GTM time:

```
Read gtm/SYSTEM.md and .gtm/GTM-STATE.md. Run the current phase.
```

The agent routes to the right phase skill, produces the artifacts, and stops at every human-action checkpoint and approval gate. Every session ends with a **"Your next moves"** block: at most 3 fully self-contained actions (the literal message to send, the exact questions to ask, how to hand results back) and direct questions with defaults instead of "still open" status lines — you should never have to ask "ok, but how?".

**2. Audit** — in a **fresh session or a different agent** than the one that did the work (this separation is the core quality mechanism; do not skip it):

```
Read gtm/skills/audit-gate.md and .gtm/GTM-STATE.md. Audit the current phase's
artifacts against its exit gate. You did not write them.
```

A phase advances only on a SHIP verdict.

**3. Weekly review** — from Phase 3 onward, ~30 minutes:

```
Read gtm/SYSTEM.md and .gtm/GTM-STATE.md. Prepare the weekly review.
```

### Verify the install (agent-checkable)

- [ ] `gtm/SYSTEM.md` is readable from the project root (or your chosen path).
- [ ] `.gtm/GTM-STATE.md` exists with the header filled: current phase set, project facts and human constraints noted.
- [ ] Public repo → `git check-ignore -q .gtm/GTM-STATE.md` succeeds (the folder is ignored).
- [ ] Ask the agent *"where are we and what's next?"* — it should answer from the state file alone and end with a "Your next moves" block.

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
  CANVAS.html                 one-page visual overview of a project's GTM state (print to PDF)
assets/                       workflow diagram (SVG + editable .drawio source)
```

Per project, everything lands in a single `.gtm/` folder: the state file, every phase artifact, and a regenerated `CANVAS.html` — a one-page dashboard (phase progress, positioning, traction numbers, current gate, next actions) you can open in a browser or print to PDF.

## Provenance

Methodology distilled from: April Dunford (positioning), Rob Fitzpatrick (The Mom Test), Weinberg/Mares (Traction/Bullseye), Pete Kazanjy (Founding Sales), YC/Gustaf Alströmer (funnel math), Sean Ellis (experiment loop), Brian Balfour (channel-model fit), Andrew Chen (The Cold Start Problem), the public GTM handbooks and histories of PostHog, Plausible, and Supabase, and the verdict/gate design of Kai Marketing OS ([cgallic/kai-cmo-harness](https://github.com/cgallic/kai-cmo-harness)).

License: MIT.

# GTM-GSD — WORKFLOW

Six phases. Each defines: goal, entry, work, artifacts, **exit gate** (observable reality, declared in advance), and loop-back rule. Gates are judged by `skills/audit-gate.md` run separately — never by the actor.

---

## Phase 0 — POSITIONING (`skills/00-positioning.md`)

**Goal:** know what this is, for whom, instead of what — in writing, evidence-backed.
**Entry:** a project exists (repo, prototype, or spec).
**Artifacts:** `POSITIONING.md` (canvas: alternatives → unique attributes w/ evidence → value themes → who cares → market frame → one-liner + boilerplate).
**Exit gate:** audit passes: every attribute has evidence; alternatives list is honest (includes "do nothing" and "build it themselves"); a stranger reading only the one-liner can say what it replaces; the segment is narrow enough to name individual people in it.
**Loop-back:** none (this is the root). Revisit whenever a later phase invalidates it — that's normal, not failure.

## Phase 1 — VALIDATION (`skills/01-validation.md`)

**Goal:** confirm the pain is real and owned by the chosen segment *before* marketing anything.
**Entry:** Phase 0 gate passed.
**Artifacts:** hypothesis doc, target list (5–10 named people from the segment), Big-Three question prep, `COMMITMENTS.md` log.
**Exit gate:** ≥5 conversations held (by the human, per Mom-Test rules) AND ≥3 ended in **commitment or advancement** (they gave time, reputation, or money — intro made, pilot agreed, pre-order, "call me when X works"). Compliments count as failures.
**Loop-back:** <3 commitments after 5 convos → one more batch of 5 with adjusted hypothesis. Two failed batches on the same segment → back to Phase 0 (re-segment) or surface the kill discussion with the evidence. Do not soften this.

## Phase 2 — FRONT DOOR (`skills/02-front-door.md`)

**Goal:** a motivated stranger can discover, understand, and run the project in under 5 minutes.
**Entry:** Phase 1 gate passed (or run opportunistically anytime — it's cheap and mechanical).
**Artifacts:** `FRONTDOOR-AUDIT.md` (before/after), fixed README/landing/quickstart, LICENSE, OG/preview metadata, published release artifacts.
**Exit gate:** fresh-context agent + one real human stranger each reach the project's defined **activation event** (see Phase 3) or its hello-world from a cold link, in <5 min, with zero help. Bots/link-previews get real content (verify with a non-browser user agent). LICENSE exists.
**Loop-back:** n/a — iterate until green; failures here are always fixable.

## Phase 3 — FIRST USERS (`skills/03-first-users.md`)

**Goal:** 10 activated users inside ONE atomic network.
**Entry:** Phase 2 gate passed.
**Definitions (write these BEFORE any launch):** **activation event** = the observable action meaning someone actually used it (node online ≥24h, first successful request, first message routed — not stars, not signups). **Atomic network** = the smallest self-sustaining pocket (one city, one community, one conference, one stack's users).
**Work:** pick the atomic network + the hard side; **flintstone** (run the missing side yourself so the experience is never empty); manual 1:1 onboarding ("Collison install" — set them up on the spot, over a call or in a hallway); THEN launch posts in the network's own watering holes (`skills/channels-freedom-tech.md`), human posting under their own name and answering every comment.
**Artifacts:** atomic-network decision record, flintstone plan, onboarding script, launch post drafts, activation tracker in `GTM-STATE.md`.
**Exit gate:** **10 strangers** (not friends, not the flintstoned side) hit the activation event; source of each is known.
**Loop-back:** lots of traffic, no activation → Phase 2 (friction) or Phase 0 (wrong promise). No traffic → wrong watering holes; re-pick within the network before concluding anything bigger.

## Phase 4 — FIRST REVENUE (`skills/04-first-revenue.md`)

**Goal:** first cleared payment, via *protocol free, convenience paid*.
**Entry:** Phase 3 gate passed. (Bootstrappers may draft the offer earlier; the gate order stands.)
**Work:** design the paid layer (hosted / QoS / pre-configured hardware / support / multiplayer-enterprise features); price it (floors, sats-native options, charge-from-day-one with money-back guarantee instead of free trial); build the ICP list starting from *activated users and their employers* (warm before cold — always); prepare outreach + the scripted demo; run the funnel with honest math.
**Artifacts:** `OFFER.md`, ICP + account list, outreach sequences, demo script + objection bank, funnel tracker.
**Exit gate:** ≥1 payment cleared from a non-friend. (Target 3 to call it real.)
**Loop-back:** demos happen but nobody pays → offer/pricing problem, redesign `OFFER.md`. No demos from 50+ warm touches → back to Phase 3 (not enough pain concentration) with the reply data.

## Phase 5 — CHANNEL ENGINE (`skills/05-channel-engine.md`) — the standing loop

**Goal:** one repeatable channel with known acquisition math.
**Entry:** Phase 4 gate passed (revenue exists to aim at).
**Work:** Bullseye loop: brainstorm ALL channels (one written idea each — no channel dismissed without a sentence saying why) → rank into 3 rings → **test exactly 3** (each test: budget + timebox + the three questions: cost per activated user? volume available? right users?) → focus 80% on the winner until saturation → re-loop. Inside each test: hypothesis → ICE score → run → log to `GTM-STATE.md § Learnings`.
**Artifacts:** channel brainstorm sheet, ranking, one `CHANNEL-TEST.md` per test, learnings log.
**Exit gate (per cycle):** one channel where cost-per-activated-user is known, repeatable, and affordable under the business model (a free protocol cannot afford sales-led CAC — check the arithmetic, it decides, not taste).
**Loop:** permanent. This phase never "completes"; it cycles.

---

## Weekly cadence (from Phase 3 onward)

One 30-minute weekly review, agent-prepared, fixed agenda: metrics vs gate floor (5 min) → last week's experiments and what they taught (10) → this week's top 3 actions with owners (10) → pipeline/blockers (5). Output: appended to `GTM-STATE.md`. Skipping two consecutive reviews is a process smell the agent should name.

## Kill criteria (honesty clause)

The workflow must be able to conclude "don't market this." Standing signals: two failed validation batches on re-segmented audiences; activation <10 after three distinct watering-hole attempts inside a well-chosen atomic network; zero payments after 3 redesigned offers in front of activated users. The agent's duty is to surface the evidence and say it plainly — the decision is the human's.

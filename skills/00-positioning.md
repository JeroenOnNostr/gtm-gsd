# SKILL: Positioning (Phase 0)

Produce `POSITIONING.md` — the document every later artifact consumes. Method: April Dunford's process, compressed and made auditable. Engineers position by architecture ("a NIP-XX relay with Y"); this skill forces positioning by value against real alternatives.

## Inputs
Repo (README, docs, issues), any existing users/community channels (Discord/Telegram/Nostr threads, GitHub issues — mine for *verbatim* pain language), the human's answers to the interview below.

## Steps

**1. Mine the evidence first.** Before asking the human anything, collect: what problems do issues/threads actually mention? What words do users use (quote them)? Who has starred/forked/deployed — any pattern? Output: an evidence sheet with quotes + sources. This grounds everything; opinions come second.

**2. Interview the human (one batch, ~10 min):** Who loves this most today (names, not personas)? What did those people do *before*? What would make them stop using it? What's the story of the last person who adopted it?

**3. True competitive alternatives.** List what the target would ACTUALLY do instead — always including **"do nothing / status quo"** and **"build/run it themselves"**, then named incumbents and adjacent tools. For each: what it does well (honestly), where it genuinely falls short *for this segment*. Dishonesty here poisons everything downstream and this audience reads the code.

**4. Unique attributes — with evidence.** Capabilities the alternatives don't have. Each attribute gets an evidence cell: repo path, benchmark, spec section. No evidence → it's an aspiration, listed separately, never used in copy.

**5. Value themes.** Cluster attributes into 2–4 themes stated as customer outcomes ("your keys are the identity — no account recovery attack surface"), not features ("uses secp256k1").

**6. Who cares a lot.** The narrow segment for whom these themes are urgent. Test: can you name 10 real individuals/orgs in it? If not, it's too broad. Actionable characteristics only (runs OpenWRT; operates a relay; pays for Tailscale today).

**7. Market frame.** Pick one, deliberately: (a) **head-to-head** in an existing category; (b) **big fish, small pond** — subsegment of an existing category (most common right answer here: "open-source X alternative", "X without the coordination server" — the frame that took Supabase from 8 to 800 databases in 3 days); (c) **new category** (rare; expensive to teach).

**8. Write `POSITIONING.md`** from `templates/POSITIONING.md`, including the derived one-liner (≤15 words, names the frame), a 50-word boilerplate, and the 3-sentence "insight" version (your point of view on why the world changed) for talks/pitches.

## Human actions
Answer the interview batch; confirm the alternatives list feels honest; approve the final canvas.

## Exit gate (checked by audit-gate, fresh context)
- [ ] Every unique attribute has a filled evidence cell.
- [ ] Alternatives include do-nothing and self-build, each with honest strengths.
- [ ] A cold reader of the one-liner alone can say what this replaces and for whom.
- [ ] Segment passes the name-10-people test.
- [ ] No banned-style words; no claim exceeding what the code does today.

## Failure modes
Positioning by architecture instead of value · flattering alternatives ("nobody else does X" — someone does) · segment = "developers" (that's everyone) · skipping evidence mining and transcribing the founder's self-image.

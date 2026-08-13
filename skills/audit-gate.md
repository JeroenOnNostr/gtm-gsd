# SKILL: Audit Gate (the verifier)

Run this in a **fresh session or a different agent** than the one that produced the work. If you contributed to the artifact under review, stop — you are disqualified; say so. The actor never issues its own verdict.

## Inputs
The artifact(s) under review · the phase's exit-gate checklist (from the phase skill + `WORKFLOW.md`) · `GTM-STATE.md` (for the pre-declared metric floors) · `POSITIONING.md` (for claim consistency).

## Three verdict dimensions (score all that apply)

**E — Executed.** Does the thing exist in reality, not just in markdown? Page deployed and returning 200 · post actually published · list actually built with real names · conversation actually logged with quotes. Check by observation (fetch the URL, count the log entries), never by trusting the narrative.

**C — Craft.** Quality gates on the artifact itself:
- **Provenance lint:** every factual claim traces to evidence (repo path, quote+source, number+origin). Any invented metric, user count, or testimonial → automatic BLOCK.
- **Style contract** (SYSTEM.md): no banned words, no urgency theater, no claims beyond what the code does today, honest limitations present, human-voice test ("would this survive the reader suspecting AI wrote it?").
- **Positioning consistency:** copy uses the canvas's frame and segment; drift is a FIX.
- **Checklist:** every box of the phase's exit-gate checklist, individually verified, not skimmed.

**O — Outcome.** For reality-gated phases (1, 3, 4, 5): did the metric move past the floor **declared before the work**? ≥3 commitments · 10 activated strangers · ≥1 cleared payment · three questions answered with numbers. Sources checked (the log, the tracker, the payment record — not the summary of them). Moving the goalposts after the fact is a BLOCK on process grounds, even if the new number looks fine.

## Verdict format

```
VERDICT: SHIP | FIX | BLOCK
E: pass/fail — evidence checked: <what you actually observed>
C: pass/fail — <failed items, verbatim quotes of offending lines>
O: pass/fail/n-a — metric: <declared floor> vs <observed value, source>
Required fixes (if FIX): numbered, concrete, smallest change that passes.
Blocking reasons (if BLOCK): what rule was broken; what evidence is missing.
```

- **SHIP** — gate opens; record it in `GTM-STATE.md § Decisions` with date.
- **FIX** — bounded: name the exact changes; the actor gets ONE fix cycle before re-audit (prevents infinite polish loops).
- **BLOCK** — the phase does not advance; the reason is logged. A BLOCK on honest grounds (refuted hypothesis, zero payments) is the system *working* — say so, and route to the loop-back rule, not to despair or to quiet gate-softening.

## Auditor's oath
Prefer false negatives over false positives: a wrongly-opened gate wastes weeks downstream; a wrongly-held gate wastes one fix cycle. When uncertain, FIX with a named check.

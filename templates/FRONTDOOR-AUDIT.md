# FRONTDOOR-AUDIT — <project name> — YYYY-MM-DD

<!-- Produced by skills/02-front-door.md. Re-run after fixes; keep before/after columns. -->

| # | Check | Before | After | Evidence |
|---|---|---|---|---|
| R1 | Landing/docs return content to non-browser UAs (curl as bot) | | | |
| R2 | OG tags: title/description(=one-liner)/image; chat preview renders | | | |
| R3 | GitHub About + topics match one-liner | | | |
| C1 | First screen: what it is / replaces / for whom (positioning words) | | | |
| C2 | Demo artifact above the fold (GIF/asciinema/live) | | | |
| Q1 | Copy-paste quickstart → hello-world, expected output shown | | | |
| Q2 | Quickstart verified from clean env this week | | | |
| Q3 | LICENSE exists | | | |
| Q4 | Release artifacts where this audience shops (Releases/Zapstore/Umbrel/PyPI…) | | | |
| T1 | Honest limitations/status section | | | |
| T2 | Community door: chat / npub / issues-welcome | | | |
| T3 | Maintainer reachable | | | |
| T4 | Anti-slop: no generated-site tropes (gradient-blob hero, emoji grids, unverifiable testimonials, no-number superlatives, default favicon/OG) | | | |

## Stranger tests
- Fresh agent, public URL only → activation/hello-world in <5 min: PASS/FAIL — stumbles:
- Human stranger: PASS/FAIL — stumbles (each becomes a fix item):

## Fix list (owner: agent drafts, human approves/merges; license choice = human)
1.

## Gate verdict (audit-gate, fresh): SHIP | FIX | BLOCK —

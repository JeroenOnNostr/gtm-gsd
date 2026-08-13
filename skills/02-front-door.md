# SKILL: Front Door (Phase 2)

Mechanical audit + fix: a motivated stranger must be able to discover, understand, and run the project in <5 minutes. Real projects fail here constantly (403s to crawlers, JS-only pages invisible to previews and search, missing LICENSE). Everything in this skill is agent-checkable and mostly agent-fixable.

## Audit checklist (produce `FRONTDOOR-AUDIT.md`, before/after)

**Reachability (test as a non-browser):**
- [ ] Landing page + docs return real content to `curl -A "Mozilla/5.0"` AND to a bot-ish UA (`curl -A "Slackbot-LinkExpanding"` / `facebookexternalhit`). A 403 or empty JS shell = the front door is closed to link previews, search, and AI-era discovery.
- [ ] OG/preview tags: title, description (uses the POSITIONING.md one-liner), image. Paste the link in a chat client — does a sane card render?
- [ ] The GitHub repo About field, description, and topics are set and match the one-liner.

**Comprehension (10-second test):**
- [ ] First screen of README/landing answers: what is it, what does it replace, who is it for — in the positioning one-liner's words, not architecture-speak.
- [ ] A demo artifact exists above the fold: GIF, asciinema, screenshot, or live instance.

**Runnability (5-minute test):**
- [ ] A copy-pasteable quickstart: one-liner install (`curl | sh` with checksum, Docker run, `cargo install`, APK) → visible hello-world/activation, with expected output shown.
- [ ] Quickstart tested from a clean environment this week (agent: actually run it in a container/VM if possible; else trace every step against the current release).
- [ ] **LICENSE file exists.** No license = legally nobody may use it. Table stakes, frequently missed.
- [ ] Release artifacts published where this audience gets software (GitHub Releases; for this scene also Zapstore/Umbrel/Start9 where applicable; PyPI/npm/crates for libraries).

**Trust surface:**
- [ ] Honest limitations/status section (early-stage candor builds trust here; absence of it reads as either naivety or spin).
- [ ] A door to the community: chat link, npub, issues welcome note. For this scene: the project should have an npub, and releases should be announced from it.
- [ ] Contact/maintainer identity visible (anonymous is fine; *unreachable* is not).
- [ ] **Anti-slop check:** no public surface pattern-matches to generated-site tropes. Concrete markers, any of which fails the check: generic gradient hero with abstract blob art · emoji feature grids · testimonial/logo cards with no verifiable names · superlative copy with no numbers ("blazingly fast", "enterprise-grade") · default favicon/OG image left in place · stock section order that reads template-first, content-second. An obviously-AI site signals "the maker doesn't sweat details" — for infrastructure software that is fatal, and **no standalone site is better than a generic one**: fall back to a great README and add a page only when a specific job demands it (e.g., a comparison page owning a search intent), built with human design judgment.

## Fix pass
Agent drafts all fixes (README rewrite using POSITIONING.md, OG tags, quickstart, LICENSE recommendation — human picks the license, that's a legal choice). Human approves and merges. Infra fixes (403s, prerendering) get a concrete recipe, not a vague recommendation.

## Exit gate (fresh-context verification — the point is zero shared knowledge)
- [ ] A fresh agent given ONLY the public URL reaches hello-world following only public docs, in <5 min of steps.
- [ ] One real human stranger (or the most distant person available) does the same. Log where they stumble — every stumble is a fix item.
- [ ] Reachability checks green with non-browser user agents.

## Failure modes
Quickstart that assumes the maintainer's environment · README that leads with architecture · fixing the landing page while the repo About line still says "WIP experiments" · prerender fix that breaks the app · declaring victory without the stranger test.

# Example audit

A real run, lightly redacted. The source was a video on "leveling up your AI agent setup" — the kind that circulates constantly. Three concrete recommendations.

The point of this example isn't the specific verdicts. It's the shape: **most claims resolve to *already-have-it* or *adopt-partially*, and one of them had already been decided weeks earlier and forgotten.**

---

```
SOURCE   "Level up your agent setup" — video, ~35 min
CLAIMS   3 concrete recommendations

─────────────────────────────────────────────────────────

CLAIM 1  "Add a vector database so your agent has real memory."

  → checked against: existing memory directory + session-start hook
  → verdict: already-have-it
  → reasoning: memory is already file-based, loaded at session start, with
    a nightly consolidation pass. A vector DB would replace a working
    system with a hosted dependency to solve a retrieval problem that
    isn't currently the bottleneck. The video never says what breaks
    without one.

─────────────────────────────────────────────────────────

CLAIM 2  "Route all your MCP servers through a gateway for
          centralized management."

  → checked against: decision log — this exact question, evaluated
    2026-07-19, verdict "rejected"
  → verdict: reject-for-now
  → reasoning: already decided. Duplicates existing MCP config, and the
    gateway requires a container runtime not installed here. Cited the
    prior entry rather than re-reasoning it.

    ⚠ This is the one that mattered. Without step 2, this would have been
    re-litigated from scratch for the second time in a month.

─────────────────────────────────────────────────────────

CLAIM 3  "Restart your session at 40-50% context, not at the limit —
          and use [Tool] to track it."

  → checked against: nothing to check; this is a behavioural claim
  → verdict: adopt-partially
  → reasoning: the PATTERN is sound and genuinely new here — instruction
    adherence degrades well before the hard limit, so waiting for the
    wall means the last stretch of work happens degraded.

    The PRODUCT is not needed. The tracking tool is a paid subscription
    for something the client already displays. Adopted the discipline,
    skipped the purchase.

─────────────────────────────────────────────────────────

NEW HERE     One thing: restart at 40-50% context, not at the limit.
NOT NEEDED   Vector DB (already solved), MCP gateway (already rejected),
             the tracking subscription (already visible for free).
LOGGED TO    decision log — 3 entries, incl. the re-confirmed rejection
```

---

## What this run cost, and what it saved

35 minutes of video, ~4 minutes of audit. One genuinely useful idea adopted, one subscription avoided, and one already-settled question closed by citation instead of being argued through a second time.

The third outcome is the one that compounds. Six weeks later, the next video pushing a gateway gets a ten-second answer.

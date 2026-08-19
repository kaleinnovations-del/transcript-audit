---
name: transcript-audit
description: Audit a video transcript, blog post, or article against the user's actual setup before adopting its advice. Use when the user pastes a transcript, URL, or article and asks whether it applies to them, whether they should adopt it, whether it's worth doing, or "should we do this?". Verifies claims against real config and code, checks prior decisions so settled questions aren't re-litigated, honors standing constraints, separates the reusable technique from the vendor pitch, and returns a plain verdict.
---

# Transcript Audit

Someone sent you a 40-minute video about how to work with coding agents. Or a blog post. Or a thread. It sounds compelling. Before you rebuild your setup around it — check whether any of it actually applies to you.

Run this when a transcript, article, or URL shows up and the real question is *"does this apply to me?"*

## Steps

### 1. Don't take the claims at face value
For every concrete recommendation, check it against the actual current state. Read the relevant config, script, or file — don't assume the source's numbers, benchmarks, or product claims are current or correct. Content is often months stale, sometimes wrong on release, and occasionally sponsored.

Specifically distrust:
- Version numbers, pricing, and rate limits (these age fastest)
- "X is impossible / Y doesn't support Z" (frequently already false)
- Benchmark claims with no methodology
- Anything the author sells or is affiliated with

### 2. Check prior decisions first
Has this category of idea already been evaluated here? Look through whatever serves as the project's decision log — `CLAUDE.md`, `AGENTS.md`, `docs/decisions/`, ADRs, a memory directory, commit history, or a rejected-ideas list.

If a prior verdict exists, **cite it and move on.** Do not re-litigate a settled decision because a new video framed it differently. Re-deciding the same question every few weeks is the failure mode this step exists to prevent.

### 3. Check against standing constraints
A good idea that violates a constraint is still a "not now." Look for:

- **Freezes / focus commitments** — has the project deliberately paused this kind of work?
- **Budget rules** — does adopting this require a subscription or purchase that isn't sanctioned?
- **Platform and hardware limits** — RAM, architecture, OS, what's installable, what's already running
- **Existing commitments** — would this duplicate or conflict with tooling already in place?

State the constraint by name in the verdict, so the reader knows it's a timing call and not a quality judgement.

### 4. Separate the pattern from the product
This is the step that earns the audit.

Most content that sounds insightful is a sound underlying technique wrapped around a specific tool the author wants you to use. Split them:

- **The pattern** — the reusable idea. Often genuinely worth having.
- **The product** — the specific service, framework, or subscription being pushed. Usually optional, frequently replaceable with something already installed, occasionally the author's own business.

Extract the pattern. Reject the vendor pitch. Say explicitly which is which.

### 5. Give the verdict plainly
Exactly one of:

| Verdict | Meaning |
|---|---|
| **adopt** | Genuinely new, applies here, no constraint blocks it |
| **adopt-partially** | The pattern is good; the specific tool/product isn't needed |
| **reject-for-now** | Sound idea, blocked by a named constraint or a prior decision |
| **already-have-it** | This is already in place, possibly under a different name |

Then state, in one or two lines, **what is actually new** versus what was already covered. Most audits end in `already-have-it` or `adopt-partially`. That is a useful result, not a failed one.

### 6. Log the verdict
Write one short entry — source, date, verdict, and the reasoning — wherever this project keeps decisions.

Log rejections **especially**. The value compounds: the next three similar pieces of content get audited in seconds by pointing at an existing verdict, instead of being reasoned through from scratch every time.

## Output format

```
SOURCE   <title / url / who made it>
CLAIMS   <the concrete recommendations, listed>

For each claim:
  <claim>
  → checked against: <the file, config, or prior decision consulted>
  → verdict: <adopt | adopt-partially | reject-for-now | already-have-it>
  → reasoning: <one or two lines>

NEW HERE     <what genuinely isn't already covered>
NOT NEEDED   <what's already in place, or is a vendor pitch>
LOGGED TO    <where the verdict was written>
```

## Notes

- If the source is a URL, fetch it. If fetching fails, ask for a paste rather than guessing at the contents.
- If there's no decision log yet, say so and suggest starting one — step 6 is what makes step 2 work next time.
- Being unable to verify a claim is itself a finding. Say "couldn't verify" rather than accepting or dismissing it.
- Keep it short. An audit that takes longer to read than the original article has failed.

## Why this exists

This was extracted from a real workflow after noticing the same manual process repeated four times in a single week — each time pasting a video transcript and reasoning from scratch about whether the advice applied, twice reaching a conclusion that had already been reached weeks earlier and forgotten.

The recurring answer, once the checking was done properly, was some version of *"the technique is fine, the product isn't needed, and we decided this in March."*

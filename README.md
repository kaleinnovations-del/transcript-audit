# transcript-audit

**You just watched a 40-minute video about how to work with coding agents. Does any of it actually apply to you?**

A skill for Claude Code and other agent harnesses that audits a transcript, article, or thread against your *real* setup — before you rebuild anything around it.

It checks the claims against your actual config, checks whether you already decided this months ago, honors whatever constraints you're operating under, and then does the part that matters: **separates the reusable technique from the product the author wants you to buy.**

Then it gives you one of four answers.

| Verdict | Meaning |
|---|---|
| `adopt` | Genuinely new, applies here, nothing blocks it |
| `adopt-partially` | The pattern is good; the tool being pushed isn't needed |
| `reject-for-now` | Sound idea, blocked by a real constraint or a prior decision |
| `already-have-it` | You already do this, possibly under a different name |

Most audits end in `already-have-it` or `adopt-partially`. That's the point.

## Install

One file. No account, no signup, no service.

```bash
mkdir -p ~/.claude/skills/transcript-audit
curl -o ~/.claude/skills/transcript-audit/SKILL.md \
  https://raw.githubusercontent.com/kaleinnovations-del/transcript-audit/main/SKILL.md
```

Or just copy [`SKILL.md`](SKILL.md) into `~/.claude/skills/transcript-audit/` by hand. It's a markdown file — read it before you install it. (You should do that with every skill you install, including this one.)

Works anywhere `SKILL.md` works. Nothing in it is harness-specific.

## Use

Paste a transcript or a URL and ask the real question:

```
Should we do what this video says? <url>
```

```
Does any of this apply to us? <pasted transcript>
```

See [a real run](examples/example-audit.md) — three claims, three different verdicts, one subscription avoided.

## Why this exists

It came out of noticing the same manual process four times in a single week: paste a transcript, reason from scratch about whether the advice applied, reach a conclusion.

Twice, that conclusion had already been reached weeks earlier and forgotten.

That's the actual failure mode. Not bad advice — **re-deciding the same question every few weeks because the last decision was never written down.** Step 2 (check prior decisions) and step 6 (log the verdict) exist entirely to kill that loop, and they're the two steps people skip.

The honest recurring answer, once things were checked properly, was some version of: *the technique is fine, the product isn't needed, and we settled this in March.*

## What it won't do

- It won't tell you the content is bad. Usually it isn't. It'll tell you which parts you already have.
- It won't verify claims it can't check. "Couldn't verify" is a valid finding and it says so.
- It won't work well without somewhere to write verdicts down. If you don't have a decision log, it'll say so — that's the first thing to fix.

## License

MIT. Take it, fork it, change the steps to match how you actually work.

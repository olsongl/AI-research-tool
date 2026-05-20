# AI Research Updater

A Claude Code project that produces a 1–2 page blog-style digest of the past week in AI by spawning research subagents in parallel.

No API key needed — it runs inside Claude Code on your Claude Max plan.

## Usage

```bash
cd ~/projs/Ai-research-updater
claude
```

Then in the Claude Code session:

```
/ai-update
```

That single command:
1. Reads `history.md` to see what's already been covered.
2. Fans out 4 research subagents in parallel (Reddit, X/Twitter, Anthropic, other big AI companies).
3. Synthesizes their findings into a blog-style post with concrete "what's now possible" examples.
4. Saves it to `reports/YYYY-MM-DD-ai-update.md`.
5. Appends covered topics to `history.md` so next week's run skips them.

## Files

| Path | What it is |
|---|---|
| `.claude/commands/ai-update.md` | The slash command itself — the prompt that orchestrates the run |
| `reports/` | One markdown report per run, named by date |
| `history.md` | Append-only ledger of what's been covered; the dedupe memory |
| `CLAUDE.md` | Project docs that Claude reads when the session opens |

## Customizing

Edit `.claude/commands/ai-update.md` to:
- Add or remove subreddits / X accounts / companies
- Change the report length (currently 600–1000 words)
- Change the structure (currently: lede → 3–5 stories with "Now possible" → also-worth-knowing → sources)
- Tune the voice (currently: "sharp, opinionated-but-grounded, concrete")

## Scheduling weekly runs (optional)

Inside Claude Code, you can use the `/schedule` skill to run `/ai-update` automatically each week. Or run it manually whenever you want — there's no harm in running twice in a week, since `history.md` will dedupe.

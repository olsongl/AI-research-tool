# AI Research Updater

A Claude Code project that produces a weekly blog-style digest of major AI updates by spawning research subagents that scrape Reddit, X/Twitter, Anthropic, and the big AI companies' news pages.

## How to run it

Inside this directory, run the slash command:

```
/ai-update
```

That's it. The command orchestrates 4 research subagents in parallel, dedupes against past runs, and writes a new blog-style report to `reports/`.

## Project layout

- `.claude/commands/ai-update.md` — the slash command that runs the pipeline
- `reports/YYYY-MM-DD-ai-update.md` — one blog-style report per run
- `history.md` — append-only log of run dates and topics already covered (read before each run so we don't repeat ourselves)
- `README.md` — human-facing readme

## Design notes

- **No API key required.** The whole pipeline runs inside Claude Code using the Agent tool to spawn `general-purpose` subagents, which use `WebSearch` and `WebFetch`. That means it's billed against the Claude Max plan, not API credits.
- **Subagents are fan-out, not chain.** All four research agents run in parallel in a single message (one Agent call per source), then the parent synthesizes.
- **History is the dedupe layer.** `history.md` lists topic slugs from previous runs. Each new run is told to skip or only-briefly-mention anything already covered there.
- **Blog style, not bullet dump.** The report has a voice, an angle, and concrete "what's now possible" examples — not a link farm.

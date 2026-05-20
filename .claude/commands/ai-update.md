---
description: Research the past week of major AI updates and produce a 1-2 page blog-style report
---

You are about to produce this week's AI update report. Follow these steps in order. Do not skip ahead and do not ask the user clarifying questions — make reasonable calls and continue.

## Step 1 — Set up

1. Run `date +%Y-%m-%d` to get today's date. Call this `TODAY`.
2. Compute the date 7 days ago. Call this `WEEK_AGO`. The research window is `[WEEK_AGO, TODAY]`.
3. Read `history.md` end-to-end. Note the topic slugs already covered in recent runs — these are things to skip or only briefly reference, not re-explain.
4. The report path is `reports/{TODAY}-ai-update.md`. If a file already exists at that path, append `-v2`, `-v3`, etc. so we never overwrite.

## Step 2 — Fan out research subagents in parallel

Send a **single message** with **four Agent tool calls** in parallel. Use `subagent_type: "general-purpose"` for each. Each subagent gets a self-contained prompt that includes the date window and the list of already-covered topics from `history.md`.

The four agents and their briefs:

### Agent A — Reddit
> You are researching the most discussed AI updates on Reddit from {WEEK_AGO} through {TODAY}. Use WebSearch and WebFetch.
>
> Cover these subs at minimum: r/singularity, r/LocalLLaMA, r/MachineLearning, r/ClaudeAI, r/OpenAI, r/StableDiffusion, r/artificial.
>
> For each major story (aim for 5–8), return:
> - one-line headline
> - 2–3 sentence summary of what happened and why people are reacting
> - the top 1–2 source links (prefer the original announcement over the Reddit thread itself, but include the thread when the discussion is the story)
> - upvote/engagement signal if visible
>
> Skip anything that overlaps with these already-covered topics: {list from history.md}
>
> Return findings as a markdown list. Be concise — under 600 words total. Do not editorialize; just report.

### Agent B — X / Twitter
> You are researching major AI announcements posted on X/Twitter from {WEEK_AGO} through {TODAY}. Use WebSearch (X often appears in results) and WebFetch on public post URLs.
>
> Focus on accounts that ship news: @OpenAI, @AnthropicAI, @sama, @demishassabis, @GoogleDeepMind, @ylecun, @Meta, @xai, @elonmusk (only for xAI/Grok announcements), @MistralAI, @perplexity_ai, @cursor_ai, @reach_vb, @karpathy.
>
> Return 5–8 items with:
> - poster + handle
> - one-line headline
> - 2–3 sentence summary
> - link to the post
>
> Skip anything overlapping with: {list from history.md}
>
> Under 600 words. Markdown list.

### Agent C — Anthropic
> You are researching everything Anthropic shipped or announced from {WEEK_AGO} through {TODAY}. Use WebFetch on:
> - https://www.anthropic.com/news
> - https://www.anthropic.com/research
> - https://docs.anthropic.com/en/release-notes (and subpages)
> - https://www.anthropic.com/engineering
>
> Also WebSearch for "Anthropic" + recent dates to catch press coverage.
>
> Return everything new: model releases, Claude Code features, API features, research papers, policy posts, partnerships, pricing changes. For each:
> - headline
> - 2–3 sentence summary
> - link
>
> Under 500 words. Markdown list. If there's literally nothing new this week, say so plainly.

### Agent D — Big AI companies (non-Anthropic)
> You are researching news from major AI companies other than Anthropic, from {WEEK_AGO} through {TODAY}. Use WebSearch and WebFetch.
>
> Companies to check: OpenAI, Google DeepMind / Google AI, Meta AI / FAIR, xAI, Mistral, Cohere, Perplexity, Hugging Face, NVIDIA (AI-specific), Microsoft AI, Amazon AGI/Bedrock, Apple Intelligence, DeepSeek, Qwen/Alibaba, Moonshot/Kimi.
>
> Sources to try first:
> - openai.com/blog, openai.com/index/{slug}
> - deepmind.google/discover/blog
> - ai.meta.com/blog
> - x.ai/news
> - mistral.ai/news
> - huggingface.co/blog
> - nvidia.com/en-us/ai/
>
> Return 6–10 items with:
> - company
> - headline
> - 2–3 sentence summary of what shipped or was announced
> - link
>
> Skip anything overlapping with: {list from history.md}
>
> Under 700 words. Markdown list.

## Step 3 — Synthesize the blog post

Take all four agent reports and write a **1–2 page** markdown blog post (target 600–1000 words, hard cap 1200). The voice is sharp, opinionated-but-grounded, and concrete — like a smart friend catching you up on the week. Not a press-release dump.

Structure:

```markdown
# {Catchy week-defining headline — name the actual through-line, don't just say "AI Updates"}

*Week of {WEEK_AGO} → {TODAY}*

{One-paragraph lede: what's the *vibe* of the week? Is it a release week, a research week, a drama week? Make a claim. 3–5 sentences.}

## {Story 1 headline}

{2–3 short paragraphs. What happened. Why it matters — how does this shift the landscape? Then end with a concrete "**Now possible:**" line giving a specific example of something a builder/user can do this week that they couldn't last week.}

## {Story 2 headline}
...

(3–5 stories total. Each one gets a "**Now possible:**" line.)

## Also worth knowing

- Short bullets (5–8) for the rest — one sentence each, with a link.

## Sources

- Bulleted links, grouped by source (Reddit, X, Anthropic, Other companies). Just the URLs that actually backed claims in the post above.
```

**Quality bar:**
- Every major story has a concrete "what's now possible" example. Not vague ("better reasoning") — specific ("you can now run a 70B model on a single 4090 with the new quantization").
- Skip filler. If only 3 stories deserve full sections, write 3.
- Don't say "exciting" or "groundbreaking." Show, don't sell.
- Quote numbers when you have them (context windows, benchmark deltas, prices, parameter counts).
- If two stories rhyme (e.g., two labs shipped similar features), make that the angle.

Write the file to `reports/{TODAY}-ai-update.md` (or `-v2` etc. if it exists).

## Step 4 — Update history.md

Append a new section to `history.md` in this format:

```markdown
## {TODAY}

Topics covered:
- {short-slug-1}: {one-line description}
- {short-slug-2}: {one-line description}
- ...

Report: `reports/{TODAY}-ai-update.md`
```

Keep slugs short and reusable — future runs grep them to decide what to skip. Example slugs: `claude-opus-4-7-release`, `openai-o4-mini-pricing`, `deepseek-r2-benchmarks`, `meta-llama-4-leak`.

## Step 5 — Report back to the user

Print a 3-line summary to the user:
- Report path
- The 3 biggest stories of the week (headlines only)
- The next run will skip these topics: {list of new slugs}

Do not paste the full report into chat — they can open the file.

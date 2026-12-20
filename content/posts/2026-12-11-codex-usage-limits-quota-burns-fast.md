---
title: "Codex Usage Limits: Why Your Quota Burns Fast"
date: 2026-12-11T06:00:00-03:00
draft: false
categories: ["AI Agent Operations"]
tags: ["codex-usage-limits", "chatgpt-codex", "openai-codex", "token-usage", "reduce-token-usage"]
keywords: ["codex usage limits", "chatgpt codex quota", "reduce codex token usage", "codex token usage", "codex limits reset"]
description: "Codex usage limits now share a single token allowance with ChatGPT. Learn which agent behaviors burn it fastest and how to reduce codex token usage per task."
summary: "A single token allowance now spans ChatGPT and Codex, and the behaviors that drain it fastest are measurable and fixable."
cover:
  image: "/images/covers/2026-12-11-codex-usage-limits-quota-burns-fast/cover.jpg"
  alt: "codex usage limits: glass hourglass on black slate, pale-grey sand above, glowing vermilion grains falling, smooth glass, matte sand, hard side-light, shallow depth of field"
  caption: "Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)"
  relative: false
  hidden: false
ShowToc: true
TocOpen: true
faq:
- q: "Does instant chat count against my Codex allowance?"
  a: "No. Instant chat sits outside the shared token allowance, so quick questions do not spend the Codex balance. Reserve it for lookups and keep the allowance for agentic work [1][6]."
- q: "How do I see how much of the shared allowance I have left?"
  a: "In the CLI, /status shows context and remaining limits and /usage shows token history [4]. The web app's Usage page under Settings shows the combined remaining allowance and reset times [6]. The tracking section above lists all of them."
- q: "Why does a short Codex task feel like it burns more than a long ChatGPT chat?"
  a: "Codex reads far more than it writes: the 124-pull-request study averaged about 353,000 input tokens against 5,700 output tokens per task, and each call carries the session [4]. OptScale reports about half of that history is tool output [5]. OptScale contrasts it with chat: a chat message is one request, while a coding agent works in a loop and re-sends history each turn [5]."
- q: "What is the single biggest change to how I should budget?"
  a: "Shift from watching a daily token number to tracking tokens per completed task. In our view, the shared allowance punishes repeated context more than hard thinking, because every call re-reads the session [4]. So record tokens used per task for a week, move quick questions into instant chat, and start new work in a fresh session. Then raise your reasoning only for the tasks that need it. The per-task total should drop, and it maps to what you actually ship. BetterClaw's write-up gives only the average, so treat it as a starting point [4]."
---

**TL;DR**

- Plus, Pro, and Business plans will draw ChatGPT and Codex from one token-based allowance starting in December [1]; OpenAI has not published the allowance size or exact switch date [6].
- A coding task reads far more than it writes: about 353,000 input tokens against 5,700 output tokens in a study of 124 pull requests [4].
- Instant chat stays outside the shared allowance [1], while Fast mode draws it at 2x the Standard rate on GPT-6.2 models [10].

OpenAI's codex usage limits are about to change. ChatGPT and Codex fold into one shared token allowance [1]: a single token-based pool replaces two separate ones on Plus, Pro, and Business plans [1]. Trade press dates the change to December [2][3], with Notebookcheck naming no specific start date [2]. Because advanced models and complex agent tasks generally use more of the allowance [1], the merge changes how you should budget. One study that ran Codex on 124 real pull requests measured an average task reading about 353,000 input tokens to write 5,700 output tokens [4]. Teams that never counted tokens per day will now share one allowance from December. The fix is not to use Codex less. Measure cost per completed task, then cut the traffic that carries no signal.

## What Changed in December 2026

One allowance instead of two: that is the whole change [1]. Plus, Pro, and Business plans now draw ChatGPT and Codex from a single token-based pool [1]. Notebookcheck and Android Authority report the shift lands in December [2][3], with no exact day named [2].

```mermaid
flowchart LR
    A[ChatGPT] --> C[Shared token allowance]
    B[Codex] --> C
    D[Instant chat] -.-> E[Outside allowance]
```

A recent sign that allowances drain faster is a billing correction: OpenAI says a launch-week error had discounted GPT-6.2 Astra and Sol usage [5]. OptScale reports that, after OpenAI's late-November billing fix, users reach limits about 40% faster on GPT-6.2 Astra and 25% faster on Sol than in launch week [5].

OpenAI has not published how big the shared allowance is on any plan, or exactly when an account switches [6]. BetterClaw notes, as of early December, that the allowance size and whether chat follows the same five-hour and weekly windows as Codex remain unspecified [6].

The drivers of burn have not changed; OpenAI names them: the model, where the task runs, task complexity, context, reasoning, speed, and tools [7].

> [!NOTE]
> Go and Free plans are not named in the shared-allowance change, as of BetterClaw's 4 December check [6].

## How the New Codex Usage Limits Work Across Plans

The windows decide when a reset matters: BetterClaw maps a five-hour allowance plus a weekly allowance on Plus and Business Standard, and weekly only on Pro [6]. LimitSheet lays out the same five-hour and weekly breakdown [8].

OpenAI's own estimates of local messages per five-hour period, on Plus and Business Standard, give a sense of the scale [6]. Keep one caveat in mind: the company says these are not fixed message limits [6].

| Model | Local messages per 5 hours (Plus, Business Standard) |
| --- | --- |
| GPT-6.2 Astra | 6-50 |
| GPT-6.2 Sol | 17-180 |
| GPT-6 Luna | 350-3,000 |

Pro 100, Pro 200, and Pro 500 currently have no five-hour limit in Work and Codex — weekly limits may still apply [6]. When an allowance runs low, a banked reset restores each covered allowance that is below 100% back to full [9].

Resets do not stack; OpenAI states plainly that two resets do not add together to give you 200% of your allowance [9].

## Where Your Codex Usage Limits Burn Fastest

Output takes a disproportionate share of credits — about 41% at GPT-6.2 Sol rates — despite being a small fraction of tokens [4]. The study that ran Codex on 124 pull requests measured an average of about 353,000 input tokens read against 5,700 output tokens written [4].

So where do the credits actually go? Output takes a disproportionate share, about 41% of credits at GPT-6.2 Sol rates, so input still takes the majority [4]. About 93% of the input was cache hits, and cached input is billed at a fraction of the output rate (2.5 vs 250 credits per million tokens at GPT-6.2 Sol rates) [4].

{{< figure src="/images/posts/2026-12-11-codex-usage-limits-quota-burns-fast/image-1.jpg" alt="Three overfull glass water jugs on honey-oak desk, water spilling over rims into puddle toward closed silver laptop, glossy sheets, cool teal reflections, shallow depth of field" caption="Quota burn: water jugs overflowing toward laptop" >}}

The other half of the drain is invisible in a single glance: each Codex call carries the chat so far [4]. OptScale traces show about half of a coding agent's prompt history is tool output: build logs, compiler messages, test runs, and progress bars [5].

One cost you can stop watching: auto-review safety checks are free, and they do not count toward plan usage limits when you are signed in with a ChatGPT account [7].

{{< key-takeaway >}}
Measure tokens per completed task, not per call. Cached input reads cheap, output writes expensive, and tool output keeps re-entering the context on every call [4][5].
{{< /key-takeaway >}}

## Why Fast Mode Doubles the Burn

Speed has a price, and it is a literal multiplier — not a vague premium [6]. On GPT-6.2 models, Fast mode draws the included allowance at 2x the Standard rate [6][10]; Ultrafast (the faster tier) is not included on the Plus plan at all [10].

For a yardstick of a routine task, a typical Codex task with GPT-6.2 Sol may use 2 to 15 credits [6]; run that same work in Fast mode and it counts double against your balance.

Is that speed worth double the spend? Reasoning is the subtler multiplier: output is the priciest token, about 41% of credits at GPT-6.2 Sol rates in BetterClaw's illustrative arithmetic [4]. OpenAI lists reasoning among the drivers of token usage [7]. Raising reasoning effort for one hard bug and never lowering it is where much of the waste comes from [4].

## How to Track Spend per Task

You cannot cut what you do not measure. In the CLI, /status shows context and remaining limits, and /usage shows the token history [4]. In the web app, the Usage page under Settings shows the combined remaining allowance and reset times [6].

Which figure should you watch? Not the raw token count, but a better metric: tokens per completed task. A raw count misleads: it hides whether one task needed ten times the context of another, even for the same change. Use /usage or session logs to read tokens [4], and log per-task totals for a week (our suggestion), then compare across models and reasoning settings.

The measurement has limits — the 353,000-token average comes from Lulla et al. (arXiv 2601.20404), a study of 124 pull requests, and BetterClaw's write-up gives only the average [4].

## Nine Fixes to Cut Tokens per Task

BetterClaw's token guide lists nine ways to cut Codex token use [4], and its newer coverage ties them to the shared-allowance plans [6]. BetterClaw ranks them biggest cut first, by its own judgement [4]. The fixes read almost like a checklist — nine small habits, not one big rewrite. Which one actually helps? In our view, the fix that helps most is the one that stops the same bytes from re-entering context. BetterClaw advises checking /usage to see whether a fix worked [4].

| Rank | Fix | What it removes |
| --- | --- | --- |
| 1 | One chat per task (/new or /clear) | Accumulated history from earlier tasks |
| 2 | Lower reasoning for routine edits | Unneeded reasoning output tokens |
| 3 | Trim [AGENTS.md](/posts/2026-05-22-agents-md-self-describing-repositories/) to essential rules | Permanent instructions in every prompt |
| 4 | Disable idle [MCP](/posts/2026-03-04-mcp-model-context-protocol/) servers | Server context injected each call |
| 5 | Compact long chats early | Surprise auto-compaction churn |
| 6 | Filter command output (RTK, xcsift) | Verbose build logs and parser noise |
| 7 | Attach only needed files | Whole-repo context bloat |
| 8 | Plan with /plan, then a fresh context | Design tokens re-read during coding |
| 9 | Pin model_verbosity to low | Chatty model responses |

The ranking is BetterClaw's own judgement [4]. Most of these fixes share one mechanism: they stop the same bytes from re-entering the context call after call.

## When Architecture Beats Prompt-Trimming

In our view, routing and caching can matter more than trimming. DoorDash [11] and Shamay [12] report large savings from routing and caching. DoorDash introduced Decoupled Search Grounding (DSG), a gateway that separates evidence retrieval from model reasoning, and cut search-provider costs from $7.90 to $0.11 per 1,000 retail queries while keeping comparable accuracy: 93.90% versus 93.40% for native search [11].

Shamay's multi-agent dashboard applies six optimization patterns (semantic caching, schema-contracted prompts, fetch-once design) that cut cold-load latency to 61-116 seconds from a baseline of 3.5-10.5 minutes, with an estimated 60-70% token reduction [12].

A companion controlled study across 2,420 trials and 661 anonymized workplace items found a 50:50 signal-to-noise prompt improved relevance accuracy by +0.077 over an all-signal prompt [12].

{{< figure src="/images/posts/2026-12-11-codex-usage-limits-quota-burns-fast/image-2.jpg" alt="Matte yellow forklift carrying kraft-brown crate up steel ramp, small gray pallets scattered on concrete floor, cool fluorescent light, hazy depth of field" caption="Architecture beats prompt-trimming: one crate on ramp, many pallets behind" >}}

The DoorDash Decoupled Search Grounding result also circulated on Hacker News [13]. For a solo engineer, the nine fixes above beat rebuilding a pipeline; for a team shipping a shared agent, routing and caching move the number that actually matters.

## What to Do When You Hit the Limit

When the balance runs out, you have a few levers: wait for it to reset, upgrade your plan, or buy credits where your plan offers them [1]; spend a banked reset to restore a covered allowance [9].

Weekly refresh dates can shift. A GitHub issue (#7354, opened November 2025) reported that weekly refresh dates seemed variable; a maintainer said a permanent fix had rolled out and closed it as completed on 5 January 2026 [14]. Banked or paid resets can still move the next refresh time [9].

For quick questions, switch to instant chat: it sits outside the shared allowance, so you can keep asking without touching the Codex balance [1][6].

For sustained work, moving the Codex CLI onto a separate API key (billed to your own account) never touches the plan allowance [6]. Deska's guide walks through the general bring-your-own-key and rate-limit mechanics if you go that route [15].

## Practical Takeaways

1. Log tokens per completed task for one week, then target the single fix that removes the most repeated context.
2. Start each task in a fresh chat and lower reasoning for routine edits, raising it only for hard bugs [4].
3. Disable idle MCP servers and filter command output so tool logs stop re-entering the context [4][5].
4. Keep quick questions in instant chat and reserve the shared allowance for agentic work [1][6].

## Conclusion

A single budget means the two apps now compete for the same balance [1]. A heavy coding day leaves less allowance for demanding ChatGPT requests [2]; Instant chat is unaffected. Watch the cost per completed piece of work instead: it exposes the context each run re-reads, and we read that as where the money hides. OptScale found agent paths vary widely by task, so expect some runs to cost far more than others [5]. Until OpenAI publishes the allowance size per plan, treat the total as a moving target and cut context before you cut capability.

## Frequently Asked Questions

### Does instant chat count against my Codex allowance?

No. Instant chat sits outside the shared token allowance, so quick questions do not spend the Codex balance. Reserve it for lookups and keep the allowance for agentic work [1][6].

### How do I see how much of the shared allowance I have left?

In the CLI, /status shows context and remaining limits and /usage shows token history [4]. The web app's Usage page under Settings shows the combined remaining allowance and reset times [6]. The tracking section above lists all of them.

### Why does a short Codex task feel like it burns more than a long ChatGPT chat?

Codex reads far more than it writes: the 124-pull-request study averaged about 353,000 input tokens against 5,700 output tokens per task, and each call carries the session [4]. OptScale reports about half of that history is tool output [5]. OptScale contrasts it with chat: a chat message is one request, while a coding agent works in a loop and re-sends history each turn [5].

### What is the single biggest change to how I should budget?

Shift from watching a daily token number to tracking tokens per completed task. In our view, the shared allowance punishes repeated context more than hard thinking, because every call re-reads the session [4]. So record tokens used per task for a week, move quick questions into instant chat, and start new work in a fresh session. Then raise your reasoning only for the tasks that need it. The per-task total should drop, and it maps to what you actually ship. BetterClaw's write-up gives only the average, so treat it as a starting point [4].

---

## Sources

| # | Publisher | Title | URL | Date | Type |
| --- | --- | --- | --- | --- | --- |
| 1 | OpenAI | "Understanding ChatGPT and Codex usage limits" | https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits | 2026 | Documentation |
| 2 | Notebookcheck | "ChatGPT and Codex will share one usage limit starting in December" | https://www.notebookcheck.net/ChatGPT-and-Codex-will-share-one-usage-limit-starting-in-December.1440897.0.html | 2026-11 | News |
| 3 | Android Authority | "ChatGPT and Codex to share usage limits starting in December" | https://www.androidauthority.com/chatgpt-codex-shared-usage-limits-3739254/ | 2026-11 | News |
| 4 | BetterClaw | "Codex Token Usage: How to Check It and 9 Ways to Cut It" | https://www.betterclaw.io/blog/codex-reduce-token-usage | 2026-11 | Blog |
| 5 | OptScale | "ChatGPT and Codex Now Share One Usage Limit. Here's What Actually Burns It" | https://optscale.ai/blog/chatgpt-codex-usage-limits | 2026-11 | Blog |
| 6 | BetterClaw | "Codex Usage Limits (Dec 2026): Now Shared With ChatGPT" | https://www.betterclaw.io/blog/chatgpt-codex-shared-usage-limit | 2026-11 | Blog |
| 7 | OpenAI | "Using Codex with your ChatGPT plan" | https://help.openai.com/en/articles/11369540-codex-in-chatgpt-usage-limits | 2026 | Documentation |
| 8 | LimitSheet | "Codex usage limits 2026: 5-hour and weekly" | https://limitsheet.com/tools/codex/limits/ | 2026 | Documentation |
| 9 | OpenAI | "How resets work in Codex" | https://help.openai.com/en/articles/20001498-how-resets-work-in-codex | 2026 | Documentation |
| 10 | Ratelimitnow | "OpenAI Codex Usage Limits & Pricing (Dec 2026)" | https://ratelimitnow.com/limits/openai-codex/ | 2026 | Documentation |
| 11 | InfoQ | "DoorDash Cuts LLM Search Costs by 98% by Decoupling Retrieval from Reasoning" | https://www.infoq.com/news/2026/11/doordash-decoupled-search/ | 2026-11 | News |
| 12 | arXiv (Dvir Shamay) | "Token Optimization and Context Window Management in Multi-Agent AI Workflows" | https://arxiv.org/abs/2608.17188 | 2026-08 | Paper |
| 13 | Hacker News | "DoorDash reduced LLM search costs by 98% without losing accuracy" | https://news.ycombinator.com/item?id=50703563 | 2026 | News |
| 14 | GitHub (OpenAI) | "Weekly usage limit refresh dates seem to be variable — Issue #7354" | https://github.com/openai/codex/issues/7354 | 2026-01 | Documentation |
| 15 | Deska | "Codex CLI Usage Limits Explained" | https://deska.dev/blog/codex-cli-usage-limits-explained | 2026-08 | Blog |

## Image Credits

- **Cover photo**: Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)
- **Figure 1**: Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)
- **Figure 2**: Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)

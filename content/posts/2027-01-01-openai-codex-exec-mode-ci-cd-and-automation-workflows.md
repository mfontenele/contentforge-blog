---
title: "Codex Exec Mode: CI/CD and Automation Workflows"
date: 2027-01-01T06:00:00-03:00
draft: false
categories: ["AI Agent Operations"]
tags: ["codex-exec", "codex-automation", "ci-cd", "codex-headless", "ai-agents"]
keywords: ["codex exec", "codex non-interactive", "codex automation", "codex ci cd", "codex headless"]
description: "Production patterns for codex exec in CI/CD: sandbox modes, structured JSON output, and four recipes for PR review, dependency audits, and auto-fix workflows."
summary: "The guardrails and recipes that let codex exec review, audit, and fix code in CI without a human at the keyboard."
cover:
  image: "/images/covers/2027-01-01-openai-codex-exec-mode-ci-cd-and-automation-workflows/cover.jpg"
  alt: "OpenAI Codex Exec Mode CI/CD and Automation Workflows cover image showing layered 'openai' text with orange shapes on a gray background"
  caption: "Photo by [Brecht Corbeel](https://unsplash.com/@brechtcorbeel) on [Unsplash](https://unsplash.com/photos/Eve1xDTD70U)"
  relative: false
  hidden: false
ShowToc: true
TocOpen: true
faq:
- q: "Which sandbox mode should I use for a PR review bot?"
  a: "Read-only. A review bot should never edit the repository, and read-only is the default for exec [1][8]."
- q: "Why split the Codex job from the apply job?"
  a: "Developers Digest describes a two-job split in which the apply job carries write permission but no API key [3]."
- q: "Does Claude Code headless have a sandbox like Codex?"
  a: "Claude's headless docs center on --allowedTools and permission modes [10], while Codex's three sandbox tiers are an OS-enforced boundary [1][8]. The models themselves are only one axis of the decision; how each tool fences a half-trusted agent is the other. Claude Code also documents a Bash sandbox that applies in claude -p runs [10]. Neither approach is wrong, but they fail differently when a prompt goes somewhere unexpected. If your workload is dominated by local file edits, Codex's sandbox tiers map onto that more directly than an allowlist does."
- q: "How do I get machine-readable output from codex exec?"
  a: "Use --json for a JSONL event stream, or --output-schema to bind output to a JSON Schema you define [1][9]. See the structured-output section above for the difference between a replayable log and a validated contract."
- q: "Is it safe to run danger-full-access in my CI runner?"
  a: "Only if the runner is isolated and holds no other credentials. OpenAI's own recommendation limits it to isolated containers or CI runners [1][6][8], and the cited docs do not spell out a safe threshold for every shared-credential configuration, so treat anything shared as a decision the sources leave open."
---

**TL;DR**

- codex exec defaults to a read-only sandbox, with workspace-write and danger-full-access as opt-in modes [1][8].
- Developers Digest documents four CI/CD recipes: a PR review bot, a nightly dependency and dead-code audit, a test-fixing loop, and changelog generation [3].
- Claude Code headless counters with JSON Schema output and explicit spend caps, while Codex adds a first-party GitHub Action and built-in sandboxes [3][10][11].

A review bot that can rewrite code can also break CI: that is the tension every codex exec workflow has to resolve. OpenAI ships the tool to run Codex without a person at the keyboard, but the hard part is not invoking the model headlessly: it is deciding what an unattended agent may touch and where its output goes. Codex's answer (a set of sandbox modes plus a GitHub Action) separates read and write jobs. This article works through the four production recipes Developers Digest documents and the sandbox and authentication choices that keep them safe [3]. Most of what follows comes from OpenAI's own documentation, so treat its pricing and capability figures as vendor-reported.

## What Codex Exec Changes About CI Automation

codex exec is OpenAI's non-interactive entry point; the version these docs reference is 0.180.0 [5]. A reference by Lizard Build walks through all 43 CLI flags plus parsing the JSON output stream, with a deployment-check example that uses a Python gate script [5]. For a pipeline, the point of all those flags is one thing: turning a model into a component with typed inputs and outputs.

Two flags do the machine-readable heavy lifting. --json emits a JSONL stream with events including thread.started, turn.started, turn.completed, turn.failed, item events, and error [1][9]. --output-schema constrains the result to a JSON Schema you supply, so a downstream job parses one fixed shape instead of free text [1][9]. The distinction matters: --json gives you a log you can replay, while --output-schema gives you a contract the next step can validate against.

```bash
codex exec --sandbox workspace-write --json --output-schema ./schema.json "review the diff and report issues"
```

Long pipelines get a two-stage trick: codex exec resume continues a saved session for a two-stage pipeline; one stage can gather context and the next can act on it [1]. The resumed session keeps three things: its working directory, its workspace roots, and its sandbox permissions [1]. That turns a single long-running hop into a two-stage pipeline where each stage can be inspected on its own.

> [!NOTE]
> Structured output is what turns a language model into a pipeline input. Choose --json when you want an event log for retries or auditing; --output-schema when a fixed result shape matters to the next job.

## Sandbox Modes: The Security Boundary That Matters

Codex exposes three sandbox modes: read-only (the default for exec), plus workspace-write and danger-full-access [1][6][8]. Each is a decision about what a failure can damage: read-only suits analysis and review work that should never edit the repository: the read-only default is the important part (most tooling ships permissive and asks you to tighten it later), because unattended agents run exactly when nobody is watching.

workspace-write lets the agent edit the working directory, /tmp, and $TMPDIR (network access disabled by default) [5][8]. That makes it the mode for auto-fix and edit workflows that stay local; it can touch files, and network access stays off by default unless you enable it.

danger-full-access removes filesystem and network restrictions entirely: OpenAI recommends it only inside isolated containers or CI runners [1][6][8]. Even in workspace-write mode, protected directories such as .git, .codex, .aws, and .agents stay read-only [7][8].

The enforcement is OS-level, not a prompt-level request [7]. Seatbelt on macOS and bubblewrap with seccomp-bpf on Linux back the restrictions, and OpenAI is replacing its Windows sandbox with one built on the MXC library [7]. Beam Cloud (in its own analysis of Codex's sandbox) covers the modes alongside VM isolation, credential brokering, and egress allowlists [6].

> [!WARNING]
> Never run danger-full-access against a repository you do not control, and never in a runner that shares credentials with anything else. The protected-directory list stays read-only even in workspace-write mode, but only danger-full-access removes every restriction.

## Authentication: API Keys Instead of Browser Sessions

The official recommendation for CI/CD is an API key via CODEX_API_KEY, not ChatGPT browser authentication [3][4]. A browser session assumes a human; a pipeline needs a credential that does not expire with a login.

OpenAI ships a first-party GitHub Action (openai/codex-action@v1) for wiring Codex into CI, where it can apply patches and post reviews [2]. Developers Digest describes a two-job split: a Codex job runs with contents: read and holds the API key, while a separate apply job applies the patch with write permissions but no key [3].

| Job | Permission | Holds API key |
| --- | --- | --- |
| Codex job | contents: read | Yes |
| Apply job | write | No |

Think of the split as a privilege boundary, not an optimization. The model runs with read access; only the deterministic apply step gets write access: that ordering is what makes the boundary enforceable even when the model output is adversarial.

## Four Production Recipes That Justify the Switch

Developers Digest documents four worked recipes: a PR review bot, a nightly dependency and dead-code audit, a test-fixing loop triggered on CI failure, and changelog generation from commits [3]. Each maps to a different sandbox and output mode.

The review bot and audit run read-only and emit structured findings. Auto-fix needs workspace-write to generate a patch (which a separate job then applies). The changelog recipe pipes git log output to the model and produces a draft artifact. None of the four requires a human to approve each turn; the sandbox does the gating instead.

Each recipe earns its place by failing closed: the review bot cannot write: a bad prompt degrades to a useless comment rather than a bad merge. The audit runs on a schedule and only reads (which makes a runaway dependency scan cheap). The test-fixing loop is the only recipe that writes, and it writes to an artifact, not to the branch: a human still decides whether the patch lands.

```yaml
jobs:
  codex-review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Run codex exec
        run: codex exec --sandbox read-only --json "review the diff"

  apply-fixes:
    needs: codex-review
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      # this job holds no API key
```

```mermaid
graph TD
  A[Developer push] --> B[Codex review]
  B --> C[patch artifact]
  C --> D[apply job]
  D --> E[pull request]
```

## Codex Exec vs Claude Code Headless

Anthropic's claude -p is the other common denominator, offering --output-format json or stream-json, --json-schema, --allowedTools, and --max-budget-usd for structured CI output [10][11]. It also ships a --bare mode, which skips auto-discovery of hooks, skills, and [MCP](/posts/2026-03-04-mcp-model-context-protocol/) servers for faster startup [10]. The flag list is long. Behind the CLI, Anthropic offers an Agent SDK with Python and TypeScript packages that expose structured outputs and tool approval callbacks [10].

Codex's edge is the first-party GitHub Action, a repo-local focus, and built-in sandbox modes [3], which OpenAI describes as OS-enforced [7][8]. Claude's edge is context size and a spend cap [11], not the number of flags. Sonnet 5.5 offers a 1M-token context window and an explicit spend cap [11]; the Codex guide notes the CLI itself has no per-run cost cap [3]. The two tools solve the same problem from opposite sides, since Codex fences the filesystem while Claude's headless docs center on --allowedTools and permission modes.

| Capability | Codex exec | Claude Code headless |
| --- | --- | --- |
| Structured output | --json, --output-schema [1][9] | --output-format json, --json-schema [10] |
| Sandbox | read-only / workspace-write / danger-full-access [1] | tool allowlist via --allowedTools [10] |
| CI credential | first-party GitHub Action [2] | — |
| Context window | — | 1M tokens (sonnet-5-5) [11] |
| Spend cap | — | --max-budget-usd [10] |

Cost lines up unevenly. Codex's API models price at 62.5 credits per 1M input and 375 per 1M output for gpt-5.4, with gpt-5.4-mini as the cheaper tier, as Developers Digest reports for codex exec pricing [3]. Claude charges $2.00/$10.00 per 1M tokens for Sonnet 5.5, and Haiku 5.5 runs $0.10/$0.50 under 100K tokens before jumping to $0.50/$2.50 above it [11]. If you need a hard per-run ceiling set before the job starts, you land on Claude's side of the table; the Codex guide notes the CLI has no per-run cost cap, though an OpenAI dashboard usage budget can cap spend [3].

Does the SDK tip that balance? Only if you are composing agents in code rather than wiring a CLI into YAML. For a pipeline of scheduled jobs, the CLI is the common denominator for both tools. The sandbox-versus-allowlist distinction matters more than the wrapper's language.

## Security Anti-Patterns to Avoid

The failure modes are as much process as code: do not let an unattended agent commit directly to a public or open-source repository, and do not let auto-generated fixes land on a production branch without review.

Two sandbox facts make these rules enforceable rather than aspirational: protected directories stay read-only even in workspace-write [7][8], and danger-full-access carries OpenAI's own recommendation to run only in isolated containers or CI runners [1][6][8].

For PR-driven workflows, treat model output as untrusted input: validate or sanitize anything a review bot writes before it reaches a write-enabled job. The split we described earlier is the concrete version of this rule: read in one job, write in another, and never let the two share a credential.

{{< key-takeaway >}}
The sandbox and the two-job split are load-bearing, not cosmetic. An unattended agent stays safe when its filesystem access and its credentials are separated, and both gaps close the moment you run everything in one privileged job.
{{< /key-takeaway >}}

## Practical Takeaways

1. Default to read-only sandbox for review and audit jobs: reserve workspace-write for auto-fix tasks that need local edits.
2. Split every pipeline into a read-only Codex job and a write-only apply job that never holds the API key.
3. Use --json for event logs and --output-schema when the next job needs a fixed result shape.
4. Treat model output as untrusted input and sanitize it before any write-enabled step.
5. Keep danger-full-access confined to isolated runners and never on shared credentials.

## Conclusion

The unstated risk is trust calibration: once an unattended agent ships patches that usually pass review, teams stop reading them. The split we described is a backstop against that laziness, not a replacement for it. The open question is whether spend limits become a first-class control as these workloads grow past a handful of repositories, or whether credit-based pricing stays a post-hoc measurement. Start with the nightly audit: it is the one place an unattended model earns trust without ever writing to the repo.

## Frequently Asked Questions

### Which sandbox mode should I use for a PR review bot?

Read-only. A review bot should never edit the repository, and read-only is the default for exec [1][8].

### Why split the Codex job from the apply job?

Developers Digest describes a two-job split in which the apply job carries write permission but no API key [3].

### Does Claude Code headless have a sandbox like Codex?

Claude's headless docs center on --allowedTools and permission modes [10], while Codex's three sandbox tiers are an OS-enforced boundary [1][8]. The models themselves are only one axis of the decision; how each tool fences a half-trusted agent is the other. Claude Code also documents a Bash sandbox that applies in claude -p runs [10]. Neither approach is wrong, but they fail differently when a prompt goes somewhere unexpected. If your workload is dominated by local file edits, Codex's sandbox tiers map onto that more directly than an allowlist does.

### How do I get machine-readable output from codex exec?

Use --json for a JSONL event stream, or --output-schema to bind output to a JSON Schema you define [1][9]. See the structured-output section above for the difference between a replayable log and a validated contract.

### Is it safe to run danger-full-access in my CI runner?

Only if the runner is isolated and holds no other credentials. OpenAI's own recommendation limits it to isolated containers or CI runners [1][6][8], and the cited docs do not spell out a safe threshold for every shared-credential configuration, so treat anything shared as a decision the sources leave open.

---

## Sources

| # | Publisher | Title | URL | Date | Type |
| --- | --- | --- | --- | --- | --- |
| 1 | OpenAI | "Non-interactive mode | ChatGPT Learn" | https://learn.chatgpt.com/docs/non-interactive-mode | undated | Documentation |
| 2 | OpenAI | "Codex GitHub Action | ChatGPT Learn" | https://learn.chatgpt.com/docs/github-action | undated | Documentation |
| 3 | Developers Digest | "Codex Exec in CI: Headless OpenAI Agents Guide (2026)" | https://www.developersdigest.tech/blog/codex-exec-ci-headless-guide | 2026-06-10 | Blog |
| 4 | OpenAI | "Codex GitHub Action README" | https://raw.githubusercontent.com/openai/codex-action/HEAD/README.md | undated | Documentation |
| 5 | Lizard Build | "codex exec: all flags, --json, resume and CI" | https://lizard.build/blog/codex-exec | 2026-09-28 | Blog |
| 6 | Beam Cloud | "Codex Sandbox: Modes, Approvals and Running Codex in a VM" | https://www.beam.cloud/blog/codex-sandbox | 2026-12-26 | Blog |
| 7 | OpenAI | "Inside the Codex sandbox" | https://openai.com/index/inside-the-codex-sandbox/ | 2026-11-18 | Blog |
| 8 | OpenAI | "Agent approvals & security | ChatGPT Learn" | https://learn.chatgpt.com/docs/agent-approvals-security | undated | Documentation |
| 9 | OpenAI | "OpenAI Codex exec.md Documentation" | https://github.com/openai/codex/blob/c4ebe4b07857ab5b47b7a42d7c3b018951f39040/docs/exec.md | undated | Documentation |
| 10 | Anthropic | "Run Claude Code programmatically - Claude Code Docs" | https://code.claude.com/docs/en/headless | undated | Documentation |
| 11 | Developers Digest | "Claude Code Headless CI Automation and Structured JSON Output (2027)" | https://www.developersdigest.tech/blog/claude-code-headless-ci-automation-and-structured-json-output-2027 | 2026-12-29 | Blog |

## Image Credits

- **Cover photo**: Photo by [Brecht Corbeel](https://unsplash.com/@brechtcorbeel) on [Unsplash](https://unsplash.com/photos/Eve1xDTD70U), used under the [Unsplash License](https://unsplash.com/license)

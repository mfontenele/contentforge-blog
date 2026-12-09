---
title: "RFC 9457 for Agents: Structured Errors That Cut Token Costs"
date: 2026-12-04T06:00:00-03:00
draft: false
categories: ["AI Agent Operations"]
tags: ["rfc-9457", "agent-error-handling", "token-optimization", "structured-errors"]
keywords: ["RFC 9457", "agent error handling", "token optimization", "structured errors", "agent cost reduction"]
description: "Learn how RFC 9457 structured error responses cut AI agent token usage versus HTML error pages, with code patterns and content negotiation for production APIs."
summary: "Cloudflare's RFC 9457-compliant error responses cut agent token usage by more than 98% on error paths; this guide shows you how to adopt the same pattern."
cover:
  image: "/images/covers/2026-12-04-rfc-9457-structured-errors-agents/cover.jpg"
  alt: "RFC 9457 structured error handling for AI agents: a pile of gray sticks stopped by a black slab beside a glowing white stepped pyramid"
  caption: "Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)"
  relative: false
  hidden: false
ShowToc: true
TocOpen: true
faq:
- q: "Do I have to drop my existing error pages?"
  a: "No. Return problem details only when the client's Accept header asks for application/problem+json, and keep your HTML page for browsers. Cloudflare shows this working automatically for its own 1xxx-class error pages, with no site-owner configuration; origin 4xx and 5xx errors are announced as next [2]."
- q: "How much does the 98% figure depend on the specific error?"
  a: "Cloudflare measured it against a live 1015 rate-limit error path [2]. Token savings on your own endpoints depend on how large your HTML error pages are, so the number is a direction, not a guarantee. A lean JSON response still beats a page with navigation, styles, and scripts on every retry."
- q: "RFC 9457 or JSON:API error objects?"
  a: "If your API already speaks JSON:API, keep its error objects [5]. For greenfield work, adopt problem details. See the JSON:API section (the RFC has an XML form too)."
- q: "What retry guidance should an error include?"
  a: "Cloudflare returns retryable as true and retry_after as 30 as structured fields, and gives the wait-and-retry advice (\"wait at least 30 seconds, then retry with exponential backoff\") in a prose field [2]. That backoff wording is prose, not a structured member. As the article's own recommendation, put a retry window such as retry_after_seconds or a retryable flag in an extension member so an agent can parse it directly, and keep the detail field short."
- q: "Can I even verify that the requester is an agent?"
  a: "Not from the user-agent string alone, because ChatGPT's agent sends standard browser user-agent strings. It does add a Signature-Agent header using RFC 9421 HTTP Message Signatures for cryptographically verifiable identity [4]. That header identifies ChatGPT agent traffic; other agents may not send it, and most APIs cannot verify the signature yet. So plan for structured errors to help every client, not just the ones you can prove are agents."
---

**TL;DR**

- AI agents make billions of HTTP requests a day yet still receive HTML error pages built for human browsers [2].
- Cloudflare reports that RFC 9457-compliant structured error responses cut token usage by more than 98% versus HTML, on a live 1015 rate-limit error [2].
- A problem detail is a small JSON object with type, status, title, detail, and instance fields under application/problem+json [1]; content negotiation steers it to agents instead of browsers.

Picture an agent that retries a rate-limited endpoint six times, and each retry burns tokens parsing an HTML page that says only that it was blocked. Cloudflare reports that agents make billions of HTTP requests per day yet still receive the same HTML error pages built for browsers [2]. RFC 9457 defines a JSON object for machine-readable errors, with type, status, title, detail, and instance members [1]. A structured response is far smaller than an HTML page. Cloudflare measured a token-usage reduction of more than 98% on a live rate-limit error [2]. The payoff is not the format spec; it is agents stopping the waste on every failure path, and the pattern is cheap to adopt.

## Why HTML Error Pages Bleed Your Agent Budget

Every agent failure costs tokens twice: the failed request, then the response that follows. The response arrives as HTML. It is a wall of navigation tags, inline styles, and scripts wrapped around a single sentence. An agent that tries to read “You were blocked” has to parse all of it before it can decide what happened.

HTTP status codes do not always help. Status codes cannot always convey enough information about an error to be helpful, and non-human consumers of an API have difficulty understanding HTML [1]. A bare status code and a human-readable page are often not enough for a machine reader [1].

{{< figure src="/images/posts/2026-12-04-rfc-9457-structured-errors-agents/image-1.jpg" alt="Gray sticks piled against a dark vertical slab on a stone base, a small glowing white stepped pyramid to the right and a plant in a vase behind" caption="Structured errors: tangled failures on one side, a clean structured result on the other" >}}

The scale makes this a budget problem — not a cosmetic one: agents issue billions of HTTP requests per day (per Cloudflare's March 2026 post) [2]. A small per-error cost, multiplied across that volume and the retries a confused agent generates, turns into real money.

> [!WARNING]
> An agent that cannot parse an error will usually retry, and a retry re-burns the full request plus a fresh error page. Structured errors cut both halves of that cost, not just the response.

## What RFC 9457 Actually Defines

RFC 9457, published in July 2023, standardizes a “problem details” JSON object for HTTP APIs [1]. The core members are type, status, title, detail, and instance. The members do distinct jobs: type is a URI naming the problem class, status holds the HTTP code, and detail carries a human-readable explanation specific to this occurrence of the problem, while machine-actionable data belongs in extension members [1].

You are not limited to those five. The spec lets an API add extension members for application-specific context [1]; a retry-after window or a rate-limit reset timestamp is the kind of member you might add. Problem details most naturally describe 4xx and 5xx responses; the media type is application/problem+json [1].

```json
{
  "type": "https://example.com/problems/rate-limit",
  "status": 429,
  "title": "Rate limit exceeded",
  "detail": "You are being rate-limited.",
  "instance": "/v1/search",
  "retry_after_seconds": 30,
  "retryable": true
}
```

Compare the retry_after_seconds member above to the HTML page it replaces. Instead of just "You were blocked," Cloudflare's agent-facing response returns retryable and retry_after as structured fields, with the backoff advice kept in prose [2]. A machine-readable retry window, not a paragraph of prose, is what lets an agent self-correct.

When an API hits several problems that do not share a type, the spec recommends representing the most relevant or urgent one in the response [1]. Do not try to stuff every error into one object.

## How Cloudflare Cut Error Tokens with RFC 9457

For Cloudflare's own 1xxx-class error pages (its platform error codes for edge-side failures like DNS resolution issues, access denials, and rate limits), Cloudflare shipped RFC 9457-compliant error responses in March 2026, with no site-owner configuration required [2]. When a request carries Accept: text/markdown, Accept: application/json, or Accept: application/problem+json, the edge returns a structured payload instead of an HTML error page [2]. Origin 4xx and 5xx errors are announced as next but not live yet [2].

The headline number comes from a live 1015 error: Cloudflare's rate-limit code. Structured responses cut payload size and token usage by more than 98% versus the HTML error page [2]. The 1015 case is their own rate-limit page, and the measurement is vendor-reported. Cloudflare's post cites no independent benchmark.

```mermaid
flowchart LR
  A[Agent request] -->|Accept: application/problem+json| B[Edge server]
  C[Browser request] -->|Accept: text/html| B
  B -->|problem+json detail| D[Agent parses issue]
  B -->|HTML page| E[Human reads page]
```

The mechanism worth copying is content negotiation: the same endpoint serves HTML to a browser and problem+json to an agent, chosen by the Accept header [2]. You get the savings without breaking the page a human still sees.

## Implementing RFC 9457 Problem Details in Your API

Adoption has two parts: emit the JSON object, then negotiate which representation to send. The object is the easy half. The negotiation can be the harder half — it means teaching the API to trust the Accept header.

Start with one middleware handler that maps your internal error types to problem details. RFC 9457 defines type as a URI identifying the problem type [1]. A short checklist follows: root that URI in your own domain, keep the detail to one sentence, and put retry guidance in a structured extension member next to transient errors.

```python
def problem_detail(exc, request):
    if isinstance(exc, RateLimitError):
        status, type_uri = 429, "https://api.example.com/problems/rate-limit"
        title, retry_after_seconds, retryable = "Rate limit exceeded", 30, True
    else:
        status, type_uri = 500, "https://api.example.com/problems/internal"
        title, retry_after_seconds, retryable = "Internal error", None, False
    body = {
        "type": type_uri,
        "status": status,
        "title": title,
        "detail": str(exc),
        "instance": request.path,
        "retry_after_seconds": retry_after_seconds,
        "retryable": retryable,
    }
    headers = {}
    if retry_after_seconds:
        headers["Retry-After"] = str(retry_after_seconds)
    if "application/problem+json" in request.headers.get("Accept", ""):
        return body, status, {**headers, "Content-Type": "application/problem+json"}
    return render_html_error(status, title), status, headers
```

Then gate on the Accept header: if the client accepts application/problem+json, return the structured object; if not, fall back to your existing error page. In the snippet, RateLimitError is your application's rate-limit exception type and render_html_error is your existing HTML error renderer, both assumed to exist in your codebase. This is the automatic content-negotiation behavior Cloudflare describes for agents and browsers [2].

> [!TIP]
> Return the retry window as an extension member (retry_after_seconds above), not buried in the detail string. This is the author's advice: keeping it structured is easier for a machine consumer to act on.

## Measuring Token Impact with Real Model Prices

A huge percentage cut on an error path only matters once you know what a token costs. The tokencost library tracks price estimates across 400+ LLMs; its reference numbers put the input price of GPT-4o at $2.50 per 1M tokens and GPT-4o-mini at $0.15 per 1M tokens [3].

For agents that hit multiple errors in a workflow, Cloudflare notes the savings compound quickly [2]. As an illustration, assume a rate-limit response drops from a few hundred tokens of HTML to an assumed 40-token JSON object: the saving repeats on every retry.

| Model | Input cost per 1M tokens |
| --- | --- |
| GPT-4o | $2.50 [3] |
| GPT-4o-mini | $0.15 [3] |

The prices are undated in the tokencost source — treat them as a reference point rather than a current invoice. The argument does not rest on any single price: a multiplicative error-path cost, times billions of daily requests, stays expensive on any model.

The math matters in two directions: input tokens are what an agent spends reading your error, and output tokens are what it spends writing yet another retry. Both shrink when the error is a flat object (a JSON problem detail) instead of a rendered page.

## JSON:API and the Prior Art You Should Know

Is RFC 9457 the only structured-error format? No. The JSON:API specification defines its own error object, with members such as status, title, detail, code, source, and meta [5]. If your API already speaks JSON:API, its error objects are an alternative to problem details — not a competitor you must migrate away from.

The two formats overlap on the fields that matter: status, title, and detail appear in both [1][5]. JSON:API adds code (an application-specific error code) and source (references to the primary source of the error) [5]. Problem details add type. Type is a URI that names the problem class. For agent consumers, either beats HTML by the same margin, because both are flat JSON a machine can parse cheaply.

Which one should you pick? Match the ecosystem you already have. Teams already invested in JSON:API tooling should keep using its error objects. Greenfield APIs and edge layers may find problem details simpler to adopt: the JSON form has its own media type, application/problem+json [1] (the RFC also defines an XML form, application/problem+xml).

## Security Considerations for Agent Error Responses

Structured errors open a new surface with two risks: echo, and type resolution. The first is detail fields that echo internal state, such as stack traces, SQL fragments, or an internal service name. RFC 9457 encourages generators that link to occurrence information to avoid exposing implementation details such as a stack dump [1], and says detail should help the client correct the problem rather than give debugging information [1]. Keep stack traces, SQL fragments, and internal service names out of detail. Those examples beyond the stack dump are our own advice.

The second is type resolution: type is a URI (nothing stops a client from fetching it). Do not put sensitive data behind a type URI. RFC 9457 says consumers SHOULD NOT automatically dereference the type URI [1], so do not make type resolution a requirement for your API to work.

The consumers are also changing. Simon Willison documented that ChatGPT's agent sends standard browser user-agent strings but adds a Signature-Agent header for cryptographically verifiable identity using RFC 9421 HTTP Message Signatures [4]. For ChatGPT agent traffic, the Signature-Agent header gives you a verifiable identity signal [4]; other agents may not send it.

That matters because structured errors will increasingly tell an agent exactly how to retry: a signed identity is what lets you trust the retry loop you just optimized.

{{< key-takeaway >}}
The error path is not a dead end. It is where an agent wastes the most tokens per failure, and a compact JSON object replaces a wall of HTML tokens. Ship the problem detail and the content negotiation together, and the retry loop starts paying for itself.
{{< /key-takeaway >}}

## Practical Takeaways

1. Audit one endpoint's error responses and count the HTML tokens a full error page contains versus a compact problem-detail object.
2. Implement a problem-detail middleware that maps your error types to a stable type URI, a short human-readable detail, and a retry window as an extension member.
3. Gate responses on the Accept header so agents get application/problem+json and browsers keep their existing page [2].
4. Put machine-readable retry guidance in a structured extension member, not buried in prose [1].
5. Keep detail free of implementation details: RFC 9457 tells generators that link to occurrence information to avoid exposing a stack dump [1]. Keep stack traces, SQL fragments, and internal service names out of detail, and never store secrets behind a resolvable type URI.

## Conclusion

You stop paying an agent to squint at markup, and you start paying it to act on a recovery instruction. An open question is whether signed agent identity (the Signature-Agent header) lets a server hand different error guidance to different agents. The next cheap experiment has two steps: count your own error-page tokens, then ship one problem-detail middleware and watch the retry cost fall.

## Frequently Asked Questions

### Do I have to drop my existing error pages?

No. Return problem details only when the client's Accept header asks for application/problem+json, and keep your HTML page for browsers. Cloudflare shows this working automatically for its own 1xxx-class error pages, with no site-owner configuration; origin 4xx and 5xx errors are announced as next [2].

### How much does the 98% figure depend on the specific error?

Cloudflare measured it against a live 1015 rate-limit error path [2]. Token savings on your own endpoints depend on how large your HTML error pages are, so the number is a direction, not a guarantee. A lean JSON response still beats a page with navigation, styles, and scripts on every retry.

### RFC 9457 or JSON:API error objects?

If your API already speaks JSON:API, keep its error objects [5]. For greenfield work, adopt problem details. See the JSON:API section (the RFC has an XML form too).

### What retry guidance should an error include?

Cloudflare returns retryable as true and retry_after as 30 as structured fields, and gives the wait-and-retry advice ("wait at least 30 seconds, then retry with exponential backoff") in a prose field [2]. That backoff wording is prose, not a structured member. As the article's own recommendation, put a retry window such as retry_after_seconds or a retryable flag in an extension member so an agent can parse it directly, and keep the detail field short.

### Can I even verify that the requester is an agent?

Not from the user-agent string alone, because ChatGPT's agent sends standard browser user-agent strings. It does add a Signature-Agent header using RFC 9421 HTTP Message Signatures for cryptographically verifiable identity [4]. That header identifies ChatGPT agent traffic; other agents may not send it, and most APIs cannot verify the signature yet. So plan for structured errors to help every client, not just the ones you can prove are agents.

---

## Sources

| # | Publisher | Title | URL | Date | Type |
| --- | --- | --- | --- | --- | --- |
| 1 | IETF | "RFC 9457: Problem Details for HTTP APIs" | https://www.rfc-editor.org/rfc/rfc9457.html | 2023-07 | Technical |
| 2 | Cloudflare | "Slashing agent token costs by 98% with RFC 9457-compliant error responses" | https://blog.cloudflare.com/rfc-9457-agent-error-pages/ | 2026-03-11 | Blog |
| 3 | AgentOps | "GitHub - AgentOps-AI/tokencost: Easy token price estimates for 400+ LLMs" | https://github.com/AgentOps-AI/tokencost | undated | Documentation |
| 4 | Simon Willison | "ChatGPT agent's user-agent" | https://simonwillison.net/2025/Aug/4/chatgpt-agents-user-agent/ | 2025-08-04 | Blog |
| 5 | JSON:API | "JSON:API Specification v1.1 — Error Objects" | https://jsonapi.org/format/#errors | undated | Documentation |

## Image Credits

- **Cover photo**: Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)
- **Figure 1**: Image generated with gpt-5.4-image-2 (Agents' Codex AI illustration)

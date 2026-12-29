---
title: "Gemini Helium: Performance and Token Changes — What Improved and What Regressed vs. Gemini 4 Hydrogen"
date: 2026-12-19 16:00:00 +0900
lang: en
translation_key: gemini-helium
permalink: /en/posts/gemini-helium/
description: "Where Gemini Helium beats Gemini 4 Hydrogen and where it regresses — long context, hallucination rate, and cost per task in tables and charts."
image:
  path: /assets/img/posts/2026-12-19-gemini-helium-cover.jpg
  alt: ""
toc: true
pin: false
hidden: true
---

On December 18, 2026, Google released Gemini Helium, a lightweight, fast model that replaces Gemini 4 Hydrogen just five weeks later. It drops the numeric generation name for a new one, but it is built on the previous version, Hydrogen, and its API (Application Programming Interface, the route developers use to call a model from outside programs) price is the same: $1.50 per million input tokens (the smallest unit in which an AI reads text) and $7.50 per million output tokens.
What changed is that you get higher performance for the same price. At its default thinking level (the setting for how long to think before answering), `high`, it scores the same intelligence index of 50 (a composite score across several tests) as Hydrogen's top `xhigh` setting while using over 40% fewer output tokens. Cost per task also fell from $3.61 to $2.28, about 37% lower. The hallucination rate (the share of answers where it makes up plausible-sounding things it doesn't know), however, more than doubled from 8% to 18%, so the gains and the regressions are sharply divided.

Here is a one-table summary of how the two models differ.

| Item | Gemini 4 Hydrogen | Gemini Helium |
| --- | --- | --- |
| Release | Launched 5 weeks ago | Launched December 18 |
| Model ID | `gemini-4-hydrogen` | `gemini-helium` |
| Thinking levels | 4 levels (no minimal) | 5 levels (adds minimal) |
| Intelligence index (xhigh) | 50 | 55 |
| Long-context accuracy | 58.5% | 86.8% |
| Default output tokens | Baseline | 40%+ reduction |
| Cost per task | $3.61 (xhigh) | $2.28 (high) |
| Hallucination rate | 8% | 18% (xhigh) |
| API price | $1.50 / $7.50 | Same |

Benchmarks (standard tests of a model's ability) produce different numbers even on the same test depending on the harness that scores them, so the comparison tables here reproduce the values stated in the model card and by Artificial Analysis.

## Who can use it?

Gemini Helium is open to all Gemini app users, but **whether you can pick the model yourself** and **whether Google Search 'AI Mode' is supported** depend on your membership. Eligible college students can get the paid Google AI Plus membership free for a year through student verification — and can apply for it multiple times.

| Plan | Cost (Korea) | Gemini app chat / tasks | Extras |
| --- | --- | --- | --- |
| Free personal account | ₩0 | Chat: only `Auto` selectable / tasks: Helium | Helium or a lightweight model assigned automatically based on the question |
| Student offer (AI Plus) | **Free for 1 year** (apply by 12/31; ₩11,000/month after) | **Manual Helium selection** in both chat and tasks | 2× usage, 400 GB storage |
| Google AI Plus | ₩11,000/month | **Manual Helium selection** in both chat and tasks | Adjust thinking level (`Low`/`Medium`/`High`) yourself |
| Google AI Pro | ~₩29,000/month (student discount ₩7,300/month, up to 4 years) | Helium + **Neon** | **Google Search 'AI Mode'**, some Workspace features |
| Google AI Ultra | Top-tier plan | Helium + Neon + **Carbon** | Google Search 'AI Mode', some Workspace features |
| Developers (AI Studio / API) | **Free tier available** / paid $1.50·$7.50 | Call `gemini-helium` directly | Default model for free, Plus, and Pro trials in Antigravity |

- **Limits on free personal accounts**: In the Gemini app you can't pin the model to Helium; you can only leave it on `Auto`. Google says it automatically assigns a fast lightweight model to simple questions and Helium to questions needing reasoning, to save usage.
- **Student free and discount terms**: College students in 140-odd countries including Korea can use Google AI Plus free for 12 months by completing SheerID student verification with a **personal Google account by December 31, 2026** (US students get Google AI Pro free for 12 months). You must apply with a **personal Google account**, not a school email; registering a payment method is required at sign-up, and it auto-renews after a year unless you cancel. If you need the larger Neon model and Search AI Mode, Google AI Pro is available at a discount of up to 74%, ₩7,300/month for up to 4 years.
- **Caveat for the developer free tier**: In Google AI Studio and the Gemini API you can test `gemini-helium` right away on the free tier without a plan. Data you enter on the free tier is used to improve Google products, though, so sensitive material is safer on the paid tier. For work or school Google Workspace accounts, support depends on your organization's license.

## What changed: performance at a glance

The biggest gains are in following a long 250k–1M token context all the way through and in automation that handles multi-step tasks on its own. However, multimodal capability (handling several input types such as text, images, and video together) and some terminal tasks were within the margin of error of no change. Intelligence scores rose across the board, but the hallucination rate grew.

| Benchmark | What it measures | Hydrogen | Helium | Other models |
| --- | --- | --- | --- | --- |
| GraphWalks (256k–1M) | Long-context tracking | 58.5% | 86.8% | Sonnet 5.5 77.9% · Terra 76.0% |
| AA Index v5.1 (xhigh) | Overall intelligence index | 50 | 55 | Opus 5.5 55 · Sonnet 5.5 52 · Terra 47 |
| AutomationBench v1.5 | Multi-step task automation | 44.0% | 52.0% | Sonnet 5.5 35.0% · Terra 24.0% |
| Agents' Last Exam v1.1 | Knowledge work | 67.3% | 74.3% | Sonnet 5.5 68.8% · Terra 65.0% |
| HLE-Diamond | Science and reasoning | 58.8% | 64.7% | Sonnet 5.5 53.3% · Terra 47.3% |
| Terminal-Bench Science | Science reasoning (terminal) | 52.9% | 61.0% | Sonnet 5.5 59.9% · Terra 58.3% |
| SWE-sweep (mini-SWE) | Agentic coding | 5.3% | 9.1% | Terra 6.2% · Sonnet 5.5 6.1% |
| AA-Briefcase (Elo) | Knowledge work deliverables | 1,563 | 1,753 | GPT-6.3 Astra 1,751 |
| AA-Omniscience accuracy | Accuracy on what it knows | 50% | 56% | - |
| AA-Omniscience hallucination rate | Making up what it doesn't know | 8% | 18% (xhigh) · 30% (low) · 59% (minimal) | Opus 5.5 50% · GPT-6.2 Sol 55% |
| MKA | Multimodal understanding | 53.4% | 53.8% | - |
| Video-MME-v2 | Video understanding | 64.1% | 64.6% | - |
| Terminal-Bench 4.1 | Terminal tasks | 59.7% | 60.0% | Sonnet 5.5 63.9% · Terra 53.3% |

In the table, Sonnet 5.5 is Claude Sonnet 5.5, Opus 5.5 is Claude Opus 5.5, and Terra is GPT-6.1 Terra. Elo (a rating system like chess) and the AA Index (Artificial Analysis's composite score across several tests) are given as scores, not percentages. Terminal-Bench 4.1 is the figure from the model card; Artificial Analysis measured it with a different harness and gives Hydrogen 55% → Helium 62%, so the numbers differ. The AA-Omniscience accuracy and hallucination rate are values published by Artificial Analysis.

![Bar chart comparing Gemini Hydrogen and Helium on key benchmarks](/assets/img/posts/2026-12-19-gemini-helium-benchmark-chart.png)

*Key benchmark comparison of Gemini Helium (xhigh) and Gemini Hydrogen (xhigh). Light gray bars are Hydrogen; teal bars are Helium.*

### Big gains

**Long-context tracking** stands out most. On GraphWalks, where you feed in 250k–1M tokens and follow relationships between the beginning and end, it jumped 28.3 points from Hydrogen's 58.5% to Helium's 86.8%, ahead of Claude Sonnet 5.5 (77.9%) and GPT-6.1 Terra (76.0%). Helium changed so that input, thinking, and output share a single context window (the total input-plus-output length you can fit at once) of around 1.04 million tokens, which widens the gap on tasks that drop in a long document all at once.

**Overall intelligence** rose from 50 to 55 at xhigh. That ties Claude Opus 5.5 (55) and beats Claude Sonnet 5.5 (52) and GPT-6.1 Terra (47). Artificial Analysis says it is one point ahead of GPT-6.2 Sol (max 54).

**Task automation and knowledge work** widened the gap further. Zapier's AutomationBench v1.5 (Pass^5) rose 8 points from 44.0% to 52.0%, roughly double GPT-6.1 Terra (24.0%) and Claude Sonnet 5.5 (35.0%). Agents' Last Exam v1.1 went from 67.3% to 74.3%, and AA-Briefcase rose 190 points from 1,563 Elo to 1,753 Elo. Presentation Elo (a score for the visual polish of reports and slides) in the same knowledge-work evaluation is 1,884, first place and 82 points ahead of GPT-6.3 Astra (1,802). Against Hydrogen, the presentation item rose 262 points and the analytical item 239.

**Science and reasoning** also climbed, with HLE-Diamond going from 58.8% to 64.7% and Terminal-Bench Science from 52.9% to 61.0%. In **coding**, SWE-sweep (a test of finding and fixing bugs across a repository) rose from 5.3% to 9.1% on the mini-SWE harness and from 13.5% to 18.9% on the Antigravity CLI harness. Its Code Arena WebDev rating rose 56 points from 1,699 to 1,755, making it the fastest model in the top ten, and TrustyWebBench v1.8, which checks whether secure code is written safely from the start, quintupled from 1.5% to 7.5%. In Google's internal live-coding tests, unrequested code changes dropped by more than half and unsupported claims by nearly half, and the share of edits developers cancel or revert fell 40%.

### Flat or worse

Not every metric moved up. **Multimodal** barely changed: MKA 53.4% → 53.8% and Video-MME-v2 64.1% → 64.6%, all within 0.5 points. **Terminal tasks** are flat too, with Terminal-Bench 4.1 at 59.7% → 60.0% by the model card, below Claude Sonnet 5.5 (63.9%). Artificial Analysis's separate harness shows an improvement (55% → 62%), but from the model card alone there is almost no gain.

The more worrying spot is **hallucination rate**. In AA-Omniscience, accuracy rose 6 points from 50% to 56%, but the rate of making up what it doesn't know jumped from 8% at Hydrogen xhigh to 18% at Helium xhigh — more than double. Lowering the thinking level makes it worse: Helium low is 30% and minimal is 59%. Artificial Analysis notes that 18% is higher than any Gemini 4 model at its highest effort level. It is still far lower than Claude Opus 5.5 (max) 50% and GPT-6.2 Sol (max) 55%, though.

## Token and cost differences in charts and tables

The token saving takes the shape of 'the same intelligence for less.' The default `high` scores the same index of 50 as Hydrogen's top `xhigh` setting while cutting cost per task about 37% from $3.61 to $2.28 and saving over 40% of output tokens. `xhigh`, by contrast, isn't a token-saving setting; it pays a little more money and time for five more points of intelligence.

Output tokens cost five times as much as input tokens ($7.50 vs. $1.50). On top of that, thinking tokens used during reasoning are billed on the output side, so a setting that cuts output tokens by 40%+ shows up directly on your bill.

![Chart comparing token usage reduction and cost per task](/assets/img/posts/2026-12-19-gemini-helium-tokens-chart.png)

*Left: token reduction versus Hydrogen. Right: cost per task on the Artificial Analysis Intelligence Index.*


### Token and time savings in real use

Real-world records outside the benchmarks point the same way. These figures come from internal Google tests and its own platform experiments, though, so we can't assume they reproduce identically outside.

| Test | What dropped | Figure |
| --- | --- | --- |
| Google internal live coding (medium) | Cost | 20–30% lower |
| Google internal live coding (xhigh) | Coding turn speed | up to 2× faster |
| Internal coding test | Repeated file reads | 54% fewer |
| Internal coding test | Edits canceled or reverted | 40% fewer |
| Google Playground 3D game generation | Input tokens / time | 56.7% / 36.1% less |
| Parking Bench (five 3D puzzles) | Total tokens / time | 30.2% / 15.9% less |
| Arena Agent Arena | Median duration / cost | 43% / 17% less |
| Throughput | Generation speed | about 251 tokens/sec |

On Arena's Agent Arena Index, Helium scored 1,284 ahead of Hydrogen (1,265), cutting median time per task 43% and cost 17%; Google says it matches larger competitors at about half the cost ($1.25 vs. $2.42).

## How to use a fast-improving AI efficiently

### Swap the model ID and tune requests in the API and AI Studio

1. Search your existing requests for the model string `gemini-4-hydrogen` or `gemini-3.8-flash`
2. Change the model ID to `gemini-helium` (the core request schema matches Hydrogen, and it works in both GenerateContent and the Interactions API of the Gemini API)
3. If you pinned `max_output_tokens` low anywhere, raise it to 65,536 or more (Helium shares a 1,048,576-token window across input, thinking, and output, and the Google AI Studio docs state a default and cap of 65,536 tokens per request. The model card lists the default synchronous output limit at up to 128K, and up to 1M for background long-form decoding)
4. For long outputs over 64K, set `background: true` together with a `max_output_tokens` above 65,536 (or use client-side continuation in the latest SDK)
5. Account for the default thinking level now being `high` (Gemini 3.8 Flash defaulted to `medium`)
6. To change the thinking level, put one of `minimal`, `low`, `medium`, `high`, `xhigh` as the `thinking_level` value inside the request's `generation_config`

### Start at high and step the thinking level down

1. Leave most tasks at the default `high` (the recommended setting for complex coding, agent runs, tool calls, and multimodal knowledge work)
2. If you need speed and fewer tokens, step down in order `medium` → `low` → `minimal` and test (`medium` fits interactive coding, UI prototyping, and latency-sensitive tool calls; `low` fits high-volume processing with light reasoning; `minimal` fits fast chat, extraction, and classification where thinking is all but off)
3. Raise to `xhigh` only for hard multi-step coding or agent problems where `high` isn't enough (it uses the most tokens and the longest latency)
4. Compare results by level on your own evaluation question set (set `max_output_tokens` high so answers aren't cut off by the output limit)
5. Pick the lowest `thinking_level` that clears your quality bar as the final value (the order Google AI Studio's docs recommend)

### Mind caching and token limits

1. For repeated requests with more than 4,096 input tokens, check that implicit caching (the server remembers recently sent identical content and reuses it) is on by default and discounts cached tokens 95% ($0.075 per million input tokens)
2. Remove any `cached_content` field or `cachedContents` / `caches.create` calls left in older code (Helium doesn't support explicit caching)
3. Budget with the knowledge that thinking tokens and internal system instructions and function declarations for grounding (attaching search results as evidence) are billable too
4. If you need Google Search grounding, note that the paid tier includes 5,000 free calls per month (shared across all Gemini 3 and later models), then $14 per 1,000, with a 1,500-per-day cap (the free tier has no grounding)

### Split planning and execution across models

1. Give planning and design turns to `gemini-4-neon` or `gemini-4-carbon`, and hand execution and editing turns to `gemini-helium`
2. To continue in one conversation session, pass `previous_interaction_id` to keep the conversation state and thinking stages
3. For parallel subagent work (small agents running divided subtasks at once), have the larger model set the plan and Helium split up research, file lookup, and implementation

Helium suits quickly executing and verifying a plan a larger model laid out, more than designing a hard open problem from scratch. That's why pairing Neon and Helium in one session shows up often in practice.

## Things to watch out for

The first number to look at is the hallucination rate. Helium raised AA-Omniscience accuracy from 50% to 56%, but in the same evaluation its rate of making up what it doesn't know jumped to 18% at xhigh, 30% at low, and 59% at minimal. Hydrogen xhigh was 8%, so even at the top setting it more than doubled.

- **Lowering the thinking level sends hallucinations soaring.** Even xhigh's 18% is lower than Claude Opus 5.5 (max) 50% and GPT-6.2 Sol (max) 55%, but it is clearly a regression from Hydrogen. Keep questions where numbers, dates, and quotes matter at `high` or above, and use `minimal` only for extraction, classification, and routing. Compare the answer's evidence against the source, and tie it to evidence with paid-tier search grounding when needed.
- **The knowledge cutoff is March 2026.** The model card states the cutoff is March 2026, and some areas may be older. Current news, prices, and policies need search grounding or freshly supplied material.
- **Don't use `xhigh` as a default.** The model card warns that high thinking levels can spend extra tokens for performance. On the same task, `high` costs $2.28 and 6.4 minutes while `xhigh` costs $3.80 and 11.0 minutes — 67% more cost and 73% more time. Raise to `xhigh` only when `high` falls short, and evaluate level by level to pick the lowest one. The model card also lists rare slow or timed-out problems as a limitation.
- **Free-tier data is used to improve products.** The AI Studio pricing table lists 'Used to improve our products' as Yes on the free tier and No on the paid tier. Sensitive documents are safer on the paid tier.
- **Free Gemini app assigns Helium automatically.** Google's blog says free users get Helium on suitable questions through automatic model selection. Don't assume Helium always answers; check the model indicator.
- **Many input types, text output only.** Artificial Analysis notes that Helium accepts text, image, video, and audio input and outputs text only. If you need an image or table as the result, attach an image-generation model or tool separately.
- **Compatibility issues remain.** Leaving the sampling settings and explicit caching from older Hydrogen or 3.8 Flash code in place causes values to be ignored or `400` errors. The specifics are in the first Q&A below.

## Q&A

<style>
  .qa-box {
    margin: 1.5rem 0 2rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .qa-item {
    border: 1px solid var(--border-color, #e5e7eb);
    border-radius: 10px;
    background: var(--card-bg, rgba(128, 128, 128, 0.04));
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }
  .qa-item[open] {
    border-color: var(--link-color, #2a7ae2);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  }
  .qa-q {
    list-style: none;
    cursor: pointer;
    padding: 1rem 1.15rem;
    display: flex;
    align-items: center;
    gap: 0.7rem;
    font-weight: 600;
    color: var(--heading-color, inherit);
    line-height: 1.45;
  }
  .qa-q::-webkit-details-marker {
    display: none;
  }
  .qa-badge {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.55rem;
    height: 1.55rem;
    border-radius: 6px;
    background: var(--link-color, #2a7ae2);
    color: #fff;
    font-size: 0.8rem;
    font-weight: 700;
  }
  .qa-q-text {
    flex: 1;
  }
  .qa-q::after {
    content: "+";
    flex-shrink: 0;
    font-size: 1.15rem;
    font-weight: 500;
    color: var(--text-muted-color, #888);
    transition: transform 0.2s ease;
  }
  .qa-item[open] .qa-q::after {
    content: "−";
  }
  .qa-a {
    padding: 0.9rem 1.15rem 1.1rem 3.4rem;
    border-top: 1px solid var(--border-color, #e5e7eb);
    color: var(--text-color, inherit);
    font-size: 0.96rem;
    line-height: 1.7;
  }
  .qa-a p:last-child {
    margin-bottom: 0;
  }
</style>
<div class="qa-box">
  <details class="qa-item" open>
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">After switching from Hydrogen to Helium I get 400 errors or tool calls break — what should I remove?</span></summary>
    <div class="qa-a"><p>The most common cause is sampling settings left in old code. Helium's guidance is to drop <code>temperature</code>, <code>top_p</code>, and <code>top_k</code> from requests. In-range <code>temperature</code> and <code>top_p</code> values are ignored by the server, but out-of-range values return a <code>400</code> validation error, and <code>top_k</code> isn't supported in the Interactions API, so it returns a <code>400</code> error regardless of value.</p><p>Remove explicit caching too. Helium doesn't support <code>cachedContents</code> or <code>caches.create</code>, so delete the <code>cached_content</code> field from requests. Instead, implicit caching runs by default for inputs over 4,096 tokens and discounts matching input tokens by 95%.</p><p>If tool calls break with <code>MALFORMED_FUNCTION_CALL</code>, you're making the model output raw-text JSON tool calls via system instructions without declaring tools. Declare function-calling tools natively or constrain the JSON response with structured output. In stateful mode the server keeps conversation state via <code>previous_interaction_id</code>, while in stateless <code>step_list</code> mode you must resend the returned <code>thought</code>, <code>processing_call</code>, and <code>processing_result</code> steps unchanged on every turn.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">How did the default token handling change for PDFs and video files?</span></summary>
    <div class="qa-a"><p>For video, if you omit the video part's <code>processing</code> in a synchronous request on a supported Google GenAI SDK version, the default becomes <code>"auto"</code>. The server routes short clips in static mode and long videos in agentic mode, saving up to 88% of tokens on long recordings. You can also choose explicitly with <code>"processing": "static"</code> or <code>"agentic"</code>. Note, though, that <code>background: true</code> requests fall back to <code>"static"</code> if <code>processing</code> is omitted, so set <code>"auto"</code> explicitly for background video jobs.</p><p>If you need fixed 1 FPS sampling or use a stateless <code>step_list</code> session, set <code>"processing": "static"</code> explicitly, and in stateless sessions preserve the <code>processing_call</code> and <code>processing_result</code> steps between turns.</p><p>For PDFs, omitting the <code>processing</code> option sends only page images rendered at 288 DPI (<code>page_image</code>) without separately extracting the embedded text. Gemini reads the text visually from those images. If you also want to send extracted text, set <code>content_layers</code> to <code>["page_image", "page_text"]</code>. Passing only <code>["page_text"]</code> omits the page images, and naming <code>page_text</code> bills extracted-text tokens.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">When do you use Helium vs. Neon, Carbon, and 3.5 Flash-Lite, and can you mix them in one task?</span></summary>
    <div class="qa-a"><p>The division of roles is clear. Helium is the high-volume, fast model following Hydrogen, suited to bulk work, parallel subagents, computer use, coding, and complex everyday tasks. Google promotes a setup where a larger model like Gemini Neon plans and coordinates an open hard problem while Helium handles research, file lookup, and implementation as parallel subagents.</p><p>Hard architecture design, debugging, science, and security verification go to Gemini Carbon. When you need frontier intelligence and fast end-to-end completion on complex software engineering and knowledge work, that's Gemini Neon. High-volume classification, routing, and tasks targeting sub-second latency stay with Gemini 3.5 Flash-Lite.</p><p>Mixing is fine too. In a multi-turn session, use <code>previous_interaction_id</code> to send planning turns to <code>gemini-4-neon</code> (long-horizon verification to <code>gemini-4-carbon</code>) and execution turns to <code>gemini-helium</code>. It's the combination the Google AI Studio docs introduce in the 'Pair models' section.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Is safety — indirect prompt injection, bio and cyber risk — better than Hydrogen?</span></summary>
    <div class="qa-a"><p>Indirect prompt injection clearly improved. In Gray Swan's Indirect Injection evaluation 2.0, its success rate across 15 injection attempts was 1.3%, lower than Hydrogen's 3.7% and the 3.1–9.0% of peer models in the same class.</p><p>Bio risk too. In Gray Swan's bio red-team evaluation it cut successful bio attacks to about one-third of Hydrogen's, while the rate of refusing legitimate graduate-level science questions fell to 3.9% from Hydrogen's 6.3%. Attempts to bypass limits on impossible tasks halved, choosing coding shortcuts fell to 1.2% (Hydrogen 3.2%), and there was fewer than one bad action across 1,000 multi-step agent runs. In cases a real-time monitor blocked before execution, Helium stopped without retrying.</p><p>In the model card's safety evaluation against Gemini 3.8 Flash, image-text safety came out at +3.50 pp, unnecessary refusals at −6.00 pp (fewer), multilingual safety at −0.40 pp, and refusal tone at −2.00 pp (worse). In the Frontier Safety evaluation, general capability increased relative to Gemini Argon but stayed below the threshold (MCC), so a full critical-capability evaluation wasn't required. The model card notes, however, that the critical capability thresholds (CCL) for bio (CBRN) and cybersecurity couldn't be ruled out even after additional targeted evaluation.</p></div>
  </details>
</div>

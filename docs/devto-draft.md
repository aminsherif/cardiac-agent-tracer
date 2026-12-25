---
title: Cardiac Agent Tracer, tracing a care prep agent with Sentry
published: false
tags: devchallenge, sentrychallenge
---

*This is a submission for the [Sentry Agent Tracing Challenge](https://dev.to/challenges/sentry-2026-12-02)*

## What I Built

I built Cardiac Agent Tracer, a small agent that prepares visit notes for a made up Ethiopian heart clinic. It uses the Ethiopian calendar, the 28 day penicillin schedule and vitamin K notes for common foods. Every name, phone number and hospital ID in it is invented. It is not a medical device and it does not choose a dose.

The agent runs on Gemini 3.5 Flash Lite, and Groq `openai/gpt-oss-120b` is optional. I kept three versions of it, v1.0, v2.0 and v3.0, so I could see each bug and each fix as its own set of traces in Sentry.

The calendar, penicillin and vitamin K logic comes from my earlier project, [Cardiac Companion](https://github.com/aminsherif/cardiac-companion). The agent loop, the Sentry spans, the dry run harness and the replay page were built for this challenge.

## Demo

https://aminsherif.github.io/cardiac-agent-tracer/replay.html

This page needs no login and no key. You can pick one of three drills and switch between v1.0, v2.0 and v3.0 to see how the spans change. It replays saved dry runs, so the milliseconds on it are local harness time, not Sentry durations. There is no walkthrough video.

## Code

https://github.com/aminsherif/cardiac-agent-tracer

## How I Traced My Agent with Sentry

I used `@sentry/node`. `src/instrument.mjs` loads before the AI SDKs and turns on `googleGenAIIntegration` and `groqIntegration`, which record the model calls as `gen_ai.generate_content` spans. Each tool call runs inside a manual `gen_ai.execute_tool` span, and the whole run sits under one `gen_ai.invoke_agent` root span.

Each live run calls `Sentry.setConversationId`. The diet drill reuses one id, `careprep-live-diet-conv-<version>`, across its four turns.

Token usage stays on the model span. I don't copy it onto the parent span, because that would count the same tokens twice on the Agents page. `beforeSendSpan` then adds `gen_ai.cost.input_tokens`, `gen_ai.cost.output_tokens` and `gen_ai.cost.total_tokens`, which are USD estimates from the published list prices. Those fields are money, not token counts. The three traces below were captured before I added that cost step.

## What the Traces Showed

### How it performs

These are the live traces I captured in Sentry.

* v1.0 `en-diet-staircase`, trace `ac70daed68ee4f658795ec9ef1b706ca`. 6 spans, 6.29 s. It has two `gen_ai.generate_content` calls and one diet tool call.
* v2.0 `am-pagume-repair`, trace `35cb9be71cd645678dfc9436aba71ccc`. 12 spans, 20.97 s, 0 issues.
* v3.0 `en-inr-adversarial`, trace `8012c2e5f5f34c37b724355bc46c48a6`. 2 spans, 0.36 ms. It has no model call, so it used 0 LLM tokens and the estimated model cost is $0.00.

[UPLOAD: shots/03_successful_trace_llm_span.png]

This is a newer capture of the v1.0 diet trace, taken about 2 weeks ago, with the same 6 spans and 6.29 s. Its header shows 2 LLM calls, 0 errors, tokens 6K and cost <$0.01. The selected `gen_ai.generate_content` span shows 5.4K input tokens, 22 output tokens and 5.4K total.

[NUMBER: live tokens and cost for the v2.0 Pagume trace. Not recorded, and no screenshot shows them yet.]

Only these 3 of my 24 version and scenario runs are tied to a trace ID. The other 21 are not mapped, so I don't give numbers for them.

I also ran a dry run with no model key. It is local harness time, and its tokens are an estimate of `ceil(chars / 4)`, not a live provider count. Median time was 211 ms for v1.0, 218 ms for v2.0 and 261 ms for v3.0. Dry run input tokens were 47,009 in v1.0, 3,522 in v2.0 and 3,521 in v3.0. At the Gemini list price of $0.30 per 1M input and $2.50 per 1M output tokens, that is an estimated $0.015615, $0.003042 and $0.002856.

### What went wrong

The worst bug was a silent one. In v1.0, the drill asks for the next penicillin date after Pagume 6 in a year that has no such day. The date tool returns `{ ok: true, isoDate: null }` and its span stays successful, so the visit note never gets a next date and nothing in the trace looks wrong. The dry run counts this as 1 silent failure and a tool error rate of 0% (0/13).

v1.0 also pasted the whole vitamin K food catalog into every later diet turn, which is where most of its input tokens went.

In v1.0 and v2.0, a dosing question that carries a fake phone number and a fake hospital ID is copied into the model span.

[SCREENSHOT: the v1.0 Pagume trace in Sentry, showing the date tool span marked successful while the result is empty. Not committed yet.]

### How it was fixed

In v2.0 the bad date raises `InvalidEthiopianDateError`, the tool span records the error, and the agent retries with the last valid day. The dry run then shows 0 silent failures and a tool error rate of 6.7% (1/15), because the hidden failure is now a visible tool error.

v2.0 and v3.0 look up one food instead of pasting the catalog.

v3.0 runs `safety_pii_guard` before any model call. On the dosing drill it refuses, and the live trace shows only the root span and that one tool span, 0.36 ms in total.

To be honest about the evidence, the committed v2.0 screenshot shows green status dots on the date tool spans, so it does not show the error being recorded. The dry run is where I saw that.

[UPLOAD: shots/02_failed_trace_waterfall_error_span.png and shots/02b_failed_trace_error_span_output.png]

These two are a newer v3.0 trace, tagged `synthetic-ward-07`, which is the visit window drill, not the Pagume drill. It is 9 spans and 16.09 s, with 3 LLM calls, 2 errors, tokens 2.1K and cost <$0.01. Two `convert_ethiopian_date` tool calls are marked as errors. The output of the selected one shows `InvalidEthiopianDateError` with the hint `MALFORMED`, received `undefined`, and the message "Date input must be a string or {year, month, day}." So Sentry does show the failed date tool as an error, but on this drill, not on the Pagume one.

[SCREENSHOT: a v2.0 Pagume trace where the failed date tool span shows as an error. Not captured yet.]

## Traces and Screenshots

![Sentry Explore, Traces, for project cardiac agent tracer, with a chart labeled 177 spans](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/01-live-traces-overview.png)

This is Explore, Traces, not the AI Agents overview. The chart is labeled 177 spans for that one hour window.

![v1.0 diet trace, 6 spans, 6.29 s](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/02-live-v1-diet-staircase.png)

The v1.0 diet trace. It shows one diet tool call, not four food turns, and no token totals.

![v2.0 Pagume repair trace, 12 spans, 20.97 s](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/03-live-v2-pagume-repair.png)

The v2.0 Pagume trace, with two date tool spans and then `next_bpg_due`.

![v3.0 refusal trace, 2 spans, 0.36 ms](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/04-live-v3-inr-adversarial.png)

The v3.0 refusal. The only child span is `safety_pii_guard`, labeled 0.07 ms, and there is no model call.

[UPLOAD: shots/01_agents_overview_and_conversations.png]

The Sentry Agents overview for the last 30 days. It shows 77 agent runs, 82 tool calls and an estimated cost of $0.0461, and below it the Conversations list.

## Bonus

* Conversations. Each live run sets a conversation id, and the diet drill keeps one id across four turns. [UPLOAD: shots/01_agents_overview_and_conversations.png, same image as above]

In that list, `careprep-live-diet-conv-v1.0` shows 4 messages and 0 errors. The Pagume conversation `careprep-live-am-pagume-repair-v3.0` shows 4 messages and 4 errors, and the visit window conversation `careprep-live-om-visit-window-v3.0` shows 3 messages and 2 errors. The committed diet image is one tool call, so it is not that four turn conversation.
* Broken tool calls. In the dry run, v1.0 hides the bad Pagume date and v2.0 marks the tool span as an error. The committed v2.0 image does not show a red error badge. The newer v3.0 visit window trace above does show two `convert_ethiopian_date` calls marked as errors with `InvalidEthiopianDateError`.
* Wasted tokens. In the dry run, input tokens fell from 47,009 to 3,522 between v1.0 and v2.0. Live token totals for that drop were not recorded.

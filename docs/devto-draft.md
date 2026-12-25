---
title: Cardiac Agent Tracer, tracing a care prep agent with Sentry
published: false
tags: devchallenge, sentrychallenge
---

*This is a submission for the [Sentry Agent Tracing Challenge](https://dev.to/challenges/sentry-2026-12-02)*

## What I Built

I built Cardiac Agent Tracer, a small agent that prepares visit notes for a made up Ethiopian heart clinic. It converts Ethiopian calendar dates, works out the next date on the 28 day penicillin schedule and looks up vitamin K notes for common foods. Every name, phone number and hospital ID in it is invented. It is not a medical device and it does not choose a dose.

The agent runs on Gemini 3.5 Flash Lite. I kept three versions, v1.0, v2.0 and v3.0, so each version shows up as its own release in Sentry.

The calendar, penicillin and vitamin K logic comes from my earlier project, [Cardiac Companion](https://github.com/aminsherif/cardiac-companion). The agent loop, the Sentry spans and the replay page were built for this challenge.

## Demo

https://aminsherif.github.io/cardiac-agent-tracer/replay.html

This page needs no login and no key. You can pick a drill and switch between v1.0, v2.0 and v3.0 to see how the spans change. It replays saved dry runs, so the milliseconds on it are local harness time, not Sentry durations. There is no walkthrough video.

## Code

https://github.com/aminsherif/cardiac-agent-tracer

## How I Traced My Agent with Sentry

I used `@sentry/node`. `src/instrument.mjs` loads before the AI SDKs and turns on `googleGenAIIntegration`, which records each model call as a `gen_ai.generate_content` span. Each tool call runs inside a manual `gen_ai.execute_tool` span, and the whole run sits under one `gen_ai.invoke_agent` root span. When a tool throws, `recordToolFailure` in `src/tools.mjs` marks that span as an error and sends the exception to Sentry.

Each live run calls `Sentry.setConversationId` with an id like `careprep-live-am-pagume-repair-v2.0`, so the turns of one drill land in one conversation. Token usage stays on the model spans, and Sentry adds it up in the trace header.

## What the Traces Showed

The drill I learned the most from is `am-pagume-repair`. It asks in Amharic for the next penicillin date after a last dose on Pagume 6, 2016. Pagume is the short 13th month, and in 2016 it has only 5 days, so that date does not exist. I ran the same question on all three versions.

### How it performs

![Sentry AI Agents overview for cardiac agent tracer with estimated cost $0.0451, 77 agent runs, 82 tool calls, and the Conversations list below](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/01_agents_overview_and_conversations.png)

The AI Agents overview for the last 30 days shows 77 agent runs, 82 tool calls and an estimated cost of $0.0451. I took it before the last v3.0 rerun described below.

On the Pagume drill, the v1.0 run took 15.35 s over 9 spans with 3 LLM calls and 2K tokens. The v2.0 run took 20.97 s over 12 spans with 4 LLM calls and 3.5K tokens, because it needed an extra model call to recover. The first v3.0 run took 20.18 s over 13 spans with 4 LLM calls and 2.8K tokens, and it never recovered. Each of these traces shows a cost under $0.01.

### What went wrong

In v1.0 the date tool hid the bad date. Trace `ee953f9a7a0c43748a3629e3d977472b` shows `convert_ethiopian_date` called with `2016-13-06`, and that span is not marked as an error.

![v1.0 Pagume trace ee953f9a, 15.35 s, 9 spans, with convert_ethiopian_date not marked as an error and next_bpg_due marked as an error](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/06_v1_pagume_timeline.png)

![Output of the v1.0 convert_ethiopian_date span showing isoDate null, ok true, silentBugMode true and swallowed true](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/06b_v1_pagume_output.png)

The output of that span is `isoDate: null` with `ok: true`, `silentBugMode: true` and `swallowed: true`. The tool caught the invalid date and returned a success with nothing in it. The trace is not clean, though. The model passed the same bad date on to `next_bpg_due`, and that span is the one error in the trace. So the failure did show up, but one step late and on the wrong tool, and the date span itself looked fine.

In the first v3.0 runs a new problem appeared. Trace `4aaad8730f0e41c7a0037156111d4f85` has 4 errors.

![v3.0 Pagume trace 4aaad873, 20.18 s, 13 spans, 4 LLM calls, 4 errors, with three convert_ethiopian_date spans and one next_bpg_due span marked as errors and empty inputs](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/08_v3_pagume_timeline.png)

![Output of a failed v3.0 convert_ethiopian_date span with input {} and error code MALFORMED, received undefined](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/08b_v3_pagume_output.png)

Every tool span in this trace has an empty input, `{}`. The date tool failed with `InvalidEthiopianDateError`, code `MALFORMED`, "Date input must be a string or {year, month, day}." Then `next_bpg_due` failed with "Gregorian date must be YYYY-MM-DD, received "null"." The agent called the date tool two more times with the same empty input, and the run ended without a recovered date. The visit window drill in v3.0, trace `a92651b82c8d456aa9107f76785b33dc`, failed the same way.

The cause is in my own code, not in the model. In the code from that time, `scrubArgs` cleaned tool arguments in v3.0 by calling `assessPrompt` on the JSON text, but `assessPrompt` returns `redactedText`, not `text`. So `text` was `undefined`, `JSON.parse` failed, and the function returned `{ redacted: undefined }`, which Sentry shows as `{}`. Every v3.0 tool call lost its arguments before the tool ran. Running that old function on its own gives the same errors as the trace.

### How it was fixed

In v2.0 the bad date is reported instead of swallowed. Trace `35cb9be71cd645678dfc9436aba71ccc` shows the first `convert_ethiopian_date` call with `2016-13-06` marked as an error.

![v2.0 Pagume trace 35cb9be7, 20.97 s, 12 spans, with the first convert_ethiopian_date marked as an error, a retry with the suggested day, and next_bpg_due succeeding](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/07_v2_pagume_timeline.png)

The error output says `InvalidEthiopianDateError`, code `PAGUME_DAY`, "Pagume 2016 has 5 days; day 6 is not valid." The model then retried with `2016-13-05`, that call succeeded, and `next_bpg_due` returned the next date. The one error in this trace is the bug being caught, and the agent recovered from it.

v3.0 was meant to add privacy scrubbing on top of that fix, and the scrubbing broke the tool arguments. I replaced `scrubArgs` so it cleans each value in place, then ran the same v3.0 drills live again on December 25.

![v3.0 Pagume trace c227c343 after the fix, 24.20 s, 12 spans, 4 LLM calls, 1 error, with the first convert_ethiopian_date marked as an error, a retry with 2016-13-05, and next_bpg_due succeeding](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/10_v3_fixed_pagume_timeline.png)

In the new trace, `c227c343902c452281d620678363c194`, every tool span has its real input. The errors went from 4 to 1, and the one left is the correct one, `PAGUME_DAY` on `2016-13-06`. The model retried with `2016-13-05`, and `next_bpg_due` returned October 8, 2024, which is Meskerem 28, 2017. The run took 24.20 s over 12 spans with 4 LLM calls and 3.5K tokens, so it was not faster than the broken one, but it finished the job.

The date tool in the visit window drill works again too, with 0 errors in trace `df67df845d19458ba8feeeff103fdfd1`.

The new traces also show what I still have to fix. The date tool's hint says to retry with day 5 only if the clinic confirms it, but the agent used day 5 and its answer never asked for that confirmation. In the visit window drill the tool returned the right date, May 18, 2025, but the model wrote the Oromo name for June next to it. Neither of these is marked as an error in Sentry. I only found them by reading the tool output next to the final answer.

## Traces and Screenshots

The screenshots above are the Sentry traces for the Pagume drill on v1.0, v2.0 and v3.0, with v3.0 before and after the fix, plus the AI Agents overview. The diet conversation screenshots are in the Bonus section.

## Bonus

* Conversations. The list under the overview groups each drill by its conversation id. In that capture, `careprep-live-en-diet-staircase-v1.0` and `careprep-live-en-diet-staircase-v3.0` show 4 messages and 0 errors. `careprep-live-am-pagume-repair-v3.0` shows 4 messages and 4 errors, and `careprep-live-om-visit-window-v3.0` shows 3 messages and 2 errors.
* Broken tool calls. The v2.0 trace shows the bad date as a failed tool span, and the first v3.0 traces show tool calls that failed because their input was empty.
* Wasted tokens. The diet drill asks about vitamin K in gomen and other foods.

![v1.0 diet conversation with 4 LLM calls, 12K tokens and 4 traces, and a check_warfarin_diet_reference result with approxTokens 3173 and the full food catalog](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/09_v1_diet_tokens.png)

In v1.0 the diet tool returned the full catalog of 16 foods, about 3173 tokens of tool output, and the conversation used 12K tokens over 4 LLM calls and 4 traces. One gomen turn appears twice in it.

![First v3.0 diet conversation with 4 LLM calls, 2.7K tokens and 2 traces, and check_warfarin_diet_reference results with matchCount 0 and an empty foods list](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/09_v3_diet_tokens.png)

In v2.0 the tool returned one indexed food, about 135 tokens of output, and the conversation used 1.2K tokens over 2 LLM calls and 2 traces. In the first v3.0 runs the tool returned `matchCount: 0` and no foods on every call, because its input was emptied the same way, and the conversation used 2.7K tokens over 4 LLM calls and 2 traces. The versions made different numbers of calls, so I compare the size of the tool results rather than the conversation totals. The smaller v2.0 result is only a saving if the food is actually found, and in those v3.0 runs it was not.

![v3.0 diet conversation after the fix with 8 LLM calls, 5.6K tokens, 4 traces and 0 errors, and a check_warfarin_diet_reference result with matchCount 1 for tikil gomen](https://aminsherif.github.io/cardiac-agent-tracer/screenshots/12_v3_fixed_diet_tokens.png)

After the fix, the v3.0 diet drill asked about gomen, tikil gomen, shiro and green chili. The tool found the right food each time and returned between 116 and 135 tokens, compared with about 3173 for the full catalog in v1.0. The whole conversation used 5.6K tokens over 8 LLM calls and 4 traces, with 0 errors.

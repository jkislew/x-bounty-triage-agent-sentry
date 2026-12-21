# X Bounty Triage Agent — traced with Sentry Agent Tracing

Live demo: https://jkislew.github.io/x-bounty-triage-agent-sentry/

An AI agent that triages free hackathon bounties found in X posts. Seed data comes from Shelley (@shelleymaeph) on X: the Dec 21 2026 post about the $3,000 Sentry Agent Hackathon, whose comments link her Dec 19 list of 14 hackathons. The agent ranks a subset by prize-per-day-left and asks a local model for a verdict.

## How it works

- Model: Qwen2.5-0.5B-Instruct running locally in the browser via Transformers.js. No API key, no payment.
- Tools: `load_model`, `get_bounties`, `score_bounties`, `verify_deadline`, plus `fetch_source` in the broken-link scenario.
- Tracing: Sentry browser SDK with manual `gen_ai.invoke_agent`, `gen_ai.chat`, and `gen_ai.execute_tool` spans, including input/output messages, tool arguments/results, model name, and estimated token counts (the local runtime reports no usage, so tokens are estimated as chars/4 and flagged `bounty.tokens_estimated=true`).

## What the traces revealed (Dec 21, 2026 runs)

- First successful trace `a3eae41aaa1041ffa57f5b2760d44b9c`: 2.78 min total, 2 LLM calls, 4 tool calls, 198 estimated tokens, 0 errors in Sentry's Agents view.
- `load_model` took 2.16 min on first run (weight download) — 78% of the whole agent run. The actual tools (`get_bounties`, `score_bounties`, `verify_deadline`) took about 1 ms each. Cold start, not reasoning, is the bottleneck.
- The two `gen_ai.chat` calls took 20.53 s and 16.17 s for ~90 and ~47 estimated output tokens.
- Output quality: the 0.5B q4f16 WebGPU model degenerated into repetition loops. The trace's `gen_ai.output.messages` made this obvious without reading app logs. Fixes applied: greedy decoding, repetition penalty, shorter outputs, and switching to WASM q4.
- Earlier provider attempts also showed up as error traces: a free hosted endpoint returned HTTP 400 (rate limit / prompt rejection) and another hung. Moving the model in-browser removed the provider dependency entirely.

## Run it

Open the live demo, pick a scenario, click **Run agent**. First run downloads model weights (then cached). The page prints the Sentry trace ID; spans appear in Sentry under Explore > Agents / Traces for project `x-bounty-triage-agent`.

Built for the DEV Sentry Agent Tracing Challenge (deadline Dec 27, 2026). AI assistance was used to build this project, as the challenge permits.

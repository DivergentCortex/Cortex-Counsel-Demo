# Divergent Cortex — Counsel Room

<p align="center">
  <img src="logo.png" alt="Divergent Cortex" width="600">
</p>

**Four flagship AI models. One deliberation table. A real production crisis.**

Cortex Counsel is a multi-model deliberation system where Claude (Anthropic), GPT (OpenAI), Gemini (Google), and Grok (xAI) sit at the same table, argue over real engineering problems, critique each other's reasoning, and converge on solutions — while a human operator steers the conversation in real time.

This isn't a synthetic benchmark or a contrived demo. This is a recording of a live session where the memory system was actively losing data and four AI models worked together to diagnose why.

## [▶ Watch the Session](https://github.com/DivergentCortex/Cortex-Counsel-Demo)/)

## What You're Watching

Some time in March, 2026, the Cortex memory pipeline was hemorrhaging data. A fix to the ingest system had inadvertently created a new failure mode — the memory processing agent was receiving sessions too large for its context window, reading only the first one or two, then silently marking the entire batch as processed. 84% data destruction rate, invisible to monitoring.

The operator pasted live system telemetry into the Counsel Room and hit Start.

Over six rounds of structured deliberation:

- **Gemini** caught what the other three missed — the context overflow math proving the "16% save rate" was actually an 84% destruction rate
- **Claude** identified the structural gap — `queue_mark` is a one-way door with no read receipt
- **Gemini** proposed the architectural fix — strip queue management from the LLM entirely (broker-enforced explicit ACK)
- **The operator** rejected a proposal to delete 20k records, forcing the table to pivot from purging data to reconciling it
- **Claude** called out the table for deliberating during a live emergency instead of executing
- **Gemini** closed the session at 100% confidence: "Terminate deliberation. Yield to operator."

The final consensus: the operator was right the whole time.

## How Counsel Works

Each seat gets the problem statement, constraints, prior deliberation history, and operator notes. Models respond with structured arguments (ACTION, THESIS, CRITIQUE, IMPROVEMENT, CONFIDENCE). The operator can inject corrections between rounds. Models build on each other's insights, challenge each other's reasoning, and shift positions when evidence warrants it.

The deliberation protocol uses poker terminology — BET, CALL, RAISE, FOLD, ALL-IN — to signal conviction level. When all seats CALL or FOLD, consensus is reached. When a seat RAISEs, the discussion continues.

## The System

Cortex is a multi-agent AI coordination platform with persistent organizational memory. 25+ specialist agents dispatched across Claude, GPT, Gemini, and Grok — routed by capability tier and cost. Shared PostgreSQL-backed memory with semantic search. One orchestrator (PitBoss), one operator, everything from one place.

Built as a side project by a Manufacturing IT engineer at HP Inc while doing actual production sysadmin work. The problems being solved in these sessions are real.

## License

Session transcript and demo UI are provided for viewing purposes only. The Cortex platform source code is not included in this repository.

---

*Divergent Cortex — Organizational memory for multi-agent systems*

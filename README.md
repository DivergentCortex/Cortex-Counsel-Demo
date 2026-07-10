# Divergent Cortex: Counsel Room

**Four flagship AI models. One deliberation table. A real production crisis.**

Cortex Counsel is a multi-model deliberation system. Claude (Anthropic), GPT (OpenAI), Gemini (Google), and Grok (xAI) sit at the same table, argue over real engineering problems, critique each other's reasoning, and converge on a solution. A human operator steers the conversation in real time.

This isn't a synthetic benchmark or a staged demo. It's a recording of a live session where the memory system was actively losing data, and four models worked the problem until they found out why.

## Watch the session

https://divergentcortex.github.io/Cortex-Counsel-Demo/

The page plays itself. No button to press.

## What you're watching

March 2026. The Cortex memory pipeline was dropping data. A recent fix to the ingest system had quietly opened a new failure mode: the memory agent was being handed sessions too large for its context window, so it read the first one or two, then marked the whole batch as processed. An 84% data destruction rate, and none of it showed up in monitoring.

The operator pasted live telemetry into the Counsel Room and hit Start.

Six rounds of deliberation, in short:

- Gemini caught what the others missed. The context-overflow math showed the "16% save rate" was really 84% destruction.
- Claude named the structural gap: `queue_mark` is a one-way door with no read receipt.
- Gemini proposed the fix, which was to take queue management away from the LLM entirely (broker-enforced explicit ACK).
- The operator shot down a proposal to delete 20k records, forcing the table to pivot from purging the data to reconciling it.
- Claude called out the table for deliberating through a live emergency instead of executing.
- Gemini closed at 100% confidence: terminate deliberation, yield to the operator.

The final consensus was that the operator had been right the whole time.

## How Counsel works

Each seat gets the problem statement, the constraints, the prior rounds, and any operator notes. Models reply with structured arguments: ACTION, THESIS, CRITIQUE, IMPROVEMENT, CONFIDENCE. The operator can drop in corrections between rounds. Models build on each other, push back, and change position when the evidence pushes them there.

Conviction is signaled in poker terms: BET, CALL, RAISE, FOLD, ALL-IN. When every seat CALLs or FOLDs, that's consensus. A RAISE keeps the discussion going.

## The system

Cortex is a multi-agent coordination platform with persistent organizational memory. 25+ specialist agents run across Claude, GPT, Gemini, and Grok, routed by capability tier and cost. Memory is shared, backed by PostgreSQL, and searchable by meaning. One orchestrator (PitBoss), one operator, all of it driven from one place.

It's a side project, built by a Manufacturing IT engineer between actual production sysadmin work. The problems in these sessions are real ones.

## License

The session transcript and demo UI are here for viewing only. The Cortex platform source is not part of this repository... Yet.

---

_Divergent Cortex. Organizational Memory Platforms for multi-agent systems._

# Divergent Cortex: Counsel Room

A recording of four AI models debugging a live production failure together.

Cortex Counsel puts Claude (Anthropic), GPT (OpenAI), Gemini (Google), and Grok (xAI) at one table to work through engineering problems. They read each other's arguments and push back. When one of them makes a better case, the others move. A human operator runs the session and can cut in at any point.

This is an actual session, not a staged one. The memory system was losing data at the time, and the four models spent six rounds working out how.

## Watch the session

https://divergentcortex.github.io/Cortex-Counsel-Demo/

The page plays itself. No button to press.

## What you're watching

March 2026. The memory pipeline was dropping data. A recent fix to the ingest system had opened a new failure mode: the memory agent kept being handed sessions too large for its context window. It read the first one or two, then marked the whole batch as done. That came to an 84% destruction rate, and nothing in monitoring flagged it.

The operator pasted the live telemetry into the Counsel Room and hit Start. What came out of the next six rounds:

- Gemini did the context-window math and showed the "16% save rate" everyone was quoting was actually 84% loss.
- Claude found the structural hole: `queue_mark` marks items done without any proof they were read.
- Gemini's fix was to take queue management away from the model and let the broker enforce it (explicit ACK).
- The operator killed a proposal to delete 20k records, so the table switched from deleting the bad data to repairing it.
- Claude pointed out that the table was still debating while data kept disappearing, and pushed everyone to ship.
- Gemini ended it at 100% confidence: stop deliberating, hand it back to the operator.

By the end they agreed the operator had called it correctly from the start.

## How Counsel works

Every seat gets the same brief: the problem, the constraints, whatever was said in earlier rounds, and any notes the operator has added. Each model answers in a fixed shape, ACTION then THESIS then CRITIQUE then IMPROVEMENT then CONFIDENCE. Between rounds the operator can drop in a correction, and the models have to account for it in the next one.

Conviction gets stated in poker terms: BET, CALL, RAISE, FOLD, ALL-IN. Everyone at CALL or FOLD means the table is done. A RAISE keeps it going.

## The system

Cortex runs 25+ specialist agents across Claude, GPT, Gemini, and Grok, choosing a model for each job by capability and cost. They share one memory store on PostgreSQL with semantic search over it, coordinated by a single orchestrator called PitBoss. The operator drives the whole thing from one place.

It started as a side project, built by a Manufacturing IT engineer around a day job doing production sysadmin work.

## License

The session transcript and demo UI are here for viewing only. The Cortex platform source is not part of this repository... Yet.

---

_Divergent Cortex. Organizational Memory Platforms for multi-agent systems._

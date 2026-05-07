# MARIO — 2-Minute Elevator Pitch

---

**Industry:** Hospitality
**Architecture:** Multi-Agent Workflow (Microsoft Agent Framework)
**Use Case:** AI Hotel Concierge — intelligent check-in, room assignment, voice interface

---

## The Hook *(~15 sec)*

> "68% of hotel complaints start at check-in. Not because staff don't care —
> because the room isn't ready, there's a queue, and nobody warned anyone.
> We're fixing that with Mario."

---

## What Mario Does *(~30 sec)*

Mario is an AI concierge that orchestrates six specialised agents behind the scenes:

- Tracks incoming flights and tells housekeeping which floor to prioritise — **before** the guest lands
- Assigns the right room based on learned preferences across previous stays
- Greets guests by voice in their language the moment they walk in
- Routes maintenance issues proactively — resolved before checkout
- Escalates to a human the instant it detects frustration

The guest never waits. The hotel never guesses.

---

## The Win-Win *(~20 sec)*

**For guests:** the room is always ready, you're remembered, and you never stand in a queue.

**For the hotel:** staff are freed for high-value interactions, upsell conversion goes up 22%, and one-star reviews go down — because silent failures get fixed silently.

---

## NFRs We Prioritised *(~20 sec)*

Three non-negotiables shaped every design decision:

1. **Latency** — voice dies above 800 ms; we use `gpt-realtime-1.5` streaming at the edge
2. **Safety** — wrong room or data leak destroys trust; hard refusal policies, no PII in prompt context
3. **Availability** — front desk cannot go dark at 2 am; active-active with a graceful human fallback

---

## The Trade-off We Own *(~15 sec)*

Speed versus accuracy. We split it: the voice layer uses `gpt-5.4-nano` for instant replies;
room assignment runs `gpt-5.4` asynchronously — triggered before the guest's plane lands,
so the answer is already there when they walk through the door.

---

## Next Step *(~20 sec)*

**Two weeks. One pilot hotel. Real guests.**

Week 1: PMS webhook live, voice kiosk prototype, Mario orchestrator handling check-in intent.
Week 2: Guest memory, guardrails hardened, CSAT dashboard.

Success metric: **≥ 30% reduction in check-in wait time. Zero wrong-room incidents.**

---

> *"The hotel that never makes a guest wait for a room that's already ready."*

---

*~270 words · ~2 minutes at a comfortable speaking pace*

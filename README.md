# MARIO — The AI Hotel Concierge

> *Industry Mapping Sprint · AMA Exercise · May 2026*

---

## The Pitch in 2 Minutes

**MARIO** is an AI-powered hotel concierge built on the **Microsoft Agent Framework** (Azure AI Foundry multi-agent architecture). He orchestrates a set of specialised agents to guarantee that every guest's room is ready when they arrive, manage voice check-ins in any language, learn preferences across stays, and resolve issues before guests even notice them.

Hotels lose revenue and reviews at the front desk. 68% of guest complaints originate at check-in. Mario fixes the root cause: the gap between when a guest lands and when their room is actually ready.

---

## The Problem

| Pain point | Impact |
|---|---|
| Room not ready on arrival | Angry guests, one-star reviews |
| Staff overwhelmed at peak hours | Rushed, impersonal check-ins |
| No cross-stay memory | Returning VIPs feel like strangers |
| Silent failures (maintenance, billing) | Damage discovered too late |
| No voice / accessibility channel | Portion of guests left behind |

---

## Architecture — Multi-Agent Workflow

Based on **aka.ms/ama/ai-multi-agent** (Microsoft Agent Framework):

```
PMS (Opera/Mews)                    Flight API
       │                                  │
       └──────────► MARIO ◄───────────────┘
                 (Orchestrator)
        ┌────────────┼────────────┐────────────┐
        ▼            ▼            ▼            ▼
  Room Readiness  Assignment   Guest Memory  Voice Interface
  (IoT + HK feed) Optimizer    (Redis + blob) (gpt-realtime-1.5)
        ▼            ▼
  Issue Resolution  Upsell Agent
```

**Models used:**
| Use case | Model |
|---|---|
| Voice interface (real-time, streaming) | `gpt-realtime-1.5` |
| Fast conversational replies | `gpt-5.4-nano` |
| Room assignment & reasoning | `gpt-5.4` |
| Embeddings / guest memory retrieval | `text-embedding-3-large` |

**The guest journey:**
1. Booking ingested from PMS
2. Flight tracked via API — housekeeping alerted to prioritise the floor
3. Guest walks in — voice greeting in their language, room already ready
4. Key encoded, upsell offered if appropriate
5. Any issue detected → resolved proactively or escalated to a human
6. CSAT measured → model learns for next time

---

## Win-Win Value

### For Guests
- Room ready on arrival — every single time
- Voice check-in: no queues, no screens, no frustration
- Remembered across stays (pillow type, floor preference, dietary needs)
- Issues resolved proactively, often before they're noticed
- Multilingual: speak in your language, feel at home anywhere

### For the Hotel
- Front-desk staff redeployed to high-value guest interactions
- Upsell conversion up ~22% — AI identifies the right moment
- Housekeeping prioritisation reduces room-ready lag by up to 40%
- Continuous CSAT feedback loop — management dashboards in real time
- One-star reviews drop as silent failures are resolved before checkout

### Target KPIs
| Metric | Target |
|---|---|
| Room-ready wait time | ↓ 40% |
| Upsell conversion | ↑ 22% |
| Average CSAT score | ≥ 4.7 ★ |
| Wrong-room incidents | 0 |

---

## Key NFRs

| NFR | Why it matters for Mario | Design decision |
|---|---|---|
| **Performance & Latency** | Voice UX dies above 800 ms | Streaming via `gpt-realtime-1.5`, Azure Front Door edge deployment |
| **Availability & Resilience** | Front desk cannot go dark at 2 am | Active-active, circuit breakers, graceful human fallback |
| **Security & Data Isolation** | Passport data, card tokens, medical notes | Tenant isolation, Azure Key Vault, PCI-DSS zone — PII never in prompt context |
| **Safety & Guardrails** | Never reveal another guest's room | Hard refusal policies; emotional distress → always escalates to human |
| **Cost Efficiency** | Guest history explodes token usage | Tiered memory: hot in Redis, cold in blob; nano for voice, full model for assignment |

---

## Key Trade-offs

| Trade-off | Resolution |
|---|---|
| **Latency vs. Accuracy** | `gpt-5.4-nano` handles voice at stream speed; `gpt-5.4` handles room assignment asynchronously, triggered before the guest even lands |
| **Automation vs. Human Touch** | Emotional distress signals always escalate to a human. Mario augments — he never replaces the human connection that defines hospitality |
| **Personalisation vs. Privacy** | Opt-in memory model with a first-class forget-me feature. GDPR is Day 1 architecture (Azure Purview + policy tagging) |

---

## The 2-Week Sprint (Mario v0.1)

**Week 1 — Foundation & Integration**
- Azure AI Foundry project provisioned
- PMS webhook → room readiness feed live
- Azure Speech Services lobby kiosk prototype
- Mario orchestrator: check-in intent + room assignment

**Week 2 — Intelligence & Safety**
- Guest memory agent with Redis hot cache
- Guardrails hardened — room privacy rules enforced
- Sentiment detection → human escalation path
- Observability: latency, cost, CSAT delta dashboard

**Success criteria:**
- ≥ 30% reduction in check-in wait time
- Zero wrong-room incidents
- Guest CSAT score tracked pre/post deployment

---

## Tech Stack

| Component | Azure Service |
|---|---|
| AI Orchestration | Azure AI Foundry · Microsoft Agent Framework |
| Language models | gpt-5.4, gpt-5.4-nano |
| Voice I/O | gpt-realtime-1.5 |
| PMS integration | Azure Event Grid + webhooks |
| Guest memory (hot) | Azure Redis Cache |
| Guest memory (cold) | Azure Blob Storage |
| Secrets & PII | Azure Key Vault |
| Data governance | Azure Purview |
| Edge delivery | Azure Front Door |

---

## Presentation

Open `index.html` in any modern browser.

**Navigation:**
- `Space` / `↓` / `PageDown` — next slide
- `↑` / `PageUp` — previous slide
- Click the gold dots on the right edge to jump to any section

**Sections:**
1. Hero
2. The Problem
3. Win-Win Value (guests + hotel)
4. Architecture
5. NFR Cheat Sheet
6. Trade-offs
7. The Sprint
8. Call to Action

---

*Presented by Amit Agrawal · aka.ms/ama/ai-multi-agent*

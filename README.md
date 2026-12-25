# SentinelTrap — Adaptive Honeypot Intelligence Platform

Hackathon prototype for the theme "AI-Powered Adaptive Honeypots for Police Cyber-Defence".

## Defensive simulation only

SentinelTrap is a **demonstration**. It does not connect to any police network, external
target, real credential or attack infrastructure, and it performs no scanning, exploitation
or malware execution. Every session, event, indicator and evidence record is **synthetic**
and generated in the browser. Source addresses come only from the reserved documentation
ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) and domains use reserved names
(`.example`, `.test`, `.invalid`). "Emergency shutdown" and "isolate" change simulated state only.

The "AI" in this prototype is a deterministic rule set (`src/sim/risk.ts`): each observed
signal has a fixed weight and the risk score is their capped sum. No external AI API is
called and no credentials are needed. Figures such as detection time are simulated values,
not measured results; a trained model and real deployment are proposed capabilities.

## Run

```sh
npm install && npm run dev
```

Tests: `npm test`

## Demo flow

Open **Guided demo** in the header for a 12-step checklist, or:

1. Overview → **Start Attack Simulation** (reconnaissance, credential abuse and privilege escalation follow in order).
2. Open the highest-risk session; read the timeline and AI explanation.
3. **Approve recommended action**, then open Adaptive Deception to see the new profile.
4. Open Threat Intelligence and Digital Evidence; export the synthetic reports.

## Structure

- `src/sim/` — data model (`types.ts`), scenarios and profiles, risk rules, simulation engine and store, exports
- `src/routes/` — the nine pages
- `src/components/` — console shell, guided demo, shared UI

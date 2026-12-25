# SentinelTrap — AI-Powered Adaptive Honeypots

SentinelTrap is a defensive prototype concept for the Tamil Nadu Police Hackathon. It demonstrates how an adaptive honeypot can detect suspicious behaviour, classify attacker activity, change a controlled deception profile, preserve synthetic evidence, and support analyst decision-making.

## Safety notice

This repository is for defensive demonstration only. It uses synthetic data and simulated attack events. It must not be connected to real police networks, external targets, real credentials, malware infrastructure, or unauthorised scanning systems.

## Repository contents

- `docs/AI-Powered_Honeypots_Competition_Abstract.docx` — full technical architecture proposal.
- `architecture/honeypot_architecture.png` — rendered system architecture diagram.
- `architecture/honeypot_architecture.mmd` — editable Mermaid source for the diagram.
- `prompts/antigravity-prototype-prompt.md` — build prompt for generating the SentinelTrap demonstration prototype in Antigravity.

## Prototype story

The demonstration follows this cycle:

1. A synthetic actor enters the isolated deception zone.
2. The honeypot records session, command, process, file, and network events.
3. Behaviour is classified and assigned a risk score.
4. A bounded policy engine recommends a safe deception change.
5. An analyst approves or rejects the recommendation.
6. Synthetic threat intelligence and evidence records are generated.

## Intended demo message

**Detect early. Understand behaviour. Adapt safely. Preserve evidence.**

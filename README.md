# OperationIronVeil

A full-cycle red vs. blue team operation against a simulated FinTech environment — attack, detect, remediate, and comply.

---

## What is this

OperationIronVeil is a joint cybersecurity project that simulates the complete security lifecycle of a fictional European FinTech company. The project runs as a real engagement: the red team attacks, the blue team monitors and defends, and both teams produce the same deliverables a professional security team would — pentest reports, remediation logs, detection rules, and a compliance audit.

This is not a CTF or a tutorial. Every phase has a concrete output that demonstrates how security works end to end in an enterprise environment.

**Red team:** [H4zz0](https://github.com/H4zz0)  
**Blue team:** [H0llowBlaze](https://github.com/Vittox)

---

## Structure

```
OperationIronVeil/
│
├── red-team/
│   ├── recon/
│   ├── initial-access/
│   ├── lateral-movement/
│   ├── persistence/
│   ├── exfiltration/
│   └── tools/
│
├── blue-team/
│   ├── infra/
│   │   └── terraform/
│   ├── siem/
│   │   ├── elk-config/
│   │   ├── sigma-rules/
│   │   └── winlogbeat/
│   ├── detection/
│   └── hardening/
│
├── reports/
│   ├── pentest/
│   ├── retest/
│   └── compliance/
│
├── joint/
│   ├── war-room-log/
│   ├── mitre-navigator/
│   └── executive-summary/
│
└── docs/
    ├── rules-of-engagement.md
    ├── scope.md
    └── architecture.md
```

---

## Phases

| Phase | Description | Owner |
|---|---|---|
| 0 — Scope | Define company, rules of engagement, attack window | Both |
| 1 — Infrastructure | Deploy lab environment, SIEM operational from day one | Blue |
| 2 — Attack | Full kill chain, red team logs every action in real time | Red |
| 3 — Report | Pentest report delivered, blue team remediates finding by finding | Both |
| 4 — Retest | Red team verifies every remediation works in practice | Red |
| 5 — Compliance | Map findings to NIS2 and ISO 27001, produce audit report | Both |
| 6 — Portfolio | Final packaging: repo, demo video, MITRE layers, LinkedIn | Both |

---

## Target environment

The fictional company is a FinTech startup operating in the EU, handling payment data from European customers. This activates GDPR, NIS2, and DORA simultaneously — making the compliance phase reflect real regulatory pressure, not a theoretical exercise.

Infrastructure details, network topology, and host configuration will be documented in `/docs/architecture.md` once Phase 1 is complete.

---

## Status

| Phase | Status |
|---|---|
| Phase 0 — Scope | In progress |
| Phase 1 — Infrastructure | Not started |
| Phase 2 — Attack | Not started |
| Phase 3 — Report and remediation | Not started |
| Phase 4 — Retest | Not started |
| Phase 5 — Compliance audit | Not started |
| Phase 6 — Portfolio | Not started |

---

## Legal notice

This project runs entirely in a controlled lab environment against infrastructure owned and operated by the project team. All techniques documented here were executed against fictional systems with no real users or data. Nothing in this repository should be used against any system without explicit written authorization.

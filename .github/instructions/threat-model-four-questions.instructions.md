---
description: "Use when performing threat modelling using the Four Questions framework (Adam Shostack). Apply to the API Gateway system described in the Arc42 document."
---

# Threat Modelling — Four Questions Framework (Adam Shostack)

Use this instruction when asked to create or elaborate a threat model. 

---

## Process

Work through the four questions in order. Each question must be answered before moving to the next.

### Question 1 — What are we building?

- Read the Arc42 document: context diagrams, building block view, deployment view, and runtime scenarios.
- Produce a concise system description covering: actors, entry points, trust boundaries, data flows, authentication mechanisms, and persistence.
- Draw or describe a simple diagram showing components and the boundaries between them. This is the foundation for all subsequent analysis.

### Question 2 — What can go wrong?

- For each trust boundary and data flow identified in Q1, enumerate threats.
- Work through the system from the outside in: external entry points first, then internal flows, then persistence and secrets.
- Use **STRIDE** as a prompt to ensure completeness — ask each category (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) against each boundary.
- Do not filter or dismiss threats at this stage. Record everything that *could* go wrong.

### Question 3 — What are we going to do about it?

- For every threat from Q2, assign an explicit treatment: **Mitigate**, **Avoid**, **Transfer**, or **Accept**.
- For mitigations, specify a concrete countermeasure.
- Prioritise by impact: address catastrophic-impact threats first, regardless of feasibility.
- Cross-reference existing architectural decisions (ADRs) in the Arc42 document — some threats may already be addressed.

### Question 4 — Did we do a good job?

- Verify every threat from Q2 has a treatment decision — no silent gaps.
- Define conditions under which the threat model must be re-run (e.g. new actor, new protocol, changed auth mechanism).
- Identify what evidence would confirm each mitigation is actually in place (test, review, tooling).

---

## Output Format

Structure the output as:

```
## Q1 — What are we building?
<system description + trust boundary list>

## Q2 — What can go wrong?
<threat list, grouped by trust boundary>

## Q3 — What are we going to do about it?
| Threat | Treatment | Countermeasure |

## Q4 — Did we do a good job?
<checklist of verification criteria and re-run triggers>
```

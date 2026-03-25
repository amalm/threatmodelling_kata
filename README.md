# Threat Modelling Kata

## What is a Threat Model?

A **threat model** is a structured analysis of a system to identify potential security threats, their likelihood, and mitigations. The goal is to find and fix vulnerabilities before attackers exploit them.

---

## STRIDE

STRIDE is a threat categorization framework developed by Microsoft:

*Table 1 — STRIDE threat categories and the security property each violates*

| Letter | Threat | Violates |
|--------|--------|----------|
| **S** | Spoofing | Authentication |
| **T** | Tampering | Integrity |
| **R** | Repudiation | Non-repudiation |
| **I** | Information Disclosure | Confidentiality |
| **D** | Denial of Service | Availability |
| **E** | Elevation of Privilege | Authorization |

---

## DREAD

DREAD is a threat-scoring model that rates each identified threat on five factors (scale 1–3), then averages them into a single risk score. It is typically used together with STRIDE: STRIDE identifies *what* the threat is, DREAD scores *how bad*.

*Table — DREAD scoring factors*

| Factor | Question | 1 | 2 | 3 |
|--------|----------|---|---|---|
| **D** Damage | How severe is the impact? | Minor | Significant | Severe |
| **R** Reproducibility | How reliably can the attack be repeated? | Rarely | Sometimes | Always |
| **E** Exploitability | How easy is it to launch the attack? | Expert needed | Skilled attacker | Anyone |
| **A** Affected users | How many users are impacted? | Few | Some | All |
| **D** Discoverability | How easy is the vulnerability to find? | Hard | With effort | Obvious |

Risk = average(D + R + E + A + D): 1.0–2.0 = Low · 2.1–2.5 = Medium · 2.6–3.0 = High

> **Criticism:** Scores are highly subjective — two analysts often disagree, reducing reproducibility. Microsoft dropped DREAD from its own SDL in favour of more structured methods.

### Example: GitHub Basic Auth Login (No 2FA)

*Table — DREAD scores per threat (1 = low, 3 = high)*

| Threat (STRIDE) | D | R | E | A | D | Score | Risk |
|-----------------|---|---|---|---|---|-------|------|
| Credential stuffing (S) | 3 | 3 | 3 | 3 | 2 | **2.8** | High |
| MITM tampering (T) | 3 | 2 | 2 | 2 | 2 | **2.2** | Medium |
| No audit trail (R) | 2 | 2 | 2 | 2 | 2 | **2.0** | Low |
| Password in logs (I) | 3 | 2 | 2 | 3 | 2 | **2.4** | Medium |
| Login DoS (D) | 2 | 3 | 3 | 3 | 2 | **2.6** | High |
| Admin account takeover (E) | 3 | 3 | 3 | 3 | 2 | **2.8** | High |

**Key finding:** Admin account takeover and credential stuffing both score 2.8, flagging them as top priorities — consistent with the richer TARA analysis.

---

## Four Questions

The **Four Questions** framework (Adam Shostack) is the minimal viable threat model: no categories, no scoring, just structured thinking. Suitable for a whiteboard session in a sprint.

1. **What are we building?**
2. **What can go wrong?**
3. **What are we going to do about it?**
4. **Did we do a good job?**

### Example: GitHub Basic Auth Login (No 2FA)

**1. What are we building?**  
A login form sending username + password as HTTP Basic Auth to GitHub over HTTPS. No 2FA enforced.

**2. What can go wrong?**
- Credentials stolen via leaked password databases (credential stuffing)
- Admin account taken over with a weak password → full org access
- Password exposed in proxy or SIEM logs
- Login endpoint flooded, locking out legitimate users
- MITM strips TLS and captures credentials in transit

**3. What are we going to do about it?**
- Enforce 2FA on all accounts; mandatory for admins
- Rate-limit login attempts; lock account after repeated failures
- Strip `Authorization` headers from all log pipelines
- Enable HSTS; reject non-TLS connections

**4. Did we do a good job?**  
Review checklist: Is 2FA enforcement tested in CI? Are log-scrubbing rules verified in the pipeline? Have new credential leaks been checked since the last review?

---

## TARA (Threat Analysis and Risk Assessment)

**TARA** is a structured risk-based methodology for identifying cybersecurity threats and determining their risk level so that appropriate treatments can be prioritized. It originates from the automotive domain (ISO/SAE 21434, SAE J3061) but applies broadly to any system.

TARA follows these steps:

*Table 2 — TARA process steps*

| Step | Activity | Question answered |
|------|----------|-------------------|
| 1 | **Asset identification** | What has value and must be protected? |
| 2 | **Threat scenario identification** | What can go wrong for each asset? |
| 3 | **Impact analysis** | How severe is the damage if the threat is realized? |
| 4 | **Attack path analysis** | How does an attacker actually reach the asset? |
| 5 | **Attack feasibility rating** | How easy is the attack to carry out? |
| 6 | **Risk determination** | Impact × Feasibility → Risk level |
| 7 | **Risk treatment** | Mitigate, avoid, transfer, or accept the risk? |

### TARA vs. STRIDE — Connection

STRIDE and TARA are **complementary, not competing**:

- **STRIDE** is a *threat identification* technique — it systematically surfaces what category of threat exists.
- **TARA** is a *risk management* process — it takes identified threats and scores them by impact and feasibility to drive prioritized decisions.

In practice, STRIDE is used **inside TARA step 2** to generate threat scenarios. Once threats are catalogued via STRIDE, TARA adds the impact and feasibility dimensions needed to rank and treat them.

```
Assets → [STRIDE] → Threat Scenarios → Impact + Feasibility → Risk Level → Treatment
          ^^^^^^
      TARA step 2
```

---

## Lightweight TARA

**Lightweight TARA** is a simplified variant defined in ISO/SAE 21434 (Annex H) for components with lower cybersecurity relevance or for rapid assessment during early design phases.

*Table 3 — Full TARA steps vs. lightweight TARA simplifications*

| Full TARA step | Lightweight variant |
|---------------|---------------------|
| **Step 3** — Impact across all four SFOP dimensions separately | Single **consolidated impact rating** — no per-dimension breakdown |
| **Step 4** — Full attack path analysis (attack trees, chains) | **Omitted entirely** |
| **Step 5** — Feasibility rated across 5 sub-factors (elapsed time, expertise, knowledge, opportunity window, equipment) | Collapsed into a **single attacker-profile classification** (e.g., script kiddie / skilled attacker / nation-state) |
| **Step 6** — Structured scoring formula | Simple **2D risk matrix** (impact × feasibility → risk cell) |

### When to use which

*Table 4 — Choosing between full TARA and lightweight TARA*

| Variant | Use when |
|---------|----------|
| Full TARA | High-cybersecurity-relevance components, late-stage design, regulatory compliance |
| Lightweight TARA | Early design / feasibility, low-relevance components, rapid assessment in agile sprints |

> **Key trade-off:** Skipping attack path analysis risks misrating feasibility — a threat may look easy but require a long, difficult attack chain. For high-risk components, always use full TARA.

### Example: GitHub Basic Auth Login (No 2FA)

**System:** User submits username + password over HTTPS to GitHub's login endpoint.

> This example uses **lightweight TARA**: no per-dimension impact breakdown, no attack path analysis, and feasibility assessed via attacker profile.

#### Step 1 — Assets

*Table 5 — Assets under analysis*

| Asset | Description |
|-------|-------------|
| User credentials | Username and password |
| GitHub account | Access to repositories, settings, secrets |
| Repository data | Source code, CI/CD secrets, issues |

#### Step 2 — Threat Scenarios (via STRIDE)

*Table 6 — Threat scenarios derived from STRIDE analysis*

| STRIDE | Threat scenario |
|--------|----------------|
| **S** Spoofing | Attacker impersonates a user via credential stuffing from a leaked password database |
| **T** Tampering | MITM attack downgrades HTTPS to HTTP and alters the login request |
| **R** Repudiation | Attacker logs in, makes changes; user denies it with no audit trail to prove otherwise |
| **I** Info Disclosure | `Authorization: Basic` header containing the password is captured by a logging proxy |
| **D** Denial of Service | Bot floods `/login` until legitimate users are locked out |
| **E** Elevation of Privilege | Attacker guesses a weak password of a repository admin and gains full org access |

#### Step 3 — Impact Rating (consolidated)

*Attack path analysis omitted (lightweight variant).*  
Scale: Negligible → Moderate → Major → Catastrophic

*Table 7 — Consolidated impact rating per threat scenario*

| Threat scenario | Impact | Rationale |
|-----------------|--------|-----------|
| Credential stuffing (Spoofing) | **Major** | Account access lost; data and secrets exposed |
| MITM tampering | **Major** | Credentials intercepted and session hijacked |
| No audit trail (Repudiation) | **Moderate** | Actions untraceable; forensic and legal impact |
| Password in logs (Info Disclosure) | **Major** | Credentials silently leaked to anyone with log access |
| Login DoS | **Major** | Legitimate users locked out; operations disrupted |
| Admin account takeover (EoP) | **Catastrophic** | Full org access; source code, secrets, pipelines compromised |

#### Step 4 — Attack Feasibility (attacker profile)

*Table 8 — Feasibility rated by minimum required attacker profile*

| Threat scenario | Minimum attacker profile | Feasibility |
|-----------------|--------------------------|-------------|
| Credential stuffing | Script kiddie — tools freely available, no skill needed | **High** |
| MITM tampering | Skilled attacker — requires network position and TLS stripping tools | **Medium** |
| Password in logs | Script kiddie (given log access) — passive read of existing logs | **Medium** |
| Login DoS | Script kiddie — commodity botnet or stress-testing tool | **High** |
| Admin account takeover (EoP) | Script kiddie — password spray with public wordlists | **High** |

#### Step 5 — Risk Matrix

*Table 9 — Risk lookup matrix: find the row matching the threat's impact, then the column matching its feasibility — the cell is the risk level.*  
*Example: Admin account takeover → Catastrophic impact + High feasibility → **Critical** risk.*

|  | **Low feasibility** | **Medium feasibility** | **High feasibility** |
|--|---------------------|------------------------|----------------------|
| **Catastrophic** | High | Critical | **Critical** |
| **Major** | Medium | Medium | **High** |
| **Moderate** | Low | Medium | **Medium** |
| **Negligible** | Low | Low | Low |

*Table 10 — Risk scores for all threat scenarios (derived from Table 9)*

| Threat scenario | Impact | Feasibility | **Risk** |
|-----------------|--------|-------------|----------|
| Admin account takeover (EoP) | Catastrophic | High | **Critical** |
| Credential stuffing (Spoofing) | Major | High | **High** |
| Login DoS | Major | High | **High** |
| MITM tampering | Major | Medium | **Medium** |
| Password in logs (Info Disclosure) | Major | Medium | **Medium** |
| No audit trail (Repudiation) | Moderate | Medium | **Medium** |

#### Step 6 — Risk Treatment

*Table 11 — Risk treatment decisions, ordered by priority*

| Threat scenario | Risk | Treatment | Countermeasure |
|-----------------|------|-----------|----------------|
| Admin account takeover (EoP) | Critical | **Mitigate** | Enforce 2FA for all privileged accounts |
| Credential stuffing (Spoofing) | High | **Mitigate** | Rate limiting, account lockout, breach password detection |
| Login DoS | High | **Mitigate** | CAPTCHA, IP-based rate limiting |
| MITM tampering | Medium | **Mitigate** | HSTS, certificate pinning |
| Password in logs | Medium | **Mitigate** | Never log `Authorization` headers; audit log pipelines |
| No audit trail | Medium | **Mitigate** | Immutable, tamper-evident audit logs tied to sessions |

**Key finding:** The **Elevation of Privilege** scenario (admin account takeover) carries **Critical** risk solely because 2FA is absent — a single stolen password yields catastrophic impact at high feasibility. Enabling 2FA collapses this to **Low** risk and is the single highest-priority countermeasure.


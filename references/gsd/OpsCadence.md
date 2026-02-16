## **Ops Cadence (Daily / Weekly / Monthly)**

### **What this page is**
A repeatable SOC rhythm that prevents “queue panic”:
- Daily = keep things moving + stop bleeding
- Weekly = reduce noise + improve posture
- Monthly = prove you’re getting better + lock in improvements
- Quarterly/Ad-hoc = maturity jumps (tabletops, playbooks, architecture reviews)

### **Related GSD pages**
- [Unified SecOps](./UnifiedSecOps.md)
- [Defender XDR SecOps](./DefenderXDR_SecOps.md)

---

## **Cadence cheat sheet**
| Cadence | Outcomes | Non-negotiables |
|---|---|---|
| Daily | Triage + investigate + contain | No stale P1/P2 incidents |
| Weekly | Reduce noise, close gaps | Tuning + posture review |
| Monthly | Trend, prove, improve | Metrics + “top repeat offenders” |
| Quarterly/Ad-hoc | Step-change maturity | Tabletop + runbook updates |

!!! tip
    “We’re busy” is not a strategy.
    A cadence turns effort into outcomes.

---

## **Daily checklist (SOC)**
### **Triage + queue health**
- [ ] Review new incidents/alerts (age + severity)
- [ ] Confirm owners for active P1/P2 incidents
- [ ] Escalate blockers (RBAC/action constraints, missing logs, missing visibility)

### **High-confidence containment**
- [ ] Execute agreed containment actions for confirmed incidents
- [ ] Record what was done + why (so shift handover works)

### **Signal hygiene**
- [ ] Identify top noisy alert(s) today
- [ ] Capture evidence needed to tune (don’t “just suppress” blind)

---

## **Weekly checklist (SOC + platform owners)**
### **Tuning + quality**
- [ ] Review top 10 noisiest detections (by volume)
- [ ] Review false positives / benign closures (what patterns repeat?)
- [ ] Update suppressions/allow-lists only with evidence + expiry date

### **Posture / exposure review**
- [ ] Review key recommendations (prioritise those linked to real incidents)
- [ ] Confirm onboarding/coverage doesn’t drift:
  - endpoints onboarded
  - identity signals present
  - mail protection policies intact
  - cloud apps monitored

### **Hunting (lightweight, consistent)**
- [ ] 1–2 hunts focused on:
  - top recent threat themes
  - org-specific crown jewels

---

## **Monthly checklist (prove improvement)**
### **Metrics (track trends)**
- [ ] MTTD / MTTR trend
- [ ] Incident backlog by severity + age
- [ ] % incidents closed as true positive vs false positive
- [ ] Repeat offenders:
  - same user/device/app appearing across incidents
- [ ] Coverage drift metrics (onboarding + policy posture)

### **Runbooks + readiness**
- [ ] Update top 5 runbooks (based on what actually happened)
- [ ] Validate “Tier 1 can do X safely” still matches reality (RBAC + approvals)
- [ ] Review escalation paths + contacts (IR lead, IAM, Endpoint, Messaging)

---

## **Quarterly / Ad-hoc (maturity jumps)**
- [ ] Tabletop exercise (one realistic scenario)
- [ ] Replay a real incident and ask:
  - where did we lose time?
  - what should be automated?
  - what should be prevented?
- [ ] Validate integration posture:
  - Sentinel ↔ Defender workflows (if used)
  - Ticketing workflows (if used)
  - Automation rules still make sense

---

## **Product-specific ops guides (anchor references)**
These are the “Microsoft says do this daily/weekly/monthly” pages:
- MDE SecOps guide  
  https://learn.microsoft.com/en-us/defender-endpoint/mde-sec-ops-guide
- MDO SecOps guide  
  https://learn.microsoft.com/en-us/defender-office-365/mdo-sec-ops-guide
- MDI Ops guide  
  https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide
- MDCA Ops guide  
  https://learn.microsoft.com/en-us/defender-cloud-apps/ops-guide/ops-guide
- Entra security operations guide  
  https://learn.microsoft.com/en-us/entra/architecture/security-operations-introduction

---

## **Optional: a simple ownership model**
| Role | Owns | Cadence focus |
|---|---|---|
| Tier 1 | Triage + handoff quality | Daily |
| Tier 2 | Investigation + containment | Daily/Weekly |
| IR lead | High-impact decisions + comms | Daily/Ad-hoc |
| Platform owner | Health + tuning + posture | Weekly/Monthly |
| Threat hunter | Hunts + detection improvement | Weekly/Monthly |
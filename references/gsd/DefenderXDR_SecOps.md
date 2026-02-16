## **Defender XDR SecOps (Operationalisation)**

### **What this page is**
A practical operational guide for running **Microsoft Defender XDR** in a real SOC:
- The **6-step SOC integration series** (Microsoft’s closest thing to a blueprint)
- “Runbook patterns” you can reuse across common incident types

### **Related GSD pages**
- [Unified SecOps](./UnifiedSecOps.md)
- [Ops Cadence](./OpsCadence.md)

---

## **Start here: the 6-step series**
Hub:
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops

1) Step 1. Plan for Defender XDR operations readiness  
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops-plan

2) Step 2. SOC integration readiness assessment (Zero Trust lens)  
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops-readiness

3) Step 3. Map Defender XDR into your SOC catalog of services  
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops-services

4) Step 4. Define roles, responsibilities, oversight  
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops-roles

5) Step 5. Develop and test use cases (runbooks/playbooks)  
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops-use-cases

6) Step 6. Identify SOC maintenance tasks  
https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops-tasks

!!! tip
    If you only do one thing from this page: do Step 5 properly.
    “We have a tool” is not a use case.

---

## **Runbook pattern (copy/paste template)**
Use this template for each repeatable incident type.

### **Runbook: <NAME>**
**Trigger(s)**
- Alert(s) / Incident type(s)

**Triage (Tier 1)**
- What do we need to know in 5 minutes?
- Severity decision rules (when do we escalate?)

**Investigation (Tier 2)**
- Primary entities to pivot:
  - user / device / mailbox / cloud app / IP / URL / file hash
- What evidence confirms this is real?
- What evidence suggests false-positive / benign?

**Containment actions**
- Safe actions analysts can take immediately
- Higher-impact actions requiring IR lead approval

**Eradication / recovery**
- What “done” looks like
- Who owns restoration tasks (IT / IAM / endpoint / messaging)

**Comms**
- Who must be notified?
- What gets recorded in the incident notes?

**Closure**
- Closure reason taxonomy
- Follow-up tasks (tuning, policy changes, backlog items)

---

## **Common runbook patterns (starter set)**

### **1) Phishing / BEC (email-led)**
**Typical pivots**
- Message / sender / URLs
- Mailbox activity
- Identity risk & sign-in anomalies

**Containment patterns**
- Remove/quarantine the message
- Block sender/domain/URL (if confirmed)
- Reset credentials / enforce MFA step-up (if identity compromise suspected)

Related:
- MDO SecOps guide  
  https://learn.microsoft.com/en-us/defender-office-365/mdo-sec-ops-guide

### **2) Malware / suspicious process (endpoint-led)**
**Typical pivots**
- Device timeline
- File hash prevalence
- User context & lateral movement indicators

**Containment patterns**
- Isolate device (high confidence)
- Block hash / IOC (after validation)
- Collect forensic package (as required)

Related:
- MDE SecOps guide  
  https://learn.microsoft.com/en-us/defender-endpoint/mde-sec-ops-guide

### **3) Identity compromise (sign-in / token / impossible travel etc.)**
**Typical pivots**
- User → sign-in logs → risky sign-ins
- Affected apps / OAuth grants (if relevant)
- Correlate to endpoint + mailbox activity

**Containment patterns**
- Force sign-out / credential reset
- Conditional Access step-up / block rules (as required)

Related:
- Entra security operations guide  
  https://learn.microsoft.com/en-us/entra/architecture/security-operations-introduction

### **4) Suspicious cloud app activity / data exfil patterns**
**Typical pivots**
- Cloud app → user → activity type
- Unusual downloads / sharing / token use
- Sanctioning / app governance workflow

Related:
- MDCA Ops guide  
  https://learn.microsoft.com/en-us/defender-cloud-apps/ops-guide/ops-guide

---

## **Use-case mapping table (keep it simple)**
| Use case | Primary “front door” | Secondary pivots | Typical owner |
|---|---|---|---|
| Phishing / BEC | MDO / incidents | Entra sign-ins, endpoint activity | Messaging + IAM + SOC |
| Endpoint malware | MDE / incidents | Identity & mail correlation | Endpoint + SOC |
| Identity compromise | Entra + incidents | Mailbox + device + cloud apps | IAM + SOC |
| Cloud app anomalies | MDCA | Entra + data movement + endpoint | Cloud + SOC |

---

## **Operational tips that avoid pain later**
- Standardise incident notes (so handoffs are not guesswork)
- Define “high confidence” containment triggers (what Tier 1 can do without permission)
- Maintain a closure taxonomy (so tuning is evidence-based)
- Run “tabletop + replay” for top 5 incident types quarterly
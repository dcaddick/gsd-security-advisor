## **Unified SecOps (Microsoft Defender portal)**

![image](https://learn.microsoft.com/en-us/unified-secops/media/overview-defender-portal/defender-portal.png)

### **What this page is**
A practical “how to think + how to plan” guide for **Unified Security Operations** in the **Microsoft Defender portal**:
- One cockpit for **XDR + SIEM + SOAR + Exposure/Posture** (Defender XDR + Sentinel + more)
- A single place to run day-to-day SecOps work (triage → investigation → response → optimisation)

### **Related GSD pages**
- [Defender XDR SecOps](./DefenderXDR_SecOps.md)
- [Ops Cadence](./OpsCadence.md)
- (Optional) link-outs to your product pages: `MDE.md`, `MDO.md`, `MDI.md`, `MDCA.md`, `Sentinel.md`, `CondAccess.md`

---

## **Start here**
- Unified security operations overview  
  https://learn.microsoft.com/en-us/unified-secops/overview-unified-security
- Microsoft Defender portal overview  
  https://learn.microsoft.com/en-us/unified-secops/overview-defender-portal
- Planning guidance for Unified SecOps in the Defender portal  
  https://learn.microsoft.com/en-us/unified-secops/overview-plan
- Deploy for Unified SecOps  
  https://learn.microsoft.com/en-us/unified-secops/overview-deploy

!!! tip
    Unified SecOps succeeds when your SOC runs a **service** (repeatable cadence + runbooks) rather than a “tool”.
    If you don’t have a cadence, your queue will own you.

---

## **What “Unified SecOps” changes (in plain terms)**
### **Before**
- XDR team works in one place
- SIEM team works in another
- Incidents/ownership/tickets bounce around
- Context gets lost in handoffs

### **After**
- Incidents/alerts/entities are **joined up**
- Analysts can pivot across endpoints, identities, mail, apps, cloud, and SIEM signals
- SOC workflows (roles, runbooks, maintenance) become easier to standardise

---

## **Planning checklist (steal this)**
### **1) Scope + operating model**
- What does the SOC own vs what is handled by IT / IAM / Endpoint / Messaging teams?
- Define “what good looks like”:
  - Target MTTD / MTTR
  - Incident SLAs by severity
  - Minimum coverage requirements (devices onboarded, identities monitored, mail flows, cloud apps)

### **2) RBAC + least privilege**
- Decide how you want to split access:
  - Tier 1 triage vs Tier 2 investigation vs IR lead vs platform engineers
- Minimise “global admin by default”
- Ensure break-glass access exists (and is monitored)

!!! warning
    RBAC is usually the #1 hidden blocker in day-to-day SecOps.
    If analysts can’t take the right actions, your runbooks are fiction.

### **3) Data + integration choices**
- Decide what lives where:
  - Defender XDR incidents only
  - Sentinel incidents only
  - Or a joined workflow (recommended where possible)
- Confirm what you need from:
  - Microsoft Sentinel in the Defender portal  
    https://learn.microsoft.com/en-us/unified-secops/microsoft-sentinel-in-defender
  - Defender XDR integration with Sentinel (details + behavior)  
    https://learn.microsoft.com/en-us/azure/sentinel/microsoft-365-defender-sentinel-integration

### **4) Workflow design**
- Decide your incident flow:
  - Queue structure / triage rules
  - Ownership rules
  - Closure taxonomy (why did we close it?)
  - Ticket integration (if any)
- Decide how you will tune detections (noise → signal):
  - Suppressions
  - Allow/block lists
  - Alert policies
  - Automation rules

### **5) Maintenance + continuous improvement**
- Commit to:
  - Weekly posture reviews
  - Monthly tuning reviews
  - Quarterly “are we actually better?” review

(Then use the cadence page)
- [Ops Cadence](./OpsCadence.md)

---

## **Recommended nav structure**
If you’re curating this as a “front-door” page in GSD:
- UnifiedSecOps.md = *platform + planning + RBAC + integration*
- DefenderXDR_SecOps.md = *how to operationalise XDR specifically*
- OpsCadence.md = *repeatable SOC rhythm*

---

## **Quick links**
- Unified SecOps overview  
  https://learn.microsoft.com/en-us/unified-secops/overview-unified-security
- Defender portal overview  
  https://learn.microsoft.com/en-us/unified-secops/overview-defender-portal
- Plan your deployment  
  https://learn.microsoft.com/en-us/unified-secops/overview-plan
- Deploy Unified SecOps  
  https://learn.microsoft.com/en-us/unified-secops/overview-deploy
- Sentinel in Defender portal  
  https://learn.microsoft.com/en-us/unified-secops/microsoft-sentinel-in-defender
- Defender XDR + Sentinel integration details  
  https://learn.microsoft.com/en-us/azure/sentinel/microsoft-365-defender-sentinel-integration
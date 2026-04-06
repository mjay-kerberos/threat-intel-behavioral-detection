# Behavioral Threat Intelligence Analysis

**Author:** Juliet Meza  
**Dataset:** 126,959 web traffic sessions — 14-day window during 
an e-commerce product launch

---

## What This Is

A full threat intel investigation into a multi-vector bot attack 
on a fictional e-commerce platform (ShopNova.com). The analysis 
identifies attack patterns, attributes the botnet to a single 
operator, maps the full attack path, and quantifies business impact.

This was completed as a technical assessment. The methodology — 
behavioral signal analysis over IP reputation — reflects how 
production detection systems handle modern bot attacks that 
appear legitimate at the infrastructure level.

---

## Key Findings

- 76–90% of pre-launch traffic was malicious
- Bots operated on a fixed schedule: 2am and 2pm UTC daily
- Single botnet (canvas FP `c9a2b147`) used 8,614 rotating IPs 
  attributed to one operator renting Google Cloud VMs (ASN 15169)
- 1,931 confirmed fraudulent transactions completed
- Primary botnet ASN scored 0/100 risk on public fraud databases — 
  caught only through behavioral signals
- 13.8% of Google paid ad clicks were fraudulent; 
  Bing DSA domestic campaign reached 62.6% bot traffic

---

## Attack Vectors

| Vector | Evidence |
|---|---|
| Account Takeover | 788 hits on /account/login, credential stuffing pattern |
| Inventory Hoarding | 887 hits on /products/browse, cart manipulation |
| Fake Account Creation | 4,431 accounts created, only 11.7% verified |
| Ad Click Fraud | 3,884 malicious paid clicks across Google campaigns |

---

## Files

| File | Description |
|---|---|
| `threat_intel_assignment.ipynb` | Full analysis notebook |
| `ShopNova_ThreatIntel_JulietMeza.pdf` | Presentation slide deck |

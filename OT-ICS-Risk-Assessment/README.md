# OT/ICS Cybersecurity Risk Assessment — Coca-Cola Southwest Beverages (Case Study)

**Author:** Jennifer Rodriguez  
**Date:** December 2026  
**Deliverable:** [OT-ICS-RiskAssessment-CocaCola-SWB.pdf](./OT-ICS-RiskAssessment-CocaCola-SWB.pdf) *(update filename if uploading as `.docx`)*

> **Educational Disclaimer:** This risk assessment is an educational case study simulating a networked beverage bottling environment modeled on Coca-Cola Southwest Beverages. It uses publicly available background information alongside generalized/simulated network architecture details for demonstration purposes and does not represent actual internal security configurations.

## Executive Summary
This CISO-level risk assessment evaluates Operational Technology (OT) and Industrial Control Systems (ICS) security risks across a simulated high-volume beverage bottling and distribution environment (7 production plants, 37 distribution facilities). It translates technical plant-floor vulnerabilities into plain-language business, safety, and revenue impacts—pairing immediate, low-cost in-house hardening with a long-term layered security strategy.

## Frameworks & Standards Applied
* **NIST SP 800-82 Rev. 3** — Guide to Operational Technology (OT) Security
* **ISA/IEC 62443 (Parts 3-2 & 2-3)** — Security Zones, Conduits, and Patch Management
* **NIST Cybersecurity Framework (CSF) 2.0** — Executive Maturity Alignment (Govern, Identify, Protect, Detect, Respond, Recover)
* **MITRE ATT&CK for ICS** — Threat & Attack-Path Mapping
* **CISA KEV & CVSS** — Vulnerability Prioritization for Legacy OEM Equipment

## Key Findings & Remediation Matrix

| Risk ID | Identified Gap | Framework | Severity | Recommended Control |
| :--- | :--- | :--- | :--- | :--- |
| **OT-01** | No buffer zone (DMZ) separating corporate IT from plant operations | NIST SP 800-82 / ISA 62443 | High | Deploy an industrial DMZ buffer zone with strict firewall filtering |
| **OT-02** | Third-party optimization software has direct read-write PLC access | ISA/IEC 62443-3-2 | Critical | Restrict third-party connections to read-only access via MFA jump hosts |
| **OT-03** | Non-critical IoT sensors share the core bottling control network | NIST SP 800-82 Rev. 3 | High | Segment IoT devices onto an isolated VLAN separate from controllers |
| **OT-04** | Open Ethernet jacks in conference rooms and public spaces | NIST CSF 2.0 (Protect) | High | Disable unused ports and enforce IEEE 802.1X Network Access Control |
| **OT-05** | Single-chain motor links and legacy unpatched controllers | NIST SP 800-82 / CISA KEV | High | Upgrade to managed ring-redundancy switches and passive SPAN monitoring |

## GRC Skills Demonstrated
* Executive & plain-language risk communication for non-technical leadership
* OT/ICS vs. IT security trade-off analysis (uptime, safety, legacy hardware constraints)
* Third-party vendor & supply-chain risk evaluation (OEMs and read-write software links)
* Passive vulnerability assessment strategy (SPAN ports / network taps vs. active scanning)
* Defense-in-depth, Zero Trust, and prioritized asset-ranking methodology

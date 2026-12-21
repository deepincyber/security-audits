# Botium Toys — Internal Security Audit

## Overview
This project is an internal security audit conducted for **Botium Toys**, a hypothetical retail and e-commerce business. The objective was to evaluate the company's current assets, internal network, security controls, and regulatory compliance posture to identify critical gaps and propose actionable remediation steps.

* **Risk Score:** 8 / 10 (High)
* **Frameworks Evaluated:** NIST CSF (Identify), PCI DSS, GDPR, SOC 1 / SOC 2

## Audit Scope
* On-premises office equipment and employee devices (desktops, laptops, smartphones, remote workstations)
* Internal network, internet access, and data storage/retention
* Systems and software (accounting, e-commerce, database, inventory management)
* Physical storefront/warehouse security and end-of-life legacy systems

## Key Findings
### Strengths (Already in Place)
* Active firewall with defined security rules and regularly monitored antivirus software
* Physical security controls (locks, CCTV surveillance, fire detection/prevention)
* Documented 72-hour breach notification plan for E.U. customers (GDPR) and established data privacy policies

### Critical Gaps Identified
* **Access Controls:** Lack of least privilege and separation of duties; all employees can currently access sensitive internal data (PII/SPII and cardholder data).
* **Data Protection:** No encryption used for customer credit card data stored or transmitted locally.
* **Network & Recovery:** No Intrusion Detection System (IDS), no disaster recovery plan, and no backups of critical data.
* **Authentication & Legacy Systems:** Weak password policies without a centralized password manager, plus no formal maintenance schedule for legacy systems.

## Top Recommendations
1. Implement encryption for all stored and transmitted cardholder data (PCI DSS).
2. Enforce Role-Based Access Control (RBAC), least privilege, and separation of duties.
3. Deploy a centralized password management system with stronger complexity rules.
4. Install an IDS to complement the existing firewall and antivirus.
5. Establish automated data backups, a disaster recovery plan, and a formal asset inventory.

## Audit Artifacts
* [Botium Toys: Scope, Goals, and Risk Assessment Report (PDF)](./Botium%20Toys_%20Scope,%20goals,%20and%20risk%20assessment%20report.pdf)
* [Controls and Compliance Checklist (PDF)](./Controls%20and%20compliance%20checklist.pdf)

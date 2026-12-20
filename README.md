# Botium Toys — Internal Security Audit: Controls and Compliance Checklist

**Organization:** Botium Toys  
**Audit Scope:** Entire security program, including on-premises equipment, employee end-user devices, internal network, e-commerce/accounting/inventory systems, data storage, and legacy systems.  
**Risk Score:** 8 / 10 (High)  

---

## Executive Summary

An internal security audit was conducted for Botium Toys based on the *Scope, Goals, and Risk Assessment Report* and the *Control Categories* framework. While Botium Toys has foundational physical security controls, a configured firewall, antivirus monitoring, and a 72-hour EU breach notification plan, the organization faces significant exposure due to missing access controls (least privilege and separation of duties), lack of encryption for cardholder and PII/SPII data, absence of an Intrusion Detection System (IDS), and no backups or disaster recovery plan.

---

## 1. Controls Assessment Checklist

*Question: Does Botium Toys currently have this control in place?*

| Control | Category | Type | In Place? | Notes / Findings |
| :--- | :--- | :--- | :---: | :--- |
| **Least Privilege** | Administrative | Preventative | **No** | All employees currently have access to internally stored data, including cardholder data and PII/SPII. |
| **Disaster recovery plans** | Administrative | Corrective | **No** | No disaster recovery plan is currently in place. |
| **Password policies** | Administrative | Preventative | **Yes** | A policy exists, but requirements are nominal and do not meet modern complexity standards (e.g., 8+ characters, letters, numbers, special characters). |
| **Separation of duties** | Administrative | Preventative | **No** | Separation of duties controls have not been implemented. |
| **Firewall** | Technical | Preventative | **Yes** | IT maintains a firewall filtering traffic based on defined security rules. |
| **Intrusion detection system (IDS)** | Technical | Detective | **No** | No IDS is currently installed. |
| **Backups** | Technical | Corrective | **No** | No backups of critical data are maintained. |
| **Antivirus software** | Technical | Preventative | **Yes** | Antivirus software is installed and monitored regularly by IT. |
| **Manual monitoring, maintenance, and intervention for legacy systems** | Technical | Preventative | **Yes** | Legacy systems are monitored and maintained manually, though without a regular schedule or clear intervention procedures. |
| **Encryption** | Technical | Deterrent | **No** | Encryption is not used to protect credit card data accepted, processed, transmitted, or stored locally. |
| **Password management system** | Technical | Preventative | **No** | No centralized password management system exists to enforce minimum password requirements. |
| **Locks (offices, storefront, warehouse)** | Physical | Deterrent / Preventative | **Yes** | Sufficient locks are in place across offices, storefront, and warehouse. |
| **Closed-circuit television (CCTV) surveillance** | Physical | Preventative / Detective | **Yes** | Up-to-date CCTV surveillance is operational. |
| **Fire detection/prevention (fire alarm, sprinkler system, etc.)** | Physical | Detective / Preventative | **Yes** | Functioning fire detection and prevention systems are in place. |

---

## 2. Compliance Checklist

*Question: Does Botium Toys currently adhere to this compliance best practice?*

### Payment Card Industry Data Security Standard (PCI DSS)

| Best Practice | Adheres? | Findings |
| :--- | :---: | :--- |
| Only authorized users have access to customers’ credit card information. | **No** | All employees can access internal databases containing cardholder data. |
| Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. | **No** | Missing encryption, least privilege, separation of duties, and IDS. |
| Implement data encryption procedures to better secure credit card transaction touchpoints and data. | **No** | Encryption is not currently implemented for credit card data. |
| Adopt secure password management policies. | **No** | Existing password policy is nominal and lacks a centralized password management system. |

### General Data Protection Regulation (GDPR)

| Best Practice | Adheres? | Findings |
| :--- | :---: | :--- |
| E.U. customers’ data is kept private/secured. | **No** | All employees can access PII/SPII and data is unencrypted. |
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | **Yes** | IT has established a 72-hour breach notification plan for E.U. customers. |
| Ensure data is properly classified and inventoried. | **No** | Asset management is inadequate; assets and data are not yet identified or classified. |
| Enforce privacy policies, procedures, and processes to properly document and maintain data. | **Yes** | Privacy policies, procedures, and processes are developed and enforced among IT and staff. |

### System and Organizations Controls (SOC Type 1, SOC Type 2)

| Best Practice | Adheres? | Findings |
| :--- | :---: | :--- |
| User access policies are established. | **No** | Least privilege and separation of duties are not implemented. |
| Sensitive data (PII/SPII) is confidential/private. | **No** | All employees have potential access to PII/SPII and encryption is absent. |
| Data integrity ensures the data is consistent, complete, accurate, and has been validated. | **Yes** | IT has integrated controls to ensure data integrity. |
| Data is available to individuals authorized to access it. | **Yes** | IT has ensured data availability. |

---

## 3. Recommendations for the IT Manager

Given the high risk score (**8/10**) and potential regulatory fines, Botium Toys should prioritize the following remediations:

1. **Asset Identification & Classification (NIST CSF – Identify):** Conduct a full inventory of hardware, software, and sensitive data (PII/SPII and cardholder data) to determine business criticality and risk exposure.
2. **Access Control Enforcement:** Implement **least privilege** and **separation of duties** immediately so only authorized personnel can access sensitive customer and payment data.
3. **Data Encryption & Network Monitoring:** Deploy **encryption** for credit card and sensitive data both in transit and at rest, and install an **Intrusion Detection System (IDS)** to detect anomalous network activity.
4. **Business Continuity:** Establish automated, regular **backups** of critical data and formalize a **Disaster Recovery Plan (DRP)**.
5. **Authentication & Legacy Governance:** Enforce strong **password complexity requirements** through a **centralized password management system**, and establish a documented schedule and intervention runbook for **legacy system maintenance**.

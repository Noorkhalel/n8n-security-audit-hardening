
# 🛡️ n8n Security Audit & Hardening

![Status](https://img.shields.io/badge/Assessment-Completed-success?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Security_Lab-blue?style=for-the-badge)
![Report](https://img.shields.io/badge/Report-v1.0-2DD4BF?style=for-the-badge)

A practical security assessment and hardening case study for self-hosted n8n infrastructure.

**Author:** Nooraldden Khalel  
**Role:** Cybersecurity Researcher / Penetration Tester  
**Assessment Period:** December 14–17, 2026  
**Environment:** Simulated Client Laboratory

---

## 📌 Project Overview

This project demonstrates a structured security assessment of a self-hosted n8n environment, covering infrastructure security, application configuration, access controls, remediation, functional retesting, and database recovery.

The objective was to identify security weaknesses, reduce unnecessary exposure, improve security configurations, and document measurable outcomes.

---

## 📊 Assessment Summary

| Metric | Result |
|---|---:|
| Original Observation IDs | 36 |
| Consolidated Observation Groups | 32 |
| Main Report Observations | 31 |
| Referenced Evidence IDs | 122 |
| Database Restorations | 2/2 |

### Recorded Risk Distribution

| Severity | Observations |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 3 |
| Low | 15 |
| Informational | 11 |
| Not Assigned | 2 |

These figures represent recorded security observations, not confirmed exploitable vulnerabilities.

---

## 🏗️ Technology Stack

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

---

## 🔍 Assessment Scope

- Linux host security
- SSH and firewall configuration
- Docker container security
- Network segmentation
- n8n authentication and access controls
- Webhook security
- Workflow input validation
- PostgreSQL access control
- Sensitive configuration protection
- Execution data retention
- Encrypted backup and database recovery

---

## 🛠️ Security Improvements

| Security Control | Implemented Improvement |
|---|---|
| SSH Security | Key-based authentication and disabled direct root login |
| Firewall | Host firewall enabled |
| Container Security | Additional n8n privilege restrictions |
| Container Resources | Memory and PID limits |
| Network Security | Dedicated Docker networks |
| Image Integrity | Immutable image digest references |
| Database Security | Restricted application database role |
| Authentication | Multi-factor authentication enabled |
| Webhook Security | Header authentication implemented |
| Input Validation | Centralized validation implemented |
| Data Protection | Restrictive permissions and retention settings |
| Backup Recovery | Isolated restoration of both databases |

Implementation and verification limitations are documented in the assessment report.

---

## 🔄 Database Recovery Testing

Both application and business databases were restored in an isolated PostgreSQL recovery environment.

Selected restored data included:

- 180 application database tables
- 4 workflows
- 3 credential records
- 3 simulated customer records
- 6 support conversations

The original application remained available after recovery testing.

This demonstrates database restoration, not full application disaster recovery or restored credential usability.

---

## 📄 Project Deliverables

| Document | Pages | Availability |
|---|---:|---|
| Sanitized Portfolio Case Study | 6 | Public |
| Security Audit & Hardening Report | 41 | Available upon request |
| Technical Evidence Appendix | 78 | Restricted |

### Public Portfolio

[View Security Audit & Hardening Case Study (PDF)](reports/n8n-Security-Audit-Portfolio.pdf)

---

## ⚠️ Assessment Limitations

- External exploitability was not established.
- Comprehensive vulnerability and dependency scanning was outside the completed scope.
- Some functional verification results remain incomplete.
- Database transport encryption was deferred.
- Recurring clock drift requires further investigation.
- Full application disaster recovery was not performed.
- Production readiness is not claimed.

---

## 🔐 Responsible Security Practice

This assessment was conducted within a controlled, simulated client laboratory.

Sensitive configuration files, credentials, private network identifiers, raw evidence, and restricted technical documentation are intentionally excluded from this public repository.

---

## 👨‍💻 About the Author

**Nooraldden Khalel**

Cybersecurity Researcher | Penetration Tester | HTB CJCA

Focused on application security, vulnerability research, infrastructure hardening, and practical security remediation.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/noorkhalel)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/noorkhalel/)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-111927?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)](https://app.hackthebox.com/public/users/3725679)

---

<div align="center">

**Research. Remediate. Verify.**

</div>

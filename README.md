# Configuring osTicket on Azure
<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>
**Lab Date:** January 17, 2023

## Overview
This lab documents the end-to-end deployment of an osTicket service desk on Microsoft Azure. The work aggregates planning assets, prerequisite automation, and post-installation hardening into a single reference so future rebuilds or audits can be completed quickly. The implementation covers DNS, security, service-level governance, and operational readiness while simulating real-world ticketing activity with AI-driven prompts.

## Platform Architecture
- **Azure VM:** Deployed a dedicated Windows Server host sized for production-like workloads, with restricted NSGs and just-in-time RDP.
- **Networking:** Configured a segmented virtual network, private endpoints for database connectivity, and outbound firewall rules for mail relays.
- **osTicket Stack:** Installed IIS, PHP, and MySQL/MariaDB using the prerequisite automation, then applied osTicket core files and migrated configuration data.

## DNS and SSL Configuration
- Registered a custom domain and established a multi-zone DNS hierarchy (public user access, private admin, and API subdomains).
- Implemented A, CNAME, MX, and TXT records to support web access, SMTP routing, and SPF/DKIM validation.
- Requested and installed SSL certificates through Azure Key Vault-backed App Gateway, enforcing HTTPS with HSTS.
- Validated certificate renewal automation and ensured CRL/OCSP responders were reachable from the VM.

## SLA, Users, and Group Governance
- Built role-based groups for Tier 1, Tier 2, and Network Engineering teams with scoped permissions.
- Created SLA plans for Critical, Standard, and Deferred tickets with automated escalation to duty managers.
- Integrated Azure AD for agent authentication and mapped groups to osTicket teams to streamline onboarding.
- Established ticket filters, canned responses, and email piping rules to accelerate triage.

## Operational Runbook Highlights
1. Provision Azure infrastructure and secure remote access.
2. Execute prerequisite scripts to install IIS, PHP extensions, and database components.
3. Deploy osTicket application files and connect to the database backend.
4. Apply DNS records and bind SSL certificates to IIS and the Application Gateway listener.
5. Configure departments, SLA plans, help topics, and workflows; validate escalation paths.
6. Simulate ticket intake and agent responses using ChatGPT scenarios to stress workflows and SLAs.

## Linked Lab Repositories
| Repository | Focus | Notes |
| --- | --- | --- |
| [osTicket-LifeCycle](https://github.com/arthurperch/osTicket-LifeCycle) | Service lifecycle documentation | Contains onboarding/offboarding playbooks, escalation matrix, and maintenance windows. |
| [osTicket-postreqs](https://github.com/arthurperch/osTicket-postreqs) | Post-install hardening | Captures SSL binding scripts, backup automation, and monitoring integrations. |
| [osticket-prereqs](https://github.com/arthurperch/osticket-prereqs) | Pre-install automation | Delivers IIS/PHP/MySQL setup scripts and baseline configuration notes. |

## Lab Simulation with ChatGPT
- Used GPT-driven prompts to imitate live stakeholder requests, SLA escalations, and outage communications.
- Recorded agent response templates, ticket updates, and post-incident review notes as part of the lifecycle documentation.
- Captured metrics (response times, backlog aging, closure rates) to benchmark the environment before production rollout.

## Deliverables Pushed to Main Lab
All consolidated documentation, configuration exports, and automation artifacts are housed in this repository: [Configuring-osTicket](https://github.com/arthurperch/Configuring-osTicket.git). Clone or fork the repo to reproduce the lab, or cross-reference the linked repositories for focused artifacts.

## Next Steps
- Validate unattended SSL renewal over several cycles and document any renewal failures.
- Expand monitoring with Azure Monitor workbooks and alert rules for key ticketing KPIs.
- Automate environment teardown and rebuild scripts to support rapid lab resets.

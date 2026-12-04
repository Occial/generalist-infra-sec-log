# Generalist Infrastructure, Security, Cloud, DevSecOps & AI Engineering Log

> **A build-in-public engineering repository documenting a `$0`-core, pure-learning, deliverable-gated Two-Track Spiral across General IT, Linux/Windows Systems, Networking, Defensive Cybersecurity, Python/SQL/FastAPI, Web AppSec, Cloud, DevSecOps, Data/BI, and AI Security.**

[![Core Budget](https://img.shields.io/badge/Core%20Budget-%240-brightgreen)](#)
[![Architecture](https://img.shields.io/badge/Architecture-Two--Track%20Spiral-blue)](#3-milestone-burn-up-checklist-track-1--track-2)
[![Progress Model](https://img.shields.io/badge/Model-Deliverable%20%26%20Module%20Gated-informational)](#3-milestone-burn-up-checklist-track-1--track-2)
[![Cadence](https://img.shields.io/badge/Cadence-Weekly%20Commit%20%7C%20Exam%20Floor%200--Commit%20Pause-orange)](#7-weekly-consistency--monthly-retention-log)
[![Freeze](https://img.shields.io/badge/Syllabus%20Freeze-Until%20T1--P0%20%2B%20T1--P1%20Complete-red)](#)

* **Master Architecture Spec:** [`ROADMAP_SPEC.md`](./ROADMAP_SPEC.md)
* **Legal & OpSec Charter (RA 10175 & RA 10173):** [`RULES_OF_ENGAGEMENT.md`](./RULES_OF_ENGAGEMENT.md)
* **8GB Windows LTSC & Codespaces Setup Guide:** [`LAPTOP_SETUP_GUIDE.md`](./LAPTOP_SETUP_GUIDE.md)
* **Lookup Vault, YouTube Directory & Quarantine Rules:** [`BACKLOG_QUARANTINE.md`](./BACKLOG_QUARANTINE.md)

> **Authorized-Lab & Privacy Disclaimer:** Every security test, scan, packet capture, and hardening audit documented in this repository was conducted strictly within isolated `127.0.0.1` environments or explicitly authorized training platforms in compliance with Philippine **RA 10175 (Cybercrime Prevention Act of 2012)** and **RA 10173 (Data Privacy Act of 2012)**. All live wargame flags/passwords are `[REDACTED]` and never committed to Git.

---

## 1. Two-Tier Portfolio Showcase

This repository intentionally separates **original engineering deliverables** (Tier 1) from **universal training gyms** (Tier 2) so foundational reps stay transparent without crowding out original architecture and hardening work.

### Tier 1 — Original Engineering Deliverables (Pinned)

| # | Deliverable & Repo Path | Track / Block | Core Stack & Standards | Status |
| :---: | :--- | :---: | :--- | :---: |
| **01** | **Production-Safe Bash Audit Script & 3-VLAN Segmented Topology**<br>[`projects/01-bash-audit-and-vlans/`](./projects/01-bash-audit-and-vlans/) | `T1-P1` / `T1-P2` | Bash (`set -euo pipefail`, `shellcheck`), `ss`, `journalctl`, sanitized Cisco Packet Tracer `9.0.1` (`.pkt` PT UI-scrubbed), Inter-VLAN Routing, ACLs, Mermaid | ⬜ Pending |
| **02** | **Modular Health Monitor API, Resilience & PH Web AppSec Bridge**<br>[`projects/02-secure-health-api/`](./projects/02-secure-health-api/) | `T1-P3a` / `T1-P3b` | Modular `3–5 endpoint / ≤3 table` Python/FastAPI, PostgreSQL, Docker Compose (2-Core Codespace), `pytest`, `gitleaks`, Nginx + TLS, 2-Instance Failover, `pg_dump` Restore, OWASP `A01:2025` / `API1:2023` & STRIDE Audit, 1-Page XAMPP (`127.0.0.1:8080`) / PHP / MySQL Security Mapping, **RA 10173 & `ISO/IEC 25010:2023`** | ⬜ Pending |
| **03** | **8–10 ITIL Tier-1 Runbooks, AD DS & SOC/KQL Investigations**<br>[`projects/03-it-runbooks-ad-soc/`](./projects/03-it-runbooks-ad-soc/) | `T1-P4` | ITIL Tier-1 Methodology, Non-Destructive Windows Diagnostics & Read-Only PowerShell, Codespaces Linux Break-Fix, MS Applied Skills AD DS (`APL-1008`) & Defender XDR (`SC-5004`), `KC7 Cyber` KQL/Phishing, Splunk Free, CyberDefenders 5h Trial | ⬜ Pending |
| **04** | **Cloud VPC/VNet Architecture, Least-Privilege IAM & FinOps Audit**<br>[`projects/04-cloud-vpc-finops/`](./projects/04-cloud-vpc-finops/) | `T1-P5` | `AWS-First` VPC (`≥2` AZ RDS subnet group, `skip_final_snapshot=true`, `deletion_protection=false`), IAM, Secrets Manager, IMDSv2 (`T1552.005`) or card-free Azure for Students VNet/PostgreSQL `B1MS`, Mermaid DFD/STRIDE, FinOps Teardown | ⬜ Pending |
| **05** | **DevSecOps CI/CD, GitOps, PLG, Chaos Postmortem & Synthetic LLM Audit**<br>[`projects/05-devsecops-chaos-llm/`](./projects/05-devsecops-chaos-llm/) | `T1-P6a` / `T1-P6b` | Docker, Trivy, `Syft`/`Grype DB v6+` (CycloneDX SBOM + native CISA KEV/EPSS), GitHub Actions OIDC + `gitleaks`, Terraform/OpenTofu, `k3d`, **Argo CD** (`Flux` drop-in) Drift Proof, **PLG (`Prometheus + Loki + Grafana`)**, Chaos Postmortem, Gemini Free Tier (Synthetic Logs), `Promptfoo`/`Garak`, OWASP GenAI LLM Top 10 (2026) & NIST AI 600-1 | ⬜ Pending |
| **06** | **Track 2 Enterprise, Data/BI & Cloud Depth Portfolio**<br>[`projects/06-track2-enterprise/`](./projects/06-track2-enterprise/) | `T2-D` *(post-`T1-P4`)* / `T2-A`–`T2-F` | `T2-D` Power Query/BI/Looker Studio, `T2-A` CCNA PT (DAI/DHCP Snooping/Port Security), `T2-B` Headless `2GB` Rocky (`SELinux`/`firewalld`/`OpenSCAP`) + ProLUG Security (10 Units), `T2-C` Exclusive Ansible + Ephemeral Azure Wazuh 4.x + `Elastic Security (ES\|QL)`/`pySigma`, optional `T2-E` Microsoft & `T2-F` GCP | ⬜ Locked |

### Tier 2 — Universal Training Gyms & Capped Offensive Literacy

* [`training-gyms/attack-to-defense-map.md`](./training-gyms/attack-to-defense-map.md) — `T1-P3b` mapping pairing every `Natas 0–10` and PortSwigger attack primitive observed to concrete defensive controls across FastAPI/PostgreSQL and PHP/MySQL.
* [`training-gyms/attacker-eye-defender-hand/`](./training-gyms/attacker-eye-defender-hand/) — `T1-P2` *"First Time Seeing My Own Traffic"* entry + biweekly `127.0.0.1` loopback drills (`nmap`/`curl` → `ss`/logs → hardening & retest).
* [`training-gyms/overthewire-bandit/`](./training-gyms/overthewire-bandit/) — `T1-P1` completion summary table + 3 flagship 3-part methodology reports (`Levels 0–32`, ending at `bandit33` login; **Levels 27–31** validate Git CLI; `[REDACTED]` passwords).
* [`training-gyms/overthewire-natas-0-10/`](./training-gyms/overthewire-natas-0-10/) — `T1-P3b` capped PHP source-code auditing warm-up (`Levels 0–10`, hard stop at Level 10).
* [`training-gyms/cylab-ctf/`](./training-gyms/cylab-ctf/) — `T1-P1`/`T1-P2` CMU CyLab Security Academy + CyberDefenders/BTLO benign `.pcap`/log summary tables and flagship write-ups.
* [`training-gyms/portswigger-apprentice/`](./training-gyms/portswigger-apprentice/) — `T1-P3b` `18–22` PortSwigger Web Security Academy labs across Access Control, Authentication, SQLi, XSS, SSRF, and CSRF using Burp Suite Community Edition.

### Optional Stretch (`optional-stretch/` — Bonus Energy Only)

* [`optional-stretch/`](./optional-stretch/) — Unlocked strictly after shipping at least one Exit-Gate-advancing commit for your active block that week: remaining **`pwn.college` *Linux Luminarium*** drills (beyond core shell/paths/permissions/processes/I/O) and unchosen `HTB Tier 0`/`TryHackMe` modules, Custom Security Builder Stretch (Nuclei YAML templates / Nmap NSE / `.pcap` triage script), PortSwigger Practitioner BOLA/business-logic/race-condition labs, remaining **CS50 SQL** Weeks 5–6 + final project, optional badges (`NDG Linux`, `LFS101`, Cisco *Intro to Cyber*, *Python Essentials 2*), **OpenTofu / Flux CD** parity, and **DuckDB + Evidence.dev**.

---

## 2. Track 1 Generalist Coverage Matrix

Track 1 (`T1-P0` → `T1-P6b`) completes hands-on coverage across all five target engineering domains using swappable `$0` modules (`1 Primary Pick + Approved Drop-Ins`), unlocking **`T2-D` (Data/BI)** early after `T1-P4` before entering Track 2 (`T2-A`, `T2-B`, `T2-C` + optional `T2-E`, `T2-F`).

| Generalist Domain | Track 1 Coverage (`T1-P0` → `T1-P6b`) | Track 2 Deep-Dive (`T2-D` post-`T1-P4` & `T2-A`–`T2-F`) | Domain Status |
| :--- | :--- | :--- | :---: |
| **1. General IT, Linux & Windows Admin** | `T1-P0` Git/SSH/GPG/WSL2/Codespaces (VirtualBox retired), `T1-P1` `pwn.college` *Linux Luminarium* + `TLCL`/`linuxjourney` + `SadServers` + `shellcheck` Bash, `T1-P4` Messer A+ (`220-1201`/`1202`) + Kevtech IT Support + Read-Only PowerShell + AD DS (`APL-1008`) | `T2-B` Headless `2GB` Rocky Linux (`SELinux`/`firewalld`/`OpenSCAP`) + ProLUG Admin Enterprise Units (11 & 16), optional `T2-E` Entra ID / `AZ-104` / Power Platform | 🟡 Starting |
| **2. Networking & Segmentation** | `T1-P2` Cisco *Networking Devices & Initial Config* (or Jeremy's IT Lab Days 1–20) + Practical Networking + Messer `N10-009` + Blank-Canvas 3-VLAN/ACL `.pkt` + `dig`/`openssl` | `T2-A` Deep CCNA Packet Tracer (Jeremy's IT Lab v1.1: DAI w/ PT bug notes, DHCP Snooping, Port Security, OSPF; `CML Free` exceeds 8GB) | ⬜ Locked |
| **3. Defensive Security & Capped Offense** | `T1-P1` Bandit `0–32`/CyLab, `T1-P2` Messer `SY0-701`/`801` delta + Endpoint Sec + (`5–8` `HTB Tier 0` *or* `THM`) + benign `.pcap`s + loopback drills, `T1-P3b` `Natas 0–10` + `18–22` PortSwigger + `attack-to-defense-map.md`, `T1-P4` `KC7 Cyber` + `SC-5004` KQL + Splunk + CyberDefenders 5h | `T2-B` Full ProLUG Linux Security (10 Units) + `OpenSCAP` + Ross Anderson, `T2-C` Ephemeral Azure Wazuh 4.x + `Elastic Security (ES\|QL)` + `pySigma` | ⬜ Locked |
| **4. Backend, Relational Data & BI** | `T1-P3a` Harvard **CS50P** + **CS50 SQL** (Weeks 0–4 incl. Views/CTEs) + `pgexercises.com` + `fastapi.tiangolo.com` + Corey Schafer 2026 + modular `3–5 endpoint / ≤3 table` FastAPI + Nginx/TLS/`pg_dump`, `T1-P3b` `phpdelusions.net/pdo` + XAMPP/PHP/MySQL + **RA 10173 & `ISO/IEC 25010:2023`** | `T2-D` *(Unlocks post-`T1-P4`)* Excel Power Query/Pivot + `0 MB` Looker Studio + standalone Power BI Desktop / `.edu` `My workspace` + BigQuery Sandbox / DuckDB, optional `T2-F` Kaggle SQL | ⬜ Locked |
| **5. Cloud, DevSecOps & AI Security** | `T1-P5` Card-free `AWS Student Rewards`/`Educate` → delayed `AWS Free Plan` deploy (`ap-southeast-1`) / card-free Azure parity + FinOps, `T1-P6a` `LFS162` + Helsinki Docker + Terraform/OpenTofu + `LFS158`/Helsinki K8s + KodeKloud + OIDC + Trivy/`Syft`/`Grype DB v6+` + `k3d` + **Argo CD** (`Flux`) + **PLG** + Chaos, `T1-P6b` PortSwigger LLM + DeepLearning.AI audit + `AI-901` + Karpathy + Gemini Free + `Promptfoo`/`Garak` + OWASP GenAI 2026 / NIST AI 600-1 | `T2-C` ProLUG Automation + **Exclusive Ansible** (KodeKloud/Red Hat/Geerling), optional `T2-E` Azure/Fabric/DevOps & `T2-F` GCP/GEAR/`OSV-Scanner`/`SLSA` | ⬜ Locked |

---

## 3. Milestone Burn-Up Checklist (Track 1 & Track 2)

> **Exit Gate Policy:** Every block has a concrete **Exit Gate Checklist** defined in [`ROADMAP_SPEC.md`](./ROADMAP_SPEC.md). Progress is measured strictly by completed modules, verified deliverables, automated scanner passes, and earned credentials—zero hour estimates or seat-time arithmetic.

### Track 1 — Complete 5-Domain Generalist Core (`0 / 9` Sub-Blocks)

| Block | Focus Area | Primary Spine *(Chosen Drop-In Logged When Swapped)* | Mandatory Exit Gate Artifacts | Status |
| :--- | :--- | :--- | :--- | :---: |
| **`T1-P0`** | Workbench, Git/GitHub & OpSec Sprint | GitHub Skills (6) + `Learn Git Branching` + Odin *Git Basics* + Pro Git Ch. 1–3 | VirtualBox retired, `VirtualMachinePlatform` checked, `2GB` NAT WSL2 (WARP paused), SSH signing + Codespaces GPG (*All repos*), `RULES_OF_ENGAGEMENT.md` (RA 10175/10173), `.gitattributes`/`.gitignore`, `.local-notes/` nested, initial signed push to empty `main`, `main` Ruleset (`0` approvals, no rebase merge, Squash default, auto-delete branches), scratch PR/conflict drill + cleanup PR | 🟡 In Progress |
| **`T1-P1`** | Linux CLI, Bash & Defensive Wargames | `pwn.college` *Linux Luminarium* + `TLCL` *(or reading-only `labex.io/linuxjourney`)* + `2–3` `SadServers` + Bandit `0–32` + CyLab | Core `Luminarium` + `TLCL`/`linuxjourney` + `SadServers` completed; Bandit `0–32` (Git `27–31`) & CyLab summary tables + 3 flagship sanitized reports (`[REDACTED]`); `shellcheck` blank-canvas Bash audit script *(Unlocks Syllabus Freeze)* | ⬜ Locked |
| **`T1-P2`** | Networking, Security+ & Benign PCAPs | Cisco *Networking Devices & Initial Config* *(or Jeremy Days 1–20)* + Practical Networking + Messer `N10-009` & `SY0-701`/`801` delta + Cisco *Endpoint Sec* + (`5–8` `HTB Tier 0` *or* `THM`) + CyberDefenders/BTLO `.pcap`s | 2 Cisco badges + Messer Net+/Sec+ + (`HTB Tier 0` `5–8` *or* `THM`) + sanitized 3-VLAN `.pkt` (PT UI-scrubbed) + ≥2 benign `.pcap`/log write-ups (3 flagship reports) + *"First Time Seeing My Own Traffic"* + ≥3 `127.0.0.1` loopback drills | ⬜ Locked |
| **`T1-P3a`** | Python, SQL & Modular FastAPI | Harvard **CS50P** + **CS50 SQL** (Weeks 0–4 incl. Views/CTEs) + full `pgexercises.com` + `fastapi.tiangolo.com` + Corey Schafer 2026 | Python + SQL + FastAPI spine completed; modular `3–5 endpoint / ≤3 table` Secure FastAPI (`pytest`/`gitleaks`) + Mermaid DFD/STRIDE + Nginx/TLS 2-instance failover + `pg_dump` restore + `A01:2025` / `API1:2023` Audit + AI Critique | ⬜ Locked |
| **`T1-P3b`** | Web AppSec & PH Capstone Bridge *(After `T1-P3a`)* | `OverTheWire Natas` (`0–10`) + `18–22` PortSwigger labs + `phpdelusions.net/pdo` + OWASP PHP/SQLi Cheat Sheets | `Natas 0–10` + `18–22` PortSwigger labs (Access/Auth/SQLi/XSS/SSRF/CSRF) summary + 3 flagship reports (`[REDACTED]`); `attack-to-defense-map.md`; 1-page XAMPP/PHP/MySQL mapping + **RA 10173 & `ISO/IEC 25010:2023`** capstone alignment | ⬜ Locked |
| **`T1-P4`** | General IT, AD DS & SOC/KQL | Messer A+ (`220-1201`/`1202`) + Kevtech IT Support + Read-Only PowerShell + `APL-1008` + `KC7 Cyber` + `SC-5004` + Splunk Free + CyberDefenders 5h | `8–10` ITIL Tier-1 Runbooks + PowerShell scripts + `APL-1008` (AD DS) & `SC-5004` (Defender XDR KQL) credentials + `KC7`/CyberDefenders triage *(Unlocks `T2-D` Early)* | ⬜ Locked |
| **`T1-P5`** | Delayed `AWS-First` Cloud & FinOps | `AWS Student Rewards` *(12-mo Skill Builder unlock)* + `AWS Educate` + Andrew Brown + Cantrill + MS Learn Azure Identity → delayed `AWS Free Plan` deploy week *(or card-free Azure parity)* | `AWS Cloud Quest` badge + `$0.01` budget alert + domainless HTTPS modular API deploy (`CloudFront`/`App Service`) & clean teardown (`skip_final_snapshot=true`, `deletion_protection=false`, `$0` idle) + Cloud DFD/STRIDE/FinOps Audit + AI Critique | ⬜ Locked |
| **`T1-P6a`** | DevSecOps, GitOps & Observability | `LFS162` + Helsinki Docker + Terraform/OpenTofu + `LFS158` *(or selective Helsinki K8s)* + KodeKloud Free + `k3d` + **Argo CD** (`Flux`) + **PLG** | `LFS162` (`≥70%`) + OIDC CI/CD (`gitleaks`/pinned SHAs) + Trivy (`vuln,misconfig`) + `Syft`/`Grype DB v6+` (raw `knownExploited`/`epss`, zero composite `RISK`) + `k3d`/Argo CD drift proof + PLG (`Prom+Loki+Grafana` or Grafana Cloud synthetic) + Chaos Postmortem + AI Critique | ⬜ Locked |
| **`T1-P6b`** | AI / LLM Security *(Track 1 Graduation)* | PortSwigger *Web LLM Attacks* (4) + DeepLearning.AI *(video audit)* + `AI-901` study guide + Karpathy + Gemini Free + `Promptfoo`/`Garak` | Synthetic Log Generator + Gemini Free endpoint + throttled `Promptfoo`/`Garak` evals + OWASP GenAI 2026 / NIST AI 600-1 Audit + AI Critique + Full 4-Point Scorecard | ⬜ Locked |

### Track 2 — Modular Extensions (`T2-D` post-`T1-P4`; `T2-A`–`T2-F` Any Order)

| Module | Enterprise / Data / Cloud Focus | Primary Spine | Mandatory Exit Gate Artifacts | Status |
| :--- | :--- | :--- | :--- | :---: |
| **`T2-D`** | Data / BI Bridge *(Unlocks after `T1-P4`)* | Excel Power Query/Pivot (`SQLBI`/Maven/Alex) + `0 MB` Looker Studio + standalone `PBIDesktopSetup.exe` / `.edu` Power BI Service *(opt: BigQuery Sandbox / DuckDB)* | Synthetic relational dashboards + `8GB` LTSC / `Publish to Web` exposure risk note | ⬜ Locked |
| **`T2-A`** | Deep CCNA Packet Tracer Security Core | Jeremy's IT Lab v1.1 & Packet Tracer Security Labs *(DAI PT bug noted; CML Free >8GB)* | Inter-VLAN, Extended ACLs, DAI, DHCP Snooping, Port Security `.pkt` suite + ATT&CK guide | ⬜ Locked |
| **`T2-B`** | Enterprise Rocky/RHEL & ProLUG Security | Headless `2GB` Rocky Hyper-V (`wsl --shutdown` first) + ProLUG Admin/Security (10 Units) + Red Hat Free Interactive + `OpenSCAP` + Ross Anderson | Hardened Rocky/RHEL baseline scripts + `OpenSCAP` report + ProLUG Security portfolio + Anderson notes | ⬜ Locked |
| **`T2-C`** | Automation, Ansible & Ephemeral SIEM | ProLUG Automation + **Exclusive Ansible** (KodeKloud/Red Hat/Geerling) + Ephemeral Azure Wazuh 4.x + `Elastic Security (ES\|QL)` + `pySigma` | Idempotent Ansible drift repo + `pySigma`/`ES\|QL` rules + Wazuh report (or TryHackMe/Loki fallback) | ⬜ Locked |
| **`T2-E`** | Optional Microsoft Enterprise & IS | Azure for Students + `MS-900`/`PL-900`/`PL-300`/`DP-900`/`AZ-104`/`SC-200` + Applied Skills (`SC-5009`, `AZ-2001`, `AZ-1004`, `AZ-1003`, `DP-603T00`, `PL-7001`/`7002`) + Fabric/Power Platform | Optional Microsoft enterprise cloud, SecOps, BI & DevOps artifacts | ⬜ Optional |
| **`T2-F`** | Optional Google Cloud & BigQuery | GCP Student `200` + GDP `GEAR` (`35/mo`) + Arcade + Cloud Shell + BigQuery Sandbox + Kaggle SQL + GA4 + `OSV-Scanner`/`SLSA` + SRE Books | Optional GCP, BigQuery, GA4 & supply-chain security artifacts | ⬜ Optional |

### Active Core Credentials Checklist (`0 / 7` Active Core)
*(If choosing an approved drop-in such as Jeremy's IT Lab Days 1–20 instead of Cisco Networking Devices, or pure Azure-First without AWS Cloud Quest, mark `[x] N/A — Completed via <Drop-In>` and adjust the active denominator accordingly.)*

* [ ] **01** (`T1-P2`) Cisco NetAcad — *Networking Devices & Initial Configuration* *(free Credly badge; or Jeremy's IT Lab Days 1–20 drop-in)*
* [ ] **02** (`T1-P2`) Cisco NetAcad — *Endpoint Security* *(free digital badge)*
* [ ] **03** (`T1-P3a`) Harvard — *CS50P: Introduction to Programming with Python* *(free CS50 certificate; or Cisco Python Essentials 1 & 2 badges)*
* [ ] **04** (`T1-P4`) Microsoft Applied Skills — *Administer Active Directory Domain Services (`APL-1008`)* *(verified credential; `72h` cooldown)*
* [ ] **05** (`T1-P4`) Microsoft Applied Skills — *Defend against cyberthreats with Microsoft Defender XDR (`SC-5004`)* *(verified credential — replacing retired `SC-5001`)*
* [ ] **06** (`T1-P5`) AWS Skill Builder — *AWS Cloud Quest: Cloud Practitioner* *(digital badge — optional if pure Azure-First fallback; Builder Center social/community badges tracked separately)*
* [ ] **07** (`T1-P6a`) Linux Foundation — *`LFS162` Introduction to DevOps and SRE* *(Credly badge — enroll ONLY at `T1-P6a`; `≥70%` exam pass)*

### Optional Bonus Credentials (Non-Blocking)
* [ ] (`$0` Uni Voucher Exemption) Microsoft Certified — *`AI-901` Azure AI Fundamentals* *(strictly via verified `$0` university free-voucher cohort; `AI-900` retired June 30, 2026)*
* [ ] (`T1-P6a` / `T2-E`) Microsoft Applied Skills — *`SC-5009`* & *`AZ-2001`*
* [ ] (`T2-E`) Microsoft Track 2 Applied Skills (*Entra ID*, *Azure Networking*, *Azure Monitor `AZ-1004`*, *Azure Files/Blob `AZ-1003`*, *Defender for Cloud*, *Fabric `DP-603T00`*, *Power Apps `PL-7001`*, *Power Automate `PL-7002`*)
* [ ] (`T2-D` / `T2-F`) Kaggle Learn — *Intro to SQL* & *Advanced SQL*
* [ ] (`T2-F`) Google Skillshop — *Google Analytics (`GA4`) Certification*
* [ ] (`T1-P6a` Drop-In) Linux Foundation — *`LFS158` Introduction to Kubernetes* *(90-day window)*
* [ ] (`T1-P1` / `T1-P3a` Drop-Ins) Linux Foundation `LFS101`, `LFD121`, Cisco *NDG Linux Essentials*, Cisco *Introduction to Cybersecurity*, Harvard *CS50 SQL* (Weeks 0–6 + final project)

### Non-Badge Completion Records
* [ ] (`T1-P0`) Microsoft Learn — *GitHub Foundations Part 1 of 2* *(optional XP completion record)*
* [ ] (`T1-P1`) `pwn.college` — *Linux Luminarium* (core shell, paths, permissions, processes, and I/O modules; remaining drills optional stretch)
* [ ] (`T1-P4`) `KC7 Cyber` — KQL & Phishing Breach Investigations
* [ ] (`T1-P6b`) Microsoft Learn — *`AI-901` Study Guide Modules*

---

## 4. OSI Layers 2–7 Mastery Matrix

Following the systems-first framework in [`ROADMAP_SPEC.md`](./ROADMAP_SPEC.md), every networking and systems lab maps to the specific protocol layers and verified `attack.mitre.org` techniques it defends against.

| OSI Layer | Core Technologies & Protocols | Defensive Controls & Hardening Built | Mapped Blocks | Status |
| :---: | :--- | :--- | :---: | :---: |
| **L2 — Data Link** | Ethernet frames, MAC tables, VLANs (802.1Q), STP, ARP | Switch Port Security, DHCP Snooping (`T1557.003`), Dynamic ARP Inspection (`T1557.002`), VLAN segmentation | `T1-P2`, `T2-A` | ⬜ |
| **L3 — Network** | IPv4/IPv6, CIDR subnetting, NAT, Routing tables, OSPF, ICMP | Extended ACLs, AWS VPC / Azure VNet private subnets & NACLs, IMDSv2 (`T1552.005`) | `T1-P2`, `T1-P5`, `T2-A` | ⬜ |
| **L4 — Transport** | TCP 3-way handshake, UDP, Ports (`22`, `53`, `80`, `443`, `5432`, `8080`) | `UFW`/`firewalld` default-deny allow-lists, `127.0.0.1` loopback isolation (incl. XAMPP `127.0.0.1:8080`), auditing listeners (`ss -tulpn`) against `T1595` Active Scanning | `T1-P1`, `T1-P2`, `T1-P3b`, `T2-B` | ⬜ |
| **L5 — Session** | SSH sessions, Auth tokens, OAuth 2.0 / OIDC, Active Directory GPOs | Key-only SSH, brute-force defenses (`T1110`), short-lived AWS/Azure OIDC, RBAC/least privilege, cron/systemd auditing (`T1053.003`, `T1543.002`) | `T1-P1`, `T1-P3a`, `T1-P4`, `T1-P6a`, `T2-B` | ⬜ |
| **L6 — Presentation** | TLS/HTTPS, X.509 certificate chains, PKI, Base64/UTF-8, Hashing | `openssl s_client` verification, Nginx TLS termination, Secrets Manager / Key Vault, SSH & Codespaces GPG commit signing | `T1-P0`, `T1-P2`, `T1-P3a`, `T1-P5` | ⬜ |
| **L7 — Application** | HTTP/REST, DNS (`A`/`MX`/`TXT`/`SPF`/`DKIM`/`DMARC`), SQL, PHP/PDO, LLMs | Parameterized SQL/PDO, IDOR/BOLA ownership checks (`A01:2025` / `API1:2023`, `T1190`, `T1539`), CSRF/XSS/SSRF controls, `SELinux`, Argo CD/Flux drift healing, OWASP GenAI LLM Top 10 (2026) (*Prompt Injection*, *Sensitive Info Disclosure*, *Hidden Context Exposure*, *Unbounded Consumption*, *Improper Output Handling*), `Promptfoo`/`Garak` | `T1-P2`, `T1-P3a`, `T1-P3b`, `T1-P6a`, `T1-P6b`, `T2-B` | ⬜ |

---

## 5. 4-Point Self-Audit Readiness Scorecard

Every major infrastructure/application build must pass objective automated scanners (`shellcheck`, `pytest`, `gitleaks`, `Trivy`, `Syft`/`Grype DB v6+`, `terraform validate` / `tofu validate`, `Promptfoo`/`Garak`), one structured adversarial AI critique pass, and all applicable columns below before closing (`T1-P4` applies Column 3 only with explicit `N/A` on Columns 1, 2, and 4).

| Deliverable | 1. Mermaid DFD + STRIDE | 2. Backup / Failover (RTO/RPO) | 3. Centralized Logs Verified | 4. SBOM + KEV/EPSS Triaged | Solo Quality Gate & Metadata Badge |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`T1-P3a/b` Health API & PH Bridge** | ⬜ | ⬜ | ⬜ | N/A *(Added in `T1-P6a`)* | `3-5 Endpoint/<=3 Table Python \| pytest+gitleaks \| A01:2025 & API1:2023 \| RA 10173 & ISO 25010:2023 \| AI Critique` |
| **`T1-P4` Tier-1 Runbooks & SOC/KQL** | N/A | N/A | ⬜ *(KQL / Defender / Events)* | N/A | `8-10 ITIL Runbooks \| Read-Only PowerShell \| APL-1008 + SC-5004 + KC7` |
| **`T1-P5` Cloud VPC/VNet & FinOps** | ⬜ | ⬜ *(DB Snapshot)* | ⬜ *(Cloud Logs)* | N/A | `$0 Idle Spend \| >=2 AZ RDS \| IMDSv2 \| Least-Privilege IAM \| AI Critique` |
| **`T1-P6a/b` DevSecOps, GitOps & LLM** | ⬜ | ⬜ *(Chaos Drill)* | ⬜ *(PLG: Prom+Loki+Grafana)* | ⬜ *(Syft/Grype, No CVSSxEPSS)* | `0 Cloud IAM Keys (OIDC; GEMINI_API_KEY via workflow_dispatch) \| Argo CD/Flux Drift \| Trivy+gitleaks \| Promptfoo/Garak \| OWASP GenAI 2026 \| AI Critique` |

---

## 6. Single 8GB Laptop Execution Topology & Fallback Summary

Full setup commands, Windows LTSC steps, WARP handling, commit-signing splits, Ruleset settings, and operational edge cases live in [`LAPTOP_SETUP_GUIDE.md`](./LAPTOP_SETUP_GUIDE.md).

| Execution Layer | Active Runtime Role | Safety & `$0` Guardrail |
| :--- | :--- | :--- |
| **Layer 1 — Browser & Native SSH** | `pwn.college` *Linux Luminarium*, `SadServers`, `cs50.dev`, `Bandit` (PowerShell `ssh :2220`), `Natas 0–10`, `CyLab`, `PortSwigger`, `HTB Tier 0` *or* `TryHackMe`, `KC7 Cyber`, `MS Applied Skills` (`APL-1008`, `SC-5004`), `CyberDefenders` (5h trial at `T1-P4`), `KodeKloud`/`Red Hat` free labs, `Looker Studio`, AWS/Azure/GCP consoles | Zero local VM bloat; `72h` MS Applied Skills retake cooldown respected; zero malware downloads onto host |
| **Layer 2 — Lightweight Native Tools + `2GB` NAT WSL2** | **Oracle VirtualBox permanently retired** (`T1-P0` pre-flight check + `VirtualMachinePlatform`/Hyper-V check). Native Git, VS Code, `Packet Tracer 9.0.1`, `Burp Community`, Wireshark (benign `.pcap`s), PowerShell / Event Viewer, standalone `PBIDesktopSetup.exe` (`T2-D`), optional host XAMPP (`127.0.0.1:8080`). `2GB` NAT WSL2 (`memory=2GB`, `processors=2`, `swap=1GB`; `7zip`; **zero Docker Desktop**, **zero Hyper-V guest VMs in Track 1**) | Pause **Cloudflare WARP** during active WSL2 labs (optional mirrored toggle documented; route flaky loopback drills to Codespaces `nmap -sT`); local SSH signing + `ssh-agent`; mandatory `127.0.0.1` binding |
| **Layer 3 — GitHub Codespaces (`$0`)** | Primary container & K8s engine (`180` core-hrs/mo & `20 GB-mo` Student Pack; `120` core-hrs/mo & `15 GB-mo` Free): **2-core default** (`T1-P3a`, `T1-P4`, `T1-P6a` Docker/Terraform, `T2-C` Automation/pySigma); **4-core strictly for `T1-P6a` `k3d` + Argo CD + PLG** | Default Linux image, `$0` hard budget (`Billing & Licensing → Budgets and alerts`), `15-min` idle timeout, `2-day` retention, GPG verification (**All repositories**), **delete stopped codespaces** (`32 GB` block disk meters continuously while stopped) |
| **Zero-RAM Observability Fallback** | **Grafana Cloud Always Free** (`$0`, no card, `10k` series, `50 GB` logs & traces, `14-day` retention) | Strictly **synthetic** logs/metrics only |
| **Cloud Sandboxes (`T1-P5`/`T1-P6a`)** | Card-free **`AWS Student Rewards`** / `AWS Educate` first → **`AWS Free Plan`** (`6 months` / `$200` credits, `ap-southeast-1`, card w/ `$1` hold, strictly deploy week) OR card-free **Azure for Students** (`$100`/yr renewable, `B1MS` Postgres, `B1s`/`B2ats v2` x86 vs `B2pts v2` ARM64) | Non-sensitive evaluation data only; `skip_final_snapshot=true`, `deletion_protection=false`, clean teardown (`$0` idle) |
| **Layer 4 — Track 2 Heavy Labs (`T2-B`/`T2-C`)** | `T2-B`: Hyper-V **1 headless Rocky VM** (`2 GB` RAM — **`wsl --shutdown` mandatory first**) + `OpenSCAP` + Killercoda + Red Hat Interactive + Azure Rocky backup.<br>`T2-C`: Ephemeral Azure VM for **Wazuh Docker 4.x** (`az vm list-skus`, `AZ = None`, delete via `az group delete --yes` without `--no-wait` + `az group show` verify; automatic TryHackMe/`ES\|QL`/Loki pivot) | `0 GB` local SSD for Wazuh; deallocated VMs still burn vCPU quota; delete `T2-B` VHDX after exit gate |

---

## 7. Weekly Consistency & Monthly Retention Log

**Cadence Rule:** Ship **at least one Exit-Gate-advancing commit every week** in `Normal` mode (batching `README.md` checkbox ticks into weekly lab PRs), or take a **true `0`-commit pause** during university exam / academic peak weeks (`Exam Floor` mode). Whenever university coursework already covered passive theory, note `Uni Overlap` and proceed directly to hands-on labs.

| Week | Week Of (`PHT / UTC+8`) | Active Block | Mode (`Normal` / `Exam Floor`) | Module / Chosen Drop-In | Uni Overlap Note | Weekly GitHub Artifact / Commit Shipped |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **W01** | `[Launch Date]` | `T1-P0` | `Normal` | GitHub Skills + `Learn Git Branching` + Setup | — | *Pending: VirtualBox retired, `2GB` NAT WSL2 + SSH signing + Codespaces GPG (`All repos`) + initial signed push to empty `main` + `main` Ruleset (`0` approvals, no rebase merge, Squash default)* |
| **W02** | `[Launch Date + 7d]` | `T1-P0` | `Normal` | Odin *Git Basics* + Pro Git Ch. 1–3 + PR Drills | — | *Pending: Scratch-branch PR/conflict drill + cleanup PR + `T1-P0` Exit Gate closed* |

### Monthly Spaced Retention & Disaster Recovery Log (Starts Month 2)
* **First-Sunday 15-Minute Cold Recall Drill (Non-Blocking):** Run one closed-book recall drill from an earlier block without notes.
* **Monthly Encrypted Backup:** From WSL2, archive `.local-notes/` (holding `HANDOFF.md`, `PAID_SUPPLEMENTS.md`, `quarantine-intake.md`, and `pcaps/`) and `/mnt/c/Users/<WindowsUsername>/.wslconfig` into an AES-256 `.7z` archive (`7z a -t7z -mhe=on -p`; strictly excluding `~/.ssh/id_ed25519`), verify with `7z t`, upload to **private Google Drive**, delete the staging copy from `Downloads`, and retain the **last 3 monthly archives** in Drive.

| Month (`PHT`) | First-Sunday Recall Drill Completed | Result / Gap Found | WSL2 `7z` AES-256 → Private Drive (`7z t` Verified, 3-Mo Rolling) | `$0` Codespaces / Cloud Budget Check |
| :--- | :--- | :--- | :---: | :--- |
| **`[Month 1]`** | *Not due yet (starts Month 2)* | — | ⬜ | ⬜ Codespaces `$0` budget & `<20 GB-mo` (`32 GB` disk cleanup) verified |
| **`[Month 2]`** | *Scheduled: Git merge/branch + Bash permissions cold drill* | — | ⬜ | ⬜ `$0` Codespaces / Cloud spend verified |

---

## 8. Repository Directory Map

```text
generalist-infra-sec-log/
├── README.md                          # This Two-Tier Showcase dashboard & milestone tracker
├── ROADMAP_SPEC.md                    # Master Two-Track Spiral blueprint (v6.0)
├── RULES_OF_ENGAGEMENT.md             # RA 10175 / RA 10173 legal charter, OpSec & loopback isolation
├── BACKLOG_QUARANTINE.md              # Lookup vault, YouTube directory, deferred sandboxes & rules
├── LAPTOP_SETUP_GUIDE.md              # 8GB LTSC laptop, WSL2, Codespaces & Track 2 setup runbook
├── .gitignore                         # Blocks .local-notes/, .env, *.tfvars, *.db, *.pcap*
├── .gitattributes                     # Enforces LF line endings + *.pkt binary protection
├── projects/                          # TIER 1: Original Engineering Deliverables (Pinned)
│   ├── 01-bash-audit-and-vlans/       # T1-P1 Bash audit script + T1-P2 sanitized 3-VLAN .pkt & Mermaid
│   ├── 02-secure-health-api/          # T1-P3a modular 3-5 endpoint/<=3 table FastAPI + T1-P3b PH/XAMPP/RA10173/ISO25010
│   ├── 03-it-runbooks-ad-soc/         # T1-P4 8-10 ITIL Runbooks + PowerShell + AD DS + KC7/SC-5004 SOC/KQL
│   ├── 04-cloud-vpc-finops/           # T1-P5 AWS-First / Azure Cloud DFD/STRIDE + VPC/IAM/FinOps Audit
│   ├── 05-devsecops-chaos-llm/        # T1-P6a OIDC/Trivy/Syft+Grype/k3d/Argo CD/PLG/Chaos + T1-P6b Synthetic LLM/Promptfoo Audit
│   └── 06-track2-enterprise/          # T2-D Data/BI (post-T1-P4) + T2-A CCNA + T2-B Rocky/OpenSCAP + T2-C Ansible/Wazuh/ES|QL + opt T2-E/F
├── training-gyms/                     # TIER 2: Universal Training Gyms & Capped Offensive Literacy
│   ├── attack-to-defense-map.md       # T1-P3b attack primitives seen vs. FastAPI & PHP/MySQL defensive controls
│   ├── attacker-eye-defender-hand/    # T1-P2 biweekly 127.0.0.1 loopback drill logs + First Traffic post
│   ├── overthewire-bandit/            # T1-P1 summary table + 3 flagship 3-part notes ([REDACTED]; Lv 0-32, Git Lv 27-31)
│   ├── overthewire-natas-0-10/        # T1-P3b sanitized notes (hard stop at Level 10, PHP source auditing)
│   ├── cylab-ctf/                     # T1-P1/P2 CyLab & benign CyberDefenders/BTLO PCAP summary + flagship write-ups
│   └── portswigger-apprentice/        # T1-P3b 18-22 PortSwigger Web Security Academy lab notes (Access/Auth/SQLi/XSS/SSRF/CSRF)
├── optional-stretch/                  # Bonus energy only (Custom Builder, CS50 SQL 5-6, OpenTofu/Flux parity)
└── .local-notes/                      # GITIGNORED (Monthly WSL2 7zip AES-256 backup: HANDOFF, PAID_SUPPLEMENTS, quarantine-intake, pcaps/)
```

---

## 9. Standing Operating Rules (Quick Reference)

1. **Man-Page First, AI Second:** Read `man`, `--help`, and raw logs first. Struggle independently for **30 minutes** before taking a small hint. Use AI strictly *after* building to run adversarial critiques—never to fetch CTF flags.
2. **Swappable-Module Lock-In & Active Watching:** Pick **one** Primary or Approved Drop-In course before starting a block and never run two side-by-side. Watch walkthrough videos (e.g., Rana Khalil) strictly *after* completing a lab or hitting the 30-minute struggle timer.
3. **Solo Quality Gate:** Every major deliverable passes objective automated scanners (`shellcheck`, `pytest`, `gitleaks`, `Trivy`, `Syft`/`Grype`, `terraform validate` / `tofu validate`, `Promptfoo`/`Garak`) plus one structured adversarial AI critique pass before checking off the 4-Point Self-Audit Scorecard.
4. **Summary Tables + 3 Flagship Write-Ups + Blocker-Only 4-Line Logs:** Track routine training-gym completions in summary tables, write full **3-Part Methodology Reports** (`[REDACTED]` flags) on **3 flagship challenges per block**, and write **4-Line Diagnostic Logs** (*Initial Hypothesis → Evidence Checked → What Contradicted My Guess → Repeatable Rule*) strictly on real blockers.
5. **Milestone-Gated Freeze & Exemptions:** New links go straight into `.local-notes/quarantine-intake.md` and the tab closes immediately until **BOTH `T1-P0` AND `T1-P1` Exit Gates are complete**. Only concrete errata, upstream vendor rotations, and verified **`$0` Time-Boxed University Free-Voucher Cohorts** (like `AI-901`) are exempt.

# ROADMAP_SPEC.md — Two-Track Generalist Infrastructure, Security, Cloud, DevSecOps & AI Blueprint

> **Document Status:** Frozen Baseline (`v6.0` — Milestone-Gated Syllabus Freeze runs from Day 1 of `T1-P0` until `T1-P0` AND `T1-P1` are complete; subject to the Errata, Vendor-Rotation & `$0` Time-Boxed University Free-Voucher Exemptions in Section 2.3)  
> **Architecture:** Two-Track Spiral — Track 1 Full 5-Domain Generalist Core (`T1-P0` → `T1-P6b`) + Early-Unlock Data/BI Bridge (`T2-D` post-`T1-P4`) → Track 2 Modular Enterprise Depth (`T2-A`, `T2-B`, `T2-C` + Optional `T2-E`, `T2-F`)  
> **Progress Model:** Strictly **Deliverable- & Module-Gated** (zero course hour estimates, zero cumulative hour tables, zero percentage splits)  
> **Core Budget:** `$0` (all mandatory courses, credentials, labs, Codespaces, and cloud sandboxes cost `$0`; optional personal AI extras are governed by Section 4.2)  
> **Hardware Model:** Single 8GB RAM Windows 11 Laptop (including Store-less / IoT LTSC builds) + `2GB`-Capped NAT WSL2 Ubuntu (Zero Docker Desktop, Oracle VirtualBox Permanently Retired) + GitHub Codespaces + Track 2 Headless Hyper-V (`wsl --shutdown` first) / Ephemeral Cloud VMs  
> **Primary Objective:** Pure learning and hands-on engineering mastery across five core domains (zero internship or job-clock deadlines)  
> **Jurisdiction & Legal Boundary:** Republic of the Philippines (**RA 10175 — Cybercrime Prevention Act of 2012** & **RA 10173 — Data Privacy Act of 2012**; authorized labs and `127.0.0.1` loopback targets strictly enforced)

---

## 1. Executive Charter & Core Engineering Philosophy

### 1.1 Target Profile: The 5-Domain Defensive Generalist
This roadmap builds durable, first-principles fluency across five interlocking infrastructure domains rather than chasing narrow certification checklists, seat-time hour counts, or gamified red-team grinding:

1. **General IT, Linux & Windows Systems Administration** (OS internals, permissions, Active Directory, read-only PowerShell, Bash, ITIL Tier-1 troubleshooting)
2. **Computer Networking & Segmentation** (OSI Layers 2–4, TCP/IP, subnetting, VLANs, routing, ACLs, DNS, TLS, packet analysis)
3. **Defensive Cybersecurity & Capped Offensive Literacy** (hardening, endpoint defense, packet/log forensics, KQL & SIEM triage, Security+ literacy, STRIDE threat modeling, MITRE ATT&CK, and bounded web/network verification)
4. **Backend Engineering, Relational Data & AppSec Bridge** (Python, OOP, unit testing, SQL, modular `3–5 endpoint / ≤3 table` secure-by-design FastAPI/PostgreSQL, Nginx reverse proxy/TLS, failover, `pg_dump` restore, capped web AppSec, and PHP/MySQL/RA 10173/ISO 25010 capstone alignment)
5. **Cloud, DevSecOps & AI/LLM Security** (`AWS-First` VPC/IAM/RDS/FinOps with card-free Azure parity, containers, OIDC CI/CD, IaC, Kubernetes, pull-based GitOps, `Syft`/`Grype` CycloneDX SBOM + CISA KEV/EPSS triage, PLG observability, chaos postmortems, and OWASP GenAI LLM / NIST AI RMF governance)

### 1.2 The Systems-First Principle (OSI Layers 2–7)
Security is supplementary to the underlying system. Learn how infrastructure operates first, learn how to configure and harden it second, and apply bounded offensive testing third to verify your defenses:

* **Layers 2–4 (Networking):** Switching, frames, VLAN segmentation, routing, ACLs, Layer 2 trust boundaries, TCP/UDP, and packet inspection.
* **Layers 3–7 (Systems & Applications):** Linux/Windows processes, permissions, SELinux/`firewalld`, Active Directory GPOs, TLS/PKI, HTTP/DNS, relational databases, REST APIs, container/cloud boundaries, GitOps reconciliation, and AI guardrails.

### 1.3 Why the Two-Track Spiral Architecture
A strictly linear roadmap that stacks deep enterprise Linux security ahead of Python, Windows/AD, SOC/KQL, Cloud, and AI delays coding and original building for far too long. The **Two-Track Spiral** eliminates domain starvation without sacrificing depth:

* **Track 1 (`T1-P0` → `T1-P6b`):** Completes hands-on, secure-by-design coverage across *all five domains*—reaching Python, SQL, and original API engineering right after Linux and Networking foundations (`T1-P3a`), bridging directly into capped Web AppSec and PHP/MySQL capstone security (`T1-P3b`), shipping five pinned original deliverables, and earning `7` active core `$0` credentials along the way.
* **Early Data/BI Unlock (`T2-D` Right After `T1-P4`):** Unlocks immediately once `T1-P4` closes so relational SQL, Power Query/Power Pivot, Looker Studio, and Power BI skills support analytics/reporting needs without delaying Track 1 Cloud (`T1-P5`) or DevSecOps (`T1-P6a`/`T1-P6b`).
* **Track 2 (`T2-A`, `T2-B`, `T2-C` + Optional `T2-E`, `T2-F` — Any Order):** Loops back after Track 1 breadth for modular enterprise specialization—deep CCNA Packet Tracer security, headless Rocky Linux administration + OpenSCAP + full ProLUG Linux Security, exclusive Ansible automation + ephemeral Azure Wazuh Docker 4.x SIEM + Elastic `ES|QL`/`pySigma`, and optional Microsoft or Google Cloud enterprise extensions.

---

## 2. Operational Guardrails, Consistency & Swappable-Module Rules

### 2.1 Weekly Consistency Cadence & University Exam Buffer
* **Standard Weekly Cadence (`Normal` Mode):** Ship **at least one meaningful GitHub commit, lab artifact, or sanitized note every week** that advances a specific checkbox on your active block's Exit Gate Checklist. Batch routine `README.md` checkbox ticks into weekly lab PRs. Zero arbitrary hour quotas or seat-time tracking.
* **University Exam-Week Pause (`Exam Floor` Mode):** During official university exam or peak academic leadership weeks (self-managed on your personal calendar), take a **true `0`-commit pause** so academic grades stay protected without artificial dummy-commit pressure. Resume weekly Exit-Gate commits cleanly afterward.
* **Competitions & Team CTFs:** Strictly user-managed and excluded from roadmap deadlines or mandatory gates.

### 2.2 The Swappable-Module Rule (1 Primary + Approved Drop-Ins)
Every core learning slot in Sections 7 and 8 names **one Primary Pick**, **Approved Drop-In Alternatives**, and **verified Video Supplements**:
* **Pick ONE Before Starting the Block:** Choose your preferred format (interactive browser lab, lecture-led, or text-first drills) at block entry and commit to finishing it.
* **Zero Side-by-Side Duplication:** Never run two equivalent alternatives in parallel, and never switch mid-block just because an exercise feels hard (tutorial hopping).
* **Identical Exit Gates:** Regardless of which approved course or drop-in you choose, the block's **Exit Gate Checklist** and **Original Engineering Deliverable** stay identical.
* **Active-Watching Rule for Videos:** YouTube supplements clarify dense concepts or provide a second angle; they never replace hands-on labs or blank-canvas builds. Walkthrough channels (such as PortSwigger breakdowns) may only be watched *after* completing a lab or hitting your 30-minute independent struggle timer.

### 2.3 Milestone-Gated Syllabus Freeze & Exemptions
* **Hard Scope Freeze:** Starting on Day 1 of `T1-P0`, no new courses, platforms, or extra scope may enter the active syllabus until **BOTH `T1-P0` AND `T1-P1` Exit Gates are complete**.
* **Errata & Vendor-Rotation Exemption (Permitted Anytime):** Fixing broken commands, typos, dead links, file paths, or adapting to upstream vendor lifecycle rotations (e.g., `SY0-701` → `SY0-801`, `SC-5001` → `SC-5004`, `AI-900` → `AI-901`, updated AWS/Azure rules, or retired APIs) is explicitly permitted without violating the freeze.
* **`$0` Time-Boxed University Free-Voucher Exemption (Permitted Anytime):** You may join a `$0` university-sponsored certification voucher cohort (such as Microsoft `AI-901`) anytime without breaking the syllabus freeze, **strictly provided all three conditions hold**:
  1. 100% free voucher eligibility criteria and expiration deadline are verified upfront before enrolling,
  2. `$0` out-of-pocket spend is strictly preserved (zero hidden exam, lab, or retake fees), and
  3. Normal active `T1-P0` / `T1-P1` weekly Exit-Gate commits continue (subject to Section 2.1 `Exam Floor` pauses; logged under Optional Bonus Credentials).
* **Quarantine Vault:** Any interesting link, tool, or course discovered mid-study goes straight into gitignored `.local-notes/quarantine-intake.md` (following [`BACKLOG_QUARANTINE.md`](./BACKLOG_QUARANTINE.md)) and the browser tab closes immediately.

### 2.4 University Coursework Overlap Rule
* Every module stays listed end-to-end so zero blind spots are hidden.
* **You remain the sole judge** of which duplicate passive videos or lectures to skip when university coursework already covered the theory.
* **Non-Negotiable Verification Guardrail:** You may skip duplicate *lectures*, never skip *hands-on labs, capstone builds, or exit-gate checks*. Note skipped overlap briefly in `README.md` (`Uni Overlap`) and move directly into the hands-on labs.

### 2.5 Cognitive, Notes & Retention Protocols
* **Man-Page First, AI Second (30-Minute Struggle Rule):** Read `man <cmd>`, `--help`, official docs, and raw logs first. Struggle independently for **30 minutes** before taking a small hint. Never ask AI for CTF flags or full walkthroughs.
* **Build-It-Before-You-Break-It Micro-Loop:** For every core service (SSH, DNS, Nginx/TLS, firewall rules, FastAPI, PostgreSQL): (1) configure it cleanly from scratch in WSL2/Codespaces, (2) inspect baseline traffic and logs (`ss -tulpn`, `journalctl`, Wireshark/Burp), and (3) introduce a controlled misconfiguration, verify the exposure, harden it, and confirm via logs.
* **Summary Tables + 3 Flagship Write-Ups Per Block:** Track routine training-gym completions in concise Markdown summary tables and write full **3-Part Methodology Reports** (*Vulnerability/Task Mechanics → Commands & Verification Steps → Defensive Remediation/Takeaway*, all live flags `[REDACTED]`) on **3 flagship challenges per block**.
* **4-Line Diagnostic Log (Strictly on Real Blockers):** Record four lines *only when hitting a real blocker or non-obvious failure* (skip on clean passes): *(1) Initial Hypothesis, (2) Evidence Checked, (3) What Contradicted My Guess, (4) Repeatable Diagnostic Rule Extracted.*
* **Non-Blocking Month-2 First-Sunday Spaced Retention Drill:** Starting Month 2, spend the first 15 minutes of the first Sunday of every month running one closed-book recall drill from an earlier block without opening notes (non-blocking — never delays block progression).

---

## 3. Legal, Security, Solo Quality Control & Backup Governance

### 3.1 Legal Boundaries & Personal OpSec (`RULES_OF_ENGAGEMENT.md`)
Create `RULES_OF_ENGAGEMENT.md` at the repository root during `T1-P0` covering all four mandatory clauses:
* **Philippine Legal & Privacy Compliance (RA 10175 & RA 10173):** *(Personal study documentation, not legal advice.)*
  * **RA 10175 (Cybercrime Prevention Act of 2012):** Section 4(a)(1) penalizes *Illegal Access*, Section 4(a)(2) penalizes *Illegal Interception*, Section 5(b) penalizes willful *Attempt*, and Section 8 imposes criminal and financial penalties (*prision mayor* or a fine of at least `PhP 200,000` up to an amount commensurate to the damage incurred, or both).
  * **RA 10173 (Data Privacy Act of 2012):** Enforces strict data-privacy awareness across every lab, script, API, database, and capstone mapping—never collect, process, store, or transmit real PII, personal student records, real host logs, or unconsented third-party data into lab tools, cloud sandboxes, BI reports, or external free-tier LLMs.
* **Authorized Scope Only:** Active scanning (`nmap`, `curl` probing, Burp Suite interception) is strictly restricted to: (1) local services bound to `127.0.0.1` inside your own isolated WSL2/Codespaces environment (or host XAMPP bound to `127.0.0.1:8080`), and (2) explicitly authorized training platforms (`pwn.college`, `SadServers`, `OverTheWire`, `CMU CyLab`, `PortSwigger`, `TryHackMe`, `HTB Academy`, `CyberDefenders`, `BTLO`, `KC7 Cyber`, `Microsoft Learn`, `KodeKloud Free Labs`, `Red Hat Free Interactive Labs`, `Killercoda`, and your own `AWS`/`Azure`/`GCP` sandboxes — subject to AWS's Customer Support Policy for Penetration Testing, Microsoft's Cloud Unified Penetration Testing Rules of Engagement, and Google Cloud's Acceptable Use Policy: strictly your own provisioned resources; zero DoS/DDoS, request/port flooding, DNS zone walking, or shared-infrastructure testing).
* **Per-Report Authorized-Lab Disclaimer:** Every security audit, write-up, and assessment report in your repository must explicitly state at the top that all testing was conducted strictly in an authorized training lab or local isolated environment.
* **Personal OpSec & Artifact Safety Baseline:** Use a free password manager (Bitwarden or KeePassXC), enable app-based TOTP MFA on every account (GitHub, Cisco NetAcad, Microsoft, AWS, edX/CS50, Red Hat, Google), passphrase-protect SSH keys, never reuse real credentials on wargames, use `mktemp -d` on shared OverTheWire servers, and **never download malware binaries or untrusted disk images onto your host Windows OS** (restrict downloadable blue-team challenges strictly to benign `.pcap` captures stored in `.local-notes/pcaps/` and plain-text logs).

### 3.2 Mandatory `127.0.0.1` Loopback Isolation (Including Host XAMPP)
Never publish local test containers, Python/Nginx lab listeners, or local XAMPP capstone stacks to `0.0.0.0`. Bind every local test service strictly to `127.0.0.1`:

```bash
# SAFE (Mandatory): Invisible to local Wi-Fi LAN interfaces
docker run --rm --name lab-target -p 127.0.0.1:3000:3000 <image>
python3 -m http.server 8080 --bind 127.0.0.1

# Host XAMPP rule (when installed locally for PHP/MySQL capstone):
# Set Apache httpd.conf Listen 127.0.0.1:8080 (never Listen 80 or 0.0.0.0:80)

# UNSAFE (Prohibited): Exposes lab services to 0.0.0.0
# docker run -p 3000:3000 <image>
```

### 3.3 Public Repository Hygiene, Secrets & Spoiler Policy
* **Clean Real-Name Public GitHub:** Keep your public repository career-ready and strictly scrubbed of local IP subnets, exact personal hardware details, private promo/billing notes, school identifiers, usernames, and credentials. Store personal study handoffs, paid-course ledgers, and live quarantine intake rows exclusively inside gitignored `.local-notes/` (`.local-notes/HANDOFF.md`, `.local-notes/PAID_SUPPLEMENTS.md`, `.local-notes/quarantine-intake.md`, `.local-notes/pcaps/`).
* **Secrets, NDA & Spoiler Hygiene:** Commit `.gitignore` and `.gitattributes` (enforcing LF line endings and `*.pkt binary`) on Day 1. Store OverTheWire level passwords strictly in `.local-notes/` (never in Git). Publish public CTF notes using summary tables plus **3 flagship 3-Part Methodology Reports per block** with all live flags/passwords replaced by `[REDACTED]`. Strictly obey Microsoft Applied Skills NDAs (zero screenshots, questions, or step-by-step answers from `APL-1008`/`SC-5004`/Track 2 exams) and respect HTB Academy / CyberDefenders restrictions on active challenge solutions.
* **Packet Tracer `.pkt` Binary Scrub & Raw `.pcap` Rule:** Modern Packet Tracer `.pkt` files (v5.3.3–9.x) are **encrypted binary containers** wrapping compressed XML (not plain text you can `grep` or hand-edit). Clear personal names, User Profile metadata (*Options → Preferences → User Profile*), topology labels, and real host strings in `show running-config` **inside the Packet Tracer UI prior to saving** `.pkt` topologies inside `projects/` (`*.pkt binary` in `.gitattributes`). Store all raw `.pcap` captures strictly inside `.local-notes/pcaps/`.

### 3.4 Solo Quality Control & 4-Point Self-Audit Readiness Scorecard
External human peer review is discontinued so your solo pace stays friction-free. Instead, every major engineering deliverable (`T1-P3a/b`, `T1-P5`, `T1-P6a/b`) passes a **Two-Layer Solo Quality Gate** before closing:
1. **Automated Objective Scanners:** Run applicable deterministic checks (`shellcheck` on Bash scripts, `pytest` security tests, `gitleaks` git secret-history scan, `Trivy` `--scanners vuln,misconfig` IaC/container scan, `Syft` + `Grype DB v6+` SBOM/KEV-EPSS scan, `terraform validate` / `tofu validate`, and throttled `Promptfoo` / `Garak` LLM probes via `workflow_dispatch`) with zero unresolved high/critical blockers.
2. **One Structured Adversarial AI Critique Pass:** *After* writing your own threat model, code, or hardened config, run one adversarial critique pass (using the fixed prompt stored in `.local-notes/HANDOFF.md`) asking AI to attack your assumptions, uncover untested failure modes, and flag defensive gaps—never accepting unverified copy-paste fixes, and verifying every AI claim against raw logs or docs.

**4-Point Self-Audit Readiness Scorecard** (required on `T1-P3a/b`, `T1-P5`, and `T1-P6a/b`; `T1-P4` applies Column 3 only with explicit `N/A` for Columns 1, 2, and 4):
1. Mermaid Data Flow Diagram (DFD) + OWASP STRIDE Threat Model completed before build.
2. Backup / restore or failover tested with documented RTO/RPO.
3. Centralized logs verified (raw log / KQL / PLG evidence checked).
4. CycloneDX SBOM generated & vulnerabilities triaged using `Syft` / `Grype DB v6+` (`-o json` or `--sort-by kev`/`--sort-by epss`) with native CISA KEV + FIRST.org EPSS criteria (zero composite `RISK` or `CVSS×EPSS` score laundering; applicable from `T1-P6a`).

### 3.5 Monthly Disaster Recovery Backup
Because `.local-notes/` (holding `HANDOFF.md`, `PAID_SUPPLEMENTS.md`, `quarantine-intake.md`, and `pcaps/`) and your local `.wslconfig` live outside public Git, run a **monthly encrypted backup** on the first Sunday of every month from WSL2 using `7zip`: archive `.local-notes/` and `/mnt/c/Users/<WindowsUsername>/.wslconfig` into an **AES-256 encrypted `.7z` archive with filename encryption (`7z a -t7z -mhe=on -p`)** staged to Windows `Downloads`—**strictly excluding `~/.ssh/id_ed25519`** (regenerate keys on new hardware; keep passphrases in Bitwarden/KeePassXC). Verify integrity with `7z t`, upload to **private Google Drive**, delete the temporary staging archive from `Downloads`, and retain the **last 3 monthly archives** in Drive.

---

## 4. Budget, Student Sandboxes & Optional AI Policy

### 4.1 Strictly `$0` Core Roadmap (Cash Cost vs. Card-Free Clarity)
Every mandatory course, digital credential, simulator, Codespace quota, and cloud lab in Track 1 and Track 2 costs **`$0`**:
* **GitHub Student Developer Pack (Claim in `T1-P0` — Card-Free):** Academic verification unlocks **GitHub Pro** (Repository Rulesets on private repos) and **180 core-hours/month + 20 GB-month storage** on GitHub Codespaces (`90` active hrs/mo on 2-core or `45` hrs/mo on 4-core). *(Personal GitHub Free includes Repository Rulesets on public repos plus `120` core-hrs/mo and `15 GB-month` storage if verification lapses.)* Configure a hard **`$0` budget stop** (`Settings → Billing & Licensing → Budgets and alerts`), set **Idle Timeout = 15 min** and **Default retention = 2 days**, enable **Codespaces GPG verification on All repositories** (covering both your repo and `cs50.dev`), use the **default Linux image**, default to **2-core** (reserving **4-core** strictly for `T1-P6a` `k3d` + Argo CD + PLG), and **explicitly delete stopped codespaces** (`github.com/codespaces` / `cs50.dev/codespaces`) because **`cs50.dev` and GitHub Codespaces meter `32 GB` allocated block disk continuously while stopped against your `20 GB-mo` (`15 GB-mo` Free) cap** (leaving two stopped codespaces for a full 7 days burns `14.93 GB-mo`).
* **AWS Student Rewards & Delayed AWS Free Plan (`T1-P5`):**
  * **Learn Card-Free First:** Upon entering `T1-P5`, unlock card-free **`AWS Student Rewards`** (`builder.aws.com/student-rewards`, SheerID `18+` verification + Builder profile — 12 months **AWS Skill Builder** subscription; separate optional Builder Center social/community badges offer `$10` at 7, `+$20` at 14, and `$100` voucher at 21, NOT interchangeable with Core Credential #6 *AWS Cloud Quest*) alongside **`AWS Educate`**.
  * **Activate `AWS Free Plan` Strictly on Deploy Week:** Wait until the exact week you deploy `projects/04-cloud-vpc-finops/` before creating the AWS account. Note that AWS Free Plan lasts **up to 6 months** or up to **`$200` credits**, **auto-suspends/closes at expiration with 90-day data retention (zero surprise card charges unless manually upgraded to Paid)**, requires a payment card (with a `$1` temporary hold; `[Verify Live]` at `T1-P5`), defaults to **`ap-southeast-1` (Singapore)**, requires configuring an **AWS Budgets `$0.01` zero-spend alert** before provisioning, and draws against credits for **Secrets Manager (`$0.40/secret/month`)** and **public IPv4 addresses (`$0.005/hr`)**. Always avoid idle NAT Gateways (`~$0.045/hr`+) and EKS (`~$73/mo`), and tear down compute/RDS cleanly right after HTTPS verification.
* **Azure for Students (Card-Free Parity & Track 2 Engine — Defer Until `T1-P5` or `T2-B`/`T2-C`):** Verified via accredited school email with **no credit card required**—includes `$100` credit, `750 hrs/mo` Azure Database for PostgreSQL Flexible Server (`B1MS`), and `750 hrs/mo` each of small burstable VMs (`B1s`, `B2pts v2`, `B2ats v2`). Disables on exhaustion and **renews annually** while enrolled full-time. *(Note: `B2pts v2` is **ARM64** while `B1s`/`B2ats v2` are x86_64 — match container/package architectures accordingly, and note all free burstable sizes are too small for Wazuh so Wazuh draws on the `$100` credit.)*
* **Grafana Cloud Always Free (`T1-P6a` Zero-RAM Fallback):** `$0`, **no credit card required**, **`10k` metrics series**, **`50 GB` logs & traces**, **`14-day` retention**. Ship **strictly synthetic** logs and metrics only.
* **Timed Linux Foundation Courses (`LFS101`, `LFD121`, `LFS158`, `LFS162`):** All are `$0` with free digital badges, each enforcing a strict **90-day enrollment access window** (`LFS162` requires `≥70%` final exam). Enroll *only* in the week you begin the corresponding block.
* **`$0` University Free-Voucher Exemption:** Permitted anytime under Section 2.3 (e.g., `AI-901` cohort vouchers).

### 4.2 Optional Personal AI Policy (`T1-P6b` LLM Runtime)
* **Default (`$0`, Card-Free):** `T1-P6b` runs on the **Gemini API Free Tier** using **strictly synthetic/generated log data**. **Critical Privacy Warning:** Gemini API Free Tier operates under Google **`Unpaid Services`** terms (allowing human review of inputs/outputs for product improvement) — **never submit real host IPs, PII, credentials, or confidential data**. *(GitHub Models was retired July 30, 2026 and is excluded.)*
* **Optional Personal Extras:** Any personal student AI subscription or optional paid API credit pack is strictly optional and never required by any roadmap block. Personal promo tracking and cancellation alarms live strictly inside private `.local-notes/HANDOFF.md`.

---

## 5. Single 8GB Laptop Execution Architecture & Fallback Matrix

Full setup commands, Windows LTSC steps, commit-signing splits, Ruleset settings, and operational edge cases live in [`LAPTOP_SETUP_GUIDE.md`](./LAPTOP_SETUP_GUIDE.md).

### 5.1 Four-Layer Execution Model (VirtualBox Retired, Zero Docker Desktop, Zero Hyper-V in Track 1)
1. **Layer 1 — Browser & Native Windows SSH (`0 MB` Extra VM Load):** `pwn.college` *Linux Luminarium* (core modules + `SENSAI`), `SadServers`, `cs50.dev`, `OverTheWire Bandit` (native PowerShell `ssh :2220`), `OverTheWire Natas 0–10`, `CMU CyLab`, `PortSwigger Web Security Academy`, `TryHackMe`, `HTB Academy Tier 0`, `KC7 Cyber`, `Microsoft Applied Skills` (`APL-1008` AD DS & `SC-5004` Defender XDR), `CyberDefenders` (5h browser trial at `T1-P4`), `KodeKloud Free Labs`, `Red Hat Free Interactive Labs`, `Looker Studio`, and `AWS`/`Azure`/`GCP` consoles.
2. **Layer 2 — Lightweight Native Windows Tools + `2GB` NAT WSL2 Ubuntu:**
   * **Retire Oracle VirtualBox Permanently:** Run `T1-P0` pre-flight check to confirm VirtualBox is removed and verify Windows `VirtualMachinePlatform` / Hyper-V readiness cleanly.
   * **Native Windows Tools (Run One Heavy App at a Time):** Git for Windows, VS Code, `Cisco Packet Tracer 9.0.1` (`T1-P2` & `T2-A`), `Burp Suite Community` (`T1-P3b`), `Wireshark` (benign `.pcap` analysis only), built-in PowerShell / Event Viewer (`T1-P4`), standalone `PBIDesktopSetup.exe` / MSI (`T2-D`), and optional host XAMPP strictly bound to `127.0.0.1:8080` for PHP/MySQL capstone work.
   * **Local `2GB`-Capped NAT WSL2 Ubuntu (Zero Docker Desktop):** Default `.wslconfig` (`memory=2GB`, `processors=2`, `swap=1GB`). **Pause Cloudflare WARP during active WSL2 lab sessions** (an optional WARP-ON `networkingMode=mirrored` toggle is documented in `LAPTOP_SETUP_GUIDE.md`). Runs local SSH commit signing (`ssh-agent` + `allowedSignersFile`), `7zip` monthly encrypted backups, offline Bash/`shellcheck` scripts, and `T1-P2` `127.0.0.1` loopback drills.
3. **Layer 3 — GitHub Codespaces (Primary Linux & Container Engine — `$0`):** Runs all multi-container Track 1 workloads (`T1-P3a` FastAPI/PostgreSQL/Nginx, `T1-P4` disposable Linux break-fix, `T1-P6a` Docker/Trivy/Syft/Grype/Terraform/OpenTofu/`k3d`/Argo CD/PLG, and `T2-C` ProLUG Automation/Ansible/pySigma) using the **default Linux image** and native **Codespaces GPG verification (`All repositories`)**. Use **2-core** by default; switch to **4-core** strictly for `T1-P6a` `k3d` + Argo CD + PLG. Always delete stopped codespaces (`32 GB` block disk rule).
4. **Layer 4 — Track 2 Enterprise Linux & SIEM (`T2-B` & `T2-C` Only):**
   * **`T2-B` Rocky Linux / RHEL:** Enable native Windows **Hyper-V** strictly at `T2-B` for **1 headless CLI Rocky Linux VM** (`1–2 vCPU`, `2 GB RAM`, `15–20 GB` dynamic VHDX — **`wsl --shutdown` mandatory before booting so WSL2 and Hyper-V never compete for RAM**; `SELinux` enforcing + `firewalld` + `OpenSCAP`), paired with ProLUG Killercoda labs, Red Hat Free Interactive Labs, and an ephemeral **Azure for Students** Rocky/AlmaLinux VM backup.
   * **`T2-C` Wazuh Docker 4.x:** Never install locally on 8GB RAM (official Wazuh Docker 4.x requires `4` cores, `8 GB` Docker host RAM, `50 GB` disk). Run strictly on an **ephemeral Azure for Students Linux VM** (`az vm list-skus` pre-check, `Availability Zone = None`, tear down cleanly with `az group delete --name rg-wazuh-ephemeral --yes` **without `--no-wait`**, and verify removal with `az group show`; note **deallocated VMs still consume vCPU quota**).

### 5.2 Official Fallback Matrix (Zero-Stall Continuity)
* **Cloudflare WARP / Local WSL2 Loopback Friction (`T1-P2`):** Pause WARP by default, or route `T1-P2` loopback drills to a 2-core **GitHub Codespace** (`nmap -sT` TCP connect scan if `NET_RAW` is restricted).
* **School-Email Verification Lapse Fallback:** Personal **GitHub Free** (`120` core-hrs/mo, `15 GB-mo`) continues covering Codespaces (using 2-core default + 4-core `k3d` only), paired with **AWS Free Plan**, **Grafana Cloud Always Free**, local `2GB` Hyper-V Rocky Linux in `T2-B`, and TryHackMe/Elastic/Loki in `T2-C`.
* **Zero-RAM Observability Fallback (`T1-P6a`):** Use **Grafana Cloud Always Free** (`10k` series, `50 GB` logs & traces, `14-day` retention) shipping **strictly synthetic logs and metrics**.
* **`T1-P5` / `T1-P6a` Cloud Parity Fallback:** Pivot seamlessly between **AWS Free Plan** (`ap-southeast-1`, AWS OIDC + S3 `use_lockfile = true`) and card-free **Azure for Students** (VNet + PostgreSQL `B1MS` + Key Vault + Workload Identity Federation OIDC + `azurerm` state).
* **`T2-C` Azure 4-vCPU SKU Policy Block:** If `az vm list-skus` shows 4-vCPU/8GB+ VMs blocked across all policy-allowed Azure regions and no free AWS VM is available, pivot the Wazuh slot to free TryHackMe Wazuh/SOC rooms + `Elastic Security (ES|QL)` + `pySigma` / `sigma-cli` + PLG Loki alerting at `$0`.

---

## 6. Track Overview & Swappable-Module Summary

| Block / Module | Domain Focus | Primary Spine | Approved Drop-In / Supplement | Core Deliverable / Gate |
| :--- | :--- | :--- | :--- | :--- |
| **`T1-P0`** | Workbench, Git & OpSec | GitHub Skills (6) + `Learn Git Branching` + Odin *Git Basics* + Pro Git Ch. 1–3 | MS Learn GitHub Foundations Pt 1 *(XP)* | VirtualBox retired, WSL2 NAT, SSH/GPG signing, `RULES_OF_ENGAGEMENT.md` (RA 10175/10173), `main` Ruleset (`0` approvals, no rebase merge, Squash default), PR drill & cleanup |
| **`T1-P1`** | Linux CLI, Bash & Wargames | `pwn.college` *Linux Luminarium* (core modules) + Shotts `TLCL` *(or reading-only `labex.io/linuxjourney`)* + 2–3 `SadServers` + Bandit `0–32` + CyLab | Optional/drop-in badges: `NDG Linux`, `LFS101` *(90d)*, Linux Upskill, Cisco *Intro to Cyber* | `shellcheck` blank-canvas Bash audit script + Bandit (`0–32`, Git `27–31`) + CyLab summary table & 3 flagship reports *(Unlocks Freeze)* |
| **`T1-P2`** | Networking, Security+ & Defense | Cisco *Networking Devices & Initial Config* + Practical Networking + Messer `N10-009` + `SY0-701`/`801` delta + Cisco *Endpoint Sec* + (`5–8` `HTB Tier 0` OR THM) + CyberDefenders/BTLO `.pcap`s | Jeremy's IT Lab Days 1–20 *(instead of Cisco Net Devices)* | 2 Cisco badges + sanitized 3-VLAN `.pkt` (PT UI-scrubbed) + `.pcap` triage + 3 `127.0.0.1` loopback drills |
| **`T1-P3a`** | Python, SQL & Modular FastAPI | Harvard **CS50P** + **CS50 SQL** (Weeks 0–4 incl. Views/CTEs) + full `pgexercises.com` + `fastapi.tiangolo.com/tutorial/` + Corey Schafer 2026 FastAPI | Helsinki MOOC 2026, Cisco PE1&2, Automate 3e + OOP bridge; `LFD121` *(90d)* | Modular `3–5 endpoint / ≤3 table` Secure FastAPI (`pytest`/`gitleaks`), Mermaid DFD/STRIDE, Nginx/TLS failover + `pg_dump` restore + `A01:2025` & `API1:2023` Audit |
| **`T1-P3b`** | Web AppSec & PH Capstone Bridge *(After `T1-P3a`)* | `OverTheWire Natas` (`0–10`) + `18–22` PortSwigger labs + `phpdelusions.net/pdo` + OWASP PHP/SQLi Cheat Sheets | `Snyk Learn PHP` *(Lookup)*; Rana Khalil *(post-struggle)* | `Natas 0–10` + `18–22` PortSwigger notes + `attack-to-defense-map.md` + 1-page XAMPP/PHP/MySQL security mapping + **RA 10173 & `ISO/IEC 25010:2023`** capstone alignment |
| **`T1-P4`** | General IT, AD DS & SOC/KQL | Messer A+ (`220-1201`/`1202`) + Kevtech IT Support + Read-Only PowerShell + MS Applied Skills `APL-1008` (AD DS) + `KC7 Cyber` + `SC-5004` (Defender XDR KQL) + Splunk Free + CyberDefenders 5h trial | John Savill; 13Cubed *(skip flaky UnderTheWire)* | `8–10` ITIL Tier-1 Runbooks + PowerShell scripts + `APL-1008` & `SC-5004` credentials + `KC7`/CyberDefenders SOC triage |
| **`T2-D`** | Modular Data / BI Bridge *(Unlocks right after `T1-P4`)* | M365 Excel Power Query/Pivot (`SQLBI`/Maven/Alex) + `0 MB` Looker Studio + standalone `PBIDesktopSetup.exe` / `.edu` Power BI Service `My workspace` | `BigQuery Sandbox` (`10 GiB`/`60d`/no DML); `DuckDB + Evidence.dev` | Synthetic BI dashboard + documented 8GB LTSC / `Publish to Web` security risk note |
| **`T1-P5`** | Delayed `AWS-First` Cloud & FinOps | `AWS Student Rewards` *(12-mo Skill Builder via SheerID)* + `AWS Educate` + Andrew Brown + Cantrill *Tech Fundamentals* + MS Learn Azure Identity → delayed `AWS Free Plan` deploy week | Card-free Azure for Students (`SC-900` + `AZ-104` paths) | Cloud Quest badge + live HTTPS FastAPI/RDS/IAM/IMDSv2 deploy & FinOps teardown + Cloud DFD/STRIDE Audit |
| **`T1-P6a`** | DevSecOps, GitOps & Observability | `LFS162` + Helsinki Docker + Terraform/OpenTofu + `LFS158` *(or selective Helsinki K8s)* + KodeKloud Free + `k3d` + **Argo CD** + OIDC + Trivy + `Syft`/`Grype DB v6+` + **PLG** *(Prom+Loki+Grafana)* | Flux CD; Grafana Cloud Always Free | `LFS162` (≥70%) + OIDC CI/CD + CycloneDX SBOM / raw KEV-EPSS + `k3d`/Argo CD drift proof + PLG + Chaos Postmortem |
| **`T1-P6b`** | AI / LLM Security | PortSwigger *Web LLM Attacks* (4 labs) + DeepLearning.AI *(video/concept audit)* + `AI-901` study guide + Karpathy + Synthetic Log Gen + Gemini Free + `Promptfoo`/`Garak` | NIST AI RMF / `AI 600-1`; OWASP GenAI 2026 | Synthetic LLM endpoint + throttled `Promptfoo`/`Garak` evals + OWASP GenAI 2026 / NIST AI 600-1 Audit |
| **`T2-A`** | Deep CCNA PT Security *(Track 2)* | Jeremy's IT Lab v1.1 PT Security Labs *(DAI PT simulator bug noted; CML Free exceeds 8GB)* | Keith Barker / DansCourses | Sanitized L2/L3 security `.pkt` suite + ATT&CK guide |
| **`T2-B`** | Enterprise Rocky/RHEL Security *(Track 2)* | Headless `2GB` Hyper-V Rocky (`wsl --shutdown` first) + ProLUG Admin/Security (10 Units) + Red Hat Free Interactive Labs + `OpenSCAP` + Ross Anderson | Azure Rocky/AlmaLinux; Killercoda; Red Hat Dev BYOS | Hardened Rocky/RHEL scripts + `OpenSCAP` report + ProLUG Security portfolio + Ross Anderson notes |
| **`T2-C`** | Automation, Ansible & SIEM *(Track 2)* | ProLUG Automation + **Exclusive Ansible** (KodeKloud/Red Hat Interactive/Geerling) + Ephemeral Azure Wazuh 4.x + `Elastic Security (ES\|QL)` + `pySigma`/`sigma-cli` | TryHackMe / PLG Loki fallback | Idempotent Ansible drift repo + Wazuh / `ES\|QL` + `pySigma` detection report |
| **`T2-E`** | Optional Microsoft Enterprise & IS *(Track 2)* | Azure for Students + MS Learn (`MS-900`/`PL-900`/`PL-300`/`DP-900`/`AZ-104`/`SC-200`) + Applied Skills (`SC-5009`, `AZ-2001`, `AZ-1004`, `AZ-1003`, `DP-603T00`, `PL-7001`/`7002`) + Fabric/Power Platform | Azure DevOps (`1` self-hosted job) | Optional enterprise cloud/BI/automation artifacts & Applied Skills badges |
| **`T2-F`** | Optional Google Cloud & BigQuery *(Track 2)* | GCP Student `200` credits + GDP `GEAR` (`35/mo`) + Arcade + Cloud Shell (`5 GB`) + BigQuery Sandbox + Kaggle SQL + GA4 + `OSV-Scanner`/`SLSA` + SRE Books | Apps Script / AppSheet Free; `GCPSketchnote` | Optional GCP/BigQuery/GA4/SLSA security & data artifacts |

---

## 7. Track 1 — Complete 5-Domain Generalist Core (`T1-P0` → `T1-P6b`)

Progression between every block is governed by its **Exit Gate Checklist**: verify and commit every artifact before unlocking the next block (`T2-D` unlocks immediately once `T1-P4` closes).

---

### Block `T1-P0`: Engineering Workbench, Git/GitHub & OpSec Sprint

* **Primary Pick:**
  * **GitHub Skills** (`learn.github.com/skills`): Complete all 6 interactive repositories — *Introduction to GitHub*, *Communicate using Markdown*, *Introduction to Git*, *Review pull requests*, *Resolve merge conflicts*, and *Code with Codespaces*.
  * **Learn Git Branching** (`learngitbranching.js.org`): Interactive visual branching, rebasing, cherry-pick, and reset drills.
  * **The Odin Project — *Git Basics*** (`theodinproject.com`): Practical CLI commit hygiene and workflow fundamentals.
  * **Pro Git Book** (`git-scm.com/book/en/v2`): Chapters 1–3 as reference manual *(Chapters 4+ stay in Lookup Vault)*.
  * *(Optional Non-Badge XP Record: Microsoft Learn — GitHub Foundations Part 1 of 2.)*
* **Video Supplement (Optional):** **freeCodeCamp / logicBase Labs** — *Git & GitHub Crash Course [2026]* or **TechWorld with Nana** (*Git Explained*).
* **Laptop Workbench, VirtualBox Retirement & Repo Bootstrap:**
  * Follow [`LAPTOP_SETUP_GUIDE.md`](./LAPTOP_SETUP_GUIDE.md):
    * **Pre-Flight Check:** Permanently retire/uninstall **Oracle VirtualBox** if installed and verify **Windows Optional Features** `VirtualMachinePlatform` (WSL2 prerequisite) and Hyper-V readiness (no Hyper-V guest VMs booted in Track 1).
    * Configure password manager + TOTP MFA, claim GitHub Student Developer Pack, set Codespaces `$0` hard budget (`Settings → Billing & Licensing → Budgets and alerts`), `15-min` idle + `2-day` retention + **Codespaces GPG verification (`All repositories`)** + `32 GB` block disk delete discipline.
    * Configure `2GB`-capped NAT WSL2 Ubuntu (`memory=2GB`, `processors=2`, `swap=1GB`, `7zip` installed; pause Cloudflare WARP during active WSL2 sessions; optional WARP-ON `networkingMode=mirrored` documented in Setup Guide), local passphrased Ed25519 SSH key + `ssh-agent` + local SSH commit signing (`allowedSignersFile`).
  * Initialize `generalist-infra-sec-log` with `.gitignore` (blocking `.local-notes/`, `.env`, `*.tfvars`, `*.db`, `*.sqlite3`, `*.pcap*`), `.gitattributes` (LF endings + `*.pkt binary`), `.gitkeep` in all 12 scaffolded dirs, `.local-notes/` (`HANDOFF.md`, `PAID_SUPPLEMENTS.md`, `quarantine-intake.md`, `pcaps/`), and full `RULES_OF_ENGAGEMENT.md` (**RA 10175 `§§ 4(a)(1), 4(a)(2), 5(b), 8` + RA 10173 data-privacy awareness + `127.0.0.1` loopback / host XAMPP `127.0.0.1:8080` + AWS/Microsoft/GCP ROE + MS Applied Skills NDA**).
  * **Empty Remote → Initial Signed Push → `main` Ruleset → PR Settings → Drill & Cleanup:**
    1. Create the empty GitHub remote repository (no auto-README/gitignore) and push the initial signed commit to `main` FIRST.
    2. Enable **`main` Repository Ruleset** (*Require a pull request before merging* with **`0` approvals**, *Restrict deletions*, *Block force pushes*, *Require signed commits*, bypass list empty).
    3. Under **Settings → General → Pull Requests**, **uncheck `Allow rebase merging`** (prevents unsigned Web UI commit replay), use **Squash and merge** as default (*Create a merge commit* optional), and **check `Automatically delete head branches`**.
    4. Execute the scratch-branch PR & merge-conflict drill followed by a quick cleanup PR.
* **Exit Gate Checklist (`T1-P0`):**
  * [ ] GitHub Skills (6 repos), `Learn Git Branching`, Odin *Git Basics*, and Pro Git Ch. 1–3 completed.
  * [ ] VirtualBox retired, `VirtualMachinePlatform`/Hyper-V checked, `2GB` NAT WSL2 + local SSH signing + `ssh-agent` active, Codespaces GPG (`All repositories`) + `$0` budget + `2-day` retention active.
  * [ ] `RULES_OF_ENGAGEMENT.md` (RA 10175, RA 10173, `127.0.0.1`, AWS/MS/GCP ROE, MS NDA), `.gitignore`, `.gitattributes` (LF + `*.pkt binary`), and nested `.local-notes/` configured.
  * [ ] Initial signed push to empty remote `main`, `main` Ruleset active (`Allow rebase merging` unchecked, Squash default, auto-delete branches on), and scratch-branch PR/conflict drill + cleanup PR merged.

---

### Block `T1-P1`: Linux CLI, Production Bash & Defensive Wargames

* **Primary Pick (Systems, CLI & Live Break-Fix):**
  * **`pwn.college` — *Linux Luminarium*** (`pwn.college/dojos`): Complete the **core shell, paths, permissions, processes, and I/O redirection modules** using the built-in `SENSAI` tutor *(remaining challenges move to `optional-stretch/`; offensive binary exploitation / reverse engineering dojos stay strictly quarantined)*.
  * **William Shotts — *The Linux Command Line* (`TLCL`)** (`linuxcommand.org/tlcl.php`) **OR** reading-only **`labex.io/linuxjourney`** *(strictly reading-only — do not purchase or chase LabEx Pro labs)*.
  * **`SadServers`** (`sadservers.com`): Complete **`2–3` free Linux break-fix scenarios** *(note free accounts enforce daily/retry limits — read logs carefully before spending retries)*.
* **Optional / Drop-In Badge Paths (Not Required for Core `7`):**
  * Cisco NetAcad *NDG Linux Essentials*, Linux Foundation `LFS101` (`90-day` window), *Linux Upskill Challenge*, or Cisco *Introduction to Cybersecurity* if you ever want an extra badge. *(Note: **ISC² One Million Certified in Cybersecurity [CC] closed May 20, 2026** and is unavailable.)*
* **Video Supplement (Optional):** **Learn Linux TV** (`@LearnLinuxTV` — systemd, permissions, Bash troubleshooting).
* **Hands-On Wargames & Blank-Canvas Mini-Build #1:**
  * **OverTheWire Bandit** (`Levels 0–32`, ending at `bandit33` login via `ssh bandit0@bandit.labs.overthewire.org -p 2220`): Save passwords strictly in `.local-notes/`. **Levels 27–31** validate Git CLI; Level 32 covers shell escape. Document in a summary table + 3 flagship 3-part methodology reports (`[REDACTED]` flags).
  * **CMU CyLab Security Academy** (General Skills, Forensics, Cryptography, intro Web/AI; enable built-in HTTP proxy under *Challenge Links* if campus Wi-Fi blocks ports; summary table + flagship write-ups).
  * **Blank-Canvas Mini-Build #1 (`projects/01-bash-audit-and-vlans/`):** Write one unguided, production-safe Bash system-audit script (`set -euo pipefail`, exit codes, modular functions, `shellcheck`-clean) reporting disk/memory usage, listening ports (`ss -tulpn`), failed SSH logins, and world-writable files inside WSL2/Codespaces.
* **Exit Gate Checklist (`T1-P1` — Unlocks Milestone-Gated Syllabus Freeze):**
  * [ ] `pwn.college` *Linux Luminarium* core modules + `TLCL` (or reading-only `labex.io/linuxjourney`) + `2–3` free `SadServers` scenarios completed.
  * [ ] `OverTheWire Bandit` Levels `0–32` completed (verified at `bandit33` login) + summary table + 3 flagship 3-part sanitized reports (`[REDACTED]`).
  * [ ] CMU `CyLab` summary table + 3 flagship sanitized write-ups committed (General Skills / Forensics / Crypto).
  * [ ] Blank-canvas Bash system-audit script passing `shellcheck` committed (plus 4-line diagnostic log on any real blocker encountered).
  * [ ] Month-2 non-blocking First-Sunday Spaced Retention Drill habit initialized on calendar.

---

### Block `T1-P2`: Networking, Security+, Endpoint Defense & Benign PCAP Forensics

* **Primary Pick (Networking & Endpoint Security):**
  * **Cisco Networking Academy — *Networking Devices and Initial Configuration*** (free Credly digital badge, IOS CLI & Packet Tracer — **Core Credential #1**) **OR Approved Drop-In:** **Jeremy's IT Lab Days 1–20** (`youtube.com`, paired with Practical Networking).
  * **Practical Networking** (*Subnetting*, *ACLs*, *Practical TLS* — visual OSI Layers 2–6 mastery).
  * **Professor Messer — *CompTIA Network+ (`N10-009`)*** (vendor-neutral Layers 1–4, subnetting, DNS/DHCP, wireless security, RTO/RPO, 7-step methodology).
  * **Professor Messer — *CompTIA Security+ (`SY0-701` + `SY0-801` Delta)***: Use complete `SY0-701` *(note: retires June 11, 2027)* supplemented with `SY0-801` delta updates (or full `SY0-801` once complete). Apply Section 2.4 (`Uni Overlap`) to skip duplicate college theory while keeping all labs.
  * **Cisco Networking Academy — *Endpoint Security*** (free Credly digital badge — **Core Credential #2**).
* **Primary Pick (Defensive Forensics & Bounded Network Drills):**
  * **`5–8` Targeted Free `HTB Academy Tier 0` Modules *OR* `TryHackMe` Free Defensive Rooms:** Choose **one primary defensive platform** for this block to cut context-switching sprawl—either pick strictly `5–8` free (`0`-Cube) `HTB Academy Tier 0` modules out of the `58`-module catalog (networking, Linux/Windows intro, web requests, security fundamentals) **or** complete equivalent free defensive network/endpoint triage rooms on `TryHackMe` (treat the unchosen platform strictly as optional stretch in Section 9.1).
  * **CyberDefenders / BTLO Benign `.pcap` & Plain-Text Log Challenges:** Download **strictly benign `.pcap` captures (saved in `.local-notes/pcaps/`) and plain-text logs**—**zero malware binaries or untrusted disk images on bare-metal Windows**. Save CyberDefenders' 5-hour browser trial for `T1-P4`.
* **Video Supplements (Optional):** **Chris Greer** (*Hands-On Traffic Analysis with Wireshark*) alongside **Practical Networking**.
* **Blank-Canvas Mini-Build #2 & Biweekly Loopback Drills:**
  * **Blank-Canvas 3-VLAN Topology (`projects/01-bash-audit-and-vlans/`):** Design and verify an unguided 3-VLAN segmented network with inter-VLAN routing and basic ACLs in **Cisco Packet Tracer `9.0.1`** *(requires NetAcad/SkillsForAll SSO; **mandatory `.pkt` OpSec warning**: modern `.pkt` files are encrypted binary containers wrapping XML, so clear personal User Profile metadata, topology labels, and device `running-config` strings inside the Packet Tracer UI before saving)*. Commit the sanitized `.pkt` file, Mermaid diagram, and subnet table.
  * **"First Time Seeing My Own Traffic" + Biweekly *"Attacker Eye, Defender Hand"* `127.0.0.1` Loopback Drills** *(run in `2GB` NAT WSL2 with Cloudflare WARP paused; if WARP/mirrored networking causes loopback flakiness, route cleanly to a 2-core GitHub Codespace using `nmap -sT`)*:
    ```bash
    # Step 1 (Attacker Eye — Authorized 127.0.0.1 Only)
    sudo nmap -sV -Pn 127.0.0.1 -p 80,8000,8080
    curl -I http://127.0.0.1:8080

    # Step 2 (Defender Eye — Telemetry Inspection)
    sudo ss -tulpn
    sudo tail -n 30 /var/log/nginx/access.log /var/log/nginx/error.log

    # Step 3 (Defender Hand — Harden & Retest)
    # Trim version banners (e.g., server_tokens off;), tighten headers/allow-lists, re-run nmap/curl to verify.
    ```
  * **MITRE ATT&CK Tagging & Protocol Inspection (`dig` / `openssl s_client`):** Practice DNS lookups (`dig`) and TLS certificate chain inspection (`openssl s_client`), and tag defensive notes with verified `attack.mitre.org` IDs (`T1595`, `T1110`, `T1557.002`, `T1557.003`, `T1053.003`, `T1543.002`, `T1190`, `T1539`, `T1552.005`).
* **Exit Gate Checklist (`T1-P2`):**
  * [ ] Cisco *Networking Devices & Initial Configuration* (or Jeremy's IT Lab Days 1–20 drop-in) + Cisco *Endpoint Security* badges earned; Messer `N10-009` + `SY0-701`/`SY0-801` delta completed.
  * [ ] `5–8` targeted `HTB Academy Tier 0` modules **or** `TryHackMe` free defensive rooms + ≥2 benign `.pcap`/log triage challenges committed (block summary table + `3` flagship 3-part reports: `2` `.pcap`/log triage + `1` defensive platform or loopback hardening report, `[REDACTED]`).
  * [ ] Blank-canvas sanitized 3-VLAN/ACL `.pkt` (User Profile & `running-config` scrubbed in PT UI before saving) + Mermaid diagram + `dig`/`openssl s_client` verification notes committed.
  * [ ] *"First Time Seeing My Own Traffic"* entry + ≥3 *"Attacker Eye, Defender Hand"* `127.0.0.1` loopback drill logs committed.

---

### Block `T1-P3a`: Python, SQL & Modular Secure-by-Design FastAPI

* **Primary Pick (Python, SQL & FastAPI Spine):**
  * **Harvard CS50P (*Introduction to Programming with Python* — Full):** Free via `cs50.harvard.edu/python` (`cs50.dev` cloud workspace; free CS50 Certificate — **Core Credential #3**). Natively covers functions, exceptions, Unit Tests (`assert`), `requests`, regex, and Classes/OOP.
    * *Approved Python Drop-Ins (Pick ONE):* **University of Helsinki *Python Programming MOOC 2026*** (`programming-26.mooc.fi`, Parts 1–14 self-study), **Cisco *Python Essentials 1 & 2*** (PE2 covers OOP), or ***Automate the Boring Stuff with Python* (3rd Ed.) + OOP bridge** (FastAPI Python Types + class tutorial).
  * **Harvard CS50 SQL (*Introduction to Databases with SQL* — Weeks 0–4 Including Views & CTEs):** Cover *Querying*, *Relating*, *Designing*, *Writing*, and *Viewing* (schemas, joins, constraints, indexes, transactions, Views, CTEs; Weeks 5–6 + final project remain in Optional Stretch).
  * **Full `pgexercises.com`:** Complete all PostgreSQL query, join, aggregation, recursive/CTE, and string exercises.
  * **FastAPI Primary Spine:** Official **`fastapi.tiangolo.com/tutorial/`** paired with **Corey Schafer's 2026 19-part Python FastAPI YouTube series** (REST routing, Pydantic validation, SQLAlchemy, JWT auth, protected routes).
  * *(Optional Companion: Linux Foundation `LFD121` — Developing Secure Software, `$0` badge, strict 90-day window.)*
* **Video Supplements (Optional):** **CS50** official lectures and **Hussein Nasser** (PostgreSQL & reverse-proxy internals).
* **Capstone Build, Resilience & Defensive Audit (`projects/02-secure-health-api/` — Run in 2-Core GitHub Codespace):**
  * **Design-Phase Threat Model (Before Coding):** Draw a **Mermaid Data Flow Diagram (DFD)** with explicit trust boundaries and run **OWASP STRIDE** (*Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege*) plus formal risk responses (*Mitigate, Eliminate, Transfer, Accept*).
  * **Capstone Build — Modular `3–5 Endpoint / ≤3 Table` Secure-by-Design API (*Server & Homelab Health Monitor API*):**
    * Stack: FastAPI + PostgreSQL (`SQLite` unit-test fixtures must enable `PRAGMA foreign_keys=ON` or pair with CI PostgreSQL service containers so SQLite does not mask Postgres constraint/FK bugs) via Docker Compose in a 2-core Codespace.
    * Scope stays intentionally modular (**`3–5` REST endpoints, `≤3` relational tables**, no arbitrary line-count caps) so every line stays readable, tested, and auditable.
    * Built **secure-by-design**: parameterized SQL/ORM queries, RBAC and object-level ownership checks (`OWASP Top 10:2025` `A01:2025` IDOR / `OWASP API Security Top 10:2023` `API1:2023` BOLA), hardened security headers/CORS (`A02:2025`), fail-closed error handling (`A10:2025`), JWT/auth tests, and automated `pytest` security regression tests.
  * **Resilience & Infrastructure Bridge:** Front the API with **Nginx** reverse proxy + self-signed TLS (`openssl req -x509`, tested via `curl -k` / `openssl s_client`) in Codespaces, verify **2-instance Nginx load-balancer failover**, and execute a full **PostgreSQL `pg_dump` backup and clean restore drill** with documented RTO/RPO.
  * **Formal Defensive Security & Configuration Audit:** Structured against OWASP WSTG / NIST SP 800-115 categories mapping controls to `OWASP Top 10:2025`, `API1:2023`, and MITRE ATT&CK, plus failover/restore proof.
* **Exit Gate Checklist (`T1-P3a`):**
  * [ ] Primary Python track (*CS50P* free certificate or approved drop-in) + *CS50 SQL* (Weeks 0–4 incl. Views/CTEs) + full `pgexercises.com` + FastAPI primary spine completed.
  * [ ] Modular `3–5 endpoint / ≤3 table` secure-by-design FastAPI + PostgreSQL repo passing `pytest` security tests and `gitleaks`.
  * [ ] Mermaid DFD + STRIDE threat model, Nginx/TLS 2-instance failover proof, and `pg_dump` restore log (RTO/RPO) committed.
  * [ ] Defensive Security & Configuration Audit (`A01:2025` & `API1:2023`) published + 1 adversarial AI critique pass + 4-Point Self-Audit Scorecard checked (Cols 1–3).

---

### Block `T1-P3b`: Web AppSec & PH Capstone Bridge *(Sequenced Strictly After `T1-P3a`)*

* **Primary Pick (Capped Web AppSec & Secure PHP/MySQL Bridge):**
  * **OverTheWire `Natas` (`Levels 0–10` — Hard Stop at Level 10):** PHP server-side source-code auditing warm-up (source inspection, `robots.txt`, headers/cookies, command injection, traversal, auth bypass; saved in `training-gyms/overthewire-natas-0-10/`).
  * **`18–22` PortSwigger Web Security Academy Labs:** Using Burp Suite Community Edition (`training-gyms/portswigger-apprentice/`), complete `18–22` foundational Apprentice/core labs across **Access Control (IDOR/privilege escalation), Authentication, SQL Injection, XSS, SSRF, and CSRF** *(leaving advanced Practitioner BOLA/business-logic/race-condition labs cleanly in Section 9.1 Optional Stretch; watch Rana Khalil walkthroughs strictly post-struggle or after solving)*.
  * **Secure PHP / PDO & Cheat Sheets:** **`phpdelusions.net/pdo`** + **OWASP PHP Configuration & SQL Injection Prevention Cheat Sheets** *(with `Snyk Learn PHP` in Lookup Vault)*.
* **Capstone Bridge Deliverables (`projects/02-secure-health-api/` & `training-gyms/attack-to-defense-map.md`):**
  * **`training-gyms/attack-to-defense-map.md`:** Two-column mapping pairing every `Natas 0–10` and PortSwigger attack primitive observed to concrete defensive controls across *both* FastAPI/PostgreSQL and PHP/MySQL.
  * **1-Page XAMPP / PHP / MySQL Security Mapping:** Map secure patterns from `T1-P3a` (parameterized PDO prepared statements, `password_hash()`, strict session cookie flags, CSRF tokens, HTML output escaping, object-level ownership checks, and `127.0.0.1:8080` local XAMPP listener binding) onto a synthetic/generic PHP/MySQL capstone pattern sheet (**never commit real university team code, student names, or school identifiers to public Git**).
  * **Philippine `RA 10173` & `ISO/IEC 25010:2023` Capstone Audit Alignment:** Document PII/consent/retention controls under **RA 10173 (Data Privacy Act of 2012)** and map non-functional quality evidence across all **9 `ISO/IEC 25010:2023` product quality characteristics** (explicitly covering updated **`Interaction capability`**, **`Safety`**, and **`Security`** alongside Functional Suitability, Performance Efficiency, Compatibility, Reliability, Maintainability, and Flexibility).
* **Exit Gate Checklist (`T1-P3b`):**
  * [ ] `OverTheWire Natas` Levels `0–10` (hard stop at Level 10) + `18–22` PortSwigger Web Security Academy labs (Access Control, Auth, SQLi, XSS, SSRF, CSRF) completed with summary table + 3 flagship 3-part reports (`[REDACTED]`).
  * [ ] `phpdelusions.net/pdo` + OWASP PHP/SQLi Cheat Sheets reviewed and `training-gyms/attack-to-defense-map.md` populated.
  * [ ] 1-page XAMPP/PHP/MySQL security mapping + **RA 10173 & `ISO/IEC 25010:2023`** (9 characteristics) capstone alignment committed.

---

### Block `T1-P4`: General IT, AD DS, Phishing & SOC/KQL *(Unlocks `T2-D` Upon Completion)*

* **Primary Pick (General IT, Windows Diagnostics & Active Directory):**
  * **Professor Messer — *CompTIA A+ Core 1 (`220-1201`) & Core 2 (`220-1202`)*** (core hardware, OS, boot/recovery, networking, and troubleshooting units).
  * **Kevtech IT Support** (practical helpdesk ticketing, AD user/password/GPO workflows, and Tier-1 triage).
  * **`8–10` ITIL-Structured Tier-1 Runbooks & Local Read-Only PowerShell (`projects/03-it-runbooks-ad-soc/`):** Author `8–10` ITIL-aligned incident/service-desk runbooks using a consistent template (*Classification: Incident vs. Service Request · Impact/Urgency → Priority · Diagnostic Commands → Fix / Workaround · Escalation Path*) pairing **non-destructive Windows diagnostics** + **local read-only PowerShell diagnostic scripts** (`Get-WinEvent`, `Get-Service`, `Get-NetTCPConnection`, `Resolve-DnsName`, `sfc`/`DISM` checks — *explicitly skip flaky UnderTheWire*) with **disposable Linux break-fix triage inside a 2-core Codespace**.
  * **Microsoft Applied Skills — *Administer Active Directory Domain Services (`APL-1008`)*** (`0 MB` local RAM, 5 prep modules + free browser-hosted interactive assessment — **Core Credential #4**; complete all 5 modules before launching because Microsoft enforces a **`72-hour` retake cooldown**).
* **Primary Pick (Phishing Triage, Defender XDR & SOC/KQL):**
  * **`KC7 Cyber`** (`kc7cyber.com`): Free gamified KQL threat-hunting + phishing `.eml`/header/breach triage investigations.
  * **Microsoft Applied Skills — `SC-5004` (*Defend against cyberthreats with Microsoft Defender XDR*)**: Free interactive KQL investigation & threat-defense lab + verifiable credential (**Core Credential #5** — replacing retired `SC-5001`; *note Microsoft Sentinel's standalone Azure portal integration retires March 31, 2027*).
  * **Splunk Free Training:** Starter SPL search & field-extraction eLearning for cross-SIEM query literacy.
  * **CyberDefenders 5-Hour Lifetime Browser Trial:** Activate and consume your saved browser trial here for 2–3 cloud SOC investigations.
  * *(Note: Grafana Loki / PLG observability lives cleanly in `T1-P6a`, not `T1-P4`.)*
* **Video Supplements & Windows LTSC Log Notes (Optional):** **John Savill's Technical Training** (*PowerShell Master Class* & *Entra ID*) and **13Cubed** (*Windows Event Log & DFIR* Event IDs `4624`, `7045`, `4104`, `106`). *(Note: Querying the `Security` event log [`4624`] requires **Administrator PowerShell**, and Script Block Logging [`4104`] is typically off by default on clean LTSC—check policy state locally or use `KC7`/13Cubed log sets without compromising host stability.)*
* **Exit Gate Checklist (`T1-P4` — Unlocks `T2-D` Early!):**
  * [ ] Professor Messer A+ (`220-1201`/`1202` core) + Kevtech IT Support completed; `8–10` ITIL Tier-1 Runbooks + local read-only PowerShell diagnostic scripts committed.
  * [ ] Microsoft Applied Skills **`APL-1008` (AD DS)** and **`SC-5004` (Defender XDR KQL)** verified credentials earned (`72h` cooldown respected).
  * [ ] `KC7 Cyber` phishing/KQL triage + Splunk Free modules + CyberDefenders 5h browser trial write-ups committed; Scorecard Column 3 checked (explicit `N/A` on Columns 1, 2, 4).
  * [ ] **`T2-D` (Modular Data/BI Bridge) Unlocked** — available anytime alongside or after Track 1 without blocking `T1-P5`.

---

### Block `T1-P5`: Delayed `AWS-First` Cloud Foundations, VPC & FinOps

* **Step 1 — Card-Free Learning First (Do NOT Create AWS Free Plan Account Yet):**
  * **`AWS Student Rewards`** (`builder.aws.com/student-rewards`): Card-free SheerID `18+` verification (+ Builder profile completion) unlocking a 12-month **AWS Skill Builder** subscription; separate optional **AWS Builder Center community/social badges** (`$10` credit at `7` badges, `+$20` = `$30` total at `14` badges, and `$100` Foundational exam voucher at `21` badges) are **not** interchangeable with hands-on technical architecture labs.
  * **`AWS Educate`** + **AWS Cloud Quest: Cloud Practitioner** (interactive 3D hands-on lab + digital badge — strictly **Core Credential #6**, not satisfied by community badges).
  * **Andrew Brown / freeCodeCamp** (*AWS Certified Cloud Practitioner 2026*) + **Adrian Cantrill free *Tech Fundamentals*** (DNS, NAT, TLS, routing, virtualization fundamentals).
  * **Microsoft Learn — Azure Identity & Entra ID Modules** (identity parity).
* **Step 2 — Delayed AWS Free Plan Activation (Deploy Week Only) + Cloud Build (`projects/04-cloud-vpc-finops/`):**
  * Activate **AWS Free Plan** (`6 months` or up to `$200` credits; requires payment card w/ `$1` temporary hold; `[Verify Live]` at `T1-P5`; default region **`ap-southeast-1` Singapore**) **strictly on deploy week** so zero months expire during passive study. *(AWS Free Plan stops surprise billing by auto-suspending/closing the account at 6 months or `$200` exhaustion with 90-day data retention unless manually upgraded to Paid—and configure an **AWS Budgets `$0.01` zero-spend alert** or **Azure Cost Management alert** before provisioning.)*
  * Draw a Mermaid Cloud VPC/VNet DFD + STRIDE threat model before provisioning.
  * **Primary Deployment (AWS Free Plan, `ap-southeast-1`):** Deploy your modular `3–5 endpoint / ≤3 table` FastAPI app behind `$0` domainless HTTPS (**EC2 `t4g.micro` / `t3.micro` + Nginx behind Amazon CloudFront `*.cloudfront.net` default TLS**, or EC2 + self-signed/`sslip.io` TLS) with:
    * Custom **AWS VPC** (public app/reverse-proxy tier + **private RDS PostgreSQL** subnet across **`≥2` Availability Zones** as required by AWS DB Subnet Groups — zero idle NAT Gateways),
    * Least-privilege **IAM** roles + enforced **IMDSv2** (`T1552.005`),
    * **Secrets Manager** (`$0.40/secret/month` credit draw) & awareness of **public IPv4 `$0.005/hr`** credit draw,
    * Clean teardown checklist: set **`skip_final_snapshot=true`** and **`deletion_protection=false`** on disposable lab RDS instances, and use **`recovery_window_in_days=0`** strictly on non-sensitive lab secrets *(warning: `recovery_window_in_days=0` is **irreversible** immediately upon delete — prevents lingering secret billing or name collisions)*.
  * **Card-Free Parity / Fallback (Azure for Students):** Deploy equivalent **VNet + Azure App Service `F1` / Container Apps (`*.azurewebsites.net` default HTTPS) + PostgreSQL Flexible Server (`B1MS`) + Managed Identity + Key Vault** in a policy-allowed region *(note: **`B2pts v2` is ARM64**, whereas `B1s`/`B2ats v2` are x86_64 — match container/binary arch if spinning compute)*.
  * Execute complete teardown of compute/RDS right after HTTPS verification (`$0` idle spend) and publish your **Cloud VPC/VNet, IAM & FinOps Audit**. *(Cross-block `T1-P6a` bridge: provision only a `$0` remote-state backend [`S3` with `use_lockfile = true` or `azurerm` Storage] + OIDC identity when starting `T1-P6a`; if >6 months pass between `T1-P5` and `T1-P6a`, pivot OIDC CI/CD cleanly to card-free **Azure for Students** `Workload Identity Federation`.)*
* **Exit Gate Checklist (`T1-P5`):**
  * [ ] `AWS Student Rewards` *(12-mo Skill Builder unlock)* + `AWS Educate` + Andrew Brown / Cantrill + MS Learn Azure Identity completed; **Core Credential #6** (*AWS Cloud Quest: Cloud Practitioner*) earned *(optional Builder Center community badge rewards tracked separately under Optional/Vault)*.
  * [ ] Zero-spend budget alert configured; live modular API verified over domainless HTTPS in cloud VPC/VNet (zero NAT Gateway), then cleanly torn down (`skip_final_snapshot=true`, `deletion_protection=false`, `$0` idle spend confirmed).
  * [ ] Cloud Mermaid DFD + STRIDE threat model + VPC/IAM/FinOps Audit committed + 1 adversarial AI critique pass + 4-Point Self-Audit Scorecard checked (Cols 1–3).

---

### Block `T1-P6a`: DevSecOps, Containers, IaC, Kubernetes, GitOps & PLG

*(Note: Ansible moved exclusively to `T2-C`. Grafana Loki moved here from `T1-P4` as part of PLG.)*

* **Primary Pick (DevSecOps, Containers, IaC, Kubernetes, GitOps & Observability):**
  * **Linux Foundation — `LFS162` (*Introduction to DevOps and Site Reliability Engineering*):** `$0`, Credly digital badge requiring **`≥70%`** final exam — **Core Credential #7** — **enroll ONLY upon entering `T1-P6a` (90-day access window)**.
  * **University of Helsinki — *DevOps with Docker* (Parts 1–3, 2-Core Codespace):** Container builds, Compose, and security hardening.
  * **HashiCorp Terraform Tutorials / OpenTofu (`MPL-2.0` drop-in):** Modular HCL (`init/plan/apply/destroy`, remote state locking via S3 `use_lockfile = true` or `azurerm`, `validate`).
  * **Linux Foundation `LFS158` (*Introduction to Kubernetes*, 90-day window, GKE-free) OR Selective Helsinki *DevOps with Kubernetes* (Skip Ch. 4 GKE)** + **KodeKloud Always-Free Crash Courses & Free Labs** (`kodekloud.com/free-labs`).
  * **`k3d` + `Argo CD` Primary (`Flux CD` Drop-In) inside 4-Core Codespace:**
    * *Important `k3d` Memory Warning:* `--agents-memory` / `--servers-memory` only emulate `/proc/meminfo` inside nodes and do **not** enforce strict container memory ceilings; inside `k3d` Docker-in-Docker containers, Kubernetes pod `resources.limits` also depend on unified **`cgroup v2`** support and still do **not** cap `k3s` control-plane overhead — keep manifests minimal (`1` replica) and delete your 4-core codespace right after pushing.
    * Deploy **Argo CD** (`Flux CD` optional drop-in) on `k3d`, manually mutate a Deployment (`kubectl edit`), and verify `OutOfSync` detection + automated self-healing back to Git.
* **Pipeline, Supply-Chain Triage, PLG & Chaos (`projects/05-devsecops-chaos-llm/`):**
  * **GitHub Actions OIDC CI/CD:** Pin all third-party actions to full commit SHAs, run `gitleaks` (git secret-history scanning) + `pytest`, authenticate strictly via **short-lived OIDC** (AWS IAM OIDC or Azure Workload Identity Federation — zero stored static AWS/Azure IAM keys), and run `terraform plan` / `tofu plan` on PRs against a bootstrapped S3/Azure remote-state backend.
  * **Trivy + `Syft` / `Grype DB v6+` Vulnerability Triage:** Run **Trivy** (`--scanners vuln,misconfig`) across IaC and container images (fail CI gate on Critical or CISA KEV findings), generate **CycloneDX SBOMs** with **`Syft`**, and scan with **`Grype DB v6+` (native CISA KEV + FIRST.org EPSS integration)**. Because `Grype DB v6+` defaults to `--sort-by risk` (computing a `0.0–100.0` composite **`RISK`** column blending severity, KEV, and EPSS), run **`grype <target> -o json`** (or override with `--sort-by kev` / `--sort-by epss`) to extract raw **`knownExploited`** (CISA KEV) and **`epss`** fields directly, triaging strictly via `first.org/epss/using-epss` order **(1) Presence/Reachability → (2) CISA KEV override → (3) EPSS 30-day probability → (4) Consequence** — **strictly zero composite `RISK` or `CVSS×EPSS` score laundering**.
  * **PLG Observability (`Prometheus + Loki + Grafana`) / Grafana Cloud Always Free:** Deploy PLG in 4-core Codespace or stream strictly **synthetic** logs & metrics to **Grafana Cloud Always Free** (`10k` series, `50 GB` logs & traces, `14-day` retention) with one dashboard + one alert rule.
  * **Timed Chaos Drill & Blameless Postmortem:** Inject a controlled pod/service failure, diagnose from raw `kubectl logs` + Loki/Prometheus telemetry, recover, write a blameless postmortem, and run an **adversarial AI critique pass** on your Terraform/GitOps/alert manifests.
* **Exit Gate Checklist (`T1-P6a`):**
  * [ ] **`LFS162`** Credly badge (`≥70%` pass) earned; Helsinki Docker + Terraform/OpenTofu + `LFS158`/selective Helsinki K8s + KodeKloud free labs completed.
  * [ ] OIDC CI/CD (pinned SHAs, `gitleaks`, Trivy `--scanners vuln,misconfig`, `Syft` CycloneDX SBOM + `Grype DB v6+` KEV/EPSS triage table, Terraform/OpenTofu PR plan) passing.
  * [ ] `k3d` + Argo CD (or Flux) drift-remediation proof + PLG (`Prometheus + Loki + Grafana` or Grafana Cloud Always Free synthetic telemetry) + Timed Chaos Drill, Blameless Postmortem & AI Critique committed.

---

### Block `T1-P6b`: AI / LLM Security & Track 1 Graduation

*(Note: Cisco Intro to Modern AI and Helsinki Elements of AI were dropped from the primary spine.)*

* **Primary Pick (AI Mechanics, Red Teaming & Evaluation):**
  * **PortSwigger Web Security Academy — *Web LLM Attacks*** (`4` free interactive browser labs: exploiting LLM APIs, indirect prompt injection, insecure output handling, excessive agency).
  * **DeepLearning.AI Short Courses (*Red Teaming LLM Applications*, *Quality and Safety for LLM Applications*):** Strictly **free video/concept audit** *(note: Pro subscription gates interactive notebooks and completion certificates — audit concepts freely, then implement tests locally)*.
  * **Microsoft Learn — `AI-901` Study Guide** *(note: `AI-900` retired June 30, 2026; if your university runs a `$0` `AI-901` voucher cohort, it qualifies anytime under Section 2.3's University Free-Voucher Exemption)*.
  * **Andrej Karpathy — *Deep Dive into LLMs like ChatGPT*** (tokenization, pre/post-training, hallucinations, context limits).
* **Capstone LLM Endpoint, Automated Probes & Audit (`projects/05-devsecops-chaos-llm/`):**
  * **Synthetic Log Generator + Gemini API Free Tier Summarizer:** Generate fake SSH brute-force, Nginx sweep, and poisoned prompt-injection log lines (~40 lines Python) and query **Gemini API Free Tier** with strict JSON schema validation and token/rate limits. **Mandatory Privacy Rule:** Because Gemini Free Tier falls under Google **`Unpaid Services` human-review terms**, transmit **100% synthetic data only** (zero real logs, IPs, or secrets).
  * **CI LLM Security Evaluation (`Promptfoo` or NVIDIA `Garak`):** Run automated prompt-injection/safety probe suites using **`Promptfoo`** (`MIT` license) or **NVIDIA `Garak`** (**strictly trigger CI probes via manual `workflow_dispatch` with throttled concurrency/delays** using scoped `GEMINI_API_KEY` secret — distinct from keyless AWS/Azure OIDC — so commit pushes never exhaust Gemini API Free Tier daily limits).
  * **OWASP GenAI LLM Top 10 (2026) & NIST AI RMF 1.0 / `NIST AI 600-1` Audit:** Audit by exact 2026 risk names (*Prompt Injection*, *Sensitive Information Disclosure*, *Hidden Context Exposure*, *Unbounded Consumption*, *Improper Output Handling*, *Excessive Agency*), cross-checking every LLM claim against raw synthetic logs.
* **Exit Gate Checklist (`T1-P6b` — Track 1 Graduation):**
  * [ ] PortSwigger *Web LLM Attacks* (`4` labs), DeepLearning.AI safety/red-team video audits, MS Learn `AI-901` study guide, and Karpathy *Deep Dive* completed.
  * [ ] Synthetic Log Generator + Gemini Free Tier endpoint + throttled `Promptfoo` / `Garak` CI evaluation committed.
  * [ ] OWASP GenAI LLM Top 10 (2026) & NIST AI RMF / `AI 600-1` Audit committed + 1 adversarial AI critique pass + Full 4-Point Self-Audit Readiness Scorecard completed (all 4 columns checked).

---

## 8. Track 2 — Modular Enterprise, Data & Cloud Depth (`T2-D` post-`T1-P4`; `T2-A`–`T2-F`)

### Module `T2-D`: Modular Data / BI Bridge *(Unlocks Immediately After `T1-P4`)*
* **Runtime (`8GB` LTSC Safe):** Browser (`0 MB` local BI via Looker Studio / `.edu` Power BI Service) + standalone Power BI Desktop.
* **Primary Pick:**
  * **Desktop Excel Power Query & Power Pivot:** Structured data shaping, star-schema modeling, and DAX fundamentals via **SQLBI** (free intro DAX/modeling guides), **Maven Analytics**, and **Alex The Analyst**.
  * **`0 MB` Google Looker Studio:** Build zero-RAM interactive BI dashboards in browser from synthetic CSV/public datasets.
  * **Standalone `PBIDesktopSetup.exe` / MSI + `.edu` Power BI Service `My workspace`:** Build relational reports on synthetic CSV/SQL exports (`<100k` rows) locally via standalone `PBIDesktopSetup.exe` and publish privately to your `.edu` `My workspace` *(if a university IT tenant blocks Power BI cloud publishing, rely cleanly on local Power BI Desktop + Looker Studio / `DuckDB`)*.
    * **8GB LTSC Guardrails:** Run `wsl --shutdown` and close browsers before opening Power BI Desktop; keep datasets `<100k` rows; **disable `Auto date/time`** in Settings to eliminate hidden date-table memory bloat.
    * **Security Warning:** Document **`Publish to Web` public-exposure risk** (creates an unauthenticated public URL searchable/accessible by anyone — strictly prohibited for any non-synthetic or organizational data).
* **Optional Extensions:** **`BigQuery Sandbox`** (`10 GiB` storage, `60-day` table TTL, no DML) and **`DuckDB + Evidence.dev`** (SQL-driven Markdown BI).
* **Exit Gate (`T2-D`):** Synthetic relational Power Query/Power BI + Looker Studio dashboard portfolio + 1-page `8GB` LTSC / `Publish to Web` governance note (`projects/06-track2-enterprise/`).

---

### Module `T2-A`: Deep CCNA Packet Tracer Security Core *(Post-Track 1)*
* **Runtime:** Local Windows **Cisco Packet Tracer `9.0.1`** *(note: **Cisco Modeling Labs [`CML`] Free** exceeds 8GB RAM comfortably — stay on Packet Tracer)*.
* **Primary Pick:** **Jeremy's IT Lab** (free CCNA v1.1 200-301 course + Packet Tracer security labs) — Inter-VLAN routing (ROAS & L3 switching), Extended ACLs, Port Security, **DHCP Snooping** (`T1557.003`), **Dynamic ARP Inspection / DAI** (`T1557.002` — *explicitly document Packet Tracer's known DAI validation simulator bug so real IOS behavior vs simulator quirks stay distinct*), Spanning Tree hardening, and OSPF basics.
* **Approved Drop-In / Video Supplements:** **Keith Barker** or **DansCourses** Packet Tracer playlists.
* **Exit Gate (`T2-A`):** Sanitized CCNA L2/L3 `.pkt` suite (PT UI-scrubbed) + DAI simulator-quirk & ATT&CK guide (`projects/06-track2-enterprise/`).

---

### Module `T2-B`: Enterprise Rocky Linux / RHEL, OpenSCAP & Full ProLUG Security *(Post-Track 1)*
* **Runtime (`8GB` Laptop Safe):** Enable native Windows **Hyper-V** strictly at `T2-B` for **1 headless CLI Rocky Linux 9 VM** (`1–2 vCPU`, `2 GB RAM`, `15–20 GB` dynamic VHDX — **`wsl --shutdown` mandatory before booting so WSL2 and Hyper-V never compete for RAM**; `SELinux` enforcing + `firewalld` active), paired with ProLUG's **Killercoda** labs, **Red Hat Free Interactive Labs** (`redhat.com/en/interactive-labs`), and an ephemeral **Azure for Students** Rocky/AlmaLinux VM backup (optional free Red Hat Developer Subscription BYOS).
* **Primary Pick:**
  * **ProLUG *Linux Admin Course* — Enterprise Units:** LVM & RAID storage, `dnf`/`rpm` patching, `firewalld`, system baselining, **Unit 11 (Monitoring)**, and **Unit 16 (Incident Response)**.
  * **ProLUG *Linux Security Course* — FULL (All 10 Units):** Enterprise Linux security, SELinux policy troubleshooting, PAM/SSH hardening, `auditd` controls, and verification.
  * **`OpenSCAP` Compliance Auditing (`openscap-scanner` + `scap-security-guide`):** Run automated CIS/DISA-style baseline scans (`oscap xccdf eval`) inside the Rocky VM, remediate findings, and re-verify compliance delta.
  * **Ross Anderson — *Security Engineering* (3rd Edition, Free Cambridge PDF):** Foundational chapters on protocols, access control, dependability, and security economics.
* **Exit Gate (`T2-B`):** Hardened Rocky/RHEL baseline scripts + `OpenSCAP` before/after report + ProLUG Security portfolio + Ross Anderson notes (`projects/06-track2-enterprise/`; delete VHDX afterward to reclaim SSD space).

---

### Module `T2-C`: Enterprise Automation, Exclusive Ansible & Ephemeral Cloud SIEM *(Post-Track 1)*
* **Primary Pick:**
  * **ProLUG *Linux Automation Course* (14-Unit Syllabus) + Exclusive Ansible:** Run inside a 2-core Codespace or headless Rocky VM covering Ansible inventories, idempotent roles, automated hardening, drift remediation, and CI/CD—paired with **KodeKloud Free Ansible Labs**, **Red Hat Interactive Ansible Labs**, and **Jeff Geerling** (*Ansible 101* conceptual companion; verify modern YAML syntax against official docs).
  * **Wazuh Docker 4.x Single-Node SIEM (Ephemeral Azure VM Only):** Pre-check `4 vCPU / 8 GB+` SKUs via `az vm list-skus` (`Availability Zone = None`), deploy on Azure for Students (`vm.max_map_count=262144`, dashboard bound to `127.0.0.1` over SSH tunnel), enroll a test agent, write 2 custom detection rules, and **tear down cleanly using `az group delete --name rg-wazuh-ephemeral --yes` (WITHOUT `--no-wait`) followed by `az group show` verification** *(remember: merely deallocating VMs still consumes vCPU quota!)*.
  * **Detection-as-Code & Modern SIEM Literacy (`Elastic Security [ES|QL]` + `pySigma`):** Author vendor-neutral Sigma detection rules with `pySigma`/`sigma-cli` and transpile to `ES|QL`/Splunk/Wazuh queries. Run **`Elastic Security (ES|QL)`** at `$0` either via `curl -fsSL https://elastic.co/start-local | sh` inside a **2-core GitHub Codespace** (`vm.max_map_count=262144` + `ES_JAVA_OPTS="-Xms512m -Xmx512m"`; avoid running 4–8 GB Elastic JVM locally on 8GB Windows) **or** via the **Elastic Cloud `14-day` free trial** activated strictly during `T2-C` detection week.
  * **Automatic `$0` Fallback:** If Azure policy blocks 4-vCPU/8GB+ SKUs across allowed regions, pivot Wazuh runtime to free TryHackMe Wazuh/SOC rooms + `Elastic Security (ES|QL)` (Codespaces `start-local` or 14-day Cloud trial) + `pySigma`/`sigma-cli` + Loki alerting.
* **Exit Gate (`T2-C`):** Idempotent Ansible drift-remediation repo + `pySigma`/`ES|QL` rules + Wazuh detection report (or zero-cost SOC/Loki fallback report) (`projects/06-track2-enterprise/`).

---

### Module `T2-E`: Optional Microsoft Enterprise Cloud, SecOps & IS *(Post-Track 1)*
* **Primary Focus:** Leverage card-free **Azure for Students (`$100`/yr renewable)** and **Microsoft Learn** Free Practice Assessments (`MS-900`, `PL-900`, `PL-300`, `DP-900`, `AZ-104`, `SC-200`) + ***Must Learn KQL***.
* **Active Microsoft Applied Skills:** *Entra ID*, *Azure Networking*, *Azure Monitor (`AZ-1004`)*, *Azure Files & Blob (`AZ-1003`)*, *Defender for Cloud*, **`SC-5009`**, **`AZ-2001`**, *Fabric Lakehouse / Real-Time Intelligence (`DP-603T00`)*, *Power Apps (`PL-7001`)*, and *Power Automate (`PL-7002`)*.
* **Platform & Tooling Notes:** **Power Apps Developer Plan** (free dev environment), **Microsoft Fabric 60-day trial**, **Power Automate Desktop on LTSC** installed via standalone **`Setup.Microsoft.PowerAutomate.exe`**, and **Azure DevOps** (`1` unlimited self-hosted agent job included immediately; request free Microsoft-hosted parallelism via `aka.ms/azpipelines-parallelism-request`, or fall back to running your ephemeral self-hosted agent inside Codespaces/Rocky VM if denied).

---

### Module `T2-F`: Optional Google Cloud, BigQuery & Workspace *(Post-Track 1)*
* **Primary Focus:** **Google Cloud for Students `200` credits** *(1-year **Google Cloud Skills Boost** learning credits, NOT live GCP infrastructure billing; PH eligible)*, **Google Developer Program + GEAR (`35` monthly Google Skills credits)** *(Cloud Innovators legacy)*, **Google Skills Arcade**, **Cloud Shell (`5 GB` persistent `$HOME`)**, **BigQuery Sandbox** (`1 TiB/mo` query, `10 GiB` storage, `60d` TTL, no DML), **Kaggle Learn** (*Intro/Advanced SQL* + `30h/wk` Notebooks), **Google Skillshop GA4 Certification**, **Google Apps Script**, **AppSheet Free**, **Google SRE Books**, **`OSV-Scanner` + `SLSA`**, **`GCPSketchnote`**, **Google Cloud *Intro to Security in the World of AI***, **freeCodeCamp GCP**, and **`@googlecloudtech`**.
* **Mandatory Traps & Sunset Warnings:**
  * GCP's standard `$300` Free Trial requires a payment card, and **GCP Always Free Compute (`e2-micro`) is strictly restricted to US regions (`us-central1`, `us-east1`, `us-west1`)**—deploying in Asia incurs billing.
  * **No free personal Google Workspace Admin console** exists without an owned custom domain and billing card.
  * **Firebase Studio Sunset:** Deprecated/sunsetting across **June 22, 2026** and **March 22, 2027** — do not anchor projects there.

---

## 9. Optional Stretch Track, Lookup Vault & Quarantine Governance

### 9.1 Optional Stretch Modules (`optional-stretch/`)
**Strict Bonus-Energy Rule:** May only be opened *after* shipping at least one Exit-Gate-advancing commit for your active block that week. Optional items never block a phase exit gate.
* **Extended `pwn.college` & Defensive Platform Stretch:** Complete remaining optional **`pwn.college` *Linux Luminarium*** drills (beyond the core shell/paths/permissions/processes/I/O modules) and explore the alternative **`HTB Academy Tier 0` / `TryHackMe`** defensive platform not selected in `T1-P2`.
* **Custom Security Builder Stretch:** Author 2 custom **Nuclei YAML templates** or 1 custom **Nmap NSE / Python `.pcap` triage script** tested strictly on `127.0.0.1`, plus PortSwigger Practitioner labs (BOLA/BFLA, business logic flaws, race conditions via Burp Repeater / Turbo Intruder).
* **Deeper Python & SQL Stretch:** Remaining **CS50 SQL** Weeks 5–6 + final project (free CS50 SQL Certificate) or Cisco *Python Essentials 2*.
* **Optional Linux / IT Badges:** `NDG Linux Essentials`, `LFS101`, Cisco *Intro to Cyber*, or *Linux Upskill Challenge*.
* **Ecosystem Parity Stretch:** Compare **OpenTofu** alongside Terraform HCL, **Flux CD** alongside Argo CD, or **`DuckDB + Evidence.dev`** alongside `T2-D`.

### 9.2 Lookup Reference Vault vs. Strictly Quarantined Resources (`BACKLOG_QUARANTINE.md`)
* **Permitted Lookup Reference Vault (Gap-Checking & Video Directory Only):** Full 2025–2026 YouTube Directory, `roadmap.sh`, `Hamed233/Cybersecurity-Mastery-Roadmap`, `r/ITCareerQuestions` Wiki, `Snyk Learn` (`PHP`), `phpdelusions.net/pdo`, `OWASP Top 10:2025`, `OWASP API Security Top 10:2023`, `OWASP PHP/SQLi Cheat Sheets`, `OWASP WSTG`, `NIST SP 800-115`, `ISO/IEC 25010:2023`, `RA 10173`, `MITRE ATT&CK`, `FIRST.org EPSS` + `CISA KEV`, `OWASP GenAI LLM Top 10 (2026)`, `NIST AI 600-1`, `OpenTofu`, `Flux CD`, and `Pro Git` Ch. 4+.
* **Strictly Quarantined / Retired Resources:** **Oracle VirtualBox** (permanently retired), Cisco *Ethical Hacker*, `GOAD`, `vulnserver.exe`, offensive `pwn.college` binary/RE dojos, local vulnerable VM suites (`Juice Shop`/`DVWA`/`Metasploitable`), `UnderTheWire` (flaky), `LabEx Pro`, `CML Free` (exceeds 8GB), `codelivly.com`, `StratoCyberLab`, **GCP** during Track 1, **retired services/certs** (`GitHub Models`, `SC-5001`, `AI-900`, `ISC² One Million CC` closed May 20, 2026, `Firebase Studio` sunset), paid exam vouchers (except `$0` university free-voucher exemption), and commercial bootcamps.

---

## 10. Two-Tier Repository Architecture

Pin original engineering deliverables at the top of `README.md` while grouping universal training gyms cleanly below. All root filenames use exact ALL-CAPS so relative links resolve cleanly on case-sensitive Linux/WSL2 and GitHub filesystems:

```text
generalist-infra-sec-log/
├── README.md                          # Two-Tier Showcase dashboard, trackers & OSI matrix
├── ROADMAP_SPEC.md                    # This master specification (public root, v6.0)
├── RULES_OF_ENGAGEMENT.md             # RA 10175 / RA 10173 legal boundaries, OpSec & loopback isolation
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
├── training-gyms/                     # TIER 2: Universal Gyms & Capped Offensive Literacy
│   ├── attack-to-defense-map.md       # T1-P3b attack primitives seen vs. FastAPI & PHP/MySQL defensive controls
│   ├── attacker-eye-defender-hand/    # T1-P2 biweekly 127.0.0.1 loopback drill logs + First Traffic post
│   ├── overthewire-bandit/            # T1-P1 summary table + 3 flagship 3-part notes ([REDACTED]; Lv 0-32, Git Lv 27-31)
│   ├── overthewire-natas-0-10/        # T1-P3b sanitized notes (hard stop at Level 10, PHP source auditing)
│   ├── cylab-ctf/                     # T1-P1/P2 CyLab & benign CyberDefenders/BTLO PCAP summary + flagship write-ups
│   └── portswigger-apprentice/        # T1-P3b 18-22 PortSwigger Web Security Academy lab notes (Access/Auth/SQLi/XSS/SSRF/CSRF)
├── optional-stretch/                  # Bonus energy only (Custom Builder, CS50 SQL 5-6, OpenTofu/Flux parity)
└── .local-notes/                      # GITIGNORED (Monthly WSL2 7zip AES-256 backup)
    ├── HANDOFF.md                     # Private master handoff, personal specs, promo dates & evidence ledger
    ├── PAID_SUPPLEMENTS.md            # Private optional paid-course ledger (stays frozen until T1-P0+P1 done)
    ├── quarantine-intake.md           # Private live quarantine intake log (30-second dump & close)
    └── pcaps/                         # Raw benign .pcap files (never committed)
```

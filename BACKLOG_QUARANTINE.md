# BACKLOG_QUARANTINE.md — Anti-Hoarding Vault, YouTube Directory, Deferred Sandboxes & Quarantine Rules

> **Purpose:** Protect your deliverable-gated study rhythm and syllabus freeze from resource hoarding, tutorial hopping, premature cloud/course timer burn, and offensive-security rabbit holes.  
> **Active Blueprint:** [`ROADMAP_SPEC.md`](./ROADMAP_SPEC.md) (`v6.0` — Deliverable- & Module-Gated Two-Track Spiral)  
> **Standing Rule:** Anything not explicitly listed as active inside `ROADMAP_SPEC.md` lives here until its unlock condition is met. *(Live intake rows, personal promo tracking, hardware specs, and private checks live strictly in gitignored `.local-notes/`.)*

---

## 1. Quarantine Intake, Release & Exemption Protocols

### 1.1 The 30-Second Intake Rule (Active During the Freeze)
Whenever you spot an intriguing thread, YouTube playlist, GitHub roadmap, CTF platform, or free course while studying:
1. **Do not sign up, bookmark it in your browser bar, or reorganize your roadmap.**
2. Append one row to **`.local-notes/quarantine-intake.md`** (gitignored private intake log) with the URL, date, and one-line reason it looked interesting.
3. **Close the browser tab immediately** and return to your active Track 1 block (`T1-P0` through `T1-P6b`).

### 1.2 Unlock Conditions (When You May Open Items Here)
* **Lookup Reference Vault & YouTube Directory (Section 2):** Gap-checking, official standards lookup, and targeted conceptual video supplements only—never treat these as extra sequential courses to binge cover-to-cover.
* **Deferred Technical Sandboxes & Timed Windows (Section 3):** Activate strictly upon entering the specific **Trigger Block** listed so 90-day, 6-month, 12-month, and lifetime browser-trial clocks never expire unused.
* **Early Data/BI Unlock (`T2-D`):** Unlocks immediately upon completing **`T1-P4`** (never before) without blocking `T1-P5` or `T1-P6a/b`.
* **Optional Stretch Track (Section 4):** Unlocked strictly on **bonus energy**, *only after* shipping at least one Exit-Gate-advancing commit for your active block that week. Optional items never block a milestone exit gate.
* **Strictly Quarantined Resources (Section 5):** Locked until **BOTH `T1-P0` AND `T1-P1` Exit Gates are complete**, and re-evaluated only under the 1-In, 1-Out Slot Swap Rule (Section 6) or after graduating from Track 1.

### 1.3 Errata, Vendor-Rotation & `$0` University Free-Voucher Exemptions
* **Errata & Vendor-Rotation Exemption (Permitted Anytime):** Fixing broken commands, typos, dead links, file paths, or adapting to upstream vendor lifecycle rotations (such as `SY0-701` → `SY0-801`, `SC-5001` → `SC-5004`, `AI-900` → `AI-901`, updated cloud Free Plan rules, or retired APIs) is explicitly permitted without violating the freeze.
* **`$0` Time-Boxed University Free-Voucher Exemption (Permitted Anytime):** Joining a `$0` university-sponsored certification voucher cohort (such as Microsoft `AI-901`) is permitted anytime without breaking the syllabus freeze, **provided all three criteria are met**:
  1. 100% free voucher eligibility criteria and expiry date are verified upfront before enrolling,
  2. `$0` out-of-pocket spend is preserved (no hidden exam, lab, or retake fees), and
  3. Active `T1-P0` / `T1-P1` weekly Exit-Gate commits continue during `Normal` weeks (subject to Section 2.1 `Exam Floor` `0`-commit pauses).

---

## 2. Permitted Lookup Reference Vault & Curated YouTube Directory

### 2.1 Primary Standards, Docs & Community Indices (Gap-Checking Only)

| Resource | URL / Primary Owner | Permitted Role in Your Workflow | Guardrail |
| :--- | :--- | :--- | :--- |
| **`roadmap.sh`** | `roadmap.sh` (Cybersecurity, DevOps, Linux, Backend, AWS) | Periodic check-off compass to verify no major domain concepts were missed | Never switch your active block order to chase unchecked boxes |
| **`Hamed233/Cybersecurity-Mastery-Roadmap`** | GitHub Community Repo | Post-Track 1 reference index for supplemental reading | Excluded from active Track 1 queue |
| **`r/ITCareerQuestions` Wiki (`index` & `security`)** | Reddit Community Wiki | Industry context & Linux/networking-first baseline check | Reference only; never adopt paid certification ladders |
| **`Snyk Learn` (Incl. `PHP`)** | `learn.snyk.io` | Free interactive secure-coding lookup lessons for `T1-P3a` / `T1-P3b` | Lookup only; do not duplicate PortSwigger labs |
| **`phpdelusions.net/pdo` & OWASP PHP/SQLi Sheets** | `phpdelusions.net` / `cheatsheetseries.owasp.org` | Canonical secure PDO & PHP/MySQL lookup references for `T1-P3b` | Pair directly with `127.0.0.1:8080` XAMPP security mapping |
| **`RA 10173` & `ISO/IEC 25010:2023`** | National Privacy Commission / ISO | Data-privacy compliance & 9-characteristic software quality taxonomy (incl. *Interaction capability*, *Safety*, *Security*) for `T1-P3b` | Reference cleanly in PH capstone audit alignment |
| **`OWASP Top 10:2025`** | `top10.owasp.org/2025/` | Canonical web security reference for `T1-P3a` & `T1-P3b` (`A01:2025` IDOR, `A02:2025`, `A10:2025`) | Cite directly across `T1-P3a/b` Defensive Audits & `attack-to-defense-map.md` |
| **`OWASP API Security Top 10:2023`** | `owasp.org/API-Security/editions/2023/` | Canonical API authorization reference for `T1-P3a` & `T1-P3b` (`API1:2023` BOLA) | Pair accurately alongside `A01:2025` (do not blend lists) |
| **`OWASP WSTG` & `NIST SP 800-115`** | OWASP / NIST | Structural checklists for `T1-P3a/b` Defensive Security & Configuration Audit reporting | Use reporting templates and control categories only |
| **`OWASP Threat Modeling Cheat Sheet`** | `cheatsheetseries.owasp.org` | STRIDE + DFD + 4-Question reference for `T1-P3a` and `T1-P5` pre-build threat models | Keep pre-build threat models concise and focused |
| **`MITRE ATT&CK`** | `attack.mitre.org` | Authoritative lookup dictionary to tag defensive runbooks with verified technique IDs | Never attempt to memorize the full matrix end-to-end |
| **`FIRST.org EPSS`, `CISA KEV` & `Syft`/`Grype DB v6+`** | `first.org/epss/using-epss` / `cisa.gov` / Anchore | Primary `T1-P6a` vulnerability triage (*Presence/Reachability → KEV override → EPSS → Consequence*; zero CVSS×EPSS score laundering) | Use `Syft` CycloneDX + `Grype DB v6+` native KEV/EPSS feeds |
| **`OWASP GenAI LLM Top 10 (2026)` & `NIST AI 600-1`** | `genai.owasp.org` / `nvlpubs.nist.gov` | Primary audit checklists for `T1-P6b` synthetic-log LLM endpoint & `Promptfoo`/`Garak` evals | Audit by exact 2026 risk name + raw-log checks |
| **`OpenTofu` (MPL-2.0 IaC Reference)** | `opentofu.org` | Linux Foundation open-source drop-in alternative to Terraform (`BSL 1.1`) during `T1-P6a` | Pick Terraform or OpenTofu at `T1-P6a` entry; compare in Stretch |
| **`Flux CD` (Apache 2.0 GitOps Reference)** | `fluxcd.io` | CNCF Graduated CLI/CRD-first pull GitOps drop-in alternative to **Argo CD** primary in `T1-P6a` | Argo CD is primary; Flux is drop-in or Stretch comparison |
| **`Pro Git` Book (Ch. 4+)** | `git-scm.com/book/en/v2` | Lookup manual for advanced Git workflows (interactive rebase, bisect, submodules) after `T1-P0` | Chapters 1–3 only during `T1-P0` |
| **Security News & Free Webcasts** | *Krebs on Security*, *Dark Reading*, SANS / BHIS free webcasts, local *BSides* | Optional passive industry awareness outside core lab blocks | Never substitute passive news reading for hands-on commits |

### 2.2 Curated 2025–2026 YouTube Reference Directory (Multi-Channel Supplements)

> **Active-Watching Guardrail:** Videos clarify dense concepts or offer a second explanation; they never replace hands-on labs or blank-canvas builds. **Never watch lab walkthrough channels (such as PortSwigger breakdowns) before finishing the lab or hitting your 30-minute independent struggle timer.**

| Domain / Sub-Domain | Mapped Block(s) | Channel & Recommended Playlist / Series | Best Use Case & Guardrail |
| :--- | :---: | :--- | :--- |
| **Git & GitHub** | `T1-P0` | **freeCodeCamp / logicBase Labs** (*Git & GitHub Crash Course [2026]*); **TechWorld with Nana** (*Git Explained*); **GitHub Official** (*Beginner's Guide 2026*) | Quick visual refresher on branching, merge conflicts, rebase, and PRs alongside GitHub Skills & `Learn Git Branching` |
| **Linux Admin & Bash** | `T1-P1`, `T2-B` | **Learn Linux TV** (`@LearnLinuxTV`) | Practical sysadmin troubleshooting, systemd, Rocky/RHEL, and Bash administration |
| **Networking, Subnetting, ACLs & TLS** | `T1-P2`, `T2-A` | **Practical Networking** (`@PracticalNetworking` — *Subnetting*, *ACLs*, *Practical TLS*); **Jeremy's IT Lab** (*Free CCNA v1.1 200-301*, Days 1–20 drop-in & full `T2-A`); backups: **Keith Barker**, **DansCourses** | Visual first-principles breakdowns of OSI Layers 2–6 and IOS CLI alongside Packet Tracer |
| **Packet Analysis (Wireshark)** | `T1-P2`, `T1-P4` | **Chris Greer** (*Hands-On Traffic Analysis with Wireshark*) | TCP handshake, retransmissions, and benign `.pcap` triage for CyberDefenders / CyLab |
| **Security+ & General IT (A+ / Helpdesk)** | `T1-P2`, `T1-P4` | **Professor Messer** (`@professormesser` — *Network+ `N10-009`*, *Security+ `SY0-701` + `SY0-801` delta*, *A+ `220-1201`/`1202`*); **Kevtech IT Support** | Vendor-neutral exam foundations paired with real Tier-1 helpdesk & AD ticketing workflows |
| **PowerShell, Windows & Entra ID** | `T1-P4`, `T1-P5`, `T2-E` | **John Savill's Technical Training** (`@NTFAQGuy` — *PowerShell Master Class*, *Entra ID*, *AZ-900/104/500*, *SC-100/300*) | Deep Microsoft infrastructure explanations alongside MS Learn / `APL-1008` / `SC-5004` |
| **Windows Event Logs & DFIR** | `T1-P4`, `T2-C` | **13Cubed** (`youtube.com/13cubed` — Windows Event Log & DFIR series) | High-signal Windows Event IDs (`4624`, `7045`, `4104`, `106`, RDP) for runbooks and SIEM rules |
| **Web AppSec (PortSwigger)** | `T1-P3b` | **Rana Khalil** (`@RanaKhalil101` — PortSwigger lab breakdowns) | **Post-struggle only:** watch strictly after solving a lab or hitting the 30-minute timer |
| **Python, SQL & FastAPI Backend** | `T1-P3a` | **CS50** (`@cs50` official lectures); **Corey Schafer** (`@coreyms` — 2026 *Python FastAPI* 19-part series — **Primary Spine**); **Hussein Nasser** (PostgreSQL & reverse-proxy internals) | Core FastAPI REST/SQLAlchemy/JWT/auth build spine + deep database internals |
| **Data / BI Bridge (`T2-D`)** | `T2-D` | **SQLBI** (free DAX/Power Pivot modeling), **Maven Analytics**, **Alex The Analyst** | Power Query, star schemas, and Power BI/Looker visualization workflows post-`T1-P4` |
| **AWS, Azure & GCP Cloud** | `T1-P5`, `T2-E`, `T2-F` | **freeCodeCamp / Andrew Brown** (*AWS CCP 2026*); **Adrian Cantrill** (free *Tech Fundamentals*); **John Savill** (*AZ-104/500*); **freeCodeCamp GCP** & **`@googlecloudtech`** | Card-free cloud foundations before activating paid-card AWS Free Plan deploy week |
| **Docker, Terraform, Ansible, K8s & GitOps** | `T1-P6a`, `T2-C` | **DevOps Directive** (Terraform, GitHub Actions, K8s); **DevOps Toolkit / Viktor Farcic** (Argo CD GitOps); **That DevOps Guy** (Flux CD & K8s security); **TechWorld with Nana**; **Anton Putra**; **Jeff Geerling** (*Ansible 101* in **`T2-C` only**) | Use Jeff Geerling strictly in `T2-C` alongside modern Ansible YAML docs |
| **AI / LLM Mechanics & Security** | `T1-P6b` | **Andrej Karpathy** (*Deep Dive into LLMs*); **3Blue1Brown** (*Transformers*); **StatQuest with Josh Starmer** | Technical intuition behind tokenization, hallucinations, and prompt injection before auditing Gemini/LLM endpoints |

---

## 3. Deferred Technical Sandboxes & Timed Access Windows

All mandatory sandboxes and quotas below are **`$0`**. Activate each timed platform strictly at its trigger block so access clocks never expire before you need them.

### 3.1 Activate at Launch (`T1-P0`)

| Platform / Sandbox | Verified Free Scope | Operational Guardrail |
| :--- | :--- | :--- |
| **GitHub Student Developer Pack & GitHub Codespaces** | Free **GitHub Pro** (Repository Rulesets on **private** repos; GitHub Free already supports public-repo Rulesets) + **180 core-hours/month & 20 GB-month storage** on Codespaces (`120` core-hrs/mo & `15 GB-month` on personal GitHub Free if verification is pending or lapses) | Set hard **`$0` budget** at **`Settings → Billing & Licensing → Budgets and alerts`**, **Idle Timeout = 15 min**, **Retention = 2 days**, **Codespaces GPG verification = All repositories** (covers both your repo and `cs50.dev`; do not sync conflicting `~/.gitconfig` signing keys), use **default Linux image**, default to **2-core** (`4-core` strictly for `T1-P6a` `k3d` + Argo CD + PLG). **Critical Storage Warning:** Both `cs50.dev` and GitHub Codespaces meter a **`32 GB` allocated block disk** continuously while stopped against your `20 GB-mo` (`15 GB-mo` Free) cap (two stopped codespaces kept 7 days burn `14.93 GB-mo`)—always **delete stopped codespaces** via `https://github.com/codespaces` / `cs50.dev/codespaces` immediately after pushing commits. |

### 3.2 Strictly Deferred Sandboxes & Timed Windows (Do NOT Activate Early)

| Platform / Sandbox | Trigger Block | Why It Must Stay Locked Until Trigger | `$0` Safety & Operational Guardrail |
| :--- | :---: | :--- | :--- |
| **Linux Foundation `LFS101`** *(Optional Drop-In)* | **`T1-P1`** | Enforces a strict **90-day enrollment access window** for its free digital badge | Enroll *only* in `T1-P1` if choosing optional `LFS101` alongside `pwn.college` *Linux Luminarium*. |
| **Linux Foundation `LFD121`** *(Optional Companion)* | **`T1-P3a`** | Enforces a strict **90-day enrollment access window** for its free digital badge | Enroll *only* during `T1-P3a` if adding secure-software design labs alongside FastAPI. |
| **CyberDefenders 5-Hour Browser Trial** | **`T1-P4`** | Caps free accounts at **5 lifetime hours total** of cloud browser machines | In `T1-P2`, use only free downloadable **benign `.pcap` and plain-text log** challenges (stored in `.local-notes/pcaps/`; **zero malware binaries on host**); save the 5-hour browser trial strictly for `T1-P4`. |
| **Grafana Cloud Always Free** | **`T1-P6a`** *(Zero-RAM Fallback)* | Zero-cost, card-free managed observability (`10k` metrics series, `50 GB` logs & traces, `14-day` retention) | `$0`, **no credit card required**. Ship **strictly synthetic logs and metrics** only. |
| **`AWS Student Rewards`** *(Unlock First)* & **`AWS Free Plan`** *(Deploy Week Only)* | **`T1-P5`** | `AWS Student Rewards` (SheerID `18+` + Builder profile, card-free: 12-mo Skill Builder; separate optional Builder Center social/community badges unlock `$10` at `7` badges, `+$20` = `$30` at `14`, and `$100` Foundational voucher at `21`) vs. `AWS Free Plan` (**6-month** clock or up to **`$200` credits** starts at account creation; **auto-suspends with 90-day data retention rather than charging your card unless manually upgraded to Paid**) | Unlock `AWS Student Rewards` + `AWS Educate` first for card-free Skill Builder study (**do not substitute Builder Center social/community badges for Core Credential #6 *AWS Cloud Quest***); create `AWS Free Plan` account (requires card w/ `$1` temporary hold; `[Verify Live]`) **strictly on deploy week** (`ap-southeast-1`) and set an **AWS Budgets `$0.01` zero-spend alert** first. Set `skip_final_snapshot=true`, `deletion_protection=false`, use `≥2` AZs for RDS subnet group, note Secrets Manager (`$0.40/secret/mo`, `recovery_window_in_days=0` is irreversible) & public IPv4 (`$0.005/hr`) draw credits, zero NAT Gateways (`~$0.045/hr`+), and tear down compute/RDS immediately (if >6 months pass before `T1-P6a`, pivot OIDC CI/CD to **Azure for Students**). |
| **Azure for Students** | **`T1-P5`** *(Fallback)* or **`T2-B` / `T2-C` / `T2-E`** | `12-month` `$100` credit + `750 hrs/mo` Azure DB for PostgreSQL Flexible Server (`B1MS`) + `750 hrs/mo` each of `B1s`, `B2pts v2`, `B2ats v2`; **renews annually** while enrolled | **No credit card required.** Note **`B2pts v2` is ARM64** (unlike x86 `B1s`/`B2ats v2`). Wazuh draws on `$100` credit; pre-check `az vm list-skus` (`AZ = None`), tear down via `az group delete --yes` **without `--no-wait`** + verify with `az group show` (deallocated VMs still consume vCPU quota). |
| **Linux Foundation `LFS162` & `LFS158`** | **`T1-P6a`** | Strict **90-day enrollment access window** (`LFS162` requires **`≥70%`** final exam) | Enroll *only* in the week you begin `T1-P6a` (`LFS158` is GKE-free K8s drop-in). |
| **Elastic Cloud Free Trial *(or Codespaces `start-local`)*** | **`T2-C`** | Elastic Cloud free tier is strictly a **14-day timed trial**, while local Docker Elastic recommends `4–8 GB` RAM | Never start Elastic Cloud early; activate strictly on `T2-C` detection week (or run `elastic.co/start-local` inside a `2-core` Codespace with `ES_JAVA_OPTS="-Xms512m -Xmx512m"`). |
| **Red Hat Developer Subscription & Free Interactive Labs** | **`T2-B` / `T2-C`** | BYOS entitlement for up to `16` self-supported RHEL nodes + browser RHEL/Ansible labs (`redhat.com/en/interactive-labs`) | Primary `T2-B` uses free **Rocky Linux** inside `2GB` Hyper-V (`wsl --shutdown` first) + `OpenSCAP` + Killercoda + Red Hat Free Interactive Labs; activate RHEL BYOS only if desired. |
| **Power Apps Dev Plan & Microsoft Fabric 60-Day Trial** | **`T2-E`** | Time-boxed Microsoft Fabric `60-day` workspace trial | Never activate Fabric trial before entering `T2-E`. |
| **GCP Student `200` Credits, GDP `GEAR` (`35/mo`) & GCP `$300`/Always Free** | **Post-Track 1 (`T2-D` / `T2-F`)** | Splitting across 3 IAM models hurts Track 1; `Google Cloud for Students 200` = **1-year Skills Boost learning credits (NOT live GCP billing)**; GCP's `$300` Free Trial requires a card and Always Free `e2-micro` is **strictly US-only** (`us-central1`, `us-east1`, `us-west1`) | Keep Track 1 on AWS + Azure (`BigQuery Sandbox` `10 GiB`/`60d`/no DML optional in `T2-D`); use card-free **Google Cloud for Students `200` learning credits** & **GDP + GEAR (`35/mo`)** in `T2-F` post-Track 1. |
| **DataCamp / JetBrains Student Pack** | **Optional (`T1-P3a`+)** | Short trial windows burn quickly | Check Student Pack terms live only if supplemental drills or JetBrains IDEs are desired. |

---

## 4. Optional Stretch Track (`optional-stretch/` — Bonus Energy Only)

> **Bonus-Energy Gate Rule:** Never open an item in this section until after shipping at least one Exit-Gate-advancing commit for your active block that week. None of these items block a phase exit gate.

| Stretch Item | Best Fit Block | Exact Scope & Safety Rule | Why It Is Optional |
| :--- | :---: | :--- | :--- |
| **Custom Security Builder Artifacts** | `T1-P2` / `T1-P3a` / `T1-P6a` | Author **2 custom Nuclei YAML templates** OR **1 custom Nmap NSE / Python `.pcap` triage script**, tested strictly against `127.0.0.1` | High-signal builder portfolio extra without inflating mandatory exit gates |
| **Thinner-Competition PortSwigger Practitioner Labs** | `T1-P3b` | Targeted Practitioner labs covering **API Access Control (`API1:2023` BOLA/BFLA)**, **Business Logic Flaws**, and **Race Conditions** using Burp Repeater / Turbo Intruder | Builds deeper AppSec intuition beyond the core `18–22` labs |
| **Deeper Python & SQL** | Post-`T1-P3a` or Track 2 | Complete remaining **Harvard CS50 SQL** Weeks 5–6 + final project (free CS50 SQL Certificate), or Cisco *Python Essentials 2* | Adds deeper SQL optimization/scaling without slowing Track 1 |
| **Optional Linux, Defensive & IT Stretch** | `T1-P1` / `T1-P2` / `T1-P4` | Remaining `pwn.college` *Linux Luminarium* drills, unchosen `HTB Academy Tier 0` / `TryHackMe` platform, Cisco *NDG Linux Essentials*, `LFS101`, Cisco *Intro to Cyber*, *Linux Upskill Challenge*, or Cisco IT Trio | Core `Luminarium` modules + `SadServers` + 1 primary `T1-P2` defensive platform + Messer A+/Kevtech already cover core skills |
| **IaC, GitOps & BI Parity** | `T1-P6a` / `T2-D` | Compare **OpenTofu** alongside Terraform HCL, **Flux CD** alongside Argo CD, or **`DuckDB + Evidence.dev`** in `T2-D` | Sharpens ecosystem fluency without adding mandatory scope |
| **Cisco *Subnetting Mastery* / *CCST Networking*** | `T1-P2` / `T2-A` | Targeted Cisco NetAcad supplemental drills on IPv4/IPv6 CIDR and Cisco IOS CLI | Pull only if subnetting or routing tables feel shaky |

---

## 5. Strictly Quarantined & Retired Resources (Excluded From Active Spine)

Every item below was intentionally audited and removed from your active queue to protect your `$0` defensive-generalist focus, your 8GB hardware limits, and your host OS safety.

### 5.1 Hardware-Conflicting, Flaky & Host-Unsafe Items
* **Oracle VirtualBox (Permanently Retired):** Removed at `T1-P0` pre-flight check to prevent Type-2 hypervisor/VirtualMachinePlatform conflicts on 8GB Windows 11. Replaced by native `2GB` WSL2 Ubuntu (Track 1) and native Hyper-V (`T2-B` only, `wsl --shutdown` first).
* **Downloadable Malware Binaries & Untrusted Disk Images on Host Windows OS:** Strictly prohibited on bare-metal Windows during Track 1 (stick strictly to benign `.pcap` captures in `.local-notes/pcaps/` and plain-text logs).
* **`GOAD` (Game of Active Directory):** Exceeds 8GB RAM. Replaced in `T1-P4` by zero-RAM **Microsoft Applied Skills: `APL-1008` (AD DS)**.
* **Cisco Modeling Labs (`CML Free`):** Exceeds 8GB RAM comfortably. Keep `T2-A` on Cisco Packet Tracer `9.0.1`.
* **Flaky / Dated CTFs & Offensive-Heavy Tracks:** **UnderTheWire** (skipped in `T1-P4` due to frequent connectivity/flakiness; replaced by local read-only PowerShell diagnostic scripts), **Cisco *Ethical Hacker***, **`vulnserver.exe`**, **offensive `pwn.college` binary/RE dojos** *(only Linux Luminarium is in `T1-P1`)*, local **OWASP Juice Shop / DVWA / Mutillidae II / WebGoat / Metasploitable2/3**, and large-scale **Bug Bounty Recon (`Amass`/`subfinder`/`ffuf`)**.

### 5.2 Duplicate, Retired, Sunsetted or Paid-Gated Courses & Services
* **Retired / Closed Services & Exams (Do Not Target):**
  * **GitHub Models** (retired July 30, 2026 — replaced in `T1-P6b` by Gemini API Free Tier with synthetic logs).
  * **Microsoft `SC-5001`** (retired — replaced in `T1-P4` by **`SC-5004`** *Defend against cyberthreats with Microsoft Defender XDR*).
  * **Microsoft `AI-900`** (retired June 30, 2026 — replaced by **`AI-901`**).
  * **ISC² One Million Certified in Cybersecurity (`CC`)** (closed May 20, 2026 — unavailable free).
  * **Microsoft Sentinel Azure Portal Integration** (retiring March 31, 2027 — focus on Defender XDR / unified portal & KQL).
  * **CompTIA `SY0-701`** (retires June 11, 2027 — pair with `SY0-801` delta).
  * **Firebase Studio** (deprecation/sunset milestones June 22, 2026 and March 22, 2027 — excluded from `T2-F`).
* **Dropped / Paid-Gated Content:** **Cisco *Introduction to Modern AI*** & **Helsinki *Elements of AI*** (dropped from `T1-P6b` primary spine; *Building AI* paid cert excluded), **LabEx Pro labs** (paid — use `labex.io/linuxjourney` reading-only or Shotts `TLCL`), **DeepLearning.AI Pro interactive notebooks/certs** (free video/concept audit only), **Helsinki *DevOps with Kubernetes* Ch. 4 (GKE)**, **`codelivly.com`**, **dated Reddit lists** (`Cybrary`, `CyberSecLabs`, `Try2Hack`, `Vulnmachines`, `RangeForce`, `HackXpert`, `Root Me`, `echoCTF`), **`StratoCyberLab`**, **`LetsDefend` free tier / `Cisco CyberOps`**, **no free personal Google Workspace Admin console without owned domain + card**, and **GCP during Track 1**.

### 5.3 Paid Certifications, Bootcamps & Vendor-Centric Traps
* **Paid Exam Vouchers (Excluded Under `$0` Policy Unless Covered by University Free-Voucher Exemption):** CompTIA `A+`, `Network+`, `Security+`, `PenTest+`, `RHCSA`, `CCNA`, `eJPT`, `CEH`, `CPENT`, `PNPT`, `OSCP`/`PEN-200`, `SC-200`, `SC-300`, `BTL1`, `SAL1`, `ISO 27001 Lead Auditor`, `AWS Security Specialty`, and PortSwigger `BSCP`. *Rule:* Study the free syllabi; never buy vouchers out of pocket. Only 100% free university cohort vouchers verified upfront under Section 1.3 (`AI-901`, etc.) are exempt.
* **Vendor-Locked UI Courses & Commercial Bootcamps:** Avoid proprietary GUI-only upsells, `KnowBe4`/`Wizer` enterprise suites, and paid bootcamps.

---

## 6. Post-Freeze Review Gate

Do not expand scope in `ROADMAP_SPEC.md` until **BOTH `T1-P0` AND `T1-P1` Exit Gates are complete** *(concrete errata, upstream vendor rotations, and verified `$0` time-boxed university free-voucher cohorts remain exempt under Section 1.3)*. At your post-freeze review, apply a strict **1-In, 1-Out Slot Swap Rule**:
1. Review entries accumulated privately inside **`.local-notes/quarantine-intake.md`**.
2. Promote a quarantined resource into active study **only** by replacing an equivalent domain slot in `ROADMAP_SPEC.md`—never by stacking parallel courses onto Track 1.
3. Mark rejected items with a one-line reason inside `.local-notes/quarantine-intake.md` so you never re-evaluate the same link twice.

---

## 7. Private Quarantine Intake Location

> **Clean Public Repo Rule:** The live quarantine intake table lives strictly inside gitignored **`.local-notes/quarantine-intake.md`** (outside public Git and backed up monthly via WSL2 `7zip`) so ad-hoc URL dumps, personal notes, and `$0` university voucher checks never clutter public commits.

Every row appended to `.local-notes/quarantine-intake.md` captures:
`Date Added (PHT)` | `Resource Name & URL` | `Domain` | `Why It Looked Tempting (1 Line)` | `Review Status` (`🔒 Quarantined` / `🎓 Uni Voucher Exempt?` / `❌ Rejected` / `🔄 Swapped In`).

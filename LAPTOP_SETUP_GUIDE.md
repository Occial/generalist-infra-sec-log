# LAPTOP_SETUP_GUIDE.md — Single 8GB Windows LTSC Laptop, WSL2, Codespaces & Track 2 Runbook

> **Target Hardware Profile:** Single `8GB RAM` Windows 11 Laptop (including Store-less / IoT Enterprise LTSC builds)  
> **Architecture Alignment:** [`ROADMAP_SPEC.md`](./ROADMAP_SPEC.md) (`v6.0` — Deliverable- & Module-Gated Two-Track Spiral)  
> **Core Principle:** Browser & Native SSH First → Lightweight Local Tools + `2GB` NAT WSL2 (VirtualBox Retired, Zero Docker Desktop) → GitHub Codespaces (`2-core`/`4-core`) → Track 2 Headless Hyper-V (`wsl --shutdown` first) & Ephemeral Cloud VMs  
> **Resource Note:** Exact RAM footprints on your specific machine remain unmeasured until you record them in Section 9.2 during Week 1. Keep Track 1 strictly free of Docker Desktop, Oracle VirtualBox, and local Hyper-V guest VMs.

---

## 1. Four-Layer Single-Laptop Execution Topology

Running Docker Desktop, Type-2 hypervisors like VirtualBox, or concurrent local VMs on an 8GB Windows laptop causes constant memory swapping. Split every workload cleanly across four lightweight layers:

```text
[8GB RAM Windows 11 LTSC Laptop — Single Machine]
 ├── Layer 1 (Browser & Native PowerShell SSH — 0 MB Extra VM Load):
 │    ├── pwn.college Linux Luminarium (core modules + SENSAI) & SadServers
 │    ├── Harvard cs50.dev (CS50P & CS50 SQL cloud workspace)
 │    ├── OverTheWire Bandit (native ssh :2220) & Natas 0–10 (browser)
 │    ├── CMU CyLab Security Academy (browser + built-in HTTP proxy)
 │    ├── PortSwigger Web Security Academy & HTB Academy Tier 0 (or TryHackMe)
 │    ├── KC7 Cyber & MS Applied Skills (APL-1008 AD DS & SC-5004 Defender XDR)
 │    ├── CyberDefenders 5-Hour Lifetime Browser Trial (saved for T1-P4)
 │    ├── KodeKloud Free Labs, Red Hat Free Interactive Labs & Looker Studio
 │    └── AWS Student Rewards/Free Plan, Azure for Students, Grafana Cloud & GCP Consoles
 │
 ├── Layer 2 (Lightweight Native Windows Tools + 2GB NAT WSL2 — VirtualBox Retired):
 │    ├── T1-P0 Pre-Flight: Retire Oracle VirtualBox permanently; verify VirtualMachinePlatform/Hyper-V
 │    ├── Native Windows: Git for Windows (LF), VS Code, PowerShell & Event Viewer
 │    ├── Deferred Native Tools (Run Solo): Packet Tracer 9.0.1 (T1-P2/T2-A), Burp Community (T1-P3b),
 │    │    Wireshark (benign .pcap only), standalone PBIDesktopSetup.exe (T2-D),
 │    │    optional host XAMPP strictly bound to 127.0.0.1:8080 (PHP/MySQL capstone)
 │    └── 2GB NAT WSL2 Ubuntu (ZERO Docker Desktop; pause Cloudflare WARP during labs; 7zip):
 │         └── Day-1 repo bootstrap, SSH signing, offline Bash/shellcheck, T1-P2 127.0.0.1 drills
 │
 ├── Layer 3 (GitHub Codespaces — Primary Linux & Container Engine — $0):
 │    ├── Default Linux Image ONLY (180 core-hrs/mo & 20 GB-mo Student Pack; 120 hrs & 15 GB-mo Free)
 │    ├── 32 GB allocated block disk meters continuously while stopped -> DELETE stopped codespaces!
 │    ├── Native Codespaces GPG Verification (All repositories — covers repo + cs50.dev)
 │    ├── 2-Core Default: T1-P3a FastAPI/Postgres/Nginx, T1-P4 Linux break-fix,
 │    │    T1-P6a Docker/Trivy/Syft+Grype/Terraform/OpenTofu, T2-C ProLUG Automation/pySigma
 │    └── 4-Core Strictly For: T1-P6a k3d + Argo CD/Flux + PLG (Prometheus + Loki + Grafana)
 │
 └── Layer 4 (Track 2 Heavy Labs ONLY — T2-B & T2-C):
      ├── T2-B (Rocky Linux / OpenSCAP / ProLUG Security): Native Hyper-V 1 headless CLI Rocky 9 VM
      │    (1–2 vCPU, 2 GB RAM, 15–20 GB dynamic VHDX; run `wsl --shutdown` first to free RAM)
      │    + ProLUG Killercoda + Red Hat Free Interactive Labs + Azure Rocky/AlmaLinux backup
      └── T2-C (Wazuh Docker 4.x SIEM): Ephemeral Azure for Students Linux VM ONLY
           (az vm list-skus pre-check, AZ=None, delete via `az group delete --yes` WITHOUT --no-wait
            + verify via `az group show`; automatic $0 pivot to TryHackMe / ES|QL + pySigma / Loki)
```

### The 5-Second Placement Rule
1. **Browser/SSH First:** If `pwn.college`, `SadServers`, `cs50.dev`, OverTheWire, CyLab, PortSwigger, TryHackMe, HTB Tier 0, `KC7 Cyber`, or Microsoft Applied Skills hosts the lab, run it directly in your browser or PowerShell.
2. **Codespaces for All Containers:** Never install Docker Desktop on 8GB Windows. Run every Docker Compose, PostgreSQL, Terraform/OpenTofu, `k3d`, Argo CD/Flux, and PLG stack inside a default-image **GitHub Codespace**.
3. **Never Run a WSL2 Distro and a Hyper-V Guest VM Simultaneously (RAM Contention):** Track 1 uses zero local Hyper-V guest VMs and zero VirtualBox VMs. At `T2-B` (and when running heavy `T2-D` Power BI Desktop), always run `wsl --shutdown` first and close extra browser tabs.
4. **Zero Malware Downloads on Host Windows:** Restrict downloadable free challenges from CyberDefenders or BTLO strictly to **benign `.pcap` captures (saved in `.local-notes/pcaps/`) and plain-text logs**—never download malware binaries or untrusted disk images onto bare-metal Windows.

---

## 2. Phase 0 Prerequisites: OpSec Baseline, Student Pack & Codespaces Hard Caps

Complete these steps before installing tools or cloning repositories:

1. **Password Manager & TOTP MFA:** Install **Bitwarden** or **KeePassXC** and enable app-based authenticator MFA on GitHub, Cisco NetAcad, Microsoft Learn, edX/CS50, Red Hat, and (later) AWS/Azure/GCP accounts.
2. **Real-Name Public GitHub Hygiene:** Keep your public `generalist-infra-sec-log` repository career-ready and strictly scrubbed of local IP subnets, exact personal hardware details, private promo/billing notes, school identifiers, and secrets. Store personal handoffs, paid-course notes, and live intake dumps exclusively inside gitignored `.local-notes/`.
3. **Claim GitHub Student Developer Pack (`T1-P0` — Card-Free):** Apply at `education.github.com/pack` to unlock **GitHub Pro** (Repository Rulesets and branch protection on **private** repos) and **180 core-hours/month + 20 GB-month storage** on GitHub Codespaces.
   * *Before Verification Completes (or if School Verification Lapses):* Personal **GitHub Free** already includes Repository Rulesets on **public** repos plus **120 core-hours/month + 15 GB-month storage** on Codespaces (`60` wall-clock hrs/mo on 2-core; `30` wall-clock hrs/mo on 4-core), so you can launch `T1-P0` immediately without paying.
4. **Lock Down Codespaces `$0` Budget, Retention, GPG Signing & Storage Discipline:**
   * **Hard `$0` Budget Stop:** Go to **`https://github.com/settings/billing`** (**Settings → Billing & Licensing → Budgets and alerts → New budget**), create a **Product-level budget** for **`Codespaces`** set to **`$0.00`** so you never incur accidental charges.
   * **Idle Timeout & Auto-Delete Retention:** Go to **Settings → Codespaces** → set **Default idle timeout** to **`15 minutes`** and **Default retention period** to **`2 days`** *(two stopped `32 GB` codespaces retained for 7 days burn `14.93 GB-month`, nearly exhausting a `15 GB-month` Free cap)*.
   * **Enable Native Codespaces GPG Verification (*All Repositories*):** Under **Settings → Codespaces → GPG verification**, enable automatic commit signing for **All repositories** so both `generalist-infra-sec-log` and `cs50.dev` (`code50`) sign commits automatically. *(Important: Do **not** configure a Codespaces dotfiles repo that pushes a local `~/.gitconfig` containing `user.signingkey`, `commit.gpgsign`, or `gpg.program`, as overriding those keys breaks Codespaces' built-in `/.codespaces/bin/gh-gpgsign` verification.)*
   * **Critical `32 GB` Block Disk Warning:** Always use GitHub's **default Linux container image** for your project codespaces. Both `cs50.dev` and GitHub Codespaces provision a **`32 GB` allocated block disk** whose storage meters continuously—**even while stopped**—against your `20 GB-month` (`15 GB-mo` Free) cap! Always **push commits and delete stopped codespaces immediately** via `https://github.com/codespaces` (and `cs50.dev/codespaces` during `T1-P3a`).

---

## 3. Native Windows Setup & `T1-P0` Pre-Flight Checks

Keep Windows lean: remove conflicting legacy hypervisors first, install only lightweight native tools, and open heavy apps one at a time.

1. **`T1-P0` Pre-Flight Check (Retire VirtualBox + Check Windows Components):**
   * **Retire Oracle VirtualBox Permanently:** If Oracle VirtualBox is installed from earlier coursework, export/delete any unneeded local VMs and **uninstall VirtualBox completely** so Type-2 hypervisor drivers never collide with WSL2 or Track 2 Hyper-V on 8GB RAM.
   * **Windows Optional Features, Boot Hypervisor & Debloat/Service Health Check:** Confirm `VirtualMachinePlatform` (required for WSL2) is enabled, verify `hypervisorlaunchtype` is `Auto`, check Hyper-V readiness for `T2-B`, and verify core OS services (`EventLog`, `hns`, `icssvc`, `W32Time`, `WinDefend`, `mpssvc`) plus PowerShell Script Block Logging (`4104` policy key) were not stripped by Windows tuning/debloat scripts:
     ```powershell
     # Run in Windows PowerShell (Administrator) — read-only health check
     Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match 'VirtualMachinePlatform|Hyper-V' } | Select-Object FeatureName, State
     bcdedit /enum | Select-String hypervisorlaunchtype
     Get-Service EventLog, hns, icssvc, W32Time, WinDefend, mpssvc -ErrorAction SilentlyContinue | Select-Object Name, Status, StartType
     Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ErrorAction SilentlyContinue
     ```
     *(If `hypervisorlaunchtype` is missing or `Off`, run `bcdedit /set hypervisorlaunchtype Auto` and reboot; restore `EventLog`, `hns`/`icssvc`, or `W32Time` if disabled; note `hns` will simply not appear yet before WSL2/Hyper-V are enabled [`-ErrorAction SilentlyContinue` prevents a false error], and clean LTSC typically leaves Event ID `4104` Script Block Logging off unless enabled.)*
2. **Install Git for Windows** (`git-scm.com/download/win`):
   * Select **"Checkout as-is, commit Unix-style line endings"** (reinforced via `.gitattributes` in Section 5.3) and **Default branch name: `main`**.
3. **Install VS Code** (`code.visualstudio.com`):
   * Install only lean extensions: **GitHub Codespaces**, **WSL** (Microsoft), and **Markdown Preview Mermaid Support** (optional).
   * Set default end-of-line to LF in VS Code Settings: `"files.eol": "\n"`.

> **Optional Archiver (`7-Zip for Windows`):** Install `7-Zip` (`7-zip.org`) if you want a lightweight native Windows GUI fallback alongside CLI tools when creating or verifying encrypted `.7z` monthly backups in Section 9.1.

4. **Verify Built-In Windows OpenSSH** in PowerShell:
   ```powershell
   ssh -V
   # Example OverTheWire Bandit connection in T1-P1 (port 2220 is mandatory):
   # ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```
5. **Host XAMPP Rule (If Installed Locally for PHP/MySQL Capstone):**
   * Whenever XAMPP is installed on host Windows for university PHP/MySQL capstone work (`T1-P3b`), bind Apache strictly to **`127.0.0.1:8080`** in `httpd.conf` (`Listen 127.0.0.1:8080`, never `Listen 80` or `0.0.0.0:80`) and keep services stopped when not actively testing.
6. **Deferred Local Tools (Install Only When Entering Their Block):**
   * **`T1-P2`:** Download **Cisco Packet Tracer `9.0.1`** (64-bit Windows via `netacad.com`; *requires Cisco NetAcad/SkillsForAll SSO login*) and **Wireshark** (`wireshark.org`, for benign `.pcap` analysis only). **Mandatory `.pkt` OpSec Warning:** Modern Packet Tracer `.pkt` files are **encrypted binary containers** wrapping compressed XML—you cannot `grep` or edit raw strings inside the saved binary `.pkt` directly. Scrub personal names, host strings, and device configs **inside the Packet Tracer UI before saving** (*Options → Preferences → User Profile*, topology labels, and `show running-config`).
   * **`T1-P3b`:** Download **Burp Suite Community Edition** (`portswigger.net/burp/communitydownload`) for the `18–22` PortSwigger labs; close extra browser tabs while running Burp.
   * **`T2-D`:** Install standalone **`PBIDesktopSetup.exe` / MSI** (`microsoft.com/en-us/download/details.aspx?id=58494`) for Power BI Desktop on Store-less LTSC (see Section 7.1 caveats).
   * **`T2-E` (Optional):** Install Power Automate Desktop on LTSC via standalone **`Setup.Microsoft.PowerAutomate.exe`**.

---

## 4. `2GB` NAT WSL2 Ubuntu Setup (Store-less / LTSC Safe & WARP Handling)

This is your Day-1 local Linux workbench (`git`, `bash`, `shellcheck`, `dos2unix`, `7zip`, `nmap`, `curl`, `python3`, `nginx`) for repo bootstrap, encrypted backups, `T1-P1` scripts, and `T1-P2` `127.0.0.1` loopback drills—with **zero Docker Desktop**.

### Step 4.1: Install WSL2 Without Relying on Microsoft Store
On Windows 11 LTSC or Store-less builds, plain `wsl --install` can stall at `0.0%`. Open **Windows PowerShell as Administrator** and use `--web-download`:

```powershell
# Store-less / LTSC-safe WSL2 Ubuntu installation
wsl --install --web-download -d Ubuntu
```

*(Fallback if your inbox WSL binary needs updating first: download and run the latest `wsl.*.x64.msi` directly from `github.com/microsoft/WSL/releases`, reboot when prompted, then run `wsl --install --web-download -d Ubuntu`.)*

### Step 4.2: Configure Standard NAT `.wslconfig` (`2GB`) & Cloudflare WARP Handling
Create `C:\Users\<YourWindowsUsername>\.wslconfig` using Notepad or VS Code using **standard NAT mode as the default** so WSL2 never starves Windows 11:

```ini
[wsl2]
memory=2GB
processors=2
swap=1GB
```

* **Cloudflare WARP Operational Rule (Default):** **Pause Cloudflare WARP** before starting active WSL2 lab sessions (standard NAT WSL2 DNS/routing stays fast and predictable when WARP is paused).
* **Optional WARP-ON Toggle (`networkingMode=mirrored`):** If you ever must keep Cloudflare WARP active while using WSL2, update WSL (`wsl --update` in PowerShell) and append the mirrored settings below to `.wslconfig`, then run `wsl --shutdown`. *(Note: If local `T1-P2` `127.0.0.1` loopback drills behave flakily under WARP/mirrored mode, keep WARP paused or route `T1-P2` loopback drills to a 2-core GitHub Codespace using `nmap -sT`.)*
  ```ini
  # Optional WARP-ON toggle ONLY (requires recent wsl --update; keep commented/omitted by default)
  # networkingMode=mirrored
  # dnsTunneling=true
  # autoProxy=true
  # hostAddressLoopback=true
  ```

### Step 4.3: Enable Systemd Safely (Append-Only) & Install Lean CLI Tools
Launch Ubuntu, create your Linux username/password, then safely enable `systemd` without overwriting any existing `/etc/wsl.conf` entries:

```bash
# Safely enable systemd without duplicating [boot] or overwriting existing /etc/wsl.conf content
if ! grep -q '^\[boot\]' /etc/wsl.conf 2>/dev/null; then
  printf '\n[boot]\nsystemd=true\n' | sudo tee -a /etc/wsl.conf > /dev/null
elif ! grep -q '^systemd=true' /etc/wsl.conf; then
  sudo sed -i '/^\[boot\]/a systemd=true' /etc/wsl.conf
fi
```

From Windows PowerShell, restart WSL2 (`wsl --shutdown`), reopen Ubuntu, and install lean CLI packages (including `7zip` for monthly AES-256 backups):

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget nmap dnsutils net-tools iproute2 \
  openssh-client python3 python3-pip python3-venv jq tree unzip file \
  shellcheck dos2unix 7zip nginx ca-certificates

# Keep nginx disabled by default until explicitly started for a T1-P2 loopback drill
sudo systemctl disable --now nginx
```

*(Note: On Ubuntu 24.04+, `7zip` provides the `7z` command directly; on older Ubuntu 22.04 images it exposes `7zz`.)*

### Step 4.4: Verify `127.0.0.1` Loopback-Only Binding (`T1-P2` Drill Readiness)
Whenever you start a local Nginx or Python test server inside WSL2 for `T1-P2`'s *"Attacker Eye, Defender Hand"* drill, bind strictly to `127.0.0.1` and verify with `ss -tulpn`:

```bash
# SAFE loopback-only listener example
python3 -m http.server 8080 --bind 127.0.0.1 &
SERVER_PID=$!

# Must show 127.0.0.1:8080 (NEVER 0.0.0.0:8080 or :::8080)
ss -tulpn | grep 8080

# Authorized loopback probe example
curl -I http://127.0.0.1:8080

# Stop the test listener when finished
kill "$SERVER_PID"
```

---

## 5. Phase 0 (`T1-P0`) Git, SSH Signing & Repository Bootstrap

Run Steps 5.1–5.5 inside your local `2GB` NAT WSL2 Ubuntu terminal *(if ever running inside a GitHub Codespace instead of local WSL2, skip Step 5.1 and rely on GitHub's native Codespaces GPG verification enabled for `All repositories` in Section 2)*.

### Step 5.1: Configure Local Identity, Passphrased SSH Key, `ssh-agent` & Local SSH Commit Signing
```bash
# 1. Set career-ready Git identity (copy the exact <id>+<username>@users.noreply.github.com from GitHub Settings -> Emails with privacy ON)
git config --global user.name "Your Real Name"
git config --global user.email "<id>+<username>@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input

# 2. Generate a passphrased Ed25519 SSH key (save passphrase in Bitwarden/KeePassXC)
ssh-keygen -t ed25519 -C "github-laptop-lab" -f ~/.ssh/id_ed25519

# 3. Start ssh-agent and cache your passphrase for the session (avoids prompting on every commit)
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 4. Enable local SSH commit signing (GitHub Verified badge + local git log --show-signature)
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

mkdir -p ~/.config/git
SIGNER_ENTRY="$(git config --global user.email) namespaces=\"git\" $(cat ~/.ssh/id_ed25519.pub)"
grep -qF "$SIGNER_ENTRY" ~/.config/git/allowed_signers 2>/dev/null || echo "$SIGNER_ENTRY" >> ~/.config/git/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers

# 5. Print public key and add it TWICE on GitHub (Settings -> SSH and GPG keys):
#    once as an "Authentication Key" and once as a "Signing Key"
cat ~/.ssh/id_ed25519.pub

# 6. Test SSH authentication to GitHub
ssh -T git@github.com
```

*(Optional WSL2 convenience: add `if [ -z "${SSH_AUTH_SOCK:-}" ]; then eval "$(ssh-agent -s)" > /dev/null; ssh-add ~/.ssh/id_ed25519; fi` to `~/.bashrc` so you enter your passphrase once per terminal session rather than on every signed commit.)*

### Step 5.2: Scaffold All 12 Directories With `.gitkeep` (Zero 404 Links on GitHub)
Git ignores empty directories. Placing `.gitkeep` inside every folder ensures every portfolio link in `README.md` resolves cleanly on Day 1, while `.local-notes/` holds your private docs and raw `.pcap` captures safely out of Git:

```bash
mkdir -p ~/projects/generalist-infra-sec-log
cd ~/projects/generalist-infra-sec-log
git init

for dir in \
  projects/01-bash-audit-and-vlans \
  projects/02-secure-health-api \
  projects/03-it-runbooks-ad-soc \
  projects/04-cloud-vpc-finops \
  projects/05-devsecops-chaos-llm \
  projects/06-track2-enterprise \
  training-gyms/attacker-eye-defender-hand \
  training-gyms/overthewire-bandit \
  training-gyms/overthewire-natas-0-10 \
  training-gyms/cylab-ctf \
  training-gyms/portswigger-apprentice \
  optional-stretch; do
  mkdir -p "$dir"
  touch "$dir/.gitkeep"
done

mkdir -p .local-notes/pcaps
touch training-gyms/attack-to-defense-map.md
```

### Step 5.3: Lock Down `.gitattributes` (LF + `*.pkt binary`) & `.gitignore`
```bash
cat <<'EOF' > .gitattributes
* text=auto eol=lf
*.sh text eol=lf
*.py text eol=lf
*.md text eol=lf
*.yml text eol=lf
*.yaml text eol=lf
*.tf text eol=lf
*.pkt binary
EOF

cat <<'EOF' > .gitignore
# Private notes, handoff ledger, paid-course notes, intake dump, passwords & raw pcaps (NEVER commit)
.local-notes/
*.secret
*.bak

# Environment variables & API keys (Gemini, AWS, Azure, GCP, DB credentials)
.env
.env.*
!.env.example

# Cryptographic keys & certificates
*.pem
*.key
*.p12
id_ed25519*
id_rsa*

# Terraform / OpenTofu state & variable files (may contain secrets/account IDs)
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json

# Local databases & raw packet captures (sanitized .pkt topologies ARE committed in projects/)
*.db
*.sqlite
*.sqlite3
*.pcap
*.pcapng

# Virtualization & OS images
*.vhdx
*.vhd
*.vmdk
*.vmem
*.vmsn
*.vmx
*.ova
*.ovf
*.iso

# Python / OS clutter
__pycache__/
*.pyc
.venv/
venv/
.pytest_cache/
.DS_Store
Thumbs.db
EOF
```

### Step 5.4: Create Complete Root `RULES_OF_ENGAGEMENT.md` (All 4 Required Clauses)
```bash
cat <<'EOF' > RULES_OF_ENGAGEMENT.md
# Rules of Engagement, Legal Boundaries, Data Privacy & Personal OpSec Charter

> *Disclaimer: The statutory summary below is personal study documentation, not legal advice.*

1. **Philippine Legal & Data-Privacy Compliance (RA 10175 & RA 10173):**
   - **RA 10175 (Cybercrime Prevention Act of 2012):** Section 4(a)(1) penalizes *Illegal Access* (accessing any computer system without right), Section 4(a)(2) penalizes *Illegal Interception*, Section 5(b) penalizes willful *Attempt*, and Section 8 imposes criminal and financial penalties (*prision mayor* or a fine of at least PhP 200,000 up to an amount commensurate to the damage incurred, or both). Zero unauthorized third-party scanning, probing, or testing is ever performed.
   - **RA 10173 (Data Privacy Act of 2012):** Never collect, store, ingest, or transmit real PII, personal student records, unconsented third-party data, or production host logs inside lab scripts, databases, BI dashboards, or external APIs.
2. **Authorized Scope & `127.0.0.1` Loopback Isolation (Including Host XAMPP):**
   Active scanning (`nmap`, `curl` probing, Burp Suite interception) is strictly restricted to: (a) local services bound exclusively to `127.0.0.1` inside my own isolated WSL2/Codespaces environment (`-p 127.0.0.1:<port>:<port>`, `--bind 127.0.0.1`, or local host XAMPP bound strictly to `127.0.0.1:8080`), and (b) explicitly authorized training platforms (`pwn.college`, `SadServers`, `OverTheWire`, `CMU CyLab`, `PortSwigger`, `TryHackMe`, `HTB Academy`, `CyberDefenders`, `BTLO`, `KC7 Cyber`, `Microsoft Learn`, `KodeKloud Free Labs`, `Red Hat Free Interactive Labs`, `Killercoda`, and my own `AWS`/`Azure`/`GCP` sandboxes — subject to AWS's Customer Support Policy for Penetration Testing, Microsoft's Cloud Unified Penetration Testing Rules of Engagement, and Google Cloud's Acceptable Use Policy: strictly my own provisioned resources; zero DoS/DDoS, request/port flooding, DNS zone walking, or shared-infrastructure testing). No local test service is ever exposed on `0.0.0.0`.
3. **Per-Report Authorized-Lab Disclaimer & Platform NDA Compliance:**
   - Every security audit, assessment report, and CTF write-up committed to this repository must explicitly state at the top that all testing was conducted strictly within an authorized training lab or local isolated environment.
   - Strictly obey Microsoft Applied Skills Assessment Lab NDAs (zero screenshots, screen recordings, questions, portal diagrams, or step-by-step lab answers from live `APL-1008`, `SC-5004`, or Track 2 Applied Skills assessments) and respect HTB Academy / CyberDefenders restrictions against publishing answers for active challenges.
4. **Personal OpSec, Artifact Safety & External LLM Hygiene:**
   - Use a free password manager (Bitwarden or KeePassXC) and app-based TOTP MFA on every account; passphrase-protect SSH keys.
   - Keep `.local-notes/` (holding `HANDOFF.md`, `PAID_SUPPLEMENTS.md`, `quarantine-intake.md`, and `pcaps/`), `.env`, `*.tfvars`, `*.db`, and `*.pcap*` permanently gitignored. Replace all live wargame flags/passwords with `[REDACTED]` in public notes.
   - Scrub local IP subnets, personal hostnames, usernames, and secrets before every public commit, and scrub personal User Profile metadata, topology labels, and device `running-config` strings **inside the Packet Tracer UI prior to saving** `.pkt` topologies (modern `.pkt` files are encrypted binary containers, not plain XML).
   - Never reuse real credentials on wargames; create private scratch workspaces with `mktemp -d` on shared OverTheWire servers and delete them when done.
   - Never download malware binaries or untrusted disk images onto bare-metal Windows (restrict downloadable blue-team challenges strictly to benign `.pcap` captures stored in `.local-notes/pcaps/` and plain-text logs).
   - Send strictly synthetic/generated log data to external free-tier LLM APIs (e.g., Gemini API Free Tier `Unpaid Services`), BI dashboards, and managed observability free tiers (e.g., Grafana Cloud Always Free). Real host logs and PII never leave local environments.
EOF
```

### Step 5.5: Empty Remote → Initial Push → `main` Ruleset → PR Settings → Drill & Cleanup (`T1-P0`)
Execute these **five steps** in exact order so the `main` Ruleset never blocks your initial push or deadlocks a solo PR:

1. **Save & Mechanically Check All Files:** Place the 4 remaining public root docs (`ROADMAP_SPEC.md`, `README.md`, `BACKLOG_QUARANTINE.md`, `LAPTOP_SETUP_GUIDE.md`) in the repo root (`.`, exact ALL-CAPS, zero `_V*` suffixes), place all 3 private files (`HANDOFF.md`, `PAID_SUPPLEMENTS.md`, `quarantine-intake.md`) strictly inside `.local-notes/` (never in `.`), and run the **5-Minute Launch Gate Mechanical Check** (Section 10).
2. **Create an Empty GitHub Remote & Push Initial Signed Commit to `main` FIRST:**
   * On GitHub, click **New repository**, name it **`generalist-infra-sec-log`** (Public), and leave README, `.gitignore`, and License **unchecked** (completely empty remote).
   * Push your signed initial commit from WSL2:
   ```bash
   git add .
   git status   # Confirm .local-notes/ and .env do NOT appear; confirm all 12 .gitkeep files DO appear!
   git commit -m "chore(init): bootstrap v6 Two-Track Spiral blueprint and OpSec charter"
   git log -1 --show-signature   # Confirm your local SSH signature verifies cleanly before pushing
   git remote add origin git@github.com:<your-github-username>/generalist-infra-sec-log.git
   git push -u origin main
   ```
3. **Configure Your Solo `main` Repository Ruleset & Pull Request Merge Settings SECOND:**
   * **Repository Ruleset (`Settings → Rules → Rulesets → New branch ruleset`):**
     * Name: `protect-main` · Enforcement status: **Active** · Target: **Include default branch (`main`)** · Bypass list: **None** (strict PR-only discipline).
     * Check: **Restrict deletions**, **Block force pushes**, **Require a pull request before merging** (set **Required approvals = `0`** so solo PRs merge without a second reviewer), and **Require signed commits** (automatically validates both your WSL2 SSH signing and Codespaces GPG verification).
   * **Pull Request Merge Settings (`Settings → General → Pull Requests`):**
     * **Uncheck `Allow rebase merging`** *(mandatory — GitHub Web UI's Rebase and merge replays unsigned commits and fails `Require signed commits` Rulesets)*.
     * Set **Squash and merge** as your default merge method (**Allow squash merging** checked; **Allow merge commits** optional).
     * **Check `Automatically delete head branches`** (keeps merged branches cleaned up automatically).
   * *Routine Weekly Workflow:* Batch weekly `README.md` checkbox ticks into your weekly lab PR—or for quick standalone edits, use GitHub Web UI's signed *"Create a new branch for this commit and start a pull request"* flow.
4. **Run the Scratch-Branch PR & Merge-Conflict Drill THIRD:** Create two branches (`drill/branch-a` and `drill/branch-b`) editing the same line of a temporary note under `training-gyms/`, merge `drill/branch-a` into `main` via Pull Request (**Squash and merge**, matching Step 3), merge `main` into `drill/branch-b`, manually resolve the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), commit (signed), and merge `drill/branch-b` via Pull Request.
5. **Run a Quick Cleanup PR FOURTH:** Open one tiny branch (`chore/cleanup-drill`), remove the temporary scratch file under `training-gyms/`, and merge via Pull Request—leaving `main` clean and career-ready while keeping your merge-conflict resolution preserved in GitHub's closed Pull Requests tab.

---

## 6. GitHub Codespaces Playbook (`T1-P3a`, `T1-P4`, `T1-P6a`, `T2-C`)

Use Codespaces for every multi-container or Kubernetes lab so your 8GB laptop stays cool and fast:

* **Machine Sizing Discipline (Protects Your Monthly Core-Hours):**
  * **Default to 2-Core / 8GB RAM** (`90` wall-clock hrs/mo on Student Pack; `60` hrs/mo on GitHub Free) for `T1-P3a` FastAPI/PostgreSQL/Nginx, `T1-P4` disposable Linux break-fix, `T1-P6a` *DevOps with Docker* / Trivy / `Syft`+`Grype` / Terraform / OpenTofu, and `T2-C` ProLUG Automation / Ansible / `pySigma`.
  * **Switch to 4-Core / 16GB RAM** (`45` wall-clock hrs/mo on Student Pack; `30` hrs/mo on GitHub Free) **strictly for `T1-P6a` `k3d` + Argo CD/Flux + PLG (`Prometheus + Loki + Grafana`)**.
* **`cs50.dev` & `32 GB` Allocated Block Disk Warning (`T1-P3a`+):** Both `cs50.dev` (`code50` org using `cs50/codespace`) and GitHub Codespaces allocate a **`32 GB` block disk** that meters continuously **even while stopped** against your `20 GB-month` (`15 GB-mo` Free) storage cap! Check **Settings → Billing & Licensing** during Week 1 of `T1-P3a`, and always delete stopped codespaces (`https://github.com/codespaces` and `cs50.dev/codespaces`) immediately after pushing commits.
* **`k3d` Memory Flag Caveat (`T1-P6a`):** Note that `k3d` flags `--agents-memory` and `--servers-memory` only emulate `/proc/meminfo` inside container nodes rather than enforcing strict container memory ceilings; inside `k3d` Docker-in-Docker containers, Kubernetes Pod `resources.limits` also depend on unified **`cgroup v2`** support and still do **not** cap `k3s` control-plane overhead—keep manifests minimal (`1` replica) and delete 4-core codespaces when finished.
* **Port Forwarding:** Every container port bound to `127.0.0.1` inside Codespaces forwards automatically through GitHub's authenticated HTTPS preview link—never mark lab ports "Public."
* **`T1-P6a` Argo CD on `k3d` Quickstart (Inside 4-Core Codespace):**
  ```bash
  k3d cluster create devsecops-lab --wait
  kubectl create namespace argocd
  kubectl apply -n argocd --server-side --force-conflicts \
    -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
  ```
* **End-of-Session Cleanup (Protects Your `20 GB-month` Storage Cap):**
  ```bash
  git status && git push
  # Immediately DELETE the stopped codespace via https://github.com/codespaces
  # (and check cs50.dev/codespaces during T1-P3a) once your work session is pushed.
  ```
  *(If you ever hit a monthly quota cap with unpushed work, GitHub's Codespaces UI lets you use **"Export changes to a branch"** before deleting the codespace.)*
* **Zero-RAM Observability Fallback (`T1-P6a`):** If running PLG alongside `k3d` feels tight, connect a lightweight collector to **Grafana Cloud Always Free** (`$0`, no credit card required, `10k` series, `50 GB` logs & traces, `14-day` retention) shipping **strictly synthetic logs and metrics**.

---

## 7. Track 2 & Data/BI Setup (`T2-D` post-`T1-P4`, `T2-B`, `T2-C`, Optional `T2-E`/`T2-F`)

### 7.1 `T2-D` (Unlocks Immediately After `T1-P4`): Power BI Desktop & Looker Studio on 8GB LTSC
* **`0 MB` First Option:** Build browser BI dashboards in **Google Looker Studio** on synthetic datasets first.
* **Standalone Power BI Desktop (`PBIDesktopSetup.exe` / MSI) + `.edu` Power BI Service `My workspace`:**
  1. Run `wsl --shutdown` and close browsers before opening Power BI Desktop on 8GB RAM.
  2. Keep imported CSV/SQL models **`<100k` rows** and immediately disable **File → Options → Data Load → Auto date/time** (eliminates hidden auto-generated date tables that bloat RAM).
  3. Publish strictly synthetic reports to your **`.edu` `My workspace`**—**never use `Publish to Web`** for any confidential, personal, or non-synthetic dataset (since `Publish to Web` creates an unauthenticated public internet link).

### 7.2 `T2-B`: 1 Headless CLI Rocky Linux VM on Native Hyper-V (`2 GB` RAM)
1. Enable Hyper-V via Windows Features (or PowerShell Admin: `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`), then reboot.
2. Download the minimal **Rocky Linux 9** ISO (`rockylinux.org`, free RHEL-compatible clone with native `SELinux` enforcing and `firewalld`—avoiding paid cloud RHEL marketplace fees).
3. Before booting the VM, **always shut down WSL2 first** so WSL2 and Hyper-V guest memory never compete on 8GB RAM:
   ```powershell
   wsl --shutdown
   ```
4. Create 1 Generation 2 VM (`1–2 vCPU`, **`2048 MB` RAM** [fixed memory], **`15–20 GB` dynamically expanding VHDX**, Default Switch, Minimal Install / CLI-only, OpenSSH Server enabled).
5. Take a clean Hyper-V Checkpoint named **`00-rocky-clean`**. Inside Rocky, install `openscap-scanner` + `scap-security-guide` for `OpenSCAP` compliance verification, pair with ProLUG **Killercoda** + **Red Hat Free Interactive Labs** + optional Azure Rocky/AlmaLinux VM, and delete the VHDX after completing `T2-B` to reclaim SSD space.

### 7.3 `T2-C`: Ephemeral Cloud Wazuh Docker 4.x on Azure for Students
Official **Wazuh Docker 4.x** requires `4` cores, `8 GB` Docker host RAM, and `50 GB` disk—never install it locally on an 8GB laptop. Run it on an ephemeral **Azure for Students** VM (drawing on your renewable `$100`/yr card-free credit, since free burstable VMs like `B1s`/`B2pts v2` are too small):

```bash
# 1. Pre-check your Azure for Students policy-allowed regions & available 4-vCPU/8GB+ SKUs
az account list-locations --query "[].name" -o table
az vm list-skus --location <allowed-region> --size Standard_B4ms --all --output table
az vm list-skus --location <allowed-region> --size Standard_D4s_v5 --all --output table

# 2. Provision Ubuntu LTS VM with Availability Zone = None (student subscriptions often block AZs)
#    Remember: merely stopping/deallocating a VM STILL consumes regional vCPU quota!
#    Inside the Azure VM, apply Wazuh's required kernel setting before docker compose up:
sudo sysctl -w vm.max_map_count=262144
#    Keep OpenSearch heap conservative (OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g)
#    Bind Wazuh dashboard to 127.0.0.1 and reach it via SSH local port forwarding:
#    ssh -L 127.0.0.1:4430:127.0.0.1:443 <user>@<azure-vm-ip>

# 3. MANDATORY immediately after every lab session (DO NOT use --no-wait; verify deletion!):
az group delete --name rg-wazuh-ephemeral --yes
az group show --name rg-wazuh-ephemeral
```

* **Automatic `$0` Fallback & `Elastic Security (ES|QL)` Runtime:** If `az vm list-skus` shows 4-vCPU/8GB+ SKUs blocked across allowed regions and no free cloud VM is available, pivot Wazuh runtime to free TryHackMe Wazuh/SOC rooms + `Elastic Security (ES|QL)` + `pySigma`/`sigma-cli` + PLG Loki alerting. To run **`Elastic Security (ES|QL)`** at `$0` without overloading 8GB Windows RAM, either run `curl -fsSL https://elastic.co/start-local | sh` inside a **2-core GitHub Codespace** (setting `vm.max_map_count=262144` and `ES_JAVA_OPTS="-Xms512m -Xmx512m"` if needed) **or** activate the **Elastic Cloud `14-day` free trial** strictly during your `T2-C` detection week.

### 7.4 Optional `T2-E` & `T2-F` Setup Notes
* **`T2-E` Microsoft on LTSC & Azure DevOps:** Install Power Automate Desktop via standalone **`Setup.Microsoft.PowerAutomate.exe`**. In Azure DevOps, you receive **`1` unlimited self-hosted agent job** immediately (request free Microsoft-hosted parallelism via `aka.ms/azpipelines-parallelism-request`).
* **`T2-F` Google Cloud:** Leverage card-free **Google Cloud for Students `200` credits** *(1-year **Google Cloud Skills Boost** learning credits — NOT live GCP billing credits)*, **Google Developer Program + GEAR (`35` monthly credits)**, and **Cloud Shell (`5 GB` persistent `$HOME`)**; watch out for GCP's card-walled `$300` Free Trial, **US-only Always Free `e2-micro` (`us-central1`, `us-east1`, `us-west1`)**, and **Firebase Studio's June 22, 2026 / March 22, 2027 sunset**.

---

## 8. Operational Edge Cases & Gotchas Reference

Keep this quick-fix lookup handy whenever an environment quirk appears:

| Area | Edge Case / Gotcha | Exact Fix / Prevention |
| :--- | :--- | :--- |
| **VirtualBox & LTSC Hypervisors** | Legacy VirtualBox drivers conflict with WSL2 / Hyper-V on 8GB RAM | Permanently uninstall Oracle VirtualBox at `T1-P0`; check `VirtualMachinePlatform`/Hyper-V, `bcdedit /enum`, and OS services via PowerShell (Section 3). |
| **Windows 11 LTSC / No Store** | `wsl --install` hangs at `0.0%` without Microsoft Store | Run `wsl --install --web-download -d Ubuntu` (or install `wsl.*.x64.msi` from `github.com/microsoft/WSL/releases` first). |
| **Cloudflare WARP & WSL2** | Active WARP client disrupts NAT WSL2 DNS or loopback drills | **Pause WARP** during active WSL2 lab sessions by default; use optional mirrored `.wslconfig` toggle (Section 4.2) only if needed, and route flaky `T1-P2` loopback drills to Codespaces `nmap -sT`. |
| **Host XAMPP (PHP/MySQL Capstone)** | Default XAMPP binds Apache on port `80` across LAN interfaces | Explicitly set `Listen 127.0.0.1:8080` in XAMPP `httpd.conf` and stop services when finished. |
| **Packet Tracer `9.0.1` & `.pkt` OpSec** | PT `9.0.1` requires NetAcad SSO; modern `.pkt` files are **encrypted binary containers** wrapping compressed XML (raw `grep` fails) | Log in via NetAcad SSO; clear User Profile, topology labels, and device configs **inside the Packet Tracer UI prior to saving**. |
| **Codespaces `32 GB` Block Disk** | Both `cs50.dev` and Codespaces meter `32 GB` block disks continuously while stopped against `20 GB-mo` (`15 GB-mo` Free) | Use default Linux image, set `$0` budget + `2-day` retention, push commits and **delete stopped codespaces immediately** via `https://github.com/codespaces` / `cs50.dev/codespaces`. |
| **Solo PRs & Signed-Commit Ruleset** | *Rebase and merge* replays unsigned commits and fails `Require signed commits`; `1` approval deadlocks solo repos | Set **Required approvals = `0`**, **uncheck `Allow rebase merging`**, use **Squash and merge** default, check `Automatically delete head branches`, and push initial signed commit before activating Ruleset. |
| **Windows CRLF & Mangled Links** | Pasted `.sh`/`.md` files pick up `\r`; tools mangle URLs into `[url](url)` inside code blocks/backticks | Commit `.gitattributes`, set VS Code `"files.eol": "\n"`, and run Section 10's `dos2unix` + `awk` check across `*.md .local-notes/*.md`. |
| **Local Git Signature Verification** | `git log --show-signature` fails locally without an allowed-signers map | Configure `~/.config/git/allowed_signers` + `gpg.ssh.allowedSignersFile` (Step 5.1). |
| **School Verification Lapse** | Student Pack or Azure for Students expires before Track 2 | Personal **GitHub Free** (`120` core-hrs/mo, `15 GB-mo`, public-repo Rulesets) + **AWS Free Plan** + **Grafana Cloud Always Free** + local `2GB` Hyper-V Rocky VM (`T2-B`) + TryHackMe/`ES\|QL`/Loki (`T2-C`) keep everything `$0`. |
| **OverTheWire Bandit Gotchas** | Connection timeout, VM NAT `broken pipe`, or shared `/tmp` clutter | Pass `-p 2220`; if hitting NAT `broken pipe`, add `IPQoS throughput` to `/etc/ssh/ssh_config`; always use `mktemp -d`. |
| **CMU CyLab Campus Firewall** | Campus Wi-Fi blocks non-standard CTF challenge ports | Enable CyLab's built-in **HTTP proxy** under *Challenge Links* in your account settings. |
| **CyberDefenders / BTLO Artifacts** | Downloadable malware samples risk host OS; browser trial caps at 5 lifetime hours | Download strictly **benign `.pcap` (saved in `.local-notes/pcaps/`) and plain-text log** challenges only; save CyberDefenders 5h trial for `T1-P4`. |
| **AWS Free Plan & Azure `B2pts v2`** | `B2pts v2` is **ARM64** (`B1s`/`B2ats v2` x86_64); AWS RDS subnet groups need `≥2` AZs; Secrets Manager (`$0.40/mo`, `recovery_window_in_days=0` irreversible), IPv4 (`$0.005/hr`), NAT Gateways (`~$0.045/hr`+), & EKS (`~$73/mo`) drain credits | Match ARM64/x86 images carefully on Azure; set `skip_final_snapshot=true`, `deletion_protection=false`, use `≥2` AZs, zero NAT Gateways/EKS, and tear down immediately. |
| **Azure `rg-wazuh-ephemeral` & Quota** | `DisallowedByPolicy` / `SkuNotAvailable` / Zone errors; `--no-wait` hides failed deletes; deallocated VMs still consume vCPU quota | Query allowed regions first, run `az vm list-skus` (`Availability Zone = None`), delete via `az group delete --name rg-wazuh-ephemeral --yes` (without `--no-wait`), and verify via `az group show`. |
| **`k3d` Memory & `cgroup v2` (`T1-P6a`)** | `--agents-memory` / `--servers-memory` emulate `/proc/meminfo` only; DinD Pod `resources.limits` rely on unified `cgroup v2` and still do not cap `k3s` control-plane overhead | Define explicit Kubernetes Pod `resources.limits` (`1` replica) and delete 4-core codespaces immediately after testing. |
| **Gemini Free Tier & `Garak` (`T1-P6b`)** | Free Tier falls under Google `Unpaid Services` human-review terms; `Garak` probes hit rate limits | Send **100% synthetic data only**; configure **throttled `Garak`/`Promptfoo` probes**. |
| **`T2-D` Power BI on LTSC** | Power BI Desktop bloats 8GB RAM; `Publish to Web` exposes reports publicly | Run `wsl --shutdown` + close browsers, keep `<100k` rows, disable **Auto date/time**, and **never use `Publish to Web` on non-synthetic data**. |
| **MS Applied Skills & `SadServers`** | MS Applied Skills enforces `72h` cooldown; `SadServers` caps free daily retries | Finish all prep modules before launching `APL-1008`/`SC-5004`; inspect logs carefully before retrying `SadServers`. |

---

## 9. Monthly Encrypted Backup & Local Hardware Benchmark

### 9.1 Monthly Encrypted Backup (First Sunday of Every Month — WSL2 `7zip`)
Sanitized `.pkt` topologies live in public Git inside `projects/` (protected by `*.pkt binary`). Because `.local-notes/` holds `HANDOFF.md`, `PAID_SUPPLEMENTS.md`, `quarantine-intake.md`, and `pcaps/`, one deterministic WSL2 command archives everything private (strictly excluding `~/.ssh/id_ed25519`—regenerate keys on new hardware and store passphrases in Bitwarden/KeePassXC):

```bash
cd ~/projects/generalist-infra-sec-log
WIN_USER="<YourWindowsUsername>"
ARCHIVE="/mnt/c/Users/${WIN_USER}/Downloads/backup-$(date +%Y-%m).7z"

# 1. Create AES-256 encrypted archive with encrypted filenames (-mhe=on; use `7zz` on older Ubuntu LTS)
7z a -t7z -mhe=on -p "$ARCHIVE" .local-notes "/mnt/c/Users/${WIN_USER}/.wslconfig"

# 2. Verify archive integrity BEFORE uploading or deleting staging copy
7z t "$ARCHIVE"

# 3. Upload backup-YYYY-MM.7z from Windows Downloads to your Private Google Drive folder
#    (keep the last 3 monthly archives in Drive; prune older backups).

# 4. Delete the temporary staging copy from Windows Downloads once upload is confirmed
rm -f "$ARCHIVE"
```

* **Optional Windows GUI Fallback:** Navigate to `\\wsl$\Ubuntu\home\<user>\projects\generalist-infra-sec-log\.local-notes\` in File Explorer while WSL2 is running, archive with `7z` + `AES-256` + `Encrypt file names`, upload to Private Google Drive, and delete the local staging copy.
* Log the verified backup date in `README.md` Section 7 alongside your non-blocking Month-2 First-Sunday Cold Recall Drill.

### 9.2 Local RAM & Disk Benchmark Log (Measure During Week 1)
Record your actual Windows Task Manager / `free -h` numbers during Week 1 so you know your exact headroom:

| Workload Configuration | Expected Range | Your Measured RAM | Notes |
| :--- | :---: | :---: | :--- |
| Idle Windows + Browser (`pwn.college` / NetAcad / `cs50.dev`) | `~3.0–4.5 GB` | *TBD* | *Close unused tabs* |
| Windows + VS Code + `2GB` NAT WSL2 Ubuntu | `~4.5–6.0 GB` | *TBD* | *VirtualBox retired, no Docker Desktop* |
| Windows + Cisco Packet Tracer `9.0.1` (`T1-P2` / `T2-A`) | `~4.0–5.5 GB` | *TBD* | *Run solo* |
| Windows + Burp Suite Community (`T1-P3b`) | `~4.5–6.5 GB` | *TBD* | *Keep browser minimal* |
| `T2-D` Standalone Power BI Desktop (`wsl --shutdown` run) | `~5.0–6.8 GB` | *TBD* | *`<100k` rows, Auto date/time OFF* |
| `T2-B` Hyper-V Headless Rocky VM (`2GB` RAM, `wsl --shutdown` run) | `~5.0–6.5 GB` | *TBD* | *Delete VHDX post-`T2-B`* |

---

## 10. 5-Minute Launch Gate Mechanical Check (Before `git push`)

Run this quick check inside WSL2 *after* Step 5.4 (`RULES_OF_ENGAGEMENT.md` generated) and Step 5.5 Step 1 (all 4 public files placed in `.` and all 3 private files placed strictly in `.local-notes/`)—then commit, push to your empty remote, and start `T1-P0` Week 1:

```bash
# 1. Confirm exact ALL-CAPS root filenames + nested .local-notes files (zero _V* suffixes)
ls -1 README.md ROADMAP_SPEC.md BACKLOG_QUARANTINE.md LAPTOP_SETUP_GUIDE.md RULES_OF_ENGAGEMENT.md
ls -1 .local-notes/HANDOFF.md .local-notes/PAID_SUPPLEMENTS.md .local-notes/quarantine-intake.md

# 2. Convert any accidental Windows CRLF endings to LF across public & private docs and verify
dos2unix *.md .local-notes/*.md
file *.md .local-notes/*.md

# 3. Confirm zero mangled Markdown URLs inside ANY fenced code block OR inline backtick span
MANGLED=$(awk '
  FNR==1 { in_code=0 }
  /^[[:space:]]*```/ { in_code=!in_code; next }
  in_code && /\]\(https?:\/\// { print FILENAME ":" FNR ":[fenced] " $0; next }
  !in_code {
    n = split($0, parts, "`")
    for (i = 2; i <= n; i += 2) {
      if (parts[i] ~ /\]\(https?:\/\//) {
        print FILENAME ":" FNR ":[inline] " $0
        break
      }
    }
  }
' *.md .local-notes/*.md)
[ -z "$MANGLED" ] && echo "PASS: Zero mangled URLs in fenced blocks or inline backticks" || printf "FAIL:\n%s\n" "$MANGLED"

# 4. Confirm .local-notes/ and .env are gitignored before pushing
git status --short
```

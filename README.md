# Gibraltar 4.0 – defensive toolkit for a CCDC-style competition

Open-source, student-operated defence tooling for a Collegiate Cyber Defense
Competition. It watches the machines, keeps scored services up, contains the
usual Red Team footholds, and writes incident-report drafts. It is **defensive
only**: it never scans or contacts anything except your own assigned machines.

> **Read first**
> * Check your event's rules and get the White Team's OK before using any tool. Most
>   events require tools to be free/open source and available to every team.
> * The Linux scripts were exercised in a sandbox (account locking, persistence
>   quarantine, process kill, rename-proof flood detection, backup/restore, dashboard,
>   the CVE and Splunk parsers, the verified-download installer, a 45-second soak). The
>   **Windows scripts, the real systemd units, and the live Trivy/Windows Update downloads have
>   not been run on real systems**.
>   Lab-test everything, including an 8-hour soak, before the event.
> * Do not publish scorecards, passwords, or exact network layouts. This repo
>   contains none; you supply your own values.

## Requirements: no Python, no extra runtimes

The Linux toolkit is plain **bash** plus tools every Rocky/Ubuntu/Debian/Kali install already has:
`awk`, `sed`, GNU `grep`, `curl`, `openssl`, `tar`, and the `coreutils`/`findutils`/`util-linux`/`procps`
packages. `bootstrap.sh` installs any that are missing (and `dig`, optional, for the dashboard's DNS check).
Windows uses only built-in PowerShell 5.1. The CVE scanner is Trivy (a single Go binary from its official
repo); its results are parsed with `jq` if present, otherwise with plain `awk`.

## What changed in 4.1 (read this first)

| Area | What it does now |
|---|---|
| **Learn as you go** | Every check has a WHAT / WHY / ATTACK / ACTION comment. `gibraltar-ctl learn` lists them, `learn NAME` explains one, `explain` shows a plain-English diary of what the guard is doing right now. |
| **Passphrase protection (even from root)** | `gibraltar-ctl init-keys` creates a key locked by your passphrase. The config, approvals and "stop" requests must be *signed*; an intruder can edit files but cannot sign, so unsigned edits are reverted and an unsigned stop flag is treated as an attack. A stop is always time-limited (max 60 min). Honest limit: root could replace every copy of the public key; there are three copies plus the off-box log, so that is noisy, not impossible. |
| **Three watchers (quorum)** | Watcher A (systemd timer), B (systemd service), C (cron), each running from its own code copy. They watch the guard and each other. Repairs that rewrite files need two watchers to agree. |
| **"Is it live?" pings** | Every component sends a signed heartbeat to `gibraltar-collector` on the workstation, which reports servers that go silent, forged or replayed heartbeats. |
| **Tamper-evident log** | Each log line is hash-chained and mirrored to the collector. `gibraltar-ctl audit verify` pinpoints an edited line; the collector reports a rewound or gapped log. |
| **Encrypted password history** | Each PCR round is encrypted automatically; only your passphrase reads it (`creds-lookup`). The plaintext CSV is shredded once you confirm the upload. |
| **Persistence** | About 40 locations plus per-user files, custom `AuthorizedKeysFile` paths, at jobs, udev, repositories, kernel modules; a 2-second change-time watcher for short-lived tricks; package-owned files are judged by rpm/dpkg so patches are not attacks. |
| **Poisoned baseline** | Anything suspicious that already exists when you baseline is NOT trusted and is listed for review. |
| **Per-item approvals** | `gibraltar-ctl approve user|path|sshkey ...` (passphrase) allows one legitimate change without re-baselining everything. |
| **No restore loops** | One file is restored at a time; repeated tampering makes the file immutable instead of looping. |
| **Trojaned binaries** | Critical packages verified against rpm/dpkg (reinstalled in the background); new unowned programs in system directories are quarantined. |
| **Flood detection** | Judged by behaviour on *any* file descriptor, with file writes subtracted, so renaming or redirecting does not help and backups are not killed. |
| **Outbound watch** | Every outbound TCP connection is logged and tied to its process; shells/interpreters, programs run from /tmp, and web servers using odd ports are killed. Web-server-spawned shells are caught as web shells. |
| **SSH bouncer** | Settings, ciphers, host keys and the running sshd are compared with the start and restored; every login is checked by key fingerprint; unknown accounts/keys are kicked out. |
| **Webroot** | Document roots are read from the real Apache/nginx configs (not guessed); every minute the site files are compared with the approved snapshot: modified pages are restored, extra script files (web shells) quarantined, and a NEW virtual host root is reported. |
| **Database backdoors** | `gibraltar-ctl db snapshot|verify|restore`: DB users and privileges (a password rotation is not a change), triggers, events, stored routines, UDFs, risky settings, and any small admin tables you list. Business data is never touched; what is removed is saved first. |
| **Default passwords** | Put the team pack's starting passwords in `/etc/gibraltar/defaults` (mode 600, see `config/defaults.example`). The guard compares them OFFLINE against `/etc/shadow` hashes every 5 min (no login attempt, cannot lock anyone out; yescrypt accounts are reported 'unverifiable'). `gibraltar-ctl defaults remote` tests SSH with ONE try per account per 30 min, max 12 tries, stops on any lockout sign. `Gibraltar-Defaults.ps1` does WinRM/SMB/RDP (one account validation covers all three) and SQL, and refuses if the lockout threshold is 1-4. `gibraltar-ctl defaults first10` is the guided student checklist. Flagged accounts are queued for the next PCR round; Gibraltar never changes the password itself. |
| **Two-person sudo + decoy group** | `gibraltar-ctl sudo init2` (person B chooses a second, different passphrase), `sudo lock` (both sign the current sudoers, `sudoers.d`, PAM sudo file and sudo-group members), `sudo decoy [GROUP]` (real admin power moves to a differently named group; the standard `sudo`/`wheel` group gets only `id`, `whoami`, `true`, and every other attempt is logged and alerts), `sudo edit FILE`, `sudo add-admin|del-admin USER`. Every change needs BOTH passphrases, is shown as a diff first, is checked with `visudo`, refuses `NOPASSWD`/`!authenticate`, refuses to leave fewer than 2 working admins, and undoes itself if any step fails. The guard re-checks every 10 s and (enforce mode) restores a changed file, quarantines an extra `sudoers.d` file and removes an unapproved group member. Files are made immutable (`GIB_SUDO_IMMUTABLE=0` to disable); **patching the `sudo` package itself fails while they are locked**. Single-passphrase `approve` is refused for sudo files. |
| **Self-test ("try to break me")** | `gibraltar-ctl selftest [--deep] [--yes] [--only a,b] [--wait N]`. Plants HARMLESS fake attacks (all named `gibtest`): rogue account, cron job, profile.d script, extra SSH key, renamed bad program, terminal flooder, shell with an outbound connection, rogue sudoers rule + sudo-group member, unsigned config edit, corrupted key copy, log wiping, default-password account. For each it waits for the guard, judges DETECT (alert logged) and CONTAIN (undone, enforce mode only), cleans up (also on Ctrl-C; `--cleanup` removes leftovers) and prints PASS/FAIL. `--deep` also kills the guard, deletes a code copy and forges a stop flag, to test the watchers. Run it after install, after `enforce on`, and after any config change. It causes REAL alerts and incident drafts: tell teammates it is a drill. |
| **Firewall rule drift** | `gibraltar-pa-watch baseline|check|watch|defaults` (workstation): saves a known-good config ON the firewall, then reports a deleted or edited GIB rule, a rule inserted above the deny, a new firewall admin, a changed admin password, or a default admin password. `check --restore` loads the saved config and commits. |
| **Windows deep checks** | All scheduled tasks including `\Microsoft\*` (with program hashes), per-user Run keys, Winlogon, IFEO, SilentProcessExit, AppInit_DLLs, LSA, netsh, BootExecute, print monitors, time providers, accessibility programs, service program hashes, accounts by SID (renames reverted), GPOs + SYSVOL files, AdminSDHolder and domain-root permissions, Kerberos delegation, SQL Agent jobs, CLR assemblies, server/logon triggers, startup procedures. Signed Windows updates are absorbed; a Microsoft-signed program with a changed command line is not. |
| **Safe hardening** | `gibraltar-ctl harden audit|apply|confirm|rollback` for remote root login, `su` and the root password. Gated (needs two working admins; refuses if the SSH log shows root logging in, because that may be the scoring engine) and **auto-reverts** unless you confirm. sudo rules are audited, not rewritten. |

### Known limits of the new features
* On **yescrypt** systems (Debian 12, Ubuntu 22.04+) the password check cannot recompute the hash, so a hostile change within 15 minutes of a rotation round would be accepted. Rocky (SHA-512) is fully covered.
* Kicking an account ends **all** its SSH sessions, including a legitimate one.
* The audit log is append-only (`chattr +a`); deleting `/var/lib/gibraltar` needs `chattr -a` first.
* The Windows scripts (including the deep checks) and the firewall watcher have **never run on a real Windows lab or a real PAN-OS firewall**; the firewall watcher was tested only against a mock of the XML API, the database checks only against a mock `mysql`.
* Windows per-user Run keys cover users whose profile is *loaded* at the time (logged on); other profiles are not read. COM hijacking is not checked.
* The default-credential audit and student checklist are built (see below). Windows half `Gibraltar-Defaults.ps1` has **never been run on a real Windows host**. RDP is covered indirectly (same account password as WinRM/SMB), not by an RDP login.
* Boot/physical/hypervisor hardening is deliberately not automated: those layers belong to the competition infrastructure, and a bootloader password only adds a way to lock yourselves out.

## What is in the box

| Path | Purpose |
|---|---|
| `linux/bootstrap.sh` / `windows/bootstrap.ps1` | **Automatic installer**: downloads, verifies the SHA-256, installs prerequisites, detects the role, installs everything |
| `release/make-release.sh` | Builds the release files and prints the exact install commands with hashes filled in |
| `linux/install-guard.sh` | Installs the guard, three code copies and three watchers on a Linux server (used by the bootstrap) |
| `linux/gibraltar-quorum.sh` | The three watchers (A/B/C) |
| `linux/gibraltar-collector.sh` | Off-box receiver for heartbeats and log copies (run on the workstation) |
| `linux/gibraltar-keys.sh` | Passphrase key pair, signing, expiring tokens, encryption |
| `linux/gibraltar-harden.sh` | Safe root-login / su / root-password hardening |
| `linux/gibraltar-db.sh` | Database security snapshot / verify / restore |
| `linux/gibraltar-pa-watch.sh` | Palo Alto rule-drift and default-password watcher (workstation) |
| `windows/Gibraltar-Deep.ps1` | The deep Windows checks (loaded by Gibraltar-Guard.ps1) |
| `linux/chk-*.sh` | The checks, one file per theme, each documented for learning |
| `linux/gibraltar-cve.sh` | Pulls live CVE data from the Internet (Trivy) and lists what to patch |
| `linux/gibraltar-splunk-discover.sh` | Finds the search the scoring engine runs on Splunk |
| `linux/gibraltar-prompt.sh` | The 28-minute password-rotation prompt (leave running on the workstation) |
| `linux/gibraltar-guard.sh` | The engine: accounts, SSH keys, persistence, Nyan/terminal flooding, resource abuse, ports, service recovery, functional checks, advisories |
| `linux/gibraltar-ctl.sh` | The command students use (`gibraltar-ctl status`, `baseline`, `enforce on`, …) |
| `linux/gibraltar-backup.sh` | Approved known-good snapshot, verify, restore (configs + web code, quarantines web shells) |
| `linux/gibraltar-creds.sh` | Builds the `username,password` CSV for the Quotient **PCR** tab |
| `linux/gibraltar-dashboard.sh` | Run on the Ubuntu workstation: tests every service from outside, incl. SMTP→IMAP round trip |
| `windows/Gibraltar-Guard.ps1` | AD, MSSQL and Windows workstation guard (**untested**) |
| `firewall/render-firewall.sh` | Generates a default-deny PAN-OS rule set (CLI or web-UI table) for *your* addressing |
| `config/*.example` | Settings templates |
| `REQUIREMENTS-STATUS.md` | Honest status of all 76 requirements |

## Two modes: observe, then enforce

Everything starts in **observe** mode (alerts only). Turn containment on only
after the baseline is recorded and the scoring page is green:
`sudo gibraltar-ctl enforce on`. Containment is reversible: files are *moved* to
`/var/lib/gibraltar/quarantine`, never deleted, and the original state is kept.

## Install: one command per machine

Publish a release once (any HTTPS location every team can reach, e.g. a GitHub release):

```
bash release/make-release.sh        # builds gibraltar-4.0.tar.gz + .zip + SHA256SUMS, prints the commands
```

Then on **every Linux machine** (as root) and **every Windows machine** (elevated PowerShell):

```
sudo bash bootstrap.sh --url https://YOUR-HOST/gibraltar-4.0.tar.gz --sha256 <hash> --baseline --protected "student1 student2"
powershell -ExecutionPolicy Bypass -File .\bootstrap.ps1 -Url https://YOUR-HOST/gibraltar-4.0.zip -Sha256 <hash> -Baseline -Protected student1,student2
```

It refuses a download whose SHA-256 does not match, installs only the tools that are missing,
detects the role (Linux: Splunk / mail / e-commerce / workstation; Windows: domain controller /
SQL Server / workstation), installs the guard, the watchdog and the CVE scanner, and records the
baseline. **Containment stays OFF** until you add `--enforce` (or run `gibraltar-ctl enforce on`).
Run the baseline on a fresh machine at the drop flag, and read the list it prints.
Ask the White Team before pulling tools from the Internet; they must be free and available to every team.

## Runbook (first 30 minutes)

1. **Drop flag.** Log in, read the Welcome inject, open the scoring page.
2. **Install** on every machine (above). Leave the workstation's dashboard and rotation prompt running.
3. **Rotate default credentials** at once. On the workstation run `gibraltar-prompt`
   (settings in `~/.gibraltar-dash.conf`, `GIB_ROTATE_USERS`): it builds the CSV, shows it,
   rings the bell, and waits for ENTER after you upload it on the Quotient **PCR** tab, then repeats
   every 28 minutes. Never change a scored account's password on the host: the scorer would not know it.
4. **Firewall** (web UI or VM console):
   ```
   bash firewall/render-firewall.sh --public-prefix A.B.C --internal-prefix D.E.F \
        --outside-zone <zone> --inside-zone <zone> --ftp-host <host> --ftp-passive 50000-50100 > rules.set
   bash firewall/render-firewall.sh ...same options... --gui     # table for the web UI
   ```
   FTP/FTPS: `--ftp-host` opens 21, 990 and the passive range on that host. Set the **same** passive
   range in the FTP server (vsftpd: `pasv_min_port`/`pasv_max_port`) or data connections are dropped.
   Add `--ecom-https`, `--mail-pop3`, `--mail-submission` only if the scoring page lists them.
   Commit, check the scoring page, and if anything turns red roll back
   (`load config from GIB-BEFORE.xml`, then `commit`). Public services must stay reachable from
   **any** source; only block IPs you have proven hostile; never allow "scoring engine only".
5. **Per-machine settings** in `/etc/gibraltar/gibraltar.conf` (Linux) or the install parameters
   (Windows): protected accounts, expected page text, a test mailbox in a mode-600 netrc, FTP URL.
6. **Find the Splunk query** (on the Splunk server, after a few minutes of scoring):
   `sudo gibraltar-ctl splunk-discover` shows the searches in Splunk's audit log ranked by how often
   they run, plus which user and address call the search API (that is the scoring engine).
   `--apply` saves the best one; the guard then re-runs it every cycle.
7. **See what to patch:** `sudo gibraltar-ctl cve` lists every CVE affecting the installed packages
   (worst first) with the fixed version and the exact patch command. Data is re-pulled every 6 hours.
   Patch on purpose, one service at a time: `gibraltar-ctl patch`, then check the scoring page.
8. **Hourly:** `gibraltar-ctl incidents`, verify each draft, edit it, submit it. After any approved
   change run `sudo gibraltar-ctl backup`, and if you added accounts/cron jobs/services,
   `sudo gibraltar-ctl rebaseline`.

## How it handles the sneakier Red Team tricks

| Trick | What Gibraltar does |
|---|---|
| Rename `nyancat` to something innocent | Judges **behaviour**: any process writing hundreds of KB/s to a terminal for 3 checks is killed; executables whose **contents** contain the code are quarantined |
| Log in with an account that is in neither AD nor local accounts | Windows: successful logons by names that exist nowhere raise a CRITICAL alert; spraying of unknown names is counted with source IPs. Linux: accepted SSH logins for non-approved accounts raise an alert and the account check locks them |
| Rename a SQL login / borrow another login's identity | SQL logins are tracked by **SID**: a rename is detected and reverted. Sessions are judged by the login that **actually connected** (`original_login_name`), so `EXECUTE AS` impersonation is caught |
| Clear logs to hide it | Windows event 1102 / 104 and Linux truncated or deleted logs raise alerts; the incident draft is written before the evidence is lost |
| Plant persistence / SSH keys / web shells | Baseline comparison of cron, systemd, profiles, sudoers, PAM, keys, setuid files, web code; reversible quarantine |

## What students should know

* `gibraltar-ctl status` is the board (`CRIT` > `FAIL` > `WARN` > `OK`). A
  heartbeat warning means the guard is stopped or stuck.
* `gibraltar-ctl stop` is the authorised way to stop it; the watchdog restarts the
  guard after crashes or a Red Team `systemctl stop`, but respects `stop`.
* Incident drafts are **drafts**. They hold evidence and times; students must verify
  and complete them (impact, remediation).
* New legitimate accounts, cron jobs or services will look like attacks to an
  enforcing guard. Re-baseline after approved changes.

## What it does *not* do

* It does not do the injects. Injects and incident reports are worth a large share
  of the score; assign owners and reviewers.
* No interactive webmail login test, no authenticated RDP test, no authenticated SSH test (banner only).
* CVE data covers packages installed through the OS package manager. Software installed by other means
  (Splunk itself, a hand-built web app) needs its own vendor advisories. Patching is on demand
  (`gibraltar-ctl patch`), not automatic, on purpose: an untested patch during scoring can cause an outage.
* The behavioural flood detector can be fooled by a program that floods slowly (<200 KB/s) or writes to a
  file instead of a terminal; tune `GIB_FLOOD_BYTES`.
* It is not tamper-proof against a root-level attacker. The watchdog handles crashes
  and casual kills, not a determined adversary.

## 8-hour soak test (do this in a lab before the event)

- [ ] Run all guards 8 h with a scripted "Red Team" (rogue account, cron job, web shell, Nyan Cat, killed service).
- [ ] `heartbeat` never older than 2 minutes; no `timeout-*` warnings.
- [ ] `/var/lib/gibraltar` stays small (logs rotate at 5 MB; incidents capped at 300).
- [ ] Reboot each server mid-test: guard and watchdog come back on their own.
- [ ] `systemctl kill -s KILL gibraltar-guard` → back within ~35 s.
- [ ] Scoring-style checks stay green with enforce **on** (no self-inflicted outages).
- [ ] A restore from the approved snapshot works and the service passes its check afterwards.

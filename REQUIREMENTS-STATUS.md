# Requirement status (v4.0)
Legend: **Done** = implemented and exercised in the Linux sandbox · **Done (untested)** = written but not
run (Windows) · **Partial** = some of it · **Manual** = by design a student step · **No** = not built.

| # | Requirement | v4.0 |
|---|---|---|
| 1 | Identify Blue Team members | Done: protected / approved lists + baseline |
| 2 | Detect unauthorized accounts | Done (Linux); Done (untested) Windows |
| 3 | Auto-disable unauthorized accounts | Done with `enforce on` |
| 4 | Reset unauthorized account passwords | Done: set to a random unknown value, then locked |
| 5 | Rotate passwords every 28 min | Done: `gibraltar-prompt` (Linux) / `-PcrPrompt` (Windows) builds the CSV every 28 min, shows it, rings the bell and waits for you to confirm the upload. Quotient has no upload API, so a student still pastes it (by design) |
| 6 | Remove unauthorized admin permissions | Done |
| 7 | Detect re-enabled accounts | Done, and re-locks |
| 8 | Verify two working admins first | Done: account changes refused otherwise |
| 9 | Coordinate credential changes with scoring | Done via the PCR CSV workflow |
| 10 | No Blue Team group needed | Done |
| 11 | Distribution identification / role | Done: distro read from os-release; role auto-detected from installed software and listening ports, remembered, override with `GIB_ROLE` (`gibraltar-ctl role`) |
| 12–13 | Resource / per-user process monitoring | Done |
| 14 | Nyan Cat detection | Done: by name, by behaviour (any process flooding a terminal), and by content (a renamed executable that still contains the code) |
| 15 | Terminal flooding prevention | Done: a process writing >200 KB/s to a terminal for 3 checks is killed whatever it is called; its persistence is reverted. Does not stop someone typing `wall` messages |
| 16 | Resource exhaustion prevention | Partial: fork floods killed, CPU hogs reniced then killed |
| 17 | SSH key monitoring | Done, with quarantine/restore |
| 18 | Persistence detection | Done: cron, systemd, profile, sudoers, PAM, ld.so, SUID, new listeners |
| 19 | Automatic security patching | Partial: on demand (`gibraltar-ctl patch`), not automatic |
| 20 | Comprehensive CVE scanning | Done for OS packages: Trivy pulls the live vulnerability database from the Internet and lists every CVE with the fixed version and patch commands (`gibraltar-ctl cve`); Windows lists pending updates with CVE ids. Does not cover software installed outside the package manager (e.g. Splunk itself) |
| 21 | Auto-remove approved software | Done (Linux), dependency-checked |
| 22 | Verified configuration recovery | Done: approved snapshot, verify, validate, restore |
| 23 | Restore required website ports | Done: unit restart, then config restore |
| 24–27 | SQL auth monitoring, sessions, client IPs | Done (untested): failures + session inventory; successful-login history needs SQL auditing |
| 28 | SQL privilege change monitoring | Done (untested) |
| 29 | Unauthorized session containment | Done (untested on Windows): tracks SQL logins by SID so a renamed login is detected and renamed back; uses the ORIGINAL login so EXECUTE AS impersonation is caught; kills sessions of unknown logins. Logons by names that exist in neither AD nor local accounts, and cleared event logs, raise alerts. Linux: SSH logins by unknown accounts and truncated/deleted logs raise alerts |
| 30 | SQL configuration restoration | Partial: xp_cmdshell only |
| 31 | Integrated session monitoring | Done (untested) |
| 32–36 | Palo Alto / VyOS CLI collection and monitoring | Unchanged from v3.9 (kept) |
| 37–38 | Firewall exposure assessment / hardening | Partial: generated default-deny rule set; applying it is Manual (with rollback) |
| 39 | Firewall backup and recovery | Partial: rollback file saved by the rule set; not automated |
| 40 | Post-change service verification | Done: dashboard + `test security-policy-match` lines |
| 41–42 | SSH retry / network monitor autostart | Unchanged from v3.9 |
| 43 | HTTP verified recovery | Done |
| 44 | HTTPS content validation | Partial: content yes, certificate trust deliberately not enforced |
| 45 | SMTP end-to-end | Done in dashboard (needs a test mailbox) |
| 46–47 | POP3/IMAP expected content | Done (needs a test mailbox) |
| 48 | Webmail interactive login | No: page check only |
| 49 | FTP/FTPS | Done: firewall opens 21, 990 and the passive range; guard and dashboard check the banner, login and an expected file. You must pin the FTP server to the same passive range |
| 50 | DNS expected response | Done (dashboard; Windows guard) |
| 51 | SSH authenticated test | Partial: banner only |
| 52, 71 | Cross-machine ICMP / health | Done (dashboard) |
| 53 | Chrony remote validation | Done: real NTP request |
| 54–55 | Splunk query / management | Done: `gibraltar-ctl splunk-discover` reads Splunk's audit log to find the search the scorer really runs (and who/where it comes from); the guard then re-runs it every cycle |
| 56 | MSSQL SMB file + auth | Done (untested) |
| 57 | MSSQL RDP authenticated session | No: listener + service only |
| 58 | MSSQL query results | Done (untested) |
| 59 | AD WinRM command execution | Done (untested): loopback Invoke-Command |
| 60 | Windows startup before logon | Done (untested): SYSTEM scheduled task |
| 61 | Linux startup after reboot | Done (installer not run on systemd here) |
| 62 | Immediate crash recovery | Done (`Restart=always`, task restart) |
| 63–64 | Independent health / integrity | Done: watchdog, hash check, pristine copy |
| 65 | Automatic installation of all modules | Done: `bootstrap.sh` / `bootstrap.ps1` download, verify the SHA-256, install prerequisites, detect the role, install guard + watchdog + CVE scanner, optionally baseline/enforce. Needs you to publish a release (`release/make-release.sh`). Installer not run on real systemd/Windows |
| 66 | Completed-cycle heartbeat | Done |
| 67 | Log rotation | Done |
| 68 | Duplicate incident suppression | Done: file-based, survives restarts |
| 69 | Recovery from timeouts | Done (Linux hard limit); Partial on Windows |
| 70 | Central dashboard | Partial: service dashboard only; guard status is per host |
| 72 | Dynamic team identification | No: you pass your own addressing |
| 73 | Server role identification | Partial: explicit role setting |
| 74 | Verified assigned-network boundaries | Done: only configured addresses are probed |
| 75 | Permission validation | Partial: failures surface as warnings |
| 76 | Four-hour (now 8-hour) continuous test | **Not performed**: see the checklist in README |


## Added in 4.1 (your later requests)
| Request | Status |
|---|---|
| More comments / learning mode | Done: WHAT/WHY/ATTACK/ACTION above every check, `learn`, `explain` |
| Two more watchdogs (quorum) | Done and tested in the sandbox (installer not run on real systemd) |
| Password protected even to root | Partly: signed config/approvals/stop tokens; cannot be absolute against root |
| Pings to prove it is live | Done: signed heartbeats + collector (tested with OpenBSD nc only) |
| Encrypted password history; shred CSV | Done and tested |
| All persistence locations | Done on Linux; Windows deep checks NOT built |
| Trojaned system binaries | Done via rpm/dpkg (dpkg path exercised; rpm path not run) |
| Flood detection on all descriptors | Done and tested with real pseudo-terminals |
| Outbound connection watch | Done and tested (loopback) |
| SSH watched incl. encryption; kick intruders | Done; parsing tested, sshd-dependent parts need real servers |
| Webroot discovery; web shells | Done and tested (Apache + nginx configs, both roots, new vhost root) |
| Database backdoors (users, privileges, triggers, UDFs, admin tables) | Done; tested only against a mock `mysql` |
| Firewall rule-drift watcher (+ default admin password) | Done; tested only against a mock PAN-OS API |
| Windows deep checks (\Microsoft tasks, HKCU/Winlogon/IFEO, service hashes, SIDs, GPO/AdminSDHolder/delegation, SQL Agent/CLR/triggers) | Written and bracket-checked; NEVER RUN on Windows |
| Cloaking (public vs local view) | Done (needs GIB_WEB_PUBLIC_URL) |
| Weak/stolen credentials on approved accounts | Partly: password drift, still-default warning, new source address. Default-credential audit NOT built |
| Restore thrash / legit work / poisoned baseline | Done and tested |
| Firewall login / default credentials | Firewall: done (`gibraltar-pa-watch defaults`). Student checklist (`gibraltar-ctl defaults first10`) and default-credential audit: built. Linux offline + SSH tested (mock ssh); Windows `Gibraltar-Defaults.ps1` untested on real Windows |
| Block root login, restrict sudo/su/root password | Done as gated, auto-reverting `harden`; sudo is audit-only by design |
| Boot / physical / hypervisor | Information only, by design |

| Two-person sudo control + decoy sudo group | Done on Linux (`gibraltar-ctl sudo ...`), sandbox-tested with test groups and a temp sudoers. NOT tested against real `/etc/sudoers`, a real `sudo` login, or a package upgrade. Windows has no equivalent yet (local Administrators / Domain Admins changes) |

| Self-test (attack simulation) | Done (`gibraltar-ctl selftest`). Sandbox-tested in enforce mode: 12 scenarios pass, and it reports FAIL when the guard is stopped. `--deep` tests (guardkill, codecopy, fakestop) are NOT tested: the sandbox has no systemd or watchers |

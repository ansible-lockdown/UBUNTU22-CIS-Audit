# Changes to Ubuntu22-CIS-Audit

## CIS Benchmark 3.0.0

## December 2026 - QA fixes

- syver 0.20.0 minimum
- run_audit.sh: os-release fallbacks, syver default binary path
- goss.yml: partition discovery block
- goss.yml: section 6.1.x included for journald and rsyslog
- vars/CIS.yml: system_type, min_int_uid, sshd_config_file, sshd_limited, gui
- vars/CIS.yml: sshd aliveinterval 15, denyusers nobody, banner text
- vars/CIS.yml: generated from the role defaults
- CONTRIBUTING.md added, README Contributing section
- README: syver config and links
- 1.1.2.x: mount option tests skip with a reason when the partition is absent
- 1.1.2.x: fstab option regexps anchored
- 1.1.2.1.2-4: /tmp options read from tmp.mount when not in fstab
- 1.1.1.9, 1.1.1.11, 1.7.6, 1.7.7, 2.1.1, 2.1.2, 2.1.11, 3.1.3: audit gates follow the Server level
- 1.3.1.2: audit checks apparmor=0 absent only
- 1.5.2: running ptrace_scope passes at the configured value or stricter
- 5.3.3.2.1: difok values of 10 and above pass
- 1.5.6: apport defaults file optional once the package is removed
- 1.6.1: banner trimmed and split per line; dynamic motd check matches active lines only
- 1.7.4, 1.7.6, 1.7.8: dconf headers escaped, db name from variable
- 1.7.4: idle-delay range 1-900
- 1.7.5, 1.7.7, 1.7.9: locks checked per key in any lock file
- 1.7.8: autorun-never key typo
- 1.7.10: XDMCP check scoped to the xdmcp block
- 1.7.11: Wayland check reads the daemon block
- 2.1.2: avahi-daemon package
- 2.1.4: named.service mask path
- 2.1.6: vsftpd package
- 2.1.10: ypserv.service mask path
- 2.1.16: tftp.socket test removed
- 2.1.18: nginx-plus package test
- 2.1.20: skip when an X server or desktop is required
- 2.1.21: skip on mail servers, ports 25/465/587, postconf inet_interfaces, title
- 3.1.1: every grub.cfg linux line checked for ipv6.disable=1
- 3.1.2: wireless driver modules checked
- 3.2.1-3.2.4: deny-list tests
- 1.7.2, 1.7.3: gdm profile and gdm.d keyfiles checked
- 1.7.4: lock-enabled and user profile checked
- 1.7.5: lock-enabled lock checked
- 2.1.20: skip when a GUI is present
- 2.2.6: tnftp tested
- 2.4.1.9: group crontab accepted, cron.deny permissions tested
- 2.4.2.1: group daemon accepted, at.deny permissions tested, skip when at is not installed
- 1.5.4: fails on any hard core value other than 0
- 4.1.5: routed default awk filter fixed
- 5.1.x: sshd file tests read ubtu22cis_sshd_config_file
- 5.1.4: per-list anchored patterns, skip when sshd access lists are unmanaged
- 5.1.x: sshd config patterns anchored and case-insensitive
- 5.1.7: ClientAlive values anchored, greater than zero
- 5.1.16, 5.1.17: MaxAuthTries and MaxSessions ranges corrected
- 5.2.2: !use_pty check replaces always-pass sudoers.d test
- 5.2.4: ubtu22cis_sudoers_exclude_nopasswd_list users excluded, commented lines ignored
- 5.2.3: log file read from sudoers files at any path
- 5.2.4: continuation lines joined
- 5.2.6: timestamp_timeout 0-15 accepted
- 5.2.7: su group lookup anchored
- 5.2.7: su group members compared with ubtu22cis_sugroup_members
- 5.3.3.1.1: deny range per benchmark
- 5.3.3.1.2: unlock_time accepts 0 or 900 and above
- 5.3.3.1.3: root_unlock_time below 60 rejected
- 5.3.3.2.x: pwquality checks tolerate missing conf.d files
- 5.3.3.2.3: any compliant class or credit setting accepted
- 5.3.3.2.2, 5.3.3.3.1: minlen and remember upper ranges fixed
- 5.4.1.x: skip-reason on disruption_high skips
- 5.4.1.1-3: benchmark ranges, not the role value
- 5.4.1.6: accounts with a password hash only
- 5.4.2.4: locked root accepted
- 5.4.2.5: root PATH directory owner and mode checked
- 5.4.2.6: root umask check per benchmark, .bashrc path fixed
- 5.4.2.7: system accounts use UID_MIN and valid shells
- 5.4.3.1: commented nologin line ignored
- 5.4.3.2: timeout value, readonly and export checked per file
- 6.1.1.1.4, 6.1.1.2.x, 6.1.2.x: visible skip by syslog service
- 6.1.2.5: rsyslog.d read, mail.warn path fixed
- 6.1.2.6, 6.1.2.7: skip with a reason on a log server
- 6.1.2.7: spaced and legacy receive settings found
- 6.2.1.3, 6.2.1.4: every grub.cfg entry checked, backlog limit at least 8192
- 6.2.2.x: auditd.conf settings anchored
- 6.2.3.x: rules-file patterns anchored with grep -h
- 6.2.3.x: auid reads min_int_uid
- 6.2.3.3: sudo log path from the role setting
- 6.2.3.14: command key inside the rule toggle
- 6.2.3.20: immutable check anchored, last -e line
- 6.2.4.1-6.2.4.4: fail when auditd.conf sets no log directory
- 6.2.4.3: log_group read from active auditd.conf line
- 6.3.3: AIDE audit tool lines anchored, /usr/sbin accepted
- 7.1.2: /etc/passwd- tested
- 7.1.8: missing /etc/gshadow- accepted
- 7.1.10: opasswd.old tested
- 7.1.11, 7.1.12: benchmark mount filter, container storage skipped
- 7.1.12: subuid and subgid ranges skipped
- 7.1.11-7.1.13: skip with a reason when run_heavy_tests is false
- 1.2.1.1: no longer tied to run_heavy_tests
- unused legacy_boot removed
- 7.2.1: every account must be shadowed
- 7.2.2: empty password pattern fixed
- 7.2.9: interactive users from valid shells
- 7.2.10: dot files checked in every interactive home
- 1.7.1, 5.3.2.x, 5.3.3.3.x, 5.3.3.4.1, 5.4.2.7, 5.4.2.8, 7.2.10: skip with a reason when disruption_high is false
- 2.1.21: listening port match ends at the port
- 3.1.1: ipv6.disable=0 on a kernel line fails
- 3.1.1, 6.2.1.3, 6.2.1.4: memtest entries ignored
- 6.1.2.8: skip with a reason unless rsyslog

## October 2026 - QA fixes

- 1.3.1.4 complain mode test made dash-compatible and corrected
- 1.5.1 to 1.5.3 sysctl conf regex fixed, conflicting values detected
- 1.5.4 limits regex anchored to the file path
- 1.7.2 checks the dconf profile and the dconf db banner settings
- 1.7.3 checks the dconf profile and the dconf db disable-user-list setting
- 5.1.2 private key mode 0600 required when group is root
- 5.1.3 public host key perms test fixed: variable name, mask /133
- 5.1.2 and 5.1.3 find -name globs quoted
- 5.1.5 sshd_config.d Banner grep missing space fixed
- 5.3.3.4.1 and 5.3.3.4.2 brace expansion replaced with explicit file list
- 5.4.1.1 to 5.4.1.3 per-user checks flag each failing account
- 5.4.1.5 per-user INACTIVE check flags each failing account
- 5.4.1.6 exit status no longer depends on the last account
- 5.4.2.1 detects any non-root UID 0 account
- 5.4.2.2 and 5.4.2.3 GID 0 tests flag any non-root entry
- 5.4.2.5 root PATH test detects empty and relative entries
- 6.1.1.1.3 to 6.1.1.1.6 and 6.1.2.3 journald tests read systemd-analyze cat-config
- 6.1.1.2.4 checks not enabled and not active instead of masked
- 6.1.2.5 rsyslog rule regexes anchored and escaped
- 6.2.3.6 checks privileged rules, live rule test added
- 6.2.4.x log, config and tool tests report every non-compliant file
- 6.2.4.7 checks group owner instead of owner
- 6.3.2 cron check requires an aide --check or --update job
- 6.3.2 timer check no longer requires aidecheck.service running
- 7.1.13 lists SUID/SGID files, fails on unpackaged or modified ones
- 7.2.5 to 7.2.8 duplicate checks sort before uniq -d
- 7.2.9 owner check brace expansion and home field corrected
- 7.2.9 home directory mode check covers every home directory
- meta levels and level gates aligned to Profile Applicability
- vars/CIS.yml: ubtu22cis_ptrace_scope default added
- 2.1.21 title separator added
- 1.6.1 dynamic motd check matches literal escapes, not whitespace
- LICENSE: company name updated to MindPoint Group - A Quantum Sky Company
- 6.2.3.20 grep reads -e 2 as a pattern, not an option
- 5.4.1.1, 5.4.1.2, 5.4.1.3 and 5.4.1.5 per-user checks skipped unless ubtu22cis_disruption_high

## [v3.00_aug26] - based upon CIS v3.0.0

- v3.00_aug26 branch
  - 1.6.1: invalid YAML escapes aborted the audit
  - 1.7.2: banner quote collision aborted the audit
  - 3.1.1: misindented file key, CIS_ID corrected
  - 3.1.2 and 5.4.2.8: process substitution removed, dash safe
  - 7.2.3: /tmp writes removed, audit read only again
  - goss.yml: IPv6 include glob corrected, eight checks were unreachable
  - Rule IDs corrected in gates, titles and CIS_ID metadata
  - run_audit.sh: goss version parse fixed, aligned to latest version
  - Minimum goss version raised to 0.5.0
  - Titles updated for alignment
  - README goss links and version updated
  - gitignore patterns added, spelling corrected
  - several tests fixed

## [2026_April_QA] - based upon CIS v3.0.0

### QA Validation

- Cross-repo validation performed against Private-UBUNTU22-CIS remediation role
- Molecule testing confirmed audit integration runs successfully (pre and post remediation audits executed in container)
- **vars/CIS.yml:** Fixed `benchmark_version` from `2.0.0` to `3.0.0` — was stale from v2 and caused version mismatch with remediation repo
- **vars/CIS.yml:** Updated Section 4 comment from `Controls 4.1.x, 4.2.x, and 4.3.x` to `Controls 4.1.x - Configure UncomplicatedFirewall` — v3.0.0 Section 4 is Host Based Firewall (UFW only), removed references to iptables/nftables options
- **vars/CIS.yml:** Fixed `ubtu22cis_time_pool_name` (string) → `ubtu22cis_time_pool` (list of dicts with `name` and `options`) — goss test `cis_2.3.2.1.yml` uses `range .Vars.ubtu22cis_time_pool` expecting a list, was causing `map has no entry for key` error at runtime (fixes [#46](https://github.com/ansible-lockdown/UBUNTU22-CIS-Audit/issues/46)) - Thank you @LucasCorey-YaresIT
- **vars/CIS.yml:** Fixed `ubtu22cis_config_aide:` (null/empty) → `ubtu22cis_config_aide: true` — goss test checks `{{ if .Vars.ubtu22cis_config_aide }}` which fails on null values, causing `map has no entry for key` error (also [#46](https://github.com/ansible-lockdown/UBUNTU22-CIS-Audit/issues/46)) - Thank you @LucasCorey-YaresIT

---

### 3.0 updates - based upon CIS v3.0.0

### Added
- Updated for CIS v3.0.0 benchmark (306 controls)
- Max-concurrent option for audit script
- Manual designation added to applicable test titles
- Extended tests for multiple controls
- File test to use > 0.4.0 goss release
- Disable IPv6 method check
- Additional conditional checks (deny check, mount options)

### Changed
- Updated variable usage across test files
- Separated and reorganized mount option controls
- Updated 6.1.2 test structure
- Improved tests and variable usage (multiple sections)
- Updated to new test format (v2)
- Updated SSHD variables to list format
- Allowed for journal_upload user
- Updated levels as per issue #9
- Improved testing for apparmor options
- Updated regex patterns
- Section 1-4 benchmark version updates
- Updated minimum version requirement
- Updated goss documentation link

### Fixed
- Fixed typo in MACs test
- Fixed typos across multiple test files (section 1-7)
- Fix incorrect var in cis_1.4.1.yml
- Fix typo in CIS.yml
- Fixed path references (thanks to @Loz, @Rafouf69)
- Fixed test for 5.2.3 as per issue #39
- Updated 2.4 test for v2 alignment (thanks to #34, #36 @Rafouf69)
- Fixed file locations for multiple controls
- Fixed regex typos
- Corrected filenames
- Improved tests and feedback (thanks to @wh-zfy issue #30)
- Updated exit status possibilities

### Removed
- Removed files not required for v3.0.0
- Removed unnecessary variables
- Removed quote causing error

### Security
- Updated script for security audit improvements

---

## 2.0 updates - based upon CIS 2.0.0

- Complete rewrite
  - number ordering changed
  - section 7 added
  - tests rewritten
  - ntp no longer an option
- run_audit script updated

## 1.0 updates - based on CIS 1.0.0

script improvements
Several tests improved
sshd mac/ciphers/kex method updated
more tests migrated to file from command
multiline banner now there
1.4.2 updated thanks to @loz on discord community
several other control and tests updates and logic improved thanks to @loz
new variable ubtu22cis_disable_dynamic_motd to set to true if you are not loading dynamic variables

- #9 thanks to @zac90
- #11 thanks to @big-yellow-duck
- #13 thanks to @berdugonoa
- #17 thanks to @LoZZoL
- #18 thanks to @LoZZoL

## 0.2 updates

Several control updates and new tests
adopted new goss binary >= 0.4.0 now required

## 0.1 initial release

- Based on CIS 1.0

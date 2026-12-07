# CLAUDE.md

Project guidance for working in `Sysmon-Config-and-Custom-Event-Viewer-Views`.

## Repository Overview

- `install/config.xml` — Microsoft Sysmon configuration (schema `4.50`, based on SwiftOnSecurity `sysmon-config` v74 under CC BY 4.0) with `<HashAlgorithms>*</HashAlgorithms>` and HTTP/HTTPS ports (`80`, `443`) enabled under Event ID 3.
- `install/cmd.bat` — helper command to install Sysmon (`.\Sysmon64.exe -accepteula -i .\config.xml`). Users download `Sysmon64.exe` directly from Microsoft Sysinternals; do not commit Microsoft binaries.
- `views/*.xml` — 17 Windows Event Viewer Custom View definitions targeting `Microsoft-Windows-Sysmon/Operational` (last 30 days).
- `other/` — third-party Sysmon Tools by Nader Shallabi (`SysmonBox`, `SysmonShell`, `SysmonView`, plus schema diagrams and `other/README.md`).

## Conventions & Rules

- **No sensitive data:** Never commit `SysmonViewDB`, `.evtx` files, `eventlog.xml`, `.pcap`/`.pcapng`, or logs containing hostnames, usernames, command lines, or IP addresses.
- **No Microsoft Sysinternals binaries:** Do not commit `Sysmon.exe`, `Sysmon64.exe`, or `Eula.txt` (restricted by Sysinternals EULA).
- **XML validity:** Keep `install/config.xml` and `views/*.xml` well-formed XML (escape `&` as `&amp;`, `<` as `&lt;`).
- **README maintenance:** Keep `README.md` bilingual (Bulgarian + English with matching content). If files or folders change, keep the folder tree in `README.md` strictly alphabetically sorted at every level — and ask before editing it.
- **Git commits:** Use the repository-local GitHub no-reply email (`git config --local user.email`). Keep commits focused and verify `git status` before pushing.

# SOC Analyst Practice Hub

A portfolio of three defensive SOC labs. This repository contains lab reports and selected evidence; lab instructions, analysis tools, and source datasets are not included.

## Lab 1 — Windows Security Log Analysis

Reviewed Windows Security events to distinguish suspicious indicators from routine administration.

- Analyzed successful and failed logons, event details, time ranges, and logon types.
- Correlated credential, privilege, account-management, and share-access events.
- Documented findings and limitations using synthetic data.
- **Report:** [Windows Security Log Analysis (PDF)](<Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/reports/Windows-Security-Log-Analysis.pdf>)
- **Evidence:** [25 screenshots](<Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/>)

## Lab 2 — Log Analysis with CLI Tools

Analyzed a fictional Apache access log using Linux command-line tools.

- Summarized request volume, clients, status codes, paths, methods, and timing.
- Reviewed scanner-like and web-attack-like patterns as investigative leads—not proof of compromise.
- Practiced log inspection with `awk`, `sed`, and `cut`.
- **Completion report:** [Lab 2 report](<Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/reports/LAB-2-COMPLETION-REPORT.md>)
- **Report template:** [Apache Log Analysis template](<Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/reports/LOG-ANALYSIS-REPORT-TEMPLATE.md>)
- **PDF report:** [Log Analysis report (PDF)](<Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/reports/Log_Analysis_Kali_Evidence_Report.pdf>)
- **Evidence:** [11 screenshots](<Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/>)

## Lab 3 — Remote Access Tools

Reviewed SSH and SFTP remote-access workflows using FileZilla, WinSCP, PuTTY, and MobaXterm.

- **Completion report:** [Lab 3 report](<Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/reports/LAB-3-COMPLETION-REPORT.md>)
- **Report template:** [Remote Access Tools template](<Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/reports/REMOTE-ACCESS-TOOLS-REPORT-TEMPLATE.md>)
- **PDF report:** [Remote Access Tools (PDF)](<Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/reports/Remote_Access_Tools.pdf>)
- Screenshots are not currently included in the repository.

## Skills Practiced

- Windows Security event review and correlation
- Offline analysis of synthetic logs
- Linux command-line log analysis
- Evidence-based reporting and documenting limitations
- SSH/SFTP security considerations and file-integrity checks

## Scope and Safety

These exercises are for defensive learning with synthetic data and systems you own or are explicitly authorized to investigate. Indicators and log patterns are investigative leads; by themselves, they do not prove compromise, attribution, or unauthorized activity.

## Privacy

The Lab 3 PDF is currently included in this repository. Check it for personal or machine-identifying information, and redact or remove sensitive details before sharing it publicly. Do not publish passwords, private keys, credentials, or real production logs.

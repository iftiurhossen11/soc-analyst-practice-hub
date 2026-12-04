# SOC Analyst Practice Hub

A portfolio of four defensive SOC practice labs. This repository contains reports and selected evidence; lab instructions, analysis tools, and source datasets are not included.

## Lab 1 — Windows Security Log Analysis

Reviewed Windows Security events, including successful and failed logons, event details, time ranges, account activity, and privilege indicators.

**Report**
- [Windows Security Log Analysis (PDF)](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/reports/Windows-Security-Log-Analysis.pdf)

**Screenshots**
- [01 — PowerShell version](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/01-powershell-version.png)
- [02 — Recent Security events](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/02-recent-security-events.png)
- [03 — Filter successful logons](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/03-filter-successful-logons.png)
- [04 — Format successful logons](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/04-format-successful-logons.png)
- [05 — Filter events by time range](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/05-filter-security-events-time-range.png)
- [06 — Time-range event results](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/06-time-range-event-results.png)
- [07 — Last-hour event results](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/07-last-hour-event-results.png)
- [08 — Failed logon event details](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/08-failed-logon-event-details.png)
- [09 — Failed logon details continuation](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/09-failed-logon-details-continuation.png)
- [10 — Failed logon event XML](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/10-failed-logon-event-xml.png)
- [11 — Failed logon summary table](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/11-failed-logon-summary-table.png)
- [12 — Source IP analysis query](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/12-source-ip-analysis-query.png)
- [13 — Top targeted accounts](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/13-top-targeted-accounts.png)
- [14 — Failed logons by type](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/14-failed-logons-by-type.png)
- [15 — Explicit credentials events](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/15-explicit-credentials-events.png)
- [16 — Special privilege events](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/16-special-privilege-events.png)
- [17 — Analysis script initialization](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/17-analysis-script-initialization.png)
- [18 — Failed logon analysis output](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/18-failed-logon-analysis-output.png)
- [19 — Successful logon analysis output](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/19-successful-logon-analysis-output.png)
- [20 — Account management analysis output](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/20-account-management-analysis-output.png)
- [21 — Privilege indicator analysis output](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/21-privilege-indicator-analysis-output.png)
- [22 — CSV export command](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/22-csv-export-command.png)
- [23 — HTML report export command](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/23-html-report-export-command.png)
- [24 — Offline analyzer synthetic demo](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/24-offline-analyzer-synthetic-demo.png)
- [25 — Event Viewer synthetic demo](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%201%20%E2%80%94%20Windows%20Security%20Log%20Analysis/screenshots/25-event-viewer-synthetic-demo.png)

## Lab 2 — Log Analysis with CLI Tools

Analyzed a fictional Apache access log using Linux command-line tools. Reviewed request volume, clients, status codes, paths, methods, timing, and scanner-like patterns as investigative leads—not proof of compromise.

**Report**
- [Log Analysis with Kali (PDF)](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/reports/Log_Analysis_Kali_Evidence_Report.pdf)

**Screenshots**
- [Kali environment](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-00-environment.png)
- [Apache log sample](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-01-log-sample.png)
- [Request count](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-02-request-count.png)
- [Status codes](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-03-status-codes.png)
- [Nikto activity](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-04-nikto-activity.png)
- [SQL-like patterns](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-05-sql-patterns.png)
- [HTTP methods](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-06-http-methods.png)
- [Sed review](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-07-sed-review.png)
- [Cut fields](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-08-cut-fields.png)
- [Full analysis run](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-09-full-runner.png)
- [Generated report](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%202%20%E2%80%94%20Log%20Analysis%20with%20CLI%20Tools/screenshots/kali-10-generated-report.png)

## Lab 3 — Remote Access Tools

Reviewed SSH and SFTP workflows with FileZilla, WinSCP, PuTTY, and MobaXterm in a virtual lab.

**Report**
- [Remote Access Tools (PDF)](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/reports/Remote_Access_Tools.pdf)

**Screenshots**
- [01 — VirtualBox Manager](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-01-virtualbox-manager.jpeg)
- [02 — Ubuntu Server console](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-02-ubuntu-server-console.jpeg)
- [03 — FileZilla connection setup](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-03-filezilla-connection-setup.jpeg)
- [04 — FileZilla SFTP session](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-04-filezilla-sftp-session.jpeg)
- [05 — WinSCP login](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-05-winscp-login.jpeg)
- [06 — WinSCP SFTP session](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-06-winscp-sftp-session.jpeg)
- [07 — PuTTY configuration](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-07-putty-configuration.jpeg)
- [08 — PuTTY SSH session](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-08-putty-ssh-session.jpeg)
- [09 — MobaXterm start screen](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%203%20%E2%80%94%20Remote%20Access%20Tools/screenshots/source-09-mobaxterm-start-screen.jpeg)

## Lab 4 — Security Monitoring Tools

**Report**
- [Security Monitoring Tools (PDF)](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/reports/Security_Monitoring_Tools.pdf)

**Screenshots**
- [01 — VirtualBox Manager](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/01-virtualbox-manager.jpeg)
- [02 — Ubuntu Server console](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/02-ubuntu-server-console.jpeg)
- [03 — FileZilla connection setup](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/03-filezilla-connection-setup.jpeg)
- [04 — FileZilla SFTP session](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/04-filezilla-sftp-session.jpeg)
- [05 — WinSCP login](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/05-winscp-login.jpeg)
- [06 — WinSCP SFTP session](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/06-winscp-sftp-session.jpeg)
- [07 — PuTTY configuration](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/07-putty-configuration.jpeg)
- [08 — PuTTY SSH session](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/08-putty-ssh-session.jpeg)
- [09 — MobaXterm start screen](https://github.com/iftiurhossen11/soc-analyst-practice-hub/blob/main/Module%201/Lab%204%20%E2%80%94%20Security%20Moitoring%20Tools/screenshots/09-mobaxterm-start-screen.jpeg)

## Skills Practiced

- Windows Security event review and correlation
- Offline analysis of synthetic logs
- Linux command-line log analysis
- Evidence-based reporting and documenting limitations
- SSH/SFTP security considerations
- Reviewing security tools and lab evidence

## Scope, Safety, and Privacy

Use synthetic data and systems you own or are explicitly authorized to investigate. Indicators and log patterns are investigative leads, not proof of compromise or attribution. Review PDFs and screenshots for personal or machine-identifying information before sharing them publicly. Never publish passwords, private keys, credentials, or real production logs.

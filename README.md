# SOC Analyst Practice Hub

An evidence archive for three defensive SOC labs. Lab instructions, source datasets, and analysis tools are not included; the reports and screenshots document the work and its findings.

## Lab 1 — Windows Security Log Analysis

**Focus:** Investigate Windows Security events and distinguish suspicious activity from routine administration.

- Review successful and failed logons, time ranges, event XML fields, source addresses, and logon types.
- Correlate events such as explicit-credential use, privilege assignments, account changes, and share access.
- Analyze a synthetic dataset offline and document findings, limitations, and follow-up evidence.
- **Reports:** [Report archive](<Module 1/Lab 1 — Windows Security Log Analysis/reports/>), including the [supplemental PDF](<Module 1/Lab 1 — Windows Security Log Analysis/reports/WINDOWS-SECURITY-LOG-ANALYSIS-REPORT-SUPPLEMENTAL.pdf>).
- **Screenshots:** [25 evidence images](<Module 1/Lab 1 — Windows Security Log Analysis/screenshots/>) covering PowerShell queries, event details, summaries, offline analysis, and report exports.

## Lab 2 — Log Analysis with CLI Tools

**Focus:** Analyze a fictional Apache access log with Linux command-line tools.

- Count requests and unique clients; summarize status codes, paths, methods, and activity by time.
- Review scanning and web-attack-like request patterns as investigative leads, not proof of compromise.
- **Reports:** [Report archive](<Module 1/Lab 2 — Log Analysis with CLI Tools/reports/>), including the completion report, report template, and [supplemental PDF](<Module 1/Lab 2 — Log Analysis with CLI Tools/reports/LOG-ANALYSIS-KALI-EVIDENCE-REPORT-SUPPLEMENTAL.pdf>).
- **Screenshots:** [11 Kali evidence images](<Module 1/Lab 2 — Log Analysis with CLI Tools/screenshots/>) showing the sample log, counts, status codes, pattern review, command-line exercises, and generated report.

## Lab 3 — Remote Access Tools

**Focus:** Compare secure SSH and SFTP administration tools in an isolated, host-only virtual lab.

- Use FileZilla and WinSCP for SFTP, and PuTTY and MobaXterm for SSH.
- Verify the SSH host-key fingerprint, transfer a harmless test file, compare SHA-256 hashes, and document cleanup.
- **Reports:** [Report archive](<Module 1/Lab 3 — Remote Access Tools/reports/>), with a sanitized completion summary and report template. The original PDF is local-only.
- **Screenshots:** [Screenshot archive](<Module 1/Lab 3 — Remote Access Tools/screenshots/>). The nine original screenshots are local-only and excluded from Git because they contain identifying details.

## Privacy

The original Remote Access PDF and screenshots contain personal and machine-identifying information. They remain local and are excluded by `.gitignore`; do not force-add or publish them.

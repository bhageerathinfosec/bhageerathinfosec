# Bhageerath Lohiya

**Aspiring SOC Analyst · Windows log analysis · Email security**

I build Python tools to investigate security alerts. My current projects focus on two questions. What happened before a successful Windows login? When does an email deserve a closer look even if its authentication checks passed?

[LinkedIn](https://www.linkedin.com/in/bhageerathlohiya/) · [Project repositories](https://github.com/bhageerathinfosec?tab=repositories)

## Featured projects

### [PhishGuard](https://github.com/bhageerathinfosec/PhishGuard) · Email triage

In one investigation, an email reported SPF, DKIM and DMARC passes. No local rule matched. One reputation engine flagged a linked domain as suspicious, moving the case from **0 to 25/100**. I marked it for review because the domain report alone could not establish where the link would take the recipient.

The tool extracts headers, compares link destinations, hashes attachments and records case summaries in SQLite. I tested the workflow with four synthetic messages and 15 automated tests.

[Read the sample investigation](https://github.com/bhageerathinfosec/PhishGuard/blob/main/docs/Case-study.md) · [Explore v2.0.0](https://github.com/bhageerathinfosec/PhishGuard/releases/tag/v2.0.0)

### [LoginWatch](https://github.com/bhageerathinfosec/LoginWatch) · Windows authentication monitoring

I built a local collector to correlate failed Windows logons (4625) with successful logons (4624). The Flask dashboard lets me review the sequence, inspect the account and logon type, and export evidence for an investigation.

## Lab in progress

I am setting up Wazuh in VMware. My next milestone is to enroll a Windows endpoint, confirm that authentication events reach the manager and document a test alert from detection through triage.

## Tools and training

![Python](https://img.shields.io/badge/Python-245579?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-245579?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-155E75?style=flat-square&logo=sqlite&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-155E75?style=flat-square&logo=flask&logoColor=white)
![VirusTotal](https://img.shields.io/badge/VirusTotal-33458A?style=flat-square&logo=virustotal&logoColor=white)

- **arcX** · Foundation Level Threat Intelligence Analyst, December 2026
- **Manipal University Jaipur** · MCA, expected 2028
- **JNVU Jodhpur** · B.A.–B.Ed., 2024

I am looking for entry-level SOC analyst opportunities in Dubai and remote roles open to candidates based in India.

## Repository activity

[![PhishGuard latest commit](https://img.shields.io/github/last-commit/bhageerathinfosec/PhishGuard?label=PhishGuard&style=flat-square)](https://github.com/bhageerathinfosec/PhishGuard/commits/main/)
[![LoginWatch latest commit](https://img.shields.io/github/last-commit/bhageerathinfosec/LoginWatch?label=LoginWatch&style=flat-square)](https://github.com/bhageerathinfosec/LoginWatch/commits/main/)

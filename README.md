# Network Protocol Security Assessment & VAPT

![Status](https://img.shields.io/badge/Status-Completed-success)
![Category](https://img.shields.io/badge/Category-Cybersecurity-blue)
![Platform](https://img.shields.io/badge/Platform-Kali_Linux-557C94)
![Type](https://img.shields.io/badge/Type-Network_VAPT-red)
![Findings](https://img.shields.io/badge/Findings-12-orange)

## Project Overview

An independent, hands-on cybersecurity project focused on
network vulnerability assessment, service enumeration,
protocol security analysis, packet-level validation,
risk classification and professional VAPT reporting.

The assessment was conducted against a designated
Metasploitable 2 virtual machine using Kali Linux
and VMware Workstation.

## Project Objectives

- Identify accessible network services.
- Analyze insecure protocol configurations.
- Perform non-destructive security validation.
- Inspect network traffic and protocol behavior.
- Research historical CVEs and CWE classifications.
- Document findings and remediation recommendations.
- Prepare a professional VAPT assessment report.

## Assessment Environment

| Component | Technology |
|---|---|
| Assessment Machine | Kali Linux 2026.3 |
| Target Machine | Metasploitable 2 |
| Virtualization | VMware Workstation |
| Assessment Period | 03-17 December 2026 |
| Assessment Type | Network Security Assessment |

## Tools Used

- Nmap
- Wireshark
- TShark
- tcpdump
- cURL
- Netcat
- smbclient
- capinfos
- Linux Networking Utilities
- SHA256 Evidence Verification

## Assessment Methodology

The assessment methodology was adapted from relevant
concepts in PTES and NIST SP 800-115.

1. Scope and rules of engagement
2. Host discovery
3. TCP and UDP enumeration
4. Service and version identification
5. Protocol security assessment
6. Controlled vulnerability validation
7. Packet capture and analysis
8. CVE and CWE research
9. Risk classification
10. Remediation recommendations and reporting

## Assessment Results

| Metric | Result |
|---|---:|
| Selected Port Combinations | 25 |
| Open | 16 |
| Closed | 8 |
| Open or Filtered | 1 |
| Protocols Assessed | 5 |
| Documented Findings | 12 |
| Historical CVE Candidates | 5 |
| Collected Screenshots | 23 |

## Severity Distribution

| Severity | Count |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 5 |
| Low | 3 |
| Informational | 4 |
| Total | 12 |

Severity ratings are provisional and reflect
the observed laboratory conditions.

## Security Findings

| ID | Finding | Severity |
|---|---|---|
| NET-001 | Technology Information Disclosure | Informational |
| NET-002 | Missing HTTP Security Headers | Informational |
| NET-003 | Anonymous FTP Access | Informational |
| NET-004 | Unencrypted FTP Communication | Informational |
| NET-005 | Weak SSH Key Exchange Algorithms | Medium |
| NET-006 | Deprecated SSH Encryption Ciphers | Medium |
| NET-007 | Legacy SSH MAC Algorithms | Low |
| NET-008 | Deprecated SSH Host Key Algorithms | Low |
| NET-009 | Unencrypted Telnet Communication | Medium |
| NET-010 | SMBv1 Protocol Enabled | Medium |
| NET-011 | SMB Message Signing Disabled | Medium |
| NET-012 | Anonymous SMB Share Access | Low |

## Protocol Security Assessment

| Protocol | Security Observations |
|---|---|
| HTTP | Information disclosure and missing headers |
| FTP | Anonymous access and cleartext communication |
| SSH | Legacy cryptographic algorithms |
| Telnet | Cleartext authentication and session data |
| SMB | SMBv1, disabled signing and guest access |

## Historical CVE Research

- CVE-2011-2523
- CVE-2008-0166
- CVE-2008-5161
- CVE-2007-2447
- CVE-2010-0926

These CVEs are research candidates only.
Target applicability remains unconfirmed.
They are excluded from the documented finding totals.

## Project Deliverables

- [Professional VAPT Report (PDF)](reports/Network_Protocol_VAPT_Report.pdf)
- [Protocol Validation Summary](evidence/sanitized/protocol-validation-summary.md)

## Skills Demonstrated

- Network Vulnerability Assessment
- Network Security Analysis
- TCP/IP and Protocol Analysis
- Service Enumeration
- Security Configuration Review
- Wireshark Packet Analysis
- CVE and CWE Research
- Risk Classification
- Evidence Integrity Verification
- Technical Security Reporting

## Assessment Limitations

- Testing was limited to selected ports and services.
- Network isolation was not independently verified.
- Historical CVE applicability remains unconfirmed.
- No CVE exploitation was performed.
- Remediation and retesting were not performed.
- Raw captures and private evidence are not published.

## Ethical Disclaimer

This project was conducted for educational purposes
and professional cybersecurity skill development.

Security testing must only be performed against
explicitly authorized systems in an isolated environment.

## Author

**Rohit Mundhe**

- B.Tech in Computer Engineering
- EC-Council Certified Ethical Hacker (CEH)
- Cybersecurity and VAPT Enthusiast

## Project Status

Core technical assessment and reporting completed.
Remediation and retesting not performed.

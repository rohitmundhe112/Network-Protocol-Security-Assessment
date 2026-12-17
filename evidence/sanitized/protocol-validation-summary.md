# Protocol Security Validation Summary

## Assessment Environment

- Assessment type: Authorized educational lab assessment
- Assessment platform: Kali Linux
- Target: Metasploitable 2
- Virtualization: VMware Workstation
- Assessment period: December 2026

## Technical Validation

| Protocol | Port | Verified Observation |
|---|---|---|
| HTTP | 80/TCP | Technology disclosure and missing security headers |
| FTP | 21/TCP | Anonymous access and cleartext communication |
| SSH | 22/TCP | Legacy cryptographic algorithms supported |
| Telnet | 23/TCP | Cleartext credentials and interactive session data |
| SMB | 139,445/TCP | SMBv1, disabled signing and anonymous directory listing |

## Packet-Level Validation

| Protocol | Captured Packets | Observation |
|---|---:|---|
| FTP | 414 | Cleartext communication |
| SSH | 153 | Encrypted session after key exchange |
| Telnet | 120 | Readable authentication and command data |
| SMB | 84 | Anonymous session and directory listing |

Packet counts represent total packets in the
respective saved captures.

## Sanitization Policy

- Authentication credentials omitted.
- Raw packet captures excluded from publication.
- Raw scan transcripts retained privately.
- Unreviewed screenshots excluded.
- Historical CVE applicability remains unconfirmed.
- Severity ratings are provisional.
- Remediation and retesting were not performed.
- Network isolation was not independently verified.

This document summarizes observed evidence.
It is not a replacement for original packet captures
or raw technical evidence.

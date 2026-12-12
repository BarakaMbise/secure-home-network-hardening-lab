# Security Event Investigation Report

## Investigation Overview

- Investigation ID: SEC-001
- Date: December 12, 2026
- Environment: Authorized home network security lab
- Target: GL.iNet Opal router
- Data Source: Router system logs collected via SSH
- Investigation Method: Linux CLI log analysis

## Executive Summary

Router security logs were collected and analyzed
to identify authentication activity, DNS security
events, DHCP activity, and encrypted DNS operation.

## Security Event Summary

| Event | Count |
|---|---:|
| Successful SSH public-key authentications | 15 |
| Failed SSH password attempts identified | 1 |
| DNS rebinding security alerts | 2 |
| Firewall denial log matches | 0 |
| Observed DHCP clients | 2 |
| Strict TLS startup messages | 3 |
| DNSSEC disabled messages | 3 |

## Finding SEC-001: Failed SSH Authentication

- Severity: Low
- Target account: root
- Source: Known internal administrative workstation
- Authentication method: Password
- Assessment: Likely benign administrative activity
- Exact cause: Not independently confirmed

A single failed password authentication was
identified. No evidence of compromise was
established from this event.

## Finding SEC-002: DNS Rebinding Detection

- Severity: Informational
- Classification: Controlled security test
- Observed alerts: 2
- Control effectiveness: Validated

The router detected and rejected upstream DNS
responses containing private IPv4 addresses
during controlled security testing.

## Finding SEC-003: Encrypted DNS Validation

- Protocol: DNS over TLS
- Resolver: Cloudflare
- Transport: TCP 853
- Local DNS proxy: Stubby
- TLS authentication: Strict

Established connections to the configured
upstream resolvers were observed.

## Evidence Integrity

SHA-256 checksum verification was completed
successfully for:

- Collected router security logs
- DNS baseline configuration backup

Both files matched their recorded checksums.

## Limitations and Residual Risks

- IPv6 DNS enforcement was deferred.
- Client-side DNS over HTTPS bypass was not tested.
- Local DNSSEC validation remains disabled.
- Centralized SIEM integration was deferred.
- Firewall-denial logging was not validated.
- Zero matching firewall log entries does not
  establish that no traffic was blocked.
- Log analysis covers the collected snapshot only.

## Conclusion

Security monitoring capabilities were demonstrated
through secure log collection, event aggregation,
authentication investigation, DNS security testing,
and evidence integrity verification.

Sensitive raw logs and configuration backups
are retained privately outside the public repository.

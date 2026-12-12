# Secure Home Network Hardening & Security Assessment

## Project Overview

An end-to-end network security assessment and
hardening project conducted against a live,
personally owned GL.iNet Opal router.

The project applies enterprise cybersecurity
principles to a residential network through
vulnerability assessment, attack surface reduction,
secure administration, encrypted DNS, network
segmentation, security event investigation,
and evidence-based control validation.

## Objectives

- Identify unnecessary network service exposure.
- Assess authentication and cryptographic controls.
- Reduce the network attack surface.
- Implement secure administrative access.
- Protect upstream DNS communications.
- Segment untrusted IoT devices.
- Investigate router security events.
- Document remediation and residual risks.
- Verify security evidence integrity.

## Lab Environment

| Component | Technology |
|---|---|
| Router | GL.iNet Opal GL-SFT1200 |
| Firmware | 4.8.3 |
| Router OS | OpenWrt 18.06 |
| Assessment workstation | Ubuntu Linux |
| Client testing | Windows PowerShell |
| Virtualization | Microsoft Hyper-V |
| Network scanning | Nmap |
| Firewall | iptables / OpenWrt |
| SSH server | Dropbear |
| DNS resolver | dnsmasq |
| Encrypted DNS | Stubby / Cloudflare |
| Wireless security | WPA2-PSK / WPA3-SAE |
| Evidence integrity | SHA-256 |

## Assessment Methodology

1. Asset discovery and baseline enumeration.
2. Network service and cryptographic assessment.
3. Risk identification and prioritization.
4. Security configuration remediation.
5. Independent post-remediation testing.
6. Reboot persistence validation.
7. Security event collection and investigation.
8. Evidence integrity verification.
9. Residual risk documentation.

## Key Security Outcomes

| Metric | Result |
|---|---|
| TCP ports assessed | 1,000 |
| Baseline open TCP ports | 5 |
| Post-remediation open TCP ports | 4 |
| Detected open port reduction | 20% |
| Unnecessary SMB service removed | 1 |
| SSH public-key authentication events | 15 |
| Historical password failure identified | 1 |
| Controlled DNS rebinding alerts | 2 |
| SHA-256 integrity checks passed | 2 of 2 |

The 20% metric represents a reduction in detected
open TCP ports, not a quantified reduction in
overall cybersecurity risk.

## Implemented Security Controls

### 1. Attack Surface Reduction

Identified an active kernel-based SMB service
(ksmbd) despite disabled Samba settings in the
administrative interface.

Removed unnecessary TCP 445 exposure and
validated remediation through independent
Nmap rescanning and a system reboot.

### 2. Secure Administrative Access

- Implemented SSH public-key authentication.
- Restricted SSH password authentication.
- Conducted positive and negative authentication tests.
- Assessed legacy SSH cryptographic algorithms.
- Enforced HTTPS administrative access.

### 3. DNS Security

- Configured authenticated DNS over TLS.
- Implemented Cloudflare upstream DNS.
- Verified TCP 853 connections.
- Enabled DNS rebinding protection.
- Generated controlled DNS rebinding test events.
- Enforced conventional IPv4 DNS redirection.
- Validated TCP and UDP port 53 redirection counters.

### 4. Wireless Security and IoT Segmentation

- Configured a dedicated guest network for IoT devices.
- Established separate IPv4 network segments.
- Verified a dedicated guest firewall zone.
- Configured WPA2/WPA3-SAE transition mode
  on the 5 GHz guest network.
- Enabled wireless client isolation.
- Verified default-deny guest firewall policies.
- Validated restricted access to the trusted
  router management address.
- Confirmed continued guest internet connectivity.

### 5. Security Monitoring and Investigation

- Collected router logs through authenticated SSH.
- Investigated successful and failed authentication.
- Analyzed DNS rebinding security alerts.
- Reviewed DHCP activity.
- Examined encrypted DNS service events.
- Generated security event summaries.
- Verified collected evidence using SHA-256.

### 6. Firmware Security Assessment

- Identified installed firmware and kernel versions.
- Assessed legacy operating system components.
- Identified a pending firmware update.
- Documented upgrade and regression testing plans.

Firmware remediation remains pending.
Specific CVE applicability has not been established.

## Network Architecture

    Internet
        |
    Upstream Network
        |
    GL.iNet Opal Router
        |
        +-- Trusted LAN
        |   +-- Administrative workstation
        |   +-- Trusted endpoints
        |
        +-- Guest / IoT Network
            +-- Separate firewall zone
            +-- WPA2/WPA3-SAE
            +-- Wireless client isolation
            +-- Internet access permitted

    Router DNS
        |
    dnsmasq
        |
    Stubby
        |
    Authenticated TLS / TCP 853
        |
    Cloudflare DNS

## Security Framework Alignment

This project demonstrates practical concepts
associated with:

- NIST CSF 2.0: Identify, Protect, Detect.
- CIS Control 4: Secure Configuration.
- CIS Control 7: Continuous Vulnerability Management.
- CIS Control 8: Audit Log Management.
- CIS Control 12: Network Infrastructure Management.
- CIS Control 13: Network Monitoring and Defense.

Framework references indicate conceptual alignment,
not formal compliance or certification.

## Tools and Technical Skills

Nmap, Linux, OpenWrt, iptables, SSH, Dropbear,
dnsmasq, Stubby, TLS, DNS, TCP/IP, PowerShell,
Bash, SHA-256, Hyper-V, vulnerability management,
network segmentation, security event analysis,
risk assessment and change management.

## Limitations and Residual Risks

- IPv6 DNS enforcement was deferred.
- Client-side DoH bypass was not tested.
- Local DNSSEC validation remains disabled.
- Centralized SIEM integration was deferred.
- Full guest-to-LAN isolation requires further testing.
- Guest-to-guest isolation was not functionally tested.
- Individual WPA3 client negotiation was not verified.
- Main wireless networks remain on WPA2-PSK.
- Firmware upgrade remains pending.
- Legacy cryptographic algorithms require review.
- Comprehensive UDP and WAN exposure assessment
  remains outside the completed scope.
- Full application regression testing remains pending.

## Future Improvements

- Perform firmware upgrade and regression testing.
- Integrate router telemetry with Splunk.
- Implement automated security event reporting.
- Validate IPv6 security controls.
- Expand IoT isolation testing.
- Develop firewall-denial detection use cases.
- Assess DNSSEC and encrypted DNS bypass controls.

## Evidence Handling

Raw security logs, private SSH keys, credentials,
configuration backups and sensitive device identifiers
are retained privately.

Only reviewed and sanitized documentation is intended
for public distribution.

## Authorization

All testing was conducted against personally owned
infrastructure in an authorized home lab environment.

## Author

Baraka Mbise

Network & Security Analyst
CompTIA Security+ | ITIL Foundation

# Network Security Risk Register

Assessment Date: December 11, 2026
Asset: GL.iNet Opal GL-SFT1200
Firmware: 4.8.3 (displayed)
Target: 192.168.8.1

| ID | Finding | Priority | Status |
|---|---|---|---|
| NET-001 | Unnecessary ksmbd service exposure | High | Remediated; reboot persistence validated; full functional regression pending |
| NET-002 | Privileged SSH password authentication enabled | Medium | Remediated; public-key authentication successful; password authentication rejected |
| NET-003 | HTTP transport security | Medium | HTTPS enforcement validated; TCP 80 remains open |
| NET-004 | Upstream DNS privacy not verified | Medium | Mitigated; authenticated DNS over TLS and IPv4 DNS redirection validated; bypass testing incomplete |
| NET-005 | LLMNR enabled on Ubuntu interfaces | Medium | Open |
| NET-006 | Firmware vulnerability status unknown | Medium | Open |
| NET-007 | WAN-to-LAN isolation not validated | High | Open |
| NET-008 | Untrusted self-signed TLS certificate | Medium | Open |
| NET-009 | Legacy CBC cipher suite support | Low | Hardening opportunity |
| NET-010 | Legacy Dropbear SSH implementation v2017.75 | Medium | CVE applicability pending |
| NET-011 | SSH listening on all IPv4 and IPv6 interfaces | Medium | WAN firewall compensating controls confirmed; functional testing pending |
| NET-012 | Legacy ssh-rsa host-key algorithm | Medium | Confirmed through SSH negotiation |
| NET-013 | Default firewall INPUT policy permits unmatched traffic | Medium | Configuration confirmed; interface assessment pending |
| NET-015 | Legacy SHA-1 SSH key exchange algorithms | Medium | Confirmed |
| NET-014 | Legacy HMAC-SHA1 support | Low | Hardening opportunity |

## Baseline Metrics

- TCP ports scanned: 1000
- Open TCP ports: 5
- Closed TCP ports: 995
- Scan duration: 60.54 seconds

## Assessment Limitations

Risk priorities are preliminary.
Open ports do not establish exploitable vulnerabilities.
WAN exposure has not been tested.
UDP services have not been assessed.
Firmware CVE applicability requires verification.

## Additional Wireless and Firmware Findings

| ID | Finding | Priority | Status |
|---|---|---|---|
| NET-016 | Legacy wireless authentication | Medium | Mitigated through WPA2-PSK/WPA3-SAE configuration |
| NET-017 | IoT devices require a separate trust boundary | High | Guest network configured; isolation testing pending |
| NET-018 | Available firmware update | Pending assessment | Vendor release notes and update applicability review pending |
| NET-019 | Guest network inter-client communication | Medium | Assessment pending |

Priorities are preliminary and subject to
independent security validation.

## Additional Security Control Assessments

| Finding | Priority | Status |
|---|---|---|
| Unencrypted upstream DNS | Medium | Remediated - authenticated DNS over TLS validated |
| DNS rebinding exposure | Medium | Remediated - controlled detection test passed |
| Client IPv4 DNS bypass | Medium | Remediated for tested TCP/UDP port 53 traffic |
| IoT network segmentation | High | Implemented - partially validated |
| Legacy guest wireless authentication | Medium | WPA2/WPA3 transition mode configured |
| Guest wireless lateral movement | Medium | AP isolation configured - functional testing pending |
| Outdated manufacturer firmware | Medium | Upgrade pending |
| IPv6 DNS enforcement | Medium | Deferred |
| Client-side encrypted DNS bypass | Medium | Not assessed |
| Local DNSSEC validation | Medium | Disabled - further assessment required |
| Centralized security monitoring | Low | Deferred to Phase 2 |

## Guest Firewall Policy Validation

- INPUT: REJECT
- FORWARD: REJECT
- OUTPUT: ACCEPT
- Guest-to-WAN forwarding: Enabled
- DHCP exception: UDP 67-68
- DNS exception: TCP/UDP 53

Configuration assessment: PASS

Functional tests confirmed restricted access to
the trusted router management address while
preserving internet connectivity.

Comprehensive isolation testing remains pending.

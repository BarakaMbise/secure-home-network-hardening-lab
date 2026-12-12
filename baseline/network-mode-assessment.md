# Network Mode Security Assessment

## Control NET-CTRL-001

- Device: GL.iNet Opal (GL-SFT1200)
- Firmware: 4.8.3 (displayed)
- Assessment Date: December 11, 2026
- Selected Mode: Router
- Assessment Method: Administrative UI inspection
- Configuration Status: PASS
- Operational Validation: Pending

## Security Objective

Establish a private routed network behind an
untrusted shared wireless network.

## Security Controls

- Network Address Translation (NAT)
- Firewall boundary
- Independent DHCP server
- Separate private network

## Risk Addressed

Potential unauthorized access from devices
connected to the shared upstream network.

## Framework Alignment

- CIS Control 12: Network Infrastructure Management
- NIST CSF 2.0: PR.IR-01

## Evidence

02-network-mode-baseline.png

## Limitations

Configuration inspection confirms router mode.
Firewall effectiveness and network isolation
require additional operational testing.

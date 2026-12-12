# Firmware Security Assessment

## Asset Information

- Assessment date: December 12, 2026
- Manufacturer: GL.iNet
- Model: Opal GL-SFT1200
- Installed firmware: 4.8.3
- Latest listed stable firmware: 4.8.5
- Operating system: OpenWrt 18.06 (LEDE)
- Kernel: Linux 4.14.90
- Architecture: MIPS sf19a28
- BusyBox: 1.29.3

## Assessment Methodology

- Authenticated SSH configuration assessment
- Operating system and kernel enumeration
- Manufacturer firmware release comparison
- Firmware lifecycle and patch status review

## Findings

- Installed firmware is behind the latest stable release.
- Legacy operating system and kernel components detected.
- Manufacturer support remains active.
- Specific CVE applicability requires further investigation.

## Risk Classification

Priority: Medium (preliminary)
Status: Open - remediation pending

## Remediation Plan

1. Review manufacturer release notes.
2. Create a secure configuration backup.
3. Verify firmware compatibility and checksum.
4. Schedule a maintenance window.
5. Install the approved stable firmware.
6. Validate connectivity and security controls.
7. Perform post-upgrade vulnerability assessment.

## Post-Upgrade Regression Testing

- SSH public-key authentication
- Password authentication restrictions
- SMB service exposure
- HTTPS enforcement
- DNS over TLS
- DNS rebinding protection
- IPv4 DNS enforcement
- Guest network segmentation
- WPA2-PSK/WPA3-SAE configuration
- Firewall policies

## References

https://dl.gl-inet.com/?model=sft1200

## Limitations

Firmware upgrade has not been performed.
Individual CVE applicability has not been confirmed.
Vendor security backports require verification.

# Network Attack Surface Reduction Report

## Asset
GL.iNet Opal GL-SFT1200

## Assessment Date
December 11, 2026

## Methodology
Equivalent pre-remediation and post-remediation
Nmap TCP service enumeration scans.

## Baseline Metrics
- TCP ports scanned: 1000
- Open TCP ports: 5
- Closed TCP ports: 995
- Scan duration: 60.54 seconds

## Post-Remediation Metrics
- TCP ports scanned: 1000
- Open TCP ports: 4
- Closed TCP ports: 996
- Scan duration: 61.05 seconds

## Improvement
- Unnecessary listening services removed: 1
- Reduction in detected open TCP ports: 20%
- SMB exposure on TCP 445 eliminated

## Root Cause
Active kernel-based SMB service (ksmbd)
despite disabled Samba configuration in the UI.

## Validation Status
- Runtime remediation: PASS
- Independent targeted rescan: PASS
- Comparable 1000-port rescan: PASS
- Reboot persistence: PASS

## Evidence
baseline/opal-tcp-baseline.nmap
validation/opal-tcp-post-remediation.nmap
validation/ksmbd-post-remediation.txt

## Limitations
Assessment covers the selected TCP ports
from the Ubuntu VM network perspective.
WAN exposure and UDP services have not
been validated.

Open port reduction does not directly
quantify overall cybersecurity risk reduction.

## Remediation Persistence Validation

Assessment date: December 11, 2026

- Pre-reboot uptime: 3 hours
- Post-reboot uptime: 6 minutes
- ksmbd automatic startup: Disabled
- TCP 445 listener: Not detected
- Active SMB server processes: None detected
- Independent TCP 445 rescan: Closed

Result: PASS - Remediation survived a system reboot.

Evidence:
- validation/ksmbd-pre-reboot.txt
- validation/ksmbd-post-reboot.txt
- validation/ksmbd-post-reboot-runtime.txt

Functional regression testing remains pending.

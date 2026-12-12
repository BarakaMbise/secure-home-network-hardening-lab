# NET-001: SMB Service Remediation

## Date
December 11, 2026

## Asset
GL.iNet Opal GL-SFT1200

## Initial Finding
TCP port 445 remained open despite Samba
being disabled in the administration panel.

## Root Cause
An active kernel-based SMB server (ksmbd)
was identified through authenticated
runtime inspection.

## Remediation
Stopped the unnecessary ksmbd service.

## Before Remediation
445/tcp open microsoft-ds syn-ack

## After Remediation
445/tcp closed microsoft-ds conn-refused

## Validation Method
Independent TCP connection and service
enumeration using Nmap from Ubuntu.

## Evidence
validation/smb-service-reassessment.txt
validation/ksmbd-post-remediation.txt

## Result
PASS - Runtime remediation validated.

## Remaining Actions
- Verify persistent startup configuration.
- Validate normal network functionality.
- Perform controlled reboot.
- Confirm remediation persists after reboot.

## Residual Risk
WAN-side exposure and specific CVE
applicability have not been assessed.

## Framework Alignment
CIS Safeguard 4.8:
Uninstall or Disable Unnecessary Services.

NIST CSF 2.0:
PR.PS-01 Configuration Management.

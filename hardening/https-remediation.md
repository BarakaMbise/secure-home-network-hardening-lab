# HTTPS Management Plane Hardening

## Finding ID
NET-003

## Asset
GL.iNet Opal GL-SFT1200

## Implementation Date
December 11, 2026

## Baseline Configuration
- HTTP returned 200 OK.
- HTTPS returned 200 OK.
- Force HTTPS was disabled.

## Remediation
Enabled Force HTTPS through the native
router administration interface.

## Post-Remediation Results
- HTTP returns 302 Moved Temporarily.
- HTTP redirects to HTTPS.
- HTTPS service remains available.

## Certificate Assessment
- Certificate type: Self-signed
- Subject: console.gl-inet.com
- Issuer: GLiNet
- IP SAN: 192.168.8.1
- Valid from: June 9, 2026
- Valid until: June 8, 2028
- Default certificate trust: Failed

## Security Improvement
HTTPS enforcement reduces exposure to
unencrypted administrative communication.

## Residual Risk
The self-signed certificate is not trusted
by the default client trust store.

## Validation Status
HTTPS enforcement: PASS
Certificate trust: FAIL
WAN isolation: Pending validation

## Evidence
baseline/web-security-assessment.txt
baseline/tls-certificate-assessment.txt
validation/https-post-remediation.txt

## Framework Alignment
- CIS Control 3: Data Protection
- CIS Control 4: Secure Configuration
- CIS Control 12: Network Infrastructure Management
- NIST CSF 2.0: PR.DS-02

# Finding NET-003: HTTP Transport Security

## Asset
GL.iNet Opal GL-SFT1200

## Assessment Method
HTTP and HTTPS header inspection using curl.

## Observed Results
- TCP 80: HTTP 200 OK
- TCP 443: HTTPS 200 OK
- Server: nginx 1.26.1
- HTTP-to-HTTPS redirect: Not observed
- HSTS header: Not observed
- X-Frame-Options: DENY
- Cache-Control: no-store, no-cache

## Risk Rating
Medium (provisional)

## Potential Impact
Unencrypted administrative traffic may be
susceptible to interception or manipulation.

## Recommended Remediation
- Enforce HTTPS administration.
- Disable HTTP access if supported.
- Validate TLS certificate configuration.
- Restrict administration to trusted devices.

## Evidence
baseline/web-security-assessment.txt

## Status
Open - Pending remediation

## Limitations
Credential transmission was not tested.
TLS certificate trust was not verified.
WAN-side exposure was not assessed.

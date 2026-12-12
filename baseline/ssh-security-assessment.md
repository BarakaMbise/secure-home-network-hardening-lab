# SSH Security Assessment

## Asset
GL.iNet Opal GL-SFT1200

## Assessment Date
December 11, 2026

## SSH Implementation
Dropbear v2017.75

## Assessment Methodology
- Nmap service enumeration
- Authenticated configuration inspection
- OpenSSH verbose protocol negotiation
- Cryptographic algorithm enumeration

## Confirmed Findings
- Root password authentication enabled
- SSH listening on all IPv4 and IPv6 addresses
- Legacy ssh-rsa host-key algorithm
- Diffie-Hellman Group 1 SHA-1 supported
- Diffie-Hellman Group 14 SHA-1 supported
- HMAC-SHA1 supported

## Positive Security Controls
- Curve25519 key exchange supported
- ECDH key exchange supported
- AES-128-CTR supported
- AES-256-CTR supported
- HMAC-SHA256 supported
- Public-key authentication supported

## Negotiated Algorithms
- KEX: curve25519-sha256@libssh.org
- Host key: ssh-rsa
- Cipher: aes128-ctr
- MAC: hmac-sha2-256
- Compression: none

## Recommended Remediation
- Implement key-based authentication
- Disable password-based SSH authentication
- Restrict SSH access to trusted networks
- Investigate vendor-supported firmware updates
- Remove legacy cryptographic algorithms where supported

## Assessment Limitations
WAN accessibility has not been validated.
Specific CVE applicability remains unverified.
Legacy algorithm support does not establish exploitation.
Nmap SSH scripts did not return algorithm details.

## Evidence
baseline/ssh-cryptographic-debug.txt
baseline/ssh-server-algorithms.txt
baseline/ssh-algorithm-assessment.txt
baseline/ssh-hostkey-assessment.txt

## Framework Alignment
- CIS Safeguard 4.6: Securely Manage Enterprise Assets and Software
- CIS Safeguard 4.8: Uninstall or Disable Unnecessary Services
- NIST CSF 2.0: PR.PS-01
- NIST CSF 2.0: PR.AA-03

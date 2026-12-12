# Cryptographic Security Assessment

## Asset
GL.iNet Opal GL-SFT1200

## Firmware
4.8.3 (displayed)

## Assessment Tools
- Nmap 7.80
- OpenSSL
- curl

## Nmap Assessment Results
- TLS 1.2 detected
- Seven supported cipher suites detected
- Minimum cipher strength grade: A
- ECDHE key exchange
- X25519 elliptic curve
- Forward secrecy supported
- TLS compression disabled
- Server cipher preference

## Cipher Suite Distribution
- AES-GCM: 2
- ChaCha20-Poly1305: 1
- AES-CBC: 4

## Positive Security Controls
- Modern authenticated encryption supported
- Ephemeral key exchange supported
- No legacy SSL protocols detected
- TLS 1.0 and 1.1 not detected

## Hardening Opportunities
- Prefer AEAD cipher suites
- Investigate removal of CBC cipher suites
- Independently verify TLS 1.3 support
- Resolve self-signed certificate trust

## Assessment Limitations
Nmap cipher grades do not represent overall
TLS security. Protocol support requires
independent validation.

## Evidence
baseline/tls-cipher-assessment.txt
baseline/tls-certificate-assessment.txt
baseline/tls-protocol-validation.txt

## Framework Alignment
- CIS Control 3: Data Protection
- CIS Control 4: Secure Configuration
- NIST CSF 2.0: PR.DS-02

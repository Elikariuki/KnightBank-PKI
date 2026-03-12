# KnightBank PKI — Secure Document Transmission System

A Public Key Infrastructure (PKI) implementation simulating a bank's secure payroll document upload and verification system. The system enforces end-to-end document integrity, authenticity, and non-repudiation using X.509 certificates, digital signatures, and CRL-based revocation checking.

---

## Overview

The system consists of three components running on separate operating systems:

- **Client** — Signs payroll documents using a CA-issued X.509 certificate and uploads them over HTTPS
- **Bank Web Server** — Hosts the upload portal and performs signature and certificate validation via PHP/OpenSSL
- **PKI Server** — Acts as the Certificate Authority (CA), issues certificates, and publishes Certificate Revocation Lists (CRLs)

---

## Features

- HTTPS enforcement with forward secrecy (ECDHE key exchange)
- RSA-2048 key pairs with AES-128-CBC encrypted private keys
- SHA-256 document digital signatures
- X.509 certificate validation including:
  - Trusted CA chain verification
  - Expiry checking
  - CRL-based revocation checking
- Web-based payroll upload with real-time validation feedback

---

## Repository Structure

```
.
├── upload.html              # Payroll upload web form
├── upload.php               # Server-side signature & certificate validation
├── CARootCert-Kbank.cer     # KnightBank Root CA certificate
├── Websrv-Kbank.cer         # Web server TLS certificate
├── certs/
│   ├── kazi.cer             # User certificate (valid)
│   ├── Kariuki.cer          # User certificate (valid)
│   ├── Yvan.cer             # User certificate (valid)
│   ├── James.cer            # User certificate (valid)
│   └── Moe.cer              # User certificate (test scenario)
└── docs/
    ├── NK-instructions.txt  # OpenSSL command reference
    └── Readme.txt           # Setup notes
```

---

## Setup

### Prerequisites

- OpenSSL
- Apache or Nginx with PHP
- Three separate OS environments (VMs recommended)

---

### 1. Generate the CA Root

```bash
# Generate CA private key (AES-128-CBC encrypted)
openssl genpkey -outform pem -algorithm rsa -pkeyopt rsa_keygen_bits:2048 \
  -aes-128-cbc -pass pass:<YOUR_PASSPHRASE> -out CA-Kbank-Priv.key

# Generate self-signed root certificate (365 days)
openssl req -new -x509 -outform pem -sha256 -set_serial 0xA \
  -key CA-Kbank-Priv.key -days 365 -out CARootCert-Kbank.cer
```

### 2. Generate the Web Server Certificate

```bash
# Generate web server private key
openssl genpkey -outform pem -algorithm rsa -pkeyopt rsa_keygen_bits:2048 \
  -aes-128-cbc -pass pass:<YOUR_PASSPHRASE> -out Websrv-Kbank-Priv.key

# Generate CSR
openssl req -new -outform pem -key Websrv-Kbank-Priv.key -out Websrv-Kbank.csr

# Sign with CA to issue certificate
openssl x509 -req -in Websrv-Kbank.csr -CA CARootCert-Kbank.cer \
  -CAkey CA-Kbank-Priv.key -set_serial 0x300 -sha256 \
  -extfile websrv.txt -days 365 -out Websrv-Kbank.cer
```

### 3. Issue User Signing Certificates

```bash
# Generate user private key
openssl genpkey -outform pem -algorithm rsa -pkeyopt rsa_keygen_bits:2048 \
  -aes-128-cbc -pass pass:<YOUR_PASSPHRASE> -out User1-Priv.key

# Generate CSR
openssl req -new -outform pem -key User1-Priv.key -out User1.csr

# Create key usage extension file (User1Sign.txt)
echo "keyUsage=digitalSignature, nonRepudiation" > User1Sign.txt

# Sign CSR with CA
openssl x509 -req -in User1.csr -CA CARootCert-Kbank.cer \
  -CAkey CA-Kbank-Priv.key -set_serial 0x101 -days 90 -sha256 \
  -extfile User1Sign.txt -out User1.cer
```

---

## Signing & Verifying Documents

```bash
# Sign a document
openssl dgst -sha256 -sign User1-Priv.key -out User1-Sig.bin document.txt

# Extract public key from certificate
openssl x509 -inform pem -in User1.cer -pubkey -out User1-Pub.key

# Verify signature
openssl dgst -sha256 -verify User1-Pub.key -signature User1-Sig.bin document.txt
```

---

## Certificate Revocation

```bash
# Generate CRL
openssl ca -config openssl.cnf -gencrl \
  -keyfile CA-Kbank-Priv.key -cert CARootCert-Kbank.cer \
  -out CAKbank.crl.pem

# Revoke a certificate
openssl ca -config openssl.cnf -revoke User2.cer \
  -keyfile CA-Kbank-Priv.key -cert CARootCert-Kbank.cer

# Verify certificate against CRL
openssl verify -verbose -crl_check \
  -CRLfile CAKbank.crl.pem -trusted CARootCert-Kbank.cer User2.cer
```

---

## How `upload.php` Works

When a payroll file is uploaded alongside its signature and signer certificate, the server performs the following checks in order:

1. **Signature validation** — Verifies the SHA-256 digital signature against the uploaded file using the public key extracted from the submitted certificate
2. **CA trust check** — Confirms the certificate was issued by KnightBank's trusted root CA
3. **Revocation check** — Validates the certificate against the current CRL to detect revoked or expired certificates

Results for each check are displayed on the page immediately after upload.

---

## Test Certificate Scenarios

The `certs/` directory contains certificates covering the following test cases as required by the project spec:

| Certificate | Scenario |
|---|---|
| Valid user cert | Normal successful upload |
| Expired cert | Server should report expiry |
| Revoked cert | Server should report revocation |
| Non-CA-issued cert | Server should reject as untrusted |

---

## Algorithms Used

| Purpose | Algorithm |
|---|---|
| Key generation | RSA-2048 |
| Private key encryption | AES-128-CBC |
| Document signing | SHA-256 with RSA |
| TLS | HTTPS with ECDHE (forward secrecy) |
| Certificate format | X.509 PEM |

---


# LOGBOOK 11 — FSI — Public Key Infrastructure (PKI) — Group 4 — Turn 13  
## PKI, HTTPS, MITM, and Compromised CA

#### Team
- Guilherme Sá — up202409670  
- Iara Brás — up202208825
- Henrique Vilarinho — up202307037  

---

# Overview

The goal of this SEED lab is to get hands-on experience with **Public Key Infrastructure (PKI)** and to understand:

- how a **Certificate Authority (CA)** creates trust by issuing certificates;
- how **X.509 certificates** are used by **HTTPS** servers (Apache);
- why PKI normally prevents **Man-In-The-Middle (MITM)** attacks (even if DNS is manipulated);
- what goes wrong if a **trusted CA is compromised** (private key stolen).

Domains used in our setup:
- Legitimate website: `www.sa2025.com`
- Alias / base domain (also accepted by our setup): `sa2025.com`
- Target domain for MITM demo: `www.example.com`

---

# 1. Task 1 — Becoming a Certificate Authority (CA)

## 1.1 Goal

Create our own **Root CA** and generate a **self-signed** root certificate.  
This root certificate will be used later to sign server certificates (so the browser can build a trust chain).

---

## 1.2 Preparing the CA environment (demoCA)

OpenSSL’s `openssl ca` command expects a CA “database” structure to track issued certificates (serial numbers, issued index, etc.).  
We prepared the `demoCA/` directory and its required files (`index.txt`, `serial`, etc.).

> Screenshot: demoCA configuration  
![Configuring demoCA](Pictures/Logbook11_-_Task1_-_configuring_demoCA.png)

---

## 1.3 Generating the CA key and self-signed certificate

We generated:
- `ca.key` — CA private key  
- `ca.crt` — CA public certificate (self-signed)

This certificate represents the **root of trust** for this lab.

> Screenshot: CA key/cert generation  
![Generating CA key/cert](Pictures/Logbook11_-_Task1_-_generating_key.png)

---

## 1.4 Inspecting the CA certificate

We inspected the CA certificate with `openssl x509 -text -noout` to understand its fields and extensions.

> Screenshots: ca.crt (part 1 and 2)  
![ca.crt](Pictures/Logbook11_-_Task1_-_ca.crt.png)  
![ca.crt p2](Pictures/Logbook11_-_Task1_-_ca.crt_p2.png)

### (a) Where do we see it is a CA certificate?
In the certificate extensions, **Basic Constraints** contains:
- `CA:TRUE`

This indicates the certificate can act as a Certificate Authority.

### (b) Where do we see it is self-signed?
The certificate is self-signed because:
- `Issuer` is the same as `Subject`

Meaning: the certificate was signed by the key belonging to itself.

### (c) RSA parameters (e, d, n, p, q)

To document the RSA parameters used by our **Root CA**, we extracted them from:
- the **CA private key** (`ca.key`) → contains the full private RSA key (n, e, d, p, q)
- the **CA certificate** (`ca.crt`) → contains only the public key (n, e) and key size

#### From the CA certificate (public key parameters)

From the `ca.crt` details (Subject Public Key Info), we can confirm:

- **n** (modulus) appears under **Modulus**
- **e** (public exponent) appears under **Exponent**
- the key size is shown (e.g., 4096-bit)

> Screenshot(s): CA certificate public-key parameters  
![CA cert public key parameters](Pictures/Logbook11_-_Task_1_-_RSA_from_ca.crt.png)  

#### From the CA private key (full RSA parameters)

From the `ca.key` details:

- **n** (modulus) appears under **modulus**
- **p** and **q** appear under **prime1** and **prime2**
- **d** (private exponent) appears under **privateExponent**
- **e** (public exponent) appears under **publicExponent**

> Screenshot: CA key — modulus (n)  
![CA key modulus](Pictures/Logbook11_-_Modulus.png)

> Screenshot: CA key — primes (p and q)  
![CA key primes](Pictures/Logbook11_-_Task1_-_Primes_from_ca.key.png)

> Screenshot: CA key — exponents (e and d)  
![CA key exponents](Pictures/Logbook_11_-_Exponents_from_ca.key.png)

---

# 2. Task 2 — Server CSR (www.sa2025.com) + SAN

## 2.1 Goal

Generate a server key pair and a **Certificate Signing Request (CSR)** for our HTTPS website.  
We also add **SAN (Subject Alternative Name)** because modern browsers validate hostnames primarily through SAN (and not only CN).

---

## 2.2 Generating server.key and server.csr

We generated:
- `server.key` — server private key  
- `server.csr` — certificate request including identity fields + SAN

> Screenshot: generating server.key / server.csr  
![Generate server.key & server.csr](Pictures/Logbook11_-_Task2_-_generate_server.key_server.crt.png)

---

## 2.3 Inspecting CSR and confirming SAN

We checked the CSR fields with `openssl req -in server.csr -text -noout` and confirmed SAN entries were included.

> Screenshots: server.csr (part 1 and 2)  
![server.csr](Pictures/Logbook_11_-_Task2_-_server.csr.png)  
![server.csr pt2](Pictures/Logbook_11_-_Task2_-_server.csr_pt2.png)

---

# 3. Task 3 — Issuing the Server Certificate (signed by our CA)

## 3.1 Goal

Turn the CSR into an actual X.509 certificate (`server.crt`) by signing it with our CA (`ca.crt` + `ca.key`).  
This makes the certificate “trusted” **only if** the browser trusts our CA.

---

## 3.2 Policy and extension copying (SAN)

By default, OpenSSL may ignore extensions from a CSR when producing a final certificate.  
To keep SAN, we updated the CA config to copy extensions (e.g., `copy_extensions = copy`) and adjusted policy as needed.

> Screenshot: policy/config update  
![policy update](Pictures/Logbbok_11_-_Task2_-_policy_update.png)

---

## 3.3 Signing the CSR and verifying server.crt

We signed the CSR and produced `server.crt`.  
We inspected the final certificate to confirm:
- `Issuer` is our CA  
- `Subject` matches our website  
- SAN includes the expected domains

> Screenshots: server.crt (part 1 and 2)  
![server.crt](Pictures/Logbook_11_-_Task2_-_server_crt.png)  
![server.crt pt2](Pictures/Logbook_11_-_Task2_-_server.crt_pt2.png)

---

# 4. Task 4 — Deploying HTTPS on Apache (container)

## 4.1 Goal

Configure Apache to serve our website through **HTTPS**, using:
- the server certificate (`server.crt`)
- the server private key (`server.key`)

Then validate browser behaviour before/after trusting our CA.

---

## 4.2 Apache SSL VirtualHost configuration

We configured an Apache SSL VirtualHost on port 443:
- `ServerName www.sa2025.com`
- alias (base domain): `sa2025.com`
- and the certificate/key paths under `/certs/...`

> Screenshot: Apache SSL VirtualHost config  
![Apache cfg](Pictures/Logbook_11_-Task4_-_Apache_cfg.png)

---

## 4.3 Importing our CA into Firefox

Initially, Firefox shows a security warning because the certificate chain ends in a CA that Firefox does not trust by default.  
We imported `ca.crt` into Firefox authorities and enabled trust for websites.

> Screenshot: adding CA to Firefox  
![Adding CA to Firefox](Pictures/Logbook_11_-_Task4_-_Adding_CA_to_firefox.png)

---

## 4.4 Successful HTTPS access

After trusting the CA, Firefox accepted the server certificate and loaded the page normally over HTTPS.

> Screenshot: sa2025.com success  
![sa2025 success](Pictures/Logbook_11_-_Task4_-_sa2025.com_success.png)

---

# 5. Task 5 — MITM (without compromised CA)

## 5.1 Goal

Simulate a MITM scenario by redirecting the victim to our server when they try to reach `www.example.com`.  
Even if the victim connects to the attacker’s IP, **PKI should still stop the attack** because the attacker cannot present a certificate valid for `www.example.com`.

---

## 5.2 DNS spoof simulation via /etc/hosts

We modified `/etc/hosts` on the VM so that `www.example.com` resolves to the attacker server IP.

> Screenshot: /etc/hosts entry for example.com  
![DNS add example.com](Pictures/Logbook_11_-_Task5_-_DNS_add_example.com.png)

---

## 5.3 Observation: browser blocks access

When visiting `https://www.example.com`, Firefox showed a security error because the certificate presented by our server did not match the hostname `www.example.com` (CN/SAN mismatch).

> Screenshot: example.com blocked  
![example.com blocked](Pictures/Logbook_11_-_Task5_-_example.com_blocked.png)

**Conclusion:** MITM fails because the browser validates the certificate identity (hostname check).

---

# 6. Task 6 — MITM with a Compromised CA (successful MITM)

## 6.1 Goal

Show the consequence of a compromised CA:  
If an attacker has the CA private key, they can issue a valid certificate for `www.example.com`, and the browser will trust it (since it trusts the CA).

---

## 6.2 Apache configuration to impersonate www.example.com

We configured (or adjusted) an Apache VirtualHost to respond to `www.example.com`.

> Screenshot: example.com VirtualHost  
![example.com VirtualHost](Pictures/Logbook_11_-_Task6_-_example.com_VirtualHost.png)

---

## 6.3 Forging a valid certificate for www.example.com

We generated a certificate for `www.example.com` and signed it with our CA (representing the “compromised CA” scenario).  
We verified the resulting certificate fields using OpenSSL.

> Screenshots: example.crt (part 1 and 2)  
![example.crt](Pictures/Logbook_11_-_Task6_-_example.crt.png)  
![example.crt pt2](Pictures/Logbook_11_-_Task6_-_example.crt_pt2.png)

---

## 6.4 Updating Apache to use the forged certificate

We updated the example.com VirtualHost to use:
- `SSLCertificateFile` → `example.crt`
- `SSLCertificateKeyFile` → `example.key`

> Screenshot: adding example.com cert/key to Apache config  
![Adding example.crt/key to cfg](Pictures/Logbook_11_-_Task6_-_adding_example.com_crt_and_key_to_cfg.png)

---

## 6.5 Result: example.com opens without warnings (MITM success)

Because Firefox trusts our CA, it also trusts certificates issued by it.  
So when visiting `https://www.example.com` (still redirected via `/etc/hosts`), the page opens with HTTPS lock and no browser warning.

> Screenshot: example.com success  
![example.com success](Pictures/Logbook_11_-_Task6_-_example.com_success.png)

**Conclusion:** with a compromised CA, MITM becomes invisible to the user because the attacker can present a certificate that passes validation.

---

# Final Conclusion

- HTTPS security depends on **certificate validation** and the trust chain to a CA.  
- In Task 5, PKI prevents MITM because the attacker cannot present a certificate valid for the target hostname.  
- In Task 6, once the CA is compromised, the attacker can issue certificates for any domain, and the browser accepts them — enabling a successful MITM attack.


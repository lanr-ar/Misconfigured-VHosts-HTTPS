# Exploiting Misconfigured Virtual Hosts in HTTPS Environments

## Overview
This project documents the identification and exploitation of misconfigured
virtual hosts (vhosts) in an HTTPS environment. The focus was on analyzing TLS
certificates, discovering alternative names (SANs), and abusing improper Host
header handling to retrieve hidden exercise keys.

This lab reinforces practical skills in HTTPS reconnaissance, TLS analysis,
and web server misconfiguration testing.

---

## Objective
- Identify misconfigured virtual hosts on an HTTPS-enabled server
- Inspect TLS/SSL certificates for alternative names (SANs)
- Access hidden vhosts using crafted Host headers
- Retrieve exercise keys exposed through misconfiguration

---

## Tools Used
- curl – HTTP/HTTPS request testing
- openssl – TLS certificate inspection
- nmap – Port and TLS enumeration
- Kali Linux – Testing environment

---

## Target Information
- Target IP: 51.158.147.132
- Open Ports: 80 (HTTP), 443 (HTTPS)
- Web Server: nginx
- TLS Certificate Authority: Let’s Encrypt

---

## Step 1: Reconnaissance
Initial reconnaissance was performed to identify open services on the target.

Findings:
- Port 80 (HTTP) was open
- Port 443 (HTTPS) was open

This confirmed that both HTTP and HTTPS virtual hosts were available for testing.

---

## Step 2: HTTP Default Virtual Host Access
The default HTTP virtual host was accessed directly using the target IP.

Observations:
- The server responded with an nginx banner
- An exercise key was disclosed in the HTTP response header

Key Retrieved:
- HTTP Default vHost:
  99d0738b-1e52-4a00-8885-b15894b2c79e

---

## Step 3: HTTPS Default Virtual Host Access
The HTTPS service was accessed while manually specifying a Host header to
trigger the default virtual host configuration.

Observations:
- TLS version: TLSv1.2
- Cipher suite: ECDHE-RSA-CHACHA20-POLY1305
- Certificate issued for: hackycorp.com
- An exercise key was disclosed in the HTML response

Key Retrieved:
- HTTPS Default vHost:
  23eafa56-6d55-4b78-8307-24e7dc2ce5e6

---

## Step 4: TLS Certificate Analysis
The TLS certificate was manually inspected to identify alternative names
associated with the service.

Findings:
- Common Name (CN): hackycorp.com
- Subject Alternative Names (SANs): additional hostnames discovered
- SNI was required for successful certificate inspection

This demonstrates how TLS certificates can leak valuable enumeration data.

---

## Challenges Encountered
- TLS handshake failed without specifying SNI
- Correct Host header was required to reach the intended virtual host
- HTTPS responses differed from HTTP behavior

---

## Lessons Learned
- Misconfigured virtual hosts can expose sensitive information
- TLS certificates are valuable enumeration assets
- Host header manipulation is a critical web testing technique
- Proper TLS and vhost configuration is essential for secure deployments

---

## Conclusion
This project demonstrated how HTTPS virtual host misconfigurations can be
identified and exploited through careful reconnaissance and TLS analysis.
By inspecting certificates and crafting appropriate Host headers, sensitive
information and hidden resources were successfully accessed.

This exercise strengthened practical skills in web security testing,
certificate analysis, and HTTPS reconnaissance.

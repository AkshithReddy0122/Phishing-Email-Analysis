# Phishing-Email-Analysis
A comprehensive security analysis of a suspected phishing email sample to identify indicators of compromise (IoCs), social engineering tactics, and technical discrepancies.

# Phishing Triage & Technical Email Header Analysis

A formal security analysis of a sophisticated phishing artifact that leverages brand impersonation, compromised infrastructure evasion tactics, and multi-layered signature bypasses to deliver a malicious tracking and exploitation vector.

## Objective
This project demonstrates the technical methodology used by a Security Analyst to investigate a live phishing campaign. The primary objective is to analyze the raw email headers, trace the delivery path, evaluate domain authentication alignment, and deconstruct the visual and protocol-level evasion techniques utilized by the adversary.

## Security Tools Utilized
* **MHA (Message Header Analyzer)**: Technical transit path and hop parsing.
* **MXToolbox**: Cryptographic record lookup and infrastructure reputation auditing.
* **Mailmeteor Domain Health Checker**: Real-time domain reputation and validation testing.
* **VirusTotal API**: Multi-engine static URL threat intelligence lookup.
* **Text/HTML Code Isolation Interface**: Secure payload analysis environment.

---

## Phishing Indicators Matrix

| # | Indicator Checked | Status | Technical Finding & Observations |
|---|---|---|---|
| 1 | Sender Address Spoofing | **CONFIRMED** | Visual display name spoofing (`TATA Neu Application`) masking a third-party domain origin (`pix.co.in`). |
| 2 | Header Authentication Failures | **NOT PRESENT** | Cryptographic compliance achieved; malicious traffic routed via fully authenticated zones. |
| 3 | Evasion-Based Message Body | **CONFIRMED** | Absence of raw text; entire message payload encapsulated within a single hosted image file. |
| 4 | Protocol Vulnerability Abuse | **CONFIRMED** | Redirection hyperlinks utilize unencrypted **HTTP** instead of industry-standard secure **HTTPS**. |
| 5 | Script Variable Failures | **CONFIRMED** | Automated generation routine failed, leaving an unpopulated `[EMAIL]` string token in the subject header. |
| 6 | Syntax & Grammatical Anomalies | **CONFIRMED** | Syntax failures present in structural content ("to take your forward"). |
| 7 | Static Threat Intel Detection | **BYPASSED** | Threat feeds returned a false-negative status; indicators bypassed static signature databases. |

---

## Technical Deep-Dive & Investigative Findings

### 1. Identity & Brand Impersonation Analysis
The adversary utilizes **Display Name Spoofing** as the primary behavioral hook to manipulate victim perception.
* **Claimed Brand Identity**: `TATA Neu Application` (Premium Indian e-commerce/digital ecosystem)
* **Actual RFC 5322 From Domain**: `sara@pix.co.in`
* **Target Recipient Vector**: `ihavechangedmymailid@gmail.com`
* **Email Subject and Body**: `Subject has no complete information. Moreover, the email body contains only a Image, which upon clicked redirect's to a http website.`
* **Analyst Assessment**: A clear organizational mismatch. A legitimate corporate identity (TATA Group) would exclusively authorize messages from managed official segments (`@tataneu.com` or `@tatadigital.com`). The deployment of an external portal domain confirms brand spoofing.

### 2. Chronological Hop & Infrastructure Evaluation
Tracing the raw email transit headers chronologically **from the bottom up** isolates the exact infrastructure generation point:

```text
Received: from kmtp.pix.co.in (kmtp.pix.co.in.) 
          by ://google.com with ESMTPS...
```
* **Origin Mail Transfer Agent (MTA)**: `kmtp.pix.co.in`
* **Origin Public IP Boundary**: `172.236.102.110`
* **Software Footprint**: The inclusion of the custom header `X-phpList-version: 3.6.12` confirms the adversary utilized an open-source bulk newsletter script installed on the source server to execute the attack sweep.

### 3. Cryptographic Defenses & Policy Alignment
Traditional secure email filters failed to drop or flag this message at the gateway perimeter due to precise configuration alignment on the attacker's host domain:
* **SPF (Sender Policy Framework)**: `PASS` — Google’s receiving gateway verified that IP address `172.236.102.110` is a globally authorized outbound node for the domain `pix.co.in`.
* **DKIM (DomainKeys Identified Mail)**: `PASS` — The header carries a cryptographically sound digital signature matching selector `s=kmta` for `d=pix.co.in`, proving the payload was not modified post-egress.
* **DMARC (Domain-based Message Authentication)**: `PASS` — Alignment was maintained successfully because the visible domain in the organizational `From:` field matched the valid SPF and DKIM execution domains.

### 4. Payload, Evasion, & Protocol Discrepancies
The message bypasses modern Natural Language Processing (NLP) filters via specific structural mechanics:
* **Image-Only Messaging**: The body text is completely embedded within a single graphic asset hosted on Google User Content servers (`://googleusercontent.com`). This ensures text-based threat keywords remain completely invisible to traditional scanning tools.
* **Clickable Action Redirection**: The graphic is heavily hyperlinked to target URL structures configured inside the tracking server directory:
  * `http://pix.co.in...`
* **Protocol Insecurity**: The destination link relies entirely on **unencrypted HTTP**. Any credential or tracking metadata transmitted over this protocol passes over public routes in plain text, making it vulnerable to interceptive Man-in-the-Middle (MitM) positioning.
* **Active Tracking Metrics**: A 1x1 hidden transparency tracking pixel (`http://pix.co.in...`) is hardcoded to force a callback to the attacker's server immediately upon rendering the document, signaling that the victim's address is active.

### 5. Defensive Verification Tool Discrepancies
Triage testing using automated inspection platforms highlights the limits of single-layer static defense engineering:
* **VirusTotal Verdict**: `CLEAN (0/90 Detection Engines)`
  * *Exploitation Tactic*: The link tracking server utilizes **conditional cloaking** or a **delayed weaponization payload**. It detects sandboxed environments or automated scanning bots (like VirusTotal) and returns a benign or empty response to maintain a flawless safety score, activating the live phishing form exclusively for real endpoints.
 
<img width="1917" height="921" alt="image" src="https://github.com/user-attachments/assets/70978fd8-3ca2-4734-9e33-a6410ce452dd" />


* **Mailmeteor Validator Verdict**: `INVALID DOMAIN STATUS`
  * *Exploitation Tactic*: Behavioral domain health auditing flagged the sending network infrastructure. While its cryptographic records were formatted correctly, the server infrastructure lacked verified corporate validation, displayed broken reverse DNS states, and carried poor domain sender reputation traits.


<img width="1722" height="862" alt="image" src="https://github.com/user-attachments/assets/02f75b29-bfa5-4086-8379-a6898b8bb9e7" />

---

## Executive Summary
This project evaluates a highly deceptive, multi-tiered phishing attack. By using a legally authenticated and signed third-party system (`pix.co.in`), the campaign cleanly bypassed strict authentication checks (**SPF, DKIM, and DMARC**). It hid keywords from content filters by placing text entirely within an image file, and successfully evaded static intelligence filters (VirusTotal) via server-side link cloaking. 

However, cross-referencing behavioral indicators—such as the massive brand identity mismatch, broken automated script tokens (`[EMAIL]`), an insecure HTTP transport layer, and infrastructure tracking footprints—proves that this message is an active phishing attempt designed for user tracking and credential harvesting.

---

## Defensive Operations and Disclaimer
This analysis was performed strictly for training, educational, and blue-team defensive development purposes. The target email sample was inspected in a secure, text-only sandbox space. No active tracking redirection links were detonated on operational host networks.

***
  **Date:** July 26, 2026

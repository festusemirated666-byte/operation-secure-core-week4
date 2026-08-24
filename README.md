# Operation Secure Core — Week 4 Security Dossier

## Overview

This repository contains my Week 4 security assessment evidence from the authorized Operation Secure Core lab.

The exercise followed a red-team attack chain from network reconnaissance through OAuth authorization-code interception and replay, followed by an SSO authorization logic flaw that allowed privilege escalation.

## Attack Chain

### 1. Reconnaissance

I performed an Nmap service scan from Kali Linux against the authorized lab host.

The scan identified five exposed services:

- 3001/tcp — HTTP
- 3002/tcp — HTTP
- 5432/tcp — PostgreSQL
- 6379/tcp — Redis
- 9000/tcp — HTTP

The reconnaissance evidence is stored in:

`01-recon-map/screenshot.png`

### 2. OAuth Authorization-Code Interception

Using Burp Suite in the authorized lab, I intercepted an OAuth authorization request containing an authorization code.

The captured code was saved as:

`02-token-hijack/captured_code.txt`

Authorization codes are temporary credentials and should be protected against interception and replay.

### 3. OAuth Code Replay

The intercepted authorization code was replayed against the lab OAuth token endpoint.

The code was exchanged for an access token, which was then used to access the protected profile endpoint.

The resulting response identified the authenticated user as:

`admin`

Evidence is stored in:

`02-token-hijack/screenshot.png`

### 4. SSO Authorization Logic Flaw

I then tested the SSO validation endpoint using a normal student authentication token while supplying a different user ID in the request body.

The vulnerable application trusted the client-supplied identity value instead of relying on the verified identity from the authentication token.

The vulnerable line identified during the class was:

`const requestedId = req.body.user_id;`

This created an authorization flaw that allowed privilege escalation.

### 5. Defensive Mapping

The attacks were mapped to defensive controls including:

- HTTPS/TLS for protecting authorization-code transmission.
- PKCE, code binding, and short authorization-code lifetimes for reducing OAuth code replay risk.
- Server-side authorization checks and trusted token claims for preventing the SSO authorization flaw.

These controls are documented in:

`03-ai-journal.md`

## Reflection

The main lesson from this exercise is that authentication and authorization are separate security responsibilities.

A system can successfully authenticate a user but still contain an authorization flaw if it trusts attacker-controlled identity information.

OAuth authorization codes must also be short-lived and single-use because captured credentials can otherwise be replayed.

The security reflection is documented in:

`04-reflection.md`

## Repository Structure

```text
operation-secure-core-week4/
├── 01-recon-map/
│   └── screenshot.png
├── 02-token-hijack/
│   ├── captured_code.txt
│   └── screenshot.png
├── 03-ai-journal.md
├── 04-reflection.md
└── README.md
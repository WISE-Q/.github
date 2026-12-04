# Security Policy

## Reporting a vulnerability

Report privately to `info@wiseq.nl`. Do **not** open a public issue for a
live vulnerability.

Include: what is affected, how to reproduce, impact, and any suggested fix.

## What counts as a vulnerability here

- Credentials or personal data committed to a repository.
- A script that writes to a production system without a human decision.
- Any path that bypasses the read-only allowlist in the MCP bridge.
- Customer or supplier data reachable from a public repository.

## What is not a vulnerability

- A failed CI job or a lint warning.
- Findings that require an existing admin credential.
- Missing documentation.

## Response

We aim to acknowledge within two business days and to triage within five.

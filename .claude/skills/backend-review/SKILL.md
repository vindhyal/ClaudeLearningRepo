---
name: backend-review
description: Reviews backend code for security issues and compliance mishaps. Use when the user asks to review, audit, or check backend code for security or compliance problems.
---

When reviewing backend code:

1. Run `git diff main...HEAD` (or review the specified files) to see the code under review.
2. Check for the following:

## Security
- Injection risks (SQL, command, template) from unsanitized input
- Missing or weak authentication/authorization checks on endpoints
- Secrets, keys, or credentials hard-coded or logged in plaintext
- Unvalidated redirects, SSRF-prone outbound requests
- Missing input validation at trust boundaries (request bodies, query params, headers)
- Insecure deserialization or unsafe use of eval/exec-like constructs

## Compliance
- PII or sensitive data logged, cached, or stored without required protections
- Missing audit trails for actions that require one
- Data retention/deletion requirements not honored

3. Report findings as a list, most severe first, with file/line references and a concrete failure scenario for each.

---
name: security-secret-scanner
description: Detect and neutralize security leaks and hardcoded secrets.
---

# Security Secret Scanner

This skill proactively scans repositories to ensure no sensitive data is leaked to the public.

## Instructions

1. Scan all files for patterns matching API keys, passwords, and tokens.
2. Check commit history for previously exposed secrets.
3. Use `bash` to run automated scanners (e.g., git-secrets, trufflehog).
4. Provide immediate instructions on how to rotate leaked keys.
5. Verify `.gitignore` is correctly configured to prevent future leaks.

## Examples

- "Scan my GitHub organization for any exposed AWS or OpenAI keys."
- "Audit this local project directory for security secrets before I push it."
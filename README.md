# Redact

A browser-based log redaction tool built to cut the time it takes to strip sensitive data out of client logs before pasting them into an AI assistant.

The main goal of this tool is to improve the speed and efficiency of analysts when Threat hunting.

## Quick start

1. Paste the log into the left panel.
2. Add any org-specific terms or keys you want handled (optional, see below).
3. Hit **Redact**, or `Ctrl` / `Cmd` + `Enter`.
4. Review the output, then copy it.

Badges under the buttons show which rules fired, so you can see at a glance what was caught.

## Redaction categories

Six toggles control which rule sets run. All are on by default except private IPs. Turn one off when its output is getting in the way of the analysis.

| Category | Covers |
| --- | --- |
| **Credentials** | Bearer tokens, JWTs, API keys (GitHub, OpenAI, Anthropic, Slack, Stripe, SendGrid, Google, npm), AWS secret keys, passwords in flags and configs, env var secrets, `.env` values, PEM blocks, session tokens, hex secrets, base64 blobs |
| **Identifiers** | UUIDs, IAM principal IDs, AWS SSO roles, usernames, hostnames, database names, k8s service accounts, short user IDs, session names, device names, RRNs, Windows domain users |
| **Names** | Values in name-carrying fields (`fullName`, `displayName`, `identity`, etc.), titled names (`Dr. Smith`), usernames embedded in Unix and Windows file paths |
| **Network** | URLs, connection strings, public IPs, IPv6, container registry images |
| **↳ Private IPs** | `10.x`, `192.168.x`, `172.16–31.x`, and k8s node names like `ip-192-168-12-88`. Off by default, since internal addressing is often useful debugging context |
| **PII** | Emails, sensitive number sequences, national ID numbers, geographic fields, lat/long coordinates |
| **Cloud / Infra** | AWS ARNs, account IDs, access keys, resource IDs (`vpc-`, `sg-`, `subnet-`, etc.), ECR registries, bucket and cluster names, infrastructure CLI flags |

## The three input fields

These handle what the built-in patterns can't know about.

### Keys to never redact

An allowlist. Any value assigned to these keys is lifted out before redaction runs and dropped back in untouched, so no rule can reach it.

Pre-loaded with `md5`, `sha1`, `sha256`, `sha512`, `imphash`, `hash`, `hashes`, `file_hash`, `checksum` — file hashes look like secrets to a pattern matcher but are exactly what you want the AI to see when hunting.

Add any key whose value keeps getting redacted when it shouldn't be.

### Redact values by key name

The inverse. Type a JSON key and every value assigned to it becomes `[REDACTED]`, whatever it looks like. The key itself is preserved so the log structure stays readable.

Useful when a field is sensitive in your environment but generic enough that no pattern would flag it — `roleName`, `policyArn`, `resourceName`.

### Custom terms to redact

Plain string replacement, This would be applied everywhere the added string is mentioned in the log. 
This is how you handle org-specific values that no pattern can infer: cluster names, internal namespaces, product codenames, etc.

Partial terms work and are often better. Adding `acme` to a log full of `acme-prod-cluster` yields `[CUSTOM_REDACTED]-prod-cluster` — the org identifier is gone, the environment context survives.

## What it won't catch

The tool is pattern-based. That sets a hard ceiling worth understanding:

- **Names and organisations in prose.** A sentence like "Daniel works at Morgan on the SOC team" has no structural marker to anchor on. Nothing gets flagged.
- **Org-specific values with no distinguishing shape.** only you know which one matters. That's what custom terms are for.
- **Log formats it hasn't met.** Every new source tends to surface a gap or two on first contact.

It will also over-redact sometimes. That's deliberate — a false positive costs you readability, a false negative costs you a leaked secret, and only one of those is recoverable.

**Always read the output before you send it.** The tool is there to make that read fast, not to replace it.

## Deployment

Single self-contained HTML file. No build step, no dependencies, no external requests.

To host on GitHub Pages: put the file in the repo root as `index.html`, add an empty `.nojekyll` file alongside it so Pages serves the HTML as-is, then enable Pages in Settings.

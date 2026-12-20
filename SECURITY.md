# Security Policy

## Reporting a vulnerability

Please do **not** report suspected security vulnerabilities in public GitHub issues, pull requests, discussions, or social media posts.

LainSecurityBot is maintained publicly, but security reports should be shared privately so maintainers can investigate and prepare a fix before details become public.

### Preferred reporting method: GitHub private vulnerability reporting

If private vulnerability reporting is enabled for this repository:

1. Open the repository's **Security** tab.
2. Select **Report a vulnerability** in the Advisories section.
3. Submit the report privately with the details requested by GitHub.

This creates a private security advisory visible to the repository maintainers and the reporter.

### If private reporting is unavailable

If the **Report a vulnerability** option is not available, contact the repository owner privately through their GitHub profile and ask for a secure channel. Do not include exploit details, credentials, personal data, or sensitive logs in a public message.

Do not open a public issue simply to ask where to send a report if doing so would disclose sensitive information.

## What to include

A useful report should include, where possible:

- A concise description of the vulnerability and its potential impact.
- The affected repository, component, file, version, commit, or workflow.
- Steps to reproduce the issue, preferably in a minimal test environment.
- Proof-of-concept code or logs that demonstrate the issue without accessing real user data.
- Any known prerequisites, configuration, or permissions needed to reproduce it.
- A suggested mitigation, if you have one.

Please redact access tokens, passwords, private keys, personal information, and other secrets from all evidence.

## Coordinated disclosure

- Give maintainers a reasonable opportunity to acknowledge, investigate, and address a report before publicly disclosing technical details.
- Do not exploit the issue beyond what is necessary to demonstrate it.
- Do not access, modify, or delete data belonging to other people; disrupt services; or test against systems you do not own or have permission to assess.
- Coordinate publication of a fix and advisory with the maintainers.
- If a report concerns a dependency or upstream project rather than LainSecurityBot itself, report it to that project's security contact as well.

We appreciate responsible reports and will make a good-faith effort to review them. Response and remediation times may vary depending on maintainer availability and the complexity of the issue.

## Scope

This policy covers security vulnerabilities in the LainSecurityBot repository and its maintained code, configuration, and automation. It does not grant permission to test third-party services, GitHub infrastructure, or systems operated by dependency maintainers.

# Security Policy

If a repository has its own `SECURITY.md`, that file applies to it.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a security vulnerability.**

Email: contact@mera.news

Please include:

- A description of the vulnerability
- Steps to reproduce it
- The repository and the version you used (for the app, the version shown in Settings)
- Your contact details, if you would like to be credited

You will get an acknowledgement within **5 business days**. For critical issues the aim is to ship a fix within **30 days**. Reporters are credited in the release notes unless they ask to stay anonymous.

If the repository's Security tab has a **Report a vulnerability** button, you can report privately there instead.

## Scope

**In scope:**

- Sign-in and session handling
- The encryption of AI requests, and the relay that carries them
- How keys and tokens are stored, in the app and in the pod
- Access to a pod or its plugins by someone who should not have it
- How the app and the news server handle requests, notifications and feed content

**Out of scope:**

- Social engineering
- Denial of service
- Vulnerabilities in third-party dependencies that are already public and tracked by their maintainers

Test only with your own accounts and your own installations.

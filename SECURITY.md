# Security Policy

## Reporting a vulnerability

Please do not disclose exploitable vulnerabilities in a public issue. Report them privately through GitHub's **Report a vulnerability** feature on the affected repository, or contact the organization through its verified GitHub contact channel. Include the affected project and version, steps to reproduce, impact, and any suggested mitigation. Please allow maintainers reasonable time to investigate and coordinate a fix before public disclosure.

## Security practices

- Keep provider credentials such as `OPENAI_API_KEY` exclusively in server-side deployment environment variables. Never place them in client code, browser storage, source control, or publicly served build output.
- Validate untrusted input and render user-provided text as text. Avoid unsafe HTML injection and review any dependency or endpoint that handles user content.
- Do not include credentials, personal data, or private deployment details in bug reports.

This policy applies to the ProofLoop organization repositories. Maintainers will update this document if a project provides a more specific reporting channel.

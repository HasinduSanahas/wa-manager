# Security Policy

WA Manager is a small-business WhatsApp message manager. It can work in demo mode or with the WhatsApp Cloud API using a token you provide.

## Protect your WhatsApp token

- Never share your WhatsApp Cloud API access token with anyone, and never paste it into an issue, pull request, screenshot, or chat.
- Your token is kept only for your browser session — it is not committed to this repository and should not be stored in code or files you share.
- If you think your token was exposed, revoke/rotate it in Meta's developer settings immediately, then report where it appeared without repeating the token itself.

## Customer data

Never include real customer phone numbers, names, messages, or other customer data in issues or pull requests. Use fake example data (for example, 94770000000) when reporting a bug.

## Reporting a vulnerability

Please report security issues privately through GitHub: use the repository's **Security** tab and choose **Report a vulnerability** (private vulnerability reporting) if available. Include what the issue is, steps to reproduce it with fake data, and its possible impact. Please do not open a public issue for a suspected vulnerability until it has been reviewed.


## Shared computers

- Contacts and settings live in the browser, so use a private browser profile on a shared computer.
- Clear the site data when you finish, and never leave a Cloud API token in Settings.
- Export a backup before clearing site data if you need the contacts later.

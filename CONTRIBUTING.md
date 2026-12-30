# Contributing to WA Manager

WA Manager is a small-business WhatsApp message manager (contacts, CSV import, {{name}} templates, demo + Cloud API modes).

## Ways to help
- Report bugs with steps to reproduce and your browser name/version.
- Suggest small-business workflows as issues before building large features.
- Improve docs, accessibility, or mobile layout.

## Before you submit
- Keep changes small and focused; test the demo mode end to end.
- Never commit real phone numbers, access tokens, or customer data.
- Note in your pull request how you tested the change.


## Manual test checklist

- Import `sample-contacts.csv` and confirm the contacts appear.
- Opt one contact out and confirm a broadcast skips them.
- Preview a `{{name}}` template before sending.
- Send in demo mode first; only then test Cloud API mode with your own number.

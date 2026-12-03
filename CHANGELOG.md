# Changelog

## [1.2.0] - 2026-12-02
### Added
- Upstream flow guide: build the weekly report email from a OneNote page and send it (`docs/onenote-to-email.md`).
- OneNote page template and rules so the email generates reliably (`docs/onenote-template.md`).
- Email-safe HTML template styled like the weekly report (`flow/email-template.html`).
- Seed file to paste the report table into a new OneNote page (`flow/onenote-template.html`).
### Changed
- README now describes the full pipeline: OneNote, then email, then SharePoint.

## [1.1.0] - 2026-09-26
### Changed
- Docs now reflect the real build: subject filter "Weekly Report", dedicated Outlook folder, attachment naming, and the email-body fallback.
- Clarified that contentBytes from dynamic content needs no base64ToBinary.
- Added warnings about RE:/FW: subjects and sanitizing screenshots.

## [1.0.0] - 2026-09-26
### Added
- Initial flow: saves email attachments to SharePoint, or the email body when there are no attachments.
- Step-by-step guide, expressions reference, and troubleshooting docs.

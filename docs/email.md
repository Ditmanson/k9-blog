# Email

griz.sh mail is Proton, on the owner's existing Proton account (same setup as k9-communication.com; runbook in `../k9-communication/CLAUDE.md`).

DNS is Route 53 (zone `Z0776499338IUALHKLN31`), not Porkbun: Porkbun is only the registrar. Porkbun email forwarding stopped when the nameservers moved to Route 53 (~2026-08-12), so these records replace it (added 2026-12-03):

- MX: `mail.protonmail.ch` (10), `mailsec.protonmail.ch` (20)
- TXT `griz.sh`: Proton verification, SPF `v=spf1 include:_spf.protonmail.ch ~all`
- TXT `_dmarc`: `v=DMARC1; p=quarantine`
- CNAME `protonmail`, `protonmail2`, `protonmail3` `._domainkey`: Proton DKIM

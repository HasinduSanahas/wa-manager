# Backup & restore

Contacts and history live in your browser's `localStorage`.
That means: same browser, same site address — and clearing site
data deletes them. Back up regularly.

## Back up
1. Open Contacts and export CSV. Save the file somewhere safe
   (cloud drive or email to yourself).
2. Open History and export CSV if you need send records.
3. Repeat weekly, or after any big import.

## Restore
1. Open WA Manager in the browser you will use daily.
2. Import the contacts CSV (keep the header row, UTF-8).
3. Check opt-out flags survived the round trip before sending.

## Notes
- The API token is never in the backup — by design. Re-enter it
  in Settings after a restore.
- Demo contacts use test numbers only; delete them before real use.

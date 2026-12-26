# Cryptographic Timestamp Proof — paper_generalized-sqg-finite-time-blowup (v2)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_generalized-sqg-finite-time-blowup (v2)`
- **Proof Package Generated:** `2026-12-26 20:03:05 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `0ef4f132640436587a185a66893f84e21cc68fc0c7af7d0f456ba20d8221d29f`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-26 20:03:04 UTC** (signed by DigiCert, serial `0x1055B6B160BEB9EC7BB3DD4BC1D34492`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-26 20:03 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `generalized_sqg_finite_time_blowup_v2.pdf` | 951,338 | `a39a6bdb9bcbd457a68306b434e13180e88f7ddacf16534388b60a06817440cc` |
| `generalized_sqg_finite_time_blowup_v2.tex` | 13,042 | `bd20794fa70b3ea88848705b8836caf6c3556b8916b24c42bfb84efcbdce70c9` |
| `generalized_sqg_finite_time_blowup_v2_source.zip` | 92,879 | `0a9c4ffa8460d3a651d980a5cf915cf399ab26d853ff659a00174319a4a91d83` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `0ef4f132640436587a185a66893f84e21cc68fc0c7af7d0f456ba20d8221d29f`) at **`2026-12-26 20:03:04 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `generalized_sqg_finite_time_blowup_v2.pdf.tsr` certifies `generalized_sqg_finite_time_blowup_v2.pdf` (SHA-256 `a39a6bdb9bcbd457a68306b434e13180e88f7ddacf16534388b60a06817440cc`) at **`2026-12-26 20:03:04 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `0ef4f132640436587a185a66893f84e21cc68fc0c7af7d0f456ba20d8221d29f`) — **Pending Bitcoin confirmation — submitted 2026-12-26 20:03 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `generalized_sqg_finite_time_blowup_v2.pdf.ots` certifies `generalized_sqg_finite_time_blowup_v2.pdf` (SHA-256 `a39a6bdb9bcbd457a68306b434e13180e88f7ddacf16534388b60a06817440cc`) — **Pending Bitcoin confirmation — submitted 2026-12-26 20:03 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **GitHub:** https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup/releases/tag/v2
- **Wayback Machine** (`https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup/releases/tag/v2`): `http_520` (Best-effort ping returned HTTP 520 (non-fatal))
- **Software Heritage** (`https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_generalized-sqg-finite-time-blowup (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `generalized_sqg_finite_time_blowup_v2.pdf` and `generalized_sqg_finite_time_blowup_v2.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```

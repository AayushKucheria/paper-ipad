# Handoff — 12 December 2026

## PDF-first release candidate

Paper opens on **On this iPad**, with **Reader PDFs** and **Review** as the other main destinations. The empty library offers Import PDF and a sample. Bookmarks and Currently Reading are available from the filter menu. Previously downloaded articles and EPUBs open from **Library actions → Saved articles and books**, including their saved ink and reading positions. New imports and Reader browsing are for PDFs.

Review has a manual **Add note** action and a **Draft with Claude** section. Analysis asks for permission before sending selected page images and text to Anthropic. Reader delivery still requires a matching passage. The app has an iPad-only 1.0 build, an app icon, and a required-reason API declaration for preferences.

## Verification

The iPad-only Release build succeeded. The signed iPad Air simulator suite passed 80 unit tests and skipped two opt-in tests. UI checks passed for offline PDF reopening, native Markup persistence, analysis and confirmed delivery through a local fixture service, and recently removed document restoration. A separate iPad Pro simulator run reopened an EPUB from Saved articles and books with the PDF-first interface active.

iPadOS rejected the old Paper installation’s signature. SideStore opened successfully and Paper 1.0 build 2 was staged there. Build 2 uses icons for download, retry, and restore in Reader PDFs. Its Release build and the signed iPad Air simulator test for Reader download and offline reopening passed. The owner confirmed the in-place SideStore update and the physical iPad workflow: Files import, Apple Pencil Markup, offline reopening, and annotated PDF export.

## Store listing draft

The [App Store submission packet](docs/app-store.md) includes draft listing fields, review instructions, privacy answers, the privacy and support URLs, and the Readwise confirmation request. Paper build 3 includes the live links and updated privacy manifest. Its unsigned archive and the 13-inch screenshot are in `~/Documents/Paper Release Prep`. The current build keeps both integrations while the first release scope is pending.

> **Paper — PDF Markup for iPad**
>
> Read PDFs offline, underline passages, and write in the margins with Apple Pencil. Import from Files, keep the original, and export a copy with your marks.

The first App Store release should focus on importing, marking up, and exporting PDFs offline.

1. Confirm Apple Developer Program membership, check the listing name in App Store Connect, and configure distribution signing.
2. Aayush sent the [distribution request](docs/readwise-distribution-request.md) to Readwise on 23 December 2026. A reply is pending. Confirm permission before including Reader in the submission. Prepare review instructions and demo access for any account-backed features included in the release.
3. Enter the live privacy and support URLs in App Store Connect. Check the listing screenshot and complete the age rating and privacy answers for the chosen build.
4. Upload the signed archive to TestFlight. Verify the fresh-install sample and Files import, Apple Pencil Markup, reopening offline, and PDF export on a real iPad before submitting for App Review.

The pre-update iPad backup contains 99 files with a SHA-256 manifest in `~/Documents/Paper Backups/2026-12-12-011223-pdf-first`. The current IPA is `~/Documents/Paper Backups/SideStore Setup/Paper-1.0-build-2.ipa`. The copy in SideStore’s Files folder matches the Mac archive byte for byte. The post-install Documents hash comparison and signing-profile expiry are still unrecorded.

## Known issues and loose ends

- Background renewal remains unverified. The 29 November recovery is recorded in [AGENTS.md](AGENTS.md#sidestore-renewal--18-november-2026).
- Reader passage matching, PDF placement and downstream Readwise retrieval still need a user-confirmed live send. EPUB delivery needs a canonical Reader text source.
- A Files backup destination still needs to be chosen. PDF palm rejection, unavailable Reader PDF sources, and broader accessibility and performance checks remain open.

## Next step

Decide whether Reader and Anthropic are in scope for the first App Store release. Reader’s distribution confirmation is pending.

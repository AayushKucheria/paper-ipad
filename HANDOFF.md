# Handoff — 12 December 2026

## PDF-first release candidate

Paper opens on **On this iPad**, with **Reader PDFs** and **Review** as the other main destinations. The empty library offers Import PDF and a sample. Bookmarks and Currently Reading are available from the filter menu. Previously downloaded articles and EPUBs open from **Library actions → Saved articles and books**, including their saved ink and reading positions. New imports and Reader browsing are for PDFs.

Review has a manual **Add note** action and a **Draft with Claude** section. Analysis asks for permission before sending selected page images and text to Anthropic. Reader delivery still requires a matching passage. The app has an iPad-only 1.0 build, an app icon, and a required-reason API declaration for preferences.

## Verification

The iPad-only Release build succeeded. The signed iPad Air simulator suite passed 80 unit tests and skipped two opt-in tests. UI checks passed for offline PDF reopening, native Markup persistence, analysis and confirmed delivery through a local fixture service, and recently removed document restoration. A separate iPad Pro simulator run reopened an EPUB from Saved articles and books with the PDF-first interface active.

iPadOS rejected the old Paper installation’s signature. SideStore opened successfully and the new IPA is staged there. On-device verification of the new build starts after SideStore completes the in-place import.

## Store listing draft

> **Paper — PDF Markup for iPad**
>
> Read PDFs offline, underline passages, and write in the margins with Apple Pencil. Import from Files, keep the original, and export a copy with your marks.

Before listing the build, configure App Store Connect and distribution signing, verify the listing name, prepare screenshots and privacy disclosures, and confirm Readwise permits distribution of the integration. A local Release build and SideStore signing are separate from App Store submission.

The pre-update iPad backup contains 99 files with a SHA-256 manifest in `~/Documents/Paper Backups/2026-12-12-011223-pdf-first`. The local IPA is `~/Documents/Paper Backups/SideStore Setup/Paper-PDF-First.ipa`. The copy in SideStore’s Files folder matches the Mac archive byte for byte. Import through SideStore with the original app identifier and team, then verify the library and profile before removing superseded copies.

## Known issues and loose ends

- Background renewal and on-device checks for the PDF-first candidate are pending. The 29 November recovery is recorded in [AGENTS.md](AGENTS.md#sidestore-renewal--18-november-2026).
- Reader passage matching, PDF placement and downstream Readwise retrieval still need a user-confirmed live send. EPUB delivery needs a canonical Reader text source.
- A Files backup destination still needs to be chosen. PDF palm rejection, unavailable Reader PDF sources, and broader accessibility and performance checks remain open.

## Next step

Import the staged candidate through SideStore with Paper’s original App ID and signing team, then verify launch and compare the 99-file backup manifest.

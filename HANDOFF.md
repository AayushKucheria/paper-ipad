# Handoff — 29 November 2026

Paper opens on the iPad after SideStore reissued the signing profile for its original app identifier. The profile expires 6 December 2026 at 12:06:25 UTC. All 99 Documents files were present after recovery. The Reader PDF catalog and book cache refreshed, and the other 97 files matched byte for byte. The current Section Buttons IPA remains in SideStore’s Files folder. Mac archives retain the two superseded IPAs.

## Known issues and loose ends

- Background signing renewal is unverified. Use the manual SideStore refresh in the README before the profile expires.
- Physical checks of the EPUB section buttons, Books rendering, and the repaired analysis flow are still open. The last simulator pass covered 72 unit tests with 2 opt-in skips and the ReaderLibraryFlowTests and ReadingFlowTests suites.
- Reader passage matching, PDF placement, and downstream Readwise retrieval need a user-confirmed end-to-end send. EPUB delivery needs a canonical Reader text source.
- An in-app Files backup destination still needs to be chosen. Palm strokes in PDF Markup, the 17 missing PDF sources, and broader accessibility and performance checks remain open.
- The public demo shows the PDF Markup flow. A direct article writing demo would show the current PencilKit reader.
- Keep the pre-public archive separate from this repository. The local pre-push hook guards against reintroducing private history.

## Next step

Refresh Paper in SideStore before 6 December, then verify EPUB navigation and Books on the iPad.

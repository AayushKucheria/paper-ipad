# Using Paper

Paper is an iPad PDF library with offline reading, Apple Pencil Markup, and optional Readwise Reader and Claude connections.

## Read and write

**On this iPad** opens first. Import a PDF from Files or open the sample to try Markup. **Reader PDFs** lets you browse and download PDFs from a connected Reader account. The filter menu opens your bookmarks and currently reading shelf. A PDF’s ••• menu offers **Review markup**, **Export annotated PDF**, and **Remove download**.

If you saved articles or EPUBs in an earlier build, open **Library actions → Saved articles and books**. Existing copies open with their saved handwriting and reading positions.

**PDFs** open in Apple's Quick Look Markup. Finish with **Done** to commit your edits. Paper preserves the untouched original and saves your handwriting in a separate annotated copy. Saving works independently of AI analysis.

**Recently Removed** keeps the whole document with its markup and review drafts. Restore returns it to your library. Permanent deletion explicitly asks for confirmation.

**Refresh:** cached metadata appears immediately. "Check for updates" fetches changed records; "Refresh entire catalog" also reconciles remote removals. Local work remains independent.

## Review your markup

1. Open **Review** for pending notes across your documents, or choose **Review markup** from a PDF’s ••• menu.
2. Choose **Add note** to write one yourself, or open **Draft with Claude** and select up to six pages. **All pages** includes surrounding context and pages with flattened ink. Paper preselects new or changed marked pages.
3. Tap **Analyze selected pages**, then confirm **Send to Anthropic**. Paper sends the selected annotated page images and nearby text using your Anthropic API account.
4. Edit the note and verify any quoted passage or AI interpretation. Use **Keep on iPad** to file it locally, or **Send to Reader** when the draft has a matching passage and the document has a Reader link.

Drawings without a clear text association stay as local drafts. Choose a meaningful source passage if you want to send one; Paper keeps the quote empty when association is uncertain. The original ink stays in the annotated PDF, while Reader receives reviewed text.

Delivery requires a matching source passage and a Reader document link. If a send has an unknown outcome, use **Check delivery** before allowing a retry. Sent records survive relaunch. One user-confirmed delivery through the real Reader account and downstream Readwise retrieval still needs verification. See [Reader’s highlight API](https://readwise.io/reader_api).

## AI quality and cost

Analysis is deliberate: reading, writing and editing drafts make no Anthropic request. A wholly unchanged selection is skipped unless you choose **Include previously analyzed pages**. Unchanged pages selected alongside new marks are included as context. Each selected page contributes a complete image, roughly 1,560 pixels on its longest edge, and up to 16,000 characters of original text.

**AI settings** offers Sonnet and cheaper Haiku. Sonnet remains the default while Haiku’s handwriting quality is evaluated. Paper retains token usage and displays estimated request costs where supported; your provider bill is authoritative. [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing):

| Model | Input / million tokens | Output / million tokens |
| --- | ---: | ---: |
| Sonnet 5.5 | US$2 | US$10 |
| Haiku 5.5, prompts under 100,000 tokens | US$0.10 | US$0.50 |

On 22 October, a private five-crop screening cost **US$0.0019437 with Haiku** and **US$0.042184 with Sonnet**, calculated from returned token counts. A separate live structured Haiku request worked: **5,573 input / 1,033 output tokens, 14 draft items, 8.03 seconds**. These establish functioning requests and sample costs; transcription, equation, diagram and passage-matching accuracy still need a reviewed benchmark. Check every result.

## Back up your library

Open **Library actions → Backups → Choose backup folder**. Select Dropbox, iCloud Drive or another folder enabled in Files. Setup requires your folder choice.

Paper keeps dated complete copies of original and annotated PDFs, article source files, review drafts, analysis records, catalogs and Recently Removed. Copies are checked against SHA-256 checksums. Earlier versions remain available after a failed backup; retained versions use additional storage. API keys are excluded. Restore into a fresh folder is covered by tests.

After setup, backups run after native saves, when leaving review and when returning to the app. Keep Paper open until verification finishes. **Last verified copy** describes the copy in your selected folder; your cloud provider controls its upload. Check the provider’s status in Files.

## Connections and keys

The Reader token and Anthropic key are stored separately in the iPad's Keychain. Reader connection and AI settings let you replace them. Downloaded documents survive connection failures. The ignored `.env` on the Mac is development configuration and is never bundled in the app.

## Signing and updates

See the [README renewal guide](../README.md#install-on-your-ipad-and-keep-it-working) for Xcode, SideStore and other distribution choices. Update over the existing app with the same bundle/signing identity, back up first, and never uninstall a library you want to preserve.

## Known limitations

- Palm strokes sometimes appear in PDF Markup despite Pencil-only settings; the cause is unresolved.
- Some Reader PDFs have no downloadable original and offer Open in Reader.
- Reader receives text highlights and notes. Native ink/image upload and exact placement in Reader's PDF view require further API support or verification.
- EPUB delivery to Reader needs a verified canonical Reader text source.

## Development

Open `Paper.xcodeproj` in Xcode with iPadOS 18+ and Developer Mode enabled. Operational commands, tests, provisioning and storage rules are in [AGENTS.md](../AGENTS.md). See [SPEC.md](../SPEC.md), [PLAN.md](../PLAN.md) and [annotation research](annotation-sync-research.md) for scope and evidence.

# Paper App Store submission

## Before enrolling

The iPad Release build passed and contains the validated privacy manifest. Two signed simulator checks passed on the 13-inch iPad Air, covering first launch and the built-in sample's Markup persistence. The owner confirmed the in-place SideStore update and the physical iPad workflow for Files import, Apple Pencil Markup, offline reopening and annotated PDF export.
- Check the submission build in portrait, landscape and a resized iPad window. The project still declares portrait and uses Apple's deprecated full-screen compatibility setting. [Apple’s iPad windowing technote](https://developer.apple.com/documentation/technotes/tn3192-Migrating-your-app-from-the-deprecated-UIRequiresFullScreen-key)
- Decide which integrations ship. The public [Reader API docs](https://readwise.io/reader_api) describe user-supplied tokens, and [Readwise’s terms](https://readwise.io/terms-of-service) describe third-party API access. Neither expressly addresses Paper’s specific App Store distribution and PDF download flow. Get confirmation for the intended build and retain the reply for [App Review guideline 5.2.2](https://developer.apple.com/app-store/review/guidelines/#intellectual-property). Aayush sent the [request](readwise-distribution-request.md) on 23 December 2026. A reply is pending. If confirmation stays open, an offline PDF build can proceed once the release scope is agreed and implemented.
- The privacy and support pages are live over HTTPS. Both links are in Paper’s Library actions menu. The current policy covers the optional integrations present in the existing app. Update it to match the first App Store build once integration scope is decided.
- Enroll Aayush Kucheria as an Individual under Apple’s sole proprietor enrollment guidance. [Apple enrollment](https://developer.apple.com/help/account/membership/program-enrollment/)

Paper 1.0 build 3 archives successfully with both integrations, the live policy and support URLs, and the updated privacy manifest. The unsigned archive is in `~/Documents/Paper Release Prep`. The iPad Air 13-inch (M4) simulator run passed 80 unit tests and both offline UI tests, with two opt-in unit tests skipped. The first submission build depends on the integration decision.

## Listing draft

| App Store Connect field | Draft |
| --- | --- |
| Seller | Aayush Kucheria (Individual enrollment) |
| Bundle ID and SKU | `com.aayush.paper.reader` |
| Name | Paper PDF Markup. Check availability in App Store Connect. |
| Subtitle | Read and annotate PDFs |
| Primary category | Productivity |
| Keywords | handwriting,offline,notes,document,sketch,highlight,underline |
| Privacy Policy URL | https://aayush.world/ipad-app-support/paper/privacy/ |
| Support URL | https://aayush.world/ipad-app-support/paper/support/ |
| Marketing URL (optional) | https://github.com/AayushKucheria/paper-ipad |
| Copyright | 2026 Aayush Kucheria. |
| Screenshots | [Sample PDF in Markup](images/app-store-markup.png), captured on a 13-inch iPad Air simulator at 2048 × 2732. Check it against the selected release build. [Apple sizes](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications) |

**Description**

Read PDFs offline and mark them up with Apple Pencil. Import a PDF from Files or try the built-in sample. Underline a passage, write in the margins, or sketch an idea. Paper keeps the original and saves your edits in a reading copy you can reopen or share.

**Review notes**

Open Paper on iPad. Select **On this iPad**, then open the sample. Tap the Markup icon, draw on the page, finish Markup and close the preview. Reopen the sample to see the saved ink. In the library, open the document’s **…** menu and choose **Export annotated PDF**. Import and offline Markup work without signing in. If the submission includes Reader or Anthropic, add live demo instructions and review credentials or a suitable demo mode. Use only a dedicated test account.

## App Privacy answers to verify against the exact archive

The app's privacy manifest declares preferences, file metadata within its container and metadata from user-selected files. Apple’s [App Privacy questionnaire](https://developer.apple.com/app-store/app-privacy-details/) separately covers data collected by the app and third-party partners. Apple counts certain off-device data retained beyond the immediate request.

| Flow | Evidence and provisional answer |
| --- | --- |
| Local PDFs, markup and drafts | App storage. No developer upload as part of ordinary offline use. For an offline-only archive, **Data Not Collected** is the starting answer, after checking all remaining paths. |
| Reader | Uses the user’s account token. Confirmed delivery sends quotes and notes that Readwise keeps in the linked account. Evaluate **Other User Content** for **App Functionality**, linked to the account, and verify any other data Readwise retains from these requests. |
| Anthropic | A confirmed analysis sends selected page images and surrounding text. API inputs and outputs can persist beyond the request. Evaluate **Photos or Videos** and **Other User Content** for **App Functionality**, and verify account linkage, request metadata and the provider’s retention rules. [API retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) |
| Backups, exports and support | Files destinations and share recipients are chosen by users. Support email is initiated outside the app. Check the final routes and support form, if added, against Apple’s disclosure criteria. |
| Tracking | Source review found no advertising, tracking or analytics integration. Verify any final dependencies before declaring no tracking. |

## After enrolling

1. Register the bundle ID and confirm it belongs to the intended team. Keep SideStore’s in-place update identity separate from any App Store migration decision. Create the iPad app record and verify the listing name.
2. Archive with distribution signing and an [accepted Xcode and SDK](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/). The current app uses system HTTPS, Keychain and system hashing. Confirm the [export-compliance determination](https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance) for the actual archive before answering the questionnaire.
3. Upload to internal TestFlight and verify fresh install, offline behavior and the approved integrations. Complete age rating, content rights, privacy labels, availability and pricing. Set [EU trader status](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/) based on how you actually distribute the app. Verify which contact information Apple will display.
4. Enter reviewer contact details and the review notes, add the screenshots, select the build and submit for [App Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app).

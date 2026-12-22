# Readwise distribution confirmation

**To** api@readwise.io

**Subject** App Store permission for Paper’s Reader integration

Hi Readwise team,

I’m Aayush Kucheria, the maintainer of Paper, an open-source iPad app for reading and marking up PDFs (https://github.com/AayushKucheria/paper-ipad). I’m preparing an App Store release and would like your written confirmation that the optional Reader integration is permitted.

Each user connects their own Reader account with their own API token, which Paper stores in the iPad Keychain. Paper calls the Reader API directly to list and display PDFs from that user’s library. Where a file is available, Paper downloads a copy to the iPad for that user’s offline reading and markup. With the user’s confirmation, Paper uses the available document text to match the selection and sends the highlight and note back to their Reader account. Local PDF import and markup also work without a Reader account.

Is it okay to distribute Paper publicly on the App Store with this integration? Are there any limits on using Reader-provided file URLs or original publisher URLs for downloads, retaining offline copies, writing highlights and notes back, or mentioning Readwise Reader in the listing? If there is a preferred way to give Apple’s reviewers demo access, I’d appreciate that guidance too.

Thanks,

Aayush Kucheria

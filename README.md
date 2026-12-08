# Cloud Networks – Outlook Email Signature Generator

Live page: https://mohassan-mejdaf.github.io/cloud-networks-signature/

Edit the signature details (name, title, mobile, email, website, city, logo, banner), preview it live, then add it to Outlook.

- Card layout: logo panel, name and title, one-line contacts (Mobile: …), banner below
- Fixed 560px width; built with tables, every text styled on its cell and span so Outlook (Word engine) keeps fonts and colours
- Logo is loaded from https://mohassan-mejdaf.github.io/cloud-networks-signature/logo.png (also embedded in `index.html` as a fallback)

## Add it to Outlook

**Classic Outlook (most reliable):** create a signature named `Cloud Networks` in Outlook, close Outlook, download the `.htm` from the page and replace `%APPDATA%\Microsoft\Signatures\Cloud Networks.htm`, then reopen Outlook.

**Paste:** copy the signature from the page and paste it in the signature editor. In classic Outlook choose **Keep Source Formatting** from the (Ctrl) paste options.

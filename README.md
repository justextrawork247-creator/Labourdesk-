# LabourDesk

A simple browser-based tool for maintaining labour/worker records and generating salary slips and appointment letters.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Open the repository **Settings**.
2. Select **Pages** in the left menu.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then Save.
5. Wait for GitHub Pages to publish the site. The exact URL appears on the Pages screen.

## Features
- Worker records: code, name, 12-digit UAN, mobile, work/designation, joining date, monthly salary and active/inactive status.
- Search and filter workers; edit and delete records.
- Company / contractor details saved once and used on generated documents.
- Individual salary slip preview and bulk slips for all active workers.
- Individual appointment letter preview and bulk appointment letters for all active workers.
- Print documents or use the browser print dialog's **Save as PDF** option.
- Full JSON backup/restore and CSV import/export/template.

## Storage and safety limitations
- Records are stored in the current browser's localStorage only. There is no cloud database, login, or automatic sync between devices or browsers.
- Export backups regularly and keep copies in separate safe locations. Clearing browser data can erase records.
- Cloud storage is not enabled. It requires a separate database project, authentication and access rules to be configured before real records are stored online.
- This is not statutory payroll software and does not file PF/ESI returns or calculate statutory compliance. Check documents before issuing them.
- Avoid storing Aadhaar, bank account details or other highly sensitive information in this version.

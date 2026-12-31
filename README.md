# LabourDesk

A lightweight browser-based starter app for labour/employee records, salary slips and appointment letters.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Open the repository's **Settings**.
2. Open **Pages** in the left menu.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then Save.
5. Wait for GitHub Pages to publish the site. The URL will appear on the Pages screen.

## Included
- Employee records: employee code, name, UAN, mobile, designation, joining date, monthly salary and active/inactive status.
- Search, edit and delete.
- Individual salary slip preview and bulk active-employee slip sheets.
- Appointment letter preview.
- JSON backup/restore and CSV import/export/template.
- UAN is displayed on generated slips and letters when provided.

## Important limitations
- Data is stored only in the current browser's localStorage. It is not a cloud database and does not sync across devices or browsers.
- Export backups regularly. Clearing browser data can erase records.
- Bulk slips are presented as a print-ready page; use the browser print dialog to print or save as PDF.
- This is an early starter, not a statutory payroll, PF/ESI filing or compliance system. Check all generated documents before issuing them.
- Do not store Aadhaar, bank account details or other highly sensitive information in this version.

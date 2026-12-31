# LabourDesk

A simple browser-based tool to generate labour salary slips and appointment letters from an editable Excel workbook.

## Publish with GitHub Pages
1. Open the repository **Settings**.
2. Select **Pages** in the left menu.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then Save.
5. Wait for GitHub Pages to publish the site. The exact URL appears on the Pages screen.

## How to use
1. Download the editable Excel template from LabourDesk.
2. Fill the **Worker Details** sheet with employee information.
3. Fill the **Salary Components** sheet with income and deduction values.
4. Upload the workbook, enter company details, choose salary slips or appointment letters, and generate a ZIP containing individual PDF files.
5. Use the 24-hour history on the same device/browser to download a previous job again.

## Editable Excel template
The workbook has two sheets:
- **Worker Details:** Worker Code, Name, UAN, Mobile, Designation, Joining Date, Work Location and Status. Keep the Name column. Other columns can be added or removed.
- **Salary Components:** Add or remove columns as needed. Use headings beginning with Income - for earnings and Deduction - for deductions. The app totals these columns automatically. Keep Worker Code to match both sheets reliably; otherwise employee name is used.

If the Salary Components sheet is not supplied, Monthly Salary in Worker Details is treated as income.

## Privacy and 24-hour history
- Excel parsing and PDF/ZIP generation happen in the browser. The workbook is not uploaded to a LabourDesk server.
- Recent generated job details are stored in this browser's local storage and automatically expire after 24 hours.
- History is available only on the same device and browser. It does not sync to other devices.
- Clearing browser/site data can remove history before 24 hours. Do not use private/incognito mode if you want history to remain after closing the browser.
- Third-party JavaScript libraries are loaded from public CDNs; spreadsheet and employee data are processed locally in the browser.

## Important
LabourDesk is a document-generation helper, not statutory payroll software. It does not file PF/ESI returns or calculate statutory compliance. Check generated documents and payroll amounts before issuing them. Avoid adding Aadhaar, bank account details or other highly sensitive information to the workbook.

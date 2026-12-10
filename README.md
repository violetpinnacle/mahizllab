# மகிழ் ஆய்வகம் — MAHIZL LAB Billing

Offline-first billing application based on the Violet Pinnacle billing model, rebranded for MAHIZL LAB & RESEARCH.

## Run locally
1. Download/extract this repository.
2. Open `index.html` in Chrome or Edge.
3. Bills and office profile are stored locally in that browser on this computer.

## Included
- GST invoice and non-GST bill modes
- Multiple service lines, quantity, rate and SAC
- Discount, per-line GST calculation, clear Grand Total, advance deduction and balance payable
- Save, reopen, edit and delete bills
- A4 print / Save as PDF with bank/payment on the left and totals on the right
- Office Profile settings for Tamil/English name, address, mobile, email, GSTIN, optional website, map link, bank details, UPI ID, UPI QR image upload, invoice prefix, logo and wordmark replacement
- Separate storage keys: `mahizlLabBills_v1` and `mahizlLabProfile_v1`

## Default office details
Tamil name: மகிழ் ஆய்வகம்
English name: MAHIZL LAB & RESEARCH
Address: #10, Ground Floor, Blue Nile Stay Complex, Opp. Registrar Office, Court Bus Stop, Thiruvaiyaru, Thanjavur - DT - 613204

## Payment QR setup
Open **Office Profile**, enter bank details and UPI ID, upload your UPI QR image, and save. In the invoice editor, enable **Show Payment Information on invoice** to include the bank details and QR in the printed bill.

## GitHub Pages
This is a static browser app. You can publish the repository with GitHub Pages; no server is required for local billing. Browser storage is device/browser-specific, so it does not automatically sync across devices.

## Important
This is a billing utility, not a GST portal or tax-compliance validator. Verify invoice details and tax treatment before issuing invoices. Keep backups of saved bill data; clearing browser data can remove locally stored records.

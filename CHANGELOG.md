# MattBooks – version history

## 3.1 – 31 Dec 2026
- CIS: choose None, PAYE or CIS as the tax taken off, in Invoice details for every new invoice or on a single invoice.
- CIS is worked out on labour only (not materials), at 20% unless you change the rate, and updates as the lines change. It has its own line on the PDF and its own total for the tax year.
- New users start with a blank day rate and no tax set.
- Settings: choose the app's name and hide the EV tab.

## 3.0 – 31 Dec 2026
- New tidy layout: every box the same height and lined up in two columns; date and month boxes no longer spill over the edge.
- Services and EV now work the same way: a "This month" card with Start/Open, and the invoice opens as a sheet with Save and Download PDF fixed at the bottom.
- Saving an invoice closes it automatically and shows a short "saved" message.
- Invoice lines are compact rows: tap one to edit it.
- EV meter photo reading now happens inside the invoice.
- Invoice lists redesigned as clean rows (month, invoice number, amount, status).
- EV invoice details moved to the EV tab; Settings now holds backup, updates and passphrase.

## 2.1 – 30 Nov 2026
- Tabs renamed to Services and EV.

## 2.0 – 30 Nov 2026
- App renamed MattBooks, with two sections: Services and EV charging.
- Services: monthly service invoices with work, materials/extras and deductions; PAYE added automatically to each new invoice.
- Fill an invoice from the Site Diary (needs functions/api/mattbooks.js added to the Site Diary). Job names you correct are remembered for next month.
- Receipt photos on any line, printed on a receipts page in the PDF. PDF includes bank details.
- Tax-year totals (6 April to 5 April) and totals per customer/job.
- One-time import of the old Calidad invoices spreadsheet.

## 1.2 – 30 Nov 2026
- Restore from a backup file straight from the first screen on a fresh install – no need to re-import.
- Reminder card to save a backup whenever there are invoices that aren't backed up yet.
- The Excel import only appears on an empty app (first-time load), and past invoices are marked as paid by default.
- "Mark every invoice as paid" and "Check for updates" in Settings.

## 1.1 – 30 Nov 2026
- Read the meter reading from a photo of the EV charger kWh meter (done on the phone; the photo never leaves it).
- The reading is sense-checked against last month's before it's filled in, and you confirm it before saving.
- The meter photo is kept with each invoice and printed on the PDF. Photos can be added to older invoices too.
- Version number shown on the lock screen and in Settings.
- Data now kept in the browser's larger storage area (moved over automatically from 1.0).

## 1.0 – 30 Nov 2026
- First version: passphrase-locked invoices, Excel import, monthly readings, PDF invoices, backup and restore.

# A first repair, from intake to pickup

[Home](../README.md) · [فارسی](GUIDE.fa.md) · [Move your data](MIGRATION.md)

Start with a fictional job. Check how a saved record, its backup and a printed label look before entering real names or phone numbers.

## Set up the shop

1. Open **Settings** or **Settings & data**. Choose a numbering method. A continuous number is shared across device types and does not reset at midnight.
2. Select a default currency for new jobs. Rates are manual and expressed as the number of toman per one currency unit. The rial is fixed at 0.1 toman. Enter any exchange rate you want to use.
3. Set the label width, height and margin in millimeters. Print one test label at actual size. The paper selected in the system print window must match the label.
4. Add frequent customers, technicians and common services. A customer can have several phone numbers. Use a separate line for each one.

| Numbering | Examples | Use when |
| --- | --- | --- |
| Device + date + daily count | AFR261222001, MIW261222001 | Each device type needs its own daily sequence |
| Continuous | 12000, 12001 | One shared counter is enough |
| Device + continuous | AFR-12000, MIW-12001 | The device should be visible in the number |
| Custom | REF-017 | An existing reference is needed |

Dates follow the device's Gregorian calendar. A daily code uses the date of registration. Editing check-in later does not rewrite it. Automatic daily codes run from 001 through 999 per type. Avoid putting customer phone numbers on public labels.

## Register and label

Choose **Quick intake** and select an air fryer. If a device type is missing, type a name and a unique three-to-five-character ID using A–Z and digits. Record the reported fault, such as a fan that stops after five minutes. Add visible scratches under condition and a photo if useful. Assign a customer and priority, review the code, then save.

Print from the receipt or the job. Choose no subtitle, custom text, a customer name with a title, or a phone number. Save a PDF if no printer is configured. Printing uses the platform's print service or driver. Direct USB and Bluetooth printer protocols are outside the app.

## Work on the job

Open a job from history or scan its label. On Windows, **F2** opens code lookup, **Ctrl+F2** opens camera scanning and **F3** opens intake. If a camera or driver is unavailable, type the code. Match duplicate custom codes using the job reference.

- Use **Check-in**, **Awaiting parts**, **Awaiting customer**, **In repair**, **Completed**, **Cancelled** or **Returned**. Save each change. Completion requires a pickup date.
- Choose **None**, **Normal**, **Medium**, **High** or **Critical** priority. A separate warning identifies returns.
- Add a technician, part or service. A price adjustment in a job leaves the catalog unchanged. The additional charge is added to the item total. Do not enter the full total a second time.
- You can link a catalog price to an exchange rate. Saved charges keep their value. Enter a historical rate on the job to compare against today's rate.
- An incorrect history event can be removed after saving. Review the resulting dates and charges. The original intake is protected. Deleting the entire job also removes its associated history and photos.

For a return, record a symptom and a root cause separately, for example “fan stops” and “worn bearing”. Review **Returns** by device and date. Use the customer update action to copy a status timeline. Preview it before sharing.

## Reports and backups

Open reports from the data or history screen. Pick a preset or enter start and end dates. Both days are included. Weeks begin on Saturday. Choose created date, check-in, pickup or any event. A matching job counts once even if multiple events fall inside the period.

- **Excel** and **A4 landscape PDF** use your selected columns. Wide reports can split into sections tied together by row numbers.
- **CSV** is a separate export. Treat data from unknown sources cautiously when opening it in a spreadsheet.
- **Range backup** includes full matching records, photos, history, linked contacts and relevant settings regardless of selected columns. It is not a redacted customer report.
- **Full backup** is the preferred method for migration. Store it privately and test restoration before deleting the original app.

See [privacy](../PRIVACY.md) for what leaves the device and [known limitations](TESTING.md) for the test scope.

# Release verification

[Build commands](BUILD.md) · [Reporting a problem](../CONTRIBUTING.md) · [Security](../SECURITY.md)

These are local results for the 4.0 preview. Tests used fictional data. A successful build or an emulated run does not establish hardware compatibility or security.

| Area | Evidence | Result |
| --- | --- | --- |
| Shared sources | 270 distinct device IDs, report column schema and workbook XML, English string coverage, Android package separation and camera permission, backup language round trip and currency name collision | Passed |
| Android host tests, both editions | Daily code example, Arabic and Persian input digits, length validation, amounts, currency conversion, totals, seven statuses and invalid dates | Passed on the JVM |
| Android packaging, both editions | ZIP alignment, APK v2 and v3 signatures, 307 primary and 298 secondary DEX classes per package, app references between DEX files | Passed offline checks |
| Windows models, both editions | New job and next number, independent counters, four modes, deleting a job, correcting a return, single-day range, range backup restore, XLSX sheet contents and landscape flag | Passed on .NET |
| Windows installers, both editions | Extracted every bundled file and compared it with the self-contained build output | 295 files matched for each language |
| Windows graphics and launch | Silent installation in a 32-bit Wine environment and the built-in verification described below | Passed in English and Persian |

A separate checkout containing only Git-tracked source files was used to build and test both Android development editions with cached dependencies. Local signing was also tested on copies of the preview APKs. Their payloads matched after excluding signing metadata.

## Windows environment

The test used QEMU, Wine and a virtual display. Wine reported Windows NT 6.1.7601 Service Pack 1. The installed application loaded the included .NET 6.0.36 x86 runtime. This is a simulation. An initial English launch in the first test environment failed while creating a window handle. A clean Wine environment was provisioned and the window opened there. The exact cause of the initial failure was not isolated.

The launcher with `--verify` opens the main form, checks the catalog count, creates a temporary job, exports and reimports a full backup, renders a label and decodes that image in memory, then creates XLSX and PDF streams. No webcam, printer or real customer database is involved. Both intake forms were inspected visually. The English form displays the ampersands on its buttons. In Wine, some Persian button captions appeared incomplete and some symbols were drawn as squares. Native Windows text rendering and font coverage still need verification.

## What still needs hands-on testing

- Physical Android devices and the Android UI, camera, storage picker, print service and SQLite migrations.
- Native Windows 7 SP1 and later Windows installations, driver differences, high DPI and restricted accounts. Windows 7 and .NET 6 are legacy compatibility targets.
- Persian text shaping and line wrapping across OS fonts, printers and different screen sizes. The translation check looks for untranslated text and cannot judge wording.
- Actual phone-to-PC and PC-to-phone migrations with photos and mixed currencies. Test on copies first.
- Hardware scanner, webcam, physical label sizes, print margins and multi-page reports in external readers.
- GitHub-hosted workflow execution, large databases, interruption recovery and professional security review.

## Manual acceptance checklist

Use only invented contacts. Keep a test backup before each destructive step.

1. Choose Air fryer and save two jobs. The suffixes should be `001` and `002`. A microwave should start at `001`. Restart, delete a job and confirm retired numbers stay reserved.
2. Enter a contact with two phones, two technicians, a fault and a photo. Deny camera access and verify manual entry still works. Grant access and test a printed label.
3. Save a status change, remove the mistaken event, finish a repair and record a return. Confirm the timeline, priority, return cause and customer history.
4. Override a part price on one job. Change the rate and check the catalog, saved amount and historical comparison separately.
5. Search for a word in the notes. Export a one-day range with few columns and a full week with all columns. Open the XLSX and landscape A4 PDF. Check dates on both boundaries and phone leading zeros.
6. Restore a range backup and then test a full backup on a separate empty installation. Compare contacts, photos, amounts, codes, linked items, timeline and next counter. Test a duplicate custom code.
7. Test a same-key Android update and Windows reinstallation. Keep an independent backup. Document every platform and failure in the release notes.

## محدودهٔ آزمون

کنترل ساخت و امضای هر دو APK، آزمون‌های منطق جاوا و ویندوز، ساختار گزارش‌ها و تبدیل زبان پشتیبان انجام شده‌اند. آزمایش اجرای ویندوز در محیط شبیه‌سازی‌شدهٔ Wine انجام شده است. در اولین محیط، ایجاد پنجره خطا داد و در محیط تمیز هر دو زبان اجرا شدند. در Wine بخشی از متن چند دکمهٔ فارسی ناقص بود و چند نماد به‌صورت مربع دیده شدند. آزمون روی ویندوز واقعی، گوشی اندروید، دوربین و چاپگر فیزیکی و ممیزی امنیتی هنوز لازم است. پیش از استفادهٔ عملی با اطلاعات ساختگی، ثبت، گزارش، چاپ و بازیابی را بررسی کنید.

# Moving between versions and languages

[English home](../README.md) · [راهنمای فارسی](../README.fa.md)

The English and Persian builds are independent applications. They do not update the earlier app in place. The Android package and signing certificate changed. Windows uses a separate data folder for each new edition.

1. In the previous app, export a **full JSON backup**. Keep the original unchanged. Close the previous program.
2. Install the new edition. If you are switching languages, use the optional local conversion below before import.
3. Restore into an empty installation. The app merges data and can reject conflicting device IDs or histories. Do not keep issuing numbers on both installations.
4. Check the job count, several old photos, jobs with multiple technicians, currencies, linked prices and your next automatic number. Try scanning an existing label. Keep the old copy until these checks pass.

A full backup from the previous 3.x releases uses the identifier `DastgahYar.Android.4`. It differs from the internal Windows file `workshop.json`. Do not rename a database to make a backup. CSV, XLSX and PDF are reports.

## Optional language conversion

Use Python 3.10+ from the repository root. Supply a **new output path**. The converter refuses to overwrite an existing file. Run one of the following commands.

```sh
python3 tools/convert_backup.py en /private/original-fa.json /private/english-copy.json
python3 tools/convert_backup.py fa /private/original-en.json /private/persian-copy.json
```

This changes matching built-in device names and currency labels, including saved currency rates. No monetary values are converted. Customer names, comments, photos and codes are left as entered. A custom name identical to a built-in value may also be recognized. Review the result, especially custom currencies. If your backup has a different format, keep it and use the original app to export a supported backup.

## انتقال از دستگاه‌یار

۱. در نسخهٔ قبلی پشتیبان کامل JSON بگیرید و اصل آن را تغییر ندهید. فایل داخلی ویندوز، اکسل، CSV یا PDF جای پشتیبان را نمی‌گیرد.

۲. نسخهٔ چهار را جداگانه نصب کنید. برای تغییر زبان می‌توانید با فرمان‌های بالا کپی تازه‌ای از پشتیبان بسازید. گزینهٔ `en` برای تبدیل به انگلیسی و `fa` برای تبدیل به فارسی است. مسیرها را با مسیر واقعی خودتان عوض کنید. تبدیل روی رایانهٔ خودتان انجام می‌شود.

۳. تبدیل فقط نام‌های پیش‌فرض دستگاه و واحدهای پول شناخته‌شده را تغییر می‌دهد. مقدار پول، کد، عکس، نام مشتری و توضیحات دست‌نخورده می‌مانند. اگر یک اسم سفارشی دقیقاً با نام پیش‌فرض یکی باشد، ممکن است آن هم تغییر کند.

۴. پشتیبان را در نسخه‌ای که هنوز خالی است بازیابی کنید. شمار پرونده‌ها، عکس‌ها، نرخ‌ها، تعمیرکارها، شمارهٔ بعدی و یک لیبل قدیمی را بررسی کنید. از صدور هم‌زمان کد روی دو دستگاه بپرهیزید. در صورت تداخل، وارد کردن اطلاعات ممکن است لغو شود. تا پایان بررسی، نسخهٔ قبلی و اصل پشتیبان را نگه دارید.

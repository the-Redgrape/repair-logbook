# Data and privacy

Records are local. The Android manifest requests the camera and does not request Internet access. The Windows application stores jobs in the current user's local application data. No analytics, cloud account or hosted sync service is included in this project. A system service, printer, file picker or sharing app that you select may transfer data outside your device.

Jobs can contain names, phone numbers, staff assignments, device photos, serial or custom codes, repair notes, prices and a history of changes. Storage is not encrypted by the app. Anyone with sufficient access to the profile or its exported files may read them. Collect only necessary data and keep exports private.

| Action | Data to consider |
| --- | --- |
| Copy a code or update | Clipboard history may retain the text |
| Print a label | A customer name or phone number can be visible on the appliance |
| Export a report | Check the selected columns and destination |
| Back up jobs | Includes linked contact data, photos, history and settings, even if they are hidden in a report |
| Remove a job | Old backups, exported photos and previous database copies can still contain it |
| Uninstall | Android app data may be lost. Windows retains the data folder |

The Windows app uses `%LOCALAPPDATA%\RepairLogbook` for English and `%LOCALAPPDATA%\RepairLogbook-FA` for Persian. Keep any `workshop.json.previous` file private. The old 3.x Windows data folder is `%LOCALAPPDATA%\DastgahYar`.

## حریم خصوصی

اطلاعات روی دستگاه ذخیره می‌شود. فایل‌ها و پشتیبان‌ها در خود برنامه رمزگذاری نمی‌شوند. کلیپ‌بورد، برنامهٔ اشتراک‌گذاری، چاپگر یا فضای ابری انتخابی شما ممکن است نسخه‌ای از اطلاعات را نگه دارد. فقط اطلاعات ضروری را با اجازهٔ مشتری ثبت کنید. حذف پرونده نسخه‌های پشتیبان قبلی را تغییر نمی‌دهد. پیش از حذف برنامهٔ اندروید پشتیبان بگیرید. در ویندوز، پوشهٔ اطلاعات پس از حذف برنامه باقی می‌ماند.

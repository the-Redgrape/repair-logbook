# Security and safe testing

Repair Logbook was generated with AI. There is no independent security audit or guaranteed maintenance window. Treat all releases as community software under evaluation. An older Windows runtime and camera libraries are included for compatibility. Avoid exposing a workstation containing customer records to untrusted users or files.

## Reporting a vulnerability

Use **Security → Report a vulnerability** if the repository owner has enabled private reporting. Otherwise ask for a private reporting channel in an issue without including exploit details, private data or attachments. Use a fictional record to describe the affected version, platform, impact and expected behavior. No public response deadline is promised.

## Practical precautions

- Test on a separate device before production use. Keep the operating system updated. The legacy Windows target uses an end-of-support runtime.
- The application has no built-in multi-user authorization or database encryption. Restrict access at the device and account level.
- Use backups from trusted devices. Large, malformed or conflicting imports may fail. Test restoration on a spare installation and retain the original.
- Keep exports, signing credentials and diagnostic logs private. Check CSV output for cells that spreadsheet software might interpret as formulas before opening data supplied by others.
- Disable access to cameras unless needed. Confirm you have permission to store photos and phone numbers.
- If an issue could affect real records, stop entering new jobs on that installation, make a private copy and inspect a separate test restore.

## گزارش محرمانه

اگر گزارش خصوصی در بخش Security مخزن فعال است، آسیب‌پذیری را همان‌جا گزارش کنید. در غیر این صورت در یک مسئلهٔ عمومی فقط راه ارتباط خصوصی بخواهید. اطلاعات مشتری، عکس، پشتیبان و جزئیات قابل سوءاستفاده را عمومی نکنید. این پروژه ممیزی امنیتی حرفه‌ای و تضمین پشتیبانی ندارد.

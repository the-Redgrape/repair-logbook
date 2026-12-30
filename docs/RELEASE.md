# Publishing Repair Logbook

[Home](../README.md) · [Build guide](BUILD.md) · [Release text](RELEASE-NOTES.md) · [Test record](TESTING.md)

## راهنمای انتشار برای صاحب مخزن

۱. بستهٔ سورس را از حالت فشرده خارج کنید. در حساب گیت‌هاب خود مخزن خالی `repair-logbook` بسازید. گزینه‌های ایجاد خودکار README، مجوز و gitignore را خاموش بگذارید چون این فایل‌ها در پروژه هستند. در GitHub Desktop مخزن را در پوشهٔ خالی دیگری Clone کنید.

۲. **محتویات** پوشهٔ `repair-logbook` را همراه فایل‌های مخفی به ریشهٔ مخزن کپی کنید. README.md و LICENSE و پوشه‌های android و windows و .github باید کنار یکدیگر باشند. فهرست تغییرات را مرور کنید، سپس Commit و Push کنید. فایل فشردهٔ سورس را به جای محتویات آن آپلود نکنید.

۳. نتیجهٔ آزمون را در Actions ببینید. گردش کار به‌صورت خودکار برنامه را منتشر نمی‌کند. پیش از انتشار رسمی اندروید، طبق [راهنمای ساخت](BUILD.md) یا [راهنمای امضا در ویندوز](ANDROID-SIGNING.md) با کلید خصوصی خودتان خروجی بگیرید. کلید و رمز را بیرون از مخزن و در یک جای امن نگه دارید. اگر ابتدا APK را با کلیدی منتشر کنید که بعداً در دسترس شما نیست، به‌روزرسانی مستقیم برای نصب‌های قبلی ممکن است از دست برود. نسخه‌های آزمایشی را با برچسب آزمایشی مشخص کنید.

۴. در Releases گزینهٔ ساخت انتشار جدید را انتخاب کنید. برای نسخهٔ نخست برچسب `v4.0.0` و عنوان `Repair Logbook 4.0` مناسب است. [متن پیشنهادی](RELEASE-NOTES.md) را کپی کنید. دو APK و دو EXE را همراه فایل جمع کنترلی متناسب با **همان چهار فایل** پیوست کنید. اگر حتی یک فایل را دوباره ساختید یا امضا کردید، جمع کنترلی را هم دوباره بسازید.

۵. ابتدا پیش‌نویس را ذخیره کنید و نام‌ها، مجوزها و لینک‌ها را بررسی کنید. تا وقتی نسخه‌ها روی گوشی و ویندوز واقعی آزمایش نشده‌اند گزینهٔ Pre-release را فعال بگذارید. هیچ پشتیبان مشتری، عکس واقعی، فایل تنظیمات شخصی یا کلید امضایی را منتشر نکنید.

## Repository setup

Suggested description — Free, offline repair shop manager for Android and Windows with job tracking, barcodes, labels and reports in English and Persian.

Suggested topics — `repair-shop`, `appliance-repair`, `work-order`, `android`, `winforms`, `barcode`, `persian`, `offline-first`.

Create a new, empty repository. To use Git instead of GitHub Desktop, run these commands inside the extracted source tree. Replace YOUR-USERNAME first. Check the staged list, including the hidden workflow files, before committing.

```bash
git init -b main
git add .
git status --short
git commit -m "Open source Repair Logbook 4.0 in English and Persian"
git remote add origin https://github.com/YOUR-USERNAME/repair-logbook.git
git push -u origin main
```

## Release checklist

- Check the MIT license, dependency notices, the AI disclosure and [known limitations](TESTING.md). Use fictional data for demonstrations. Enable private security reports if available.
- Inspect the results of the workflow. It builds unsigned Windows installers and development APKs. It has read-only repository permissions and no release step. It needs no signing secrets.
- Build from the reviewed commit. Preserve the Android release keystore privately. Never publish CI development APKs as stable builds. Use a consistent signing identity across updates and increment the Android version code.
- Confirm the four filenames in the README. Check both languages on real devices, including a test migration. Verify permission-denial behavior, installer removal, camera, label printing and reports. Describe gaps in the release notes.
- From the folder containing the final four files, generate a fresh checksum file. Linux commands follow.

```bash
sha256sum RepairLogbook-4.0-en.apk RepairLogbook-4.0-fa.apk \
  RepairLogbook-4.0-en-win-x86.exe RepairLogbook-4.0-fa-win-x86.exe > SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

On Windows use `Get-FileHash -Algorithm SHA256 .\RepairLogbook-4.0-en.apk` and compare the digest to the corresponding line. Repeat for each asset. Checksums help detect file changes. Verify the origin separately.

- Create a draft release for the reviewed commit with tag `v4.0.0`. Use the [bilingual notes](RELEASE-NOTES.md) and attach the four binaries and SHA256SUMS.txt. Keep binaries out of the Git history. Publish as a pre-release until the manual checks are complete.
- Download the release into an empty folder and check the digests. Retain the source revision, build environment details and encrypted key backup privately.

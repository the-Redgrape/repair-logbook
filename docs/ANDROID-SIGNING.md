# امضای نسخهٔ رسمی اندروید

[راهنمای انتشار](RELEASE.md) · [ساخت از سورس](BUILD.md)

برای نصب آزمایشی به امضای مجدد نیازی نیست. برای انتشار عمومی، کلید خودتان را **قبل از اولین انتشار پایدار** انتخاب کنید. اگر کلید امضا عوض شود معمولاً نصب نسخهٔ تازه روی نسخهٔ قبلی امکان‌پذیر نیست. پیش از هر جابه‌جایی، از اطلاعات پشتیبان کامل JSON بگیرید.

روش اصلی، ساختن از [کد منبع](BUILD.md) با کلید خودتان است. برای اولین انتشار می‌توانید دو APK مورد اعتماد و بررسی‌شده را بدون کامپایل مجدد با کلید خودتان امضا کنید. مراحل زیر به JDK 21 و Android SDK Build Tools 34.0.0 نیاز دارد. آن‌ها را در PowerShell و در پوشه‌ای خصوصی بیرون از مخزن اجرا کنید. دو APK باید با نام‌های اصلی در همین پوشه باشند. متغیر ANDROID_HOME باید مسیر SDK را داشته باشد.

## یک بار برای ایجاد کلید

اگر از قبل کلید دارید، مرحلهٔ ایجاد را رد کنید و مسیر و نام مستعار درست را قرار دهید. رمز طولانی و منحصربه‌فرد انتخاب کنید. نام و مشخصات گواهی برای همه قابل مشاهده است. فایل کلید و رمز را در دو محل امن نگه دارید. هیچ‌کدام را به مخزن یا صفحهٔ Releases نفرستید.

```powershell
$key = Join-Path $HOME ".repair-logbook-release\release.p12"
$aliasName = "logbook"
if (Test-Path $key) { throw "Existing key. Do not replace it." }
New-Item -ItemType Directory -Force -Path (Split-Path $key) | Out-Null
keytool -genkeypair -storetype PKCS12 -keystore $key -alias $aliasName -keyalg RSA -keysize 3072 -validity 9000
if ($LASTEXITCODE -ne 0) { throw "Key creation failed" }
```

## امضای هر دو زبان

در هر انتشار مسیر و نام مستعار همان کلید را استفاده کنید. فرمان رمز را از شما می‌پرسد. پوشهٔ خروجی باید تازه باشد. فایل‌های ورودی تغییر نمی‌کنند.

```powershell
$key = Join-Path $HOME ".repair-logbook-release\release.p12"
$aliasName = "logbook"
$tools = Join-Path $env:ANDROID_HOME "build-tools\34.0.0"
$signer = Join-Path $tools "lib\apksigner.jar"
if (!(Test-Path $key) -or !(Test-Path $signer)) { throw "Check key and SDK paths" }
New-Item -ItemType Directory -Path .\signed -ErrorAction Stop | Out-Null
foreach ($lang in @("en","fa")) {
    $file = "RepairLogbook-4.0-$lang.apk"
    $dest = Join-Path ".\signed" $file
    java -jar $signer verify $file
    if ($LASTEXITCODE -ne 0) { throw "Invalid input APK" }
    java -jar $signer sign --ks $key --ks-key-alias $aliasName --v4-signing-enabled false --out $dest $file
    if ($LASTEXITCODE -ne 0) { throw "Signing failed" }
    java -jar $signer verify --verbose --print-certs $dest
    if ($LASTEXITCODE -ne 0) { throw "Signature check failed" }
    & (Join-Path $tools "zipalign.exe") -c 4 $dest
    if ($LASTEXITCODE -ne 0) { throw "Alignment check failed" }
}
```

خروجی‌های پوشهٔ signed را روی گوشی آزمایش کنید. اثر انگشت گواهی انتشار را ثبت کنید. اکنون دو نصب‌کنندهٔ ویندوز را هم کنار APKهای تازه بگذارید و در همین پوشه، فرمان‌های زیر را برای تهیهٔ فهرست جدید SHA-256 اجرا کنید. فهرست قبلی بعد از تغییر امضا معتبر نیست.

```powershell
$files = @("RepairLogbook-4.0-en.apk","RepairLogbook-4.0-fa.apk",
           "RepairLogbook-4.0-en-win-x86.exe","RepairLogbook-4.0-fa-win-x86.exe")
$lines = foreach ($name in $files) {
    $hash = (Get-FileHash -LiteralPath $name -Algorithm SHA256 -ErrorAction Stop).Hash
    $hash.ToLowerInvariant() + "  " + $name
}
$lines | Set-Content -Encoding ascii SHA256SUMS.txt
```

## English summary

The supplied preview APKs are already signed. To control future updates, create and privately back up your own signing key **before the first public release**. Prefer a reviewed [source build](BUILD.md). Alternatively, the Windows PowerShell examples above use JDK 21, ANDROID_HOME and Build Tools 34.0.0 to sign trusted preview APKs in a new folder. Skip key generation when you already have your production key. Keep all credentials outside the repository. Verify the input source and file hashes first. The verification command checks signature integrity, not who provided a file.

Test both outputs on hardware. Copy the two matching Windows installers into the signed folder and run the last block there to generate new checksums for all four release assets. Store the certificate fingerprint. Increment the Android version code and keep the same private key for subsequent releases. The signing and payload checks were exercised on copies using the Java tools on Linux. The PowerShell wrapper still needs a Windows test.

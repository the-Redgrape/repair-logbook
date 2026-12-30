# Build and test

[Home](../README.md) · [Architecture](ARCHITECTURE.md) · [Release guide](RELEASE.md)

Run these commands from the repository root on Linux or a Linux environment such as WSL. The resulting programs run on Android and Windows respectively. The scripts use the Python standard library. The old APK and EXE are not build inputs.

## Prerequisites

| Shared | Android | Windows |
| --- | --- | --- |
| Python 3.10 or later, HTTPS access to dependencies, a writable temporary directory | JDK 21, Android platform 35, Android Build Tools 34.0.0 | .NET SDK 6.0.428, MinGW-w64 i686 GCC and binutils, NSIS 3 with English and Farsi |

The first run downloads build dependencies into `.cache`. Source files stay in place. Each run replaces the generated tree for the selected platform and language under `build`. Distributable files appear under `dist`. Use `en` for English or `fa` for Persian. The two editions have separate storage.

## Android

Install the indicated packages from the Android SDK and set `ANDROID_HOME` to the SDK root. With the Android SDK command-line tools already configured, the following commands build both developer editions.

```bash
sdkmanager "platforms;android-35" "build-tools;34.0.0"
python3 tools/android.py en
python3 tools/android.py fa
python3 tests/java_test.py en
python3 tests/java_test.py fa
python3 tests/check_apk.py dist/*.apk
```

Java model classes are compiled with the Android boot class path. D8 converts them and ZXing to the secondary DEX. Apktool assembles the checked-in Smali sources and resources. The script combines the two DEX files, aligns the package and verifies its signature. The checked-in public resource IDs must remain stable.

### Signing a release

See also [signing on Windows · راهنمای فارسی](ANDROID-SIGNING.md) for a local signing option before the first public release.

With no environment overrides the script creates a local development keystore under `~/.repair-logbook-dev` and adds `-dev` to the APK filename. This development key uses the public Android test password. Never use it to sign an official release.

Create and back up your own private signing key **outside the repository** before distributing a long-lived build. If you already have a key, skip the creation command. Do not overwrite that key. The following example prompts for the passphrase.

```bash
umask 077
mkdir -p "$HOME/.repair-logbook-release"
export REPAIR_KEYSTORE="$HOME/.repair-logbook-release/release.p12"
export REPAIR_ALIAS="logbook"
keytool -genkeypair -storetype PKCS12 -keystore "$REPAIR_KEYSTORE" \
  -alias "$REPAIR_ALIAS" -keyalg RSA -keysize 3072 -validity 9000
read -rs -p "Keystore password " REPAIR_STORE_PASS
export REPAIR_STORE_PASS
python3 tools/android.py en
python3 tools/android.py fa
unset REPAIR_STORE_PASS
```

If your key password differs, supply it via `REPAIR_KEY_PASS`. Save credentials in a private password manager. APKs signed by a different key cannot normally update the installed copy. Back up data before removing any installation. Increase `versionCode` in `android/apktool.yml` for each public Android update. Keep package names and release signing identities stable once chosen.

## Windows

On Debian or Ubuntu, install the cross-compiler and packaging tools. Install the .NET 6.0.428 SDK in an isolated build environment and make `dotnet` available on PATH. If multiple SDKs are installed, select the 6.0.428 SDK for this checkout.

```bash
sudo apt-get install gcc-mingw-w64-i686 binutils-mingw-w64-i686 nsis
dotnet --version
python3 tools/windows.py en
python3 tools/windows.py fa
dotnet build tests/desktop/Checks.csproj -t:Rebuild -p:Edition=en
dotnet tests/desktop/bin/Debug/net6.0/Checks.dll
dotnet build tests/desktop/Checks.csproj -t:Rebuild -p:Edition=fa
dotnet tests/desktop/bin/Debug/net6.0/Checks.dll
```

The build pins .NET 6.0.36 for historical Windows compatibility. The SDK may emit NETSDK1074 when cross-building. The script checks the PE format and sets the GUI subsystem on the generated x86 app host. A native launcher adds an icon and basic startup diagnostics. The installer writes per-user shortcuts and an uninstaller. Each language also has a portable folder under `build/<language>/windows/bundle`. Copy the whole folder.

Use a supported runtime for a maintained modern fork. The legacy build targets Windows 7 SP1. Some installations may require KB3063858 and the x86 Visual C++ runtime. See [Microsoft's Windows compatibility notes](https://learn.microsoft.com/en-us/dotnet/core/install/windows#windows-7--81--server-2012). The build does not sign Windows executables.

On Windows, run the launcher from PowerShell in its installation folder to test with a temporary in-memory job.

```powershell
Start-Process -FilePath ".\RepairLogbook.exe" -ArgumentList "--verify" -Wait
Get-Content "$env:TEMP\RepairLogbook-verify.txt"
```

The expected last line is `PASS`. The built-in check opens the window and exercises the catalog, intake, backup, barcode, XLSX and PDF. If startup fails, check `startup.log` in the language's local data folder.

## Shared checks

```bash
python3 tests/test_project.py
```

This checks catalog uniqueness, report templates, translation coverage and a bilingual backup conversion. [Testing](TESTING.md) separates automated checks from manual device checks.

## خلاصهٔ فارسی

فرمان‌ها را از ریشهٔ مخزن در لینوکس یا WSL اجرا کنید. ابتدا ابزارهای جدول بالا را نصب کنید. دستورهای `python3 tools/android.py fa` و `python3 tools/windows.py fa` نسخهٔ فارسی می‌سازند. برای انگلیسی به جای `fa` از `en` استفاده کنید. خروجی در پوشهٔ `dist` است. برای انتشار عمومی اندروید، کلید شخصی خودتان را طبق بخش امضا بسازید، امن نگه دارید و هرگز به گیت‌هاب نفرستید. خروجی دارای پسوند `-dev` برای آزمایش است.

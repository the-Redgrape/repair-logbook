<p align="center"><img src="docs/icon.png" width="90" height="90" alt="Repair Logbook label icon"></p>
<h1 align="center">Repair Logbook</h1>
<p align="center">A free, offline job tracker for appliance repair shops<br>Android · Windows · English · فارسی</p>
<p align="center"><a href="docs/README.fa.md">راهنمای فارسی</a> · <a href="docs/GUIDE.md">User guide</a> · <a href="docs/BUILD.md">Build from source</a> · <a href="docs/SECURITY.md">Security</a></p>

A customer brings in an air fryer. Choose **Air fryer**, add the reported fault, save, and put the generated label on the appliance. Scan the label later to see the job, record a part or copy a status update for the customer.

> [!WARNING]
> **AI-generated community project.** This software was created with artificial intelligence. For that reason, we are sharing it free of charge and as open source so other repair shops can use it, inspect it and improve it. It was created without a professional software development team or an advanced software architecture. It has not had a professional security audit. Bugs, security vulnerabilities and data loss are possible. Try it with fictional jobs and verify that backups can be restored before trusting it with customer data.

## Get started

Choose the asset for your platform and language under **Releases**. If the repository has no releases yet, follow the [build guide](docs/BUILD.md).

| Edition | Android 8 or later | Windows x86 or x64 |
| --- | --- | --- |
| English | `RepairLogbook-4.0-en.apk` | `RepairLogbook-4.0-en-win-x86.exe` |
| فارسی | `RepairLogbook-4.0-fa.apk` | `RepairLogbook-4.0-fa-win-x86.exe` |

- **Android** — Install the APK from a trusted source. The camera permission is for scans and photos. Manual entry works without a camera.
- **Windows** — Run the per-user installer. It includes the x86 .NET 6 desktop runtime. The installer does not carry an Authenticode signature. Windows 7 SP1 is a legacy compatibility target. Both Windows 7 and .NET 6 are out of support. Use a maintained operating system and review dependencies before deployment.
- **Upgrading from دستگاه‌یار** — Export a full JSON backup first. The new editions have separate storage. Read [Migration](docs/MIGRATION.md) before entering jobs. There is no automatic cloud sync.

![Quick intake in the English Windows edition running under Wine](docs/intake.png)

## Inside the workshop

| Task | Tools |
| --- | --- |
| Receive a device | 270 device types, custom IDs, four code formats, fault description, condition and photos |
| Track work | Seven timestamped statuses, five priorities, history corrections, repeat returns and causes |
| Find a job | Scan a label or search by code, contact, keyword, dates, device, technician and status |
| Manage contacts | Repeat customers, multiple phone numbers and technicians, job history |
| Price a repair | Parts and services, per-job overrides, manual exchange rates and historical comparison |
| Hand over the device | Copy or save a status update, print a label or export a PDF |
| Review the week | Select up to 27 columns, export Excel or landscape A4 PDF, or save a date-range JSON backup |

### How the code works

For an air fryer received on December 22, 2026, the first two daily codes are `AFR261222001` and `AFR261222002`. The first microwave is `MIW261222001`. You can also start a continuous counter at `12000`, prefix it with the device ID, or use a custom display code. Duplicate custom codes are allowed. Use the job reference to resolve them.

Use a single device to issue numbers for a shop. Independent devices can generate the same automatic code.

## For contributors

The Windows app uses C# and WinForms. The Android app uses Java and Smali, the text assembly language for Android bytecode. The original source trees were unavailable for this release. The implementations were recovered from earlier builds of this project. The Android UI and SQLite logic still contain generated code. All app code needed to build is included as text. No prior APK or EXE is required.

- [Architecture, translation and file formats](docs/ARCHITECTURE.md)
- [Builds and tests](docs/BUILD.md) · [Test record and limitations](docs/TESTING.md)
- [Contributing](CONTRIBUTING.md) · [Release history](CHANGELOG.md)
- [Publishing a release](docs/RELEASE.md) · [Bilingual release notes](docs/RELEASE-NOTES.md)
- [Privacy](PRIVACY.md) · [Third-party notices](THIRD_PARTY.md)

The project code is available under the [MIT License](LICENSE). Third-party fonts, libraries and runtimes retain their own licenses. The software is provided without warranty.

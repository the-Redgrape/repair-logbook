# Source map and data model

## Origins

The public source tree was reconstructed from this project's Persian Android 3.1 APK and Windows 3.1/3.2 applications. It is not the lost authoring tree. Some local variable names and event handlers are generated. Compiler-generated C# state-machine code for the reporting dialog was replaced by a normal asynchronous method. Android routines whose Java recovery was unreliable remain in Smali to preserve executable behavior. Contributions that port one class at a time with before-and-after tests are welcome.

## What to edit

| Path | Responsibility |
| --- | --- |
| `android/java` | Intake identifiers, text normalization, JSON access, currency math, status validation, label and camera file provider |
| `android/smali/ir/dastgahyar/intake` | Activities, shared widgets, contacts, SQLite transactions, return search, media, scanner and export logic |
| `android/res` and `android/assets` | Vector drawables, theme, stable IDs, font files and notices |
| `windows/src/Desk.cs`, `X.cs` | Records, numbering, search, changes, backup and money handling |
| `windows/src/Main.cs`, `UI.cs` | WinForms pages and dialogs |
| `windows/src/Media.cs`, `Paper.cs` | Capture, barcode reading and label printing |
| `windows/src/Range*.cs` | Date filters, report rows, XLSX and PDF |
| `windows/packaging` | Launcher, manifest, localized NSIS installer and user notes |
| `shared/devices.tsv`, `shared/fields.tsv` | 267 extra device types and 27 report columns. AFR, MIW and KTL are seeded in each app. |
| `shared/xlsx` | Editable workbook XML. The build creates the small book.zip resource. |
| `shared/locale/en.json`, `tools/prepare.py` | English string translations, directional layout and edition-specific resources |
| `tests` | Model tests, migration checks, template checks and DEX linkage checks |

## Translation

The canonical UI literals are Persian. The generator matches complete quoted literals and writes English versions into a disposable build directory. This happens at build time. There is no runtime translation service or in-app language toggle. Strings in previously saved jobs are not machine translated. Preserve escape sequences and surrounding whitespace in the dictionary. Some Persian letters and digits remain in normalization expressions.

When editing an Android layout, check that its register-specific LTR conversions in the generator still apply. The report renderer uses points and mirrors table coordinates in English. A changed Smali instruction can require a matching generator change. For a Java port, preserve the original fully qualified names, member signatures and visibility, remove the corresponding Smali classes, and run the cross-DEX checks. Do not edit the generated files in `build`.

## Local persistence

Android uses a private SQLite database named `dastgahyar.db` and private photo files. Windows uses a JSON document and a previous copy during replacement. The Windows application places photos in the document. These stores are separate. There is no synchronization server.

Automatic daily IDs concatenate the device ID, six Gregorian date digits and a three-digit sequence. The continuous and manual modes use an internal reference independent of the visible label. Visible codes can repeat in manual mode. Scanning a shared code may require choosing the matching job.

Status indices are stable. In order, 0 to 6 represent check-in, waiting for parts, waiting for the customer, repair in progress, completion, cancellation and return. Priority runs from 0 to 4. Each status row records a timestamp, status index, check-in date, optional pickup date, total and comment. A completed job requires a pickup date. Dates use `YYYY-MM-DD` and timestamps use local `YYYY-MM-DD HH:mm:ss`.

## JSON interchange

The v4 envelope retains the historical identifier `DastgahYar.Android.4`. Preserve the order below because Android reads the stream sequentially. Stringified JSON inside array rows is part of the interchange format.

| Field | Contents |
| --- | --- |
| `format` | Version identifier |
| `devices` | Pairs of device name and device ID |
| `entries` | Device ID, creation day, creation time, sequence, intake note, internal reference, status array, metadata JSON string, photos |
| `counters` | Device ID, YYMMDD stamp and largest reserved sequence |
| `objects` | Object ID, type and JSON string for contacts, technicians, catalog items, settings or hidden types |
| `peak` | Continuous counter high-water mark |

Treat backups as sensitive unencrypted files. Always test migration with invented records. A range backup selects jobs, not fields, and carries linked objects and counter information. Reports are read-only views. The date interval includes both ends. An event-based selection counts matching jobs once.

## Maintenance priorities

Review import limits and malformed inputs, test round trips on hardware, modernize the desktop runtime, and incrementally replace Android assembly with tested Java. Before changing the backup schema, preserve fixtures for all existing editions and add explicit migrations.

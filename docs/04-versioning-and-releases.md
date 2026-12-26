# 4. Versioning and releases

> **Nothing is released yet.** There is no APK, Windows program or source code to download from this repository today. The names below are the plan for the first release.

## How versions are numbered
The number is the one the app itself shows, such as 2.0.

| Part | Goes up when | Example |
|---|---|---|
| First number | The look or the way the app works changes in a big way | 1.9 to 2.0 |
| Second number | New features are added | 1.4 to 1.5 |
| Third number | Only small fixes are made | 2.0 to 2.0.1 (example only) |

Older versions keep the numbers they had. The Windows app has its own number.

## All versions
| Version | Summary | State |
|---|---|---|
| **2.0** | Three themes and a new scan animation | Current, being tested |
| 1.9 | Pages prepared in the background for quick export | Older |
| 1.8 | Curved book pages straightened | Older |
| 1.7 | Auto-rotate, finger removal and Erase tool | Older |
| 1.6 | Auto photo rebuilt | Older |
| 1.5 | Share chosen pages, pages grid | Older |
| 1.4 | Google Drive backup, "No shine", first Windows app | Older |
| 1.1 to 1.3 | Folders, search, trash and ID card mode | Older |
| 1.0 | Auto-crop, Magic Color, PDF and JPG | Older |

Details of each one are in the [changelog](../CHANGELOG.md).

## Windows app and phone app
Each Windows version was made together with a phone version.

| Windows app | Made with phone app | Summary | State |
|---|---|---|---|
| **1.2** | 1.6 | Fixed the app not opening on real Windows | Current |
| 1.1 | 1.5 | Signs in to Google directly | Older |
| 1.0 | 1.4 | First Windows app | Older |

## Planned names
| Item | Name |
|---|---|
| Tag | `v2.0` |
| Phone app | `OWN-Scan-v2.0.apk` |
| Windows app | `OWN-Scan-Windows-v1.2.exe` |

Later releases follow the same pattern. The tag uses the phone app's number.

## Checking a file (coming with the first release)
The release notes will list a SHA-256 checksum for each file. It shows whether your copy is exactly the file that was uploaded.

On Windows, open PowerShell in the folder with the file and run:

```powershell
Get-FileHash .\OWN-Scan-v2.0.apk -Algorithm SHA256
```

Compare the `Hash` value with the one in the release notes. Capital and small letters don't matter. If anything else differs, delete the file and download it again.

A matching checksum means the file is unchanged. It doesn't prove that an app is safe, so only use files from this repository's own Releases page.

---
Previous: [Testing](03-testing.md) · [All docs](README.md) · Next: [Privacy](05-privacy.md)

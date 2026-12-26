<p align="center">
  <img src="assets/banner.png" alt="OWN Scan banner: an ad-free document scanner for Android, with design drawings of the three themes" width="100%">
</p>

<h1 align="center">OWN Scan</h1>

<p align="center">
  <b>An ad-free document scanner for Android.</b><br>
  It finds the page, cleans it up and shares it as a PDF. No ads, no login, no watermark.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0-2346E0?style=flat&labelColor=17181C" alt="Version 2.0">
  <img src="https://img.shields.io/badge/platform-Android_10%2B-2346E0?style=flat&labelColor=17181C" alt="Platform: Android 10 and newer">
  <img src="https://img.shields.io/badge/status-testing_on_my_phone-2346E0?style=flat&labelColor=17181C" alt="Status: testing on my phone">
  <img src="https://img.shields.io/badge/AI--assisted-code_by_Claude-2346E0?style=flat&labelColor=17181C" alt="AI-assisted: code by Claude">
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#themes">Themes</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#test-results">Test results</a> ·
  <a href="#versions">Versions</a> ·
  <a href="#documentation">Docs</a>
</p>

> [!NOTE]
> **[Download OWN Scan 2.0 for Android (APK, 27.8 MB)](https://amitkumardey138.github.io/files/OWN-Scan-v2.0.apk)**
>
> This is a **test version** (26 Dec 2026). I am still testing it on my phone, so keep your original papers. It is a personal app and is not on the Play Store. The source code is not published yet.
>
> Phone pictures on this page are design drawings with sample names, not screenshots.

## Who made this

- **Claude**, an AI assistant by Anthropic, wrote the code.
- **I (Amit)** had the idea, chose the features and designs, and gave 99 of my own page photos to improve the page finder. I test versions on my phone (CMF Phone 2 Pro) and report what is wrong.

## Why

I wanted a scanner that does the basic job well: an accurate crop, a clean page and quick PDF sharing, without ads, a login or a watermark.

## Features

| Area | What you get |
|---|---|
| **Scan** | Auto-crop, auto photo, auto-rotate and curved-page straightening |
| **Fix** | Draggable corners with a magnifier, finger removal with Undo, and an Erase tool |
| **Looks** | Magic Color with a strength slider, Original, No Shadow, Grayscale and B&W |
| **ID cards** | Front and back on one A4 page. "No shine" removes a reflection |
| **Organise** | Multi-page scans, gallery import, reorder, folders, search and trash |
| **Share** | PDF or JPG in three sizes, for all pages or a range such as `1-5, 8` |
| **Back up** | Optional Google Drive backup, plus a small Windows app to read the scans on a PC |

[See every feature](docs/01-features.md)

## Themes

Marker, Index tabs and Blocks. Each has its own Home and Edit screen, and you can switch at any time.

![Design drawing of the Home screen in three themes: Marker, Index tabs and Blocks](assets/01-themes-home.png)

![Design drawing of the Edit screen in three themes: Marker, Index tabs and Blocks](assets/02-themes-edit.png)

*These are design drawings with sample names, not screenshots.*

## How it works

![The five steps for each page: find, flatten, turn upright, clean and prepare the export](assets/03-page-pipeline.png)

A small neural network on the phone finds the page. The app then flattens it, turns it upright, cleans it and prepares the export in the background.

**Built with:** Kotlin · Jetpack Compose · CameraX · C++ · OpenCV · ncnn · Google Drive API

[Read each step in plain words](docs/02-how-it-works.md)

## Test results

| Test | Version | Result |
|---|---|---|
| 1,000 labelled photos not used for tuning | 1.0 | All four corners within 1% in about 96% |
| Hardest case: white paper on a white background | 1.0 | About 64% |
| Hard ID card photos | 1.4 | Card found in 84 of 96 |
| My own 99 book-page photos | 1.8 | 99 of 99 cropped, 43 sideways ones turned |

- Claude ran these tests on a computer, not on a phone.
- The 99 photos were also used to train the page finder, so that row is **not an independent test**.
- Each result is for the version shown. They are not version 2.0 results.

[What the tests mean, and the known limits](docs/03-testing.md)

## Versions

![Timeline of OWN Scan versions from 1.0 to 2.0](assets/04-version-timeline.png)

| Version | Main change |
|---|---|
| **2.0** (26 Dec 2026) | Three themes, a new scan animation and a crash fix |
| **1.9** | Pages prepared in the background, so export is quick |
| **1.8** | Curved book pages straightened |
| **1.7** | Auto-rotate, finger removal and the Erase tool |

[Full version history](CHANGELOG.md)

## Download

| File | Needs | Size |
|---|---|---|
| [OWN-Scan-v2.0.apk](https://amitkumardey138.github.io/files/OWN-Scan-v2.0.apk) | Android 10 or newer, 64-bit (arm64) phone | 27.8 MB |

1. Open the link on your phone and download the file.
2. Open the file. If Android asks, allow your browser to install apps. This is normal for apps from outside the Play Store.
3. Open OWN Scan and allow the camera.

- **Google Drive backup may not work for you.** The Google sign-in is still in testing mode. Scanning, editing and sharing work without it.
- Uninstalling the app deletes scans that are not backed up.

SHA-256: `33b70cc1d5666cae06425d6f0b5ecf0a0a70085991fc1eac3815b2236fc49c0e`

[How to check the file, and how versions work](docs/04-versioning-and-releases.md)

## Documentation

| Page | What it covers |
|---|---|
| [1. Features](docs/01-features.md) | Every feature and the version it came in |
| [2. How it works](docs/02-how-it-works.md) | From photo to finished page |
| [3. Testing](docs/03-testing.md) | Results, what they mean and known limits |
| [4. Versioning and releases](docs/04-versioning-and-releases.md) | Version numbers and checking the file |
| [5. Privacy](docs/05-privacy.md) | Offline use, internet permission and backup |
| [6. Credits](docs/06-credits.md) | Who did what, and the open-source work used |

## Credits

The page-detection model started from [MakeACopy](https://github.com/egdels/makeacopy) (Apache License 2.0). The app also uses [ncnn](https://github.com/Tencent/ncnn), [OpenCV](https://opencv.org) and Android libraries such as CameraX and Jetpack Compose. [Full credits and licences](docs/06-credits.md)

## Author

**Amit Kumar Dey**, EEE, CUET · [Website](https://amitkumardey138.github.io/#projects/own-scan) · [LinkedIn](https://www.linkedin.com/in/amitkumardey138)

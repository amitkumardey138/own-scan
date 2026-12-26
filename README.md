# OWN Scan

An ad-free document scanner for Android: accurate auto-crop, a clean "Magic Color" look and quick PDF sharing. No ads, no login, no watermark.

![OWN Scan](images/ownscan-cover.jpg)

> **Status:** version 2.0 (26 Dec 2026) is being tested on my phone. This is a personal app and is not on the Play Store. **This repository has the documentation and version history. The source code and APK are not published here yet.**

## Who made this
The code was written by **Claude**, an AI assistant by Anthropic. **My part:** the idea, the feature list, choosing the designs, giving 99 of my own page photos to improve the page finder, testing versions on my phone (CMF Phone 2 Pro) and reporting what was wrong.

## Features
**Scanning**
- Auto-crop that finds and straightens the page, including curved book pages
- Corners you can drag by hand, with a magnifier
- Auto photo: takes the picture when the phone is steady and the whole page is visible
- Auto-rotate for sideways pages
- Finger removal with Undo, and an Erase tool for stains and marks

**Looks**
- Magic Color with a strength slider
- Original, No Shadow, Grayscale and B&W

**ID cards**
- Front and back on one A4 page
- "No shine" joins two photos to remove a reflection

**Pages and sharing**
- Multi-page scans, import from gallery, reorder, folders, search and trash
- PDF or JPG in three sizes
- Share only some pages: pick them, or type a range such as `1-5, 8`

**Backup (optional)**
- Google Drive backup and restore. The app can only see the files it made itself
- A small Windows app to read, search and copy the backed-up scans on a PC

**Themes**
- Marker, Index tabs and Blocks. Switch any time

![The three themes, home screen](images/ownscan-themes.jpg)
![The three themes, edit screen](images/ownscan-edit.jpg)

*These are design drawings with sample names, not screenshots.*

## How a page is processed
1. **Find the page:** a small neural network on the phone (ncnn) marks the page, then its edges are refined.
2. **Flatten it:** the tilt is corrected and curved pages are straightened.
3. **Turn it upright:** sideways pages are found and rotated.
4. **Clean it:** shadows and fingers are removed and the chosen filter is applied.
5. **Prepare the export:** finished pages are made in the background, so saving is quick.

## Test results
| Test | Result |
|---|---|
| Auto-crop, 1,000 labelled photos not used for tuning (v1.0) | All four corners within 1% in about 96% |
| Hardest case: white paper on a white background (v1.0) | About 64% |
| My own 99 book-page photos (v1.8) | 99 of 99 cropped, 43 sideways ones turned |
| Hard ID card photos (v1.4) | Card found in 84 of 96 |

These tests were run by Claude on a computer. The 99 photos were also used to train the page finder, so that row is not an independent test.

## Known limits
- White paper on a white table is still the hardest case for auto-crop.
- Writing hidden under a finger can't be recovered. The app suggests a retake.
- Version 1.8 takes about 50% longer per page than 1.7, because it also straightens curved pages.

## Privacy
Scanning works offline. The internet permission is used only for the optional Google Drive backup.

## Built with
Kotlin · Jetpack Compose · CameraX · C++ · OpenCV · ncnn · Google Drive API

## Credits
- Page-detection model: started from [MakeACopy](https://github.com/egdels/makeacopy) (Apache License 2.0)
- [ncnn](https://github.com/Tencent/ncnn) by Tencent (BSD 3-Clause)
- [OpenCV](https://opencv.org), using the [opencv-mobile](https://github.com/nihui/opencv-mobile) build (Apache License 2.0)
- AndroidX, CameraX, Jetpack Compose and Kotlin (Apache License 2.0)

Full version history: [CHANGELOG.md](CHANGELOG.md)

## Author
Amit Kumar Dey, EEE, CUET · [Website](https://amitkumardey138.github.io/#projects/own-scan) · [LinkedIn](https://www.linkedin.com/in/amitkumardey138)

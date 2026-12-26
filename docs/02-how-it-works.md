# 2. How it works

This page follows one page from photo to PDF. The "In general" notes explain the idea for a beginner. They are not a description of the app's exact code, which is not published here yet.

![The five steps for each page: find, flatten, turn upright, clean and prepare the export](../assets/03-page-pipeline.png)

## Step 1: Find the page

A small neural network marks the page in the photo. It runs on the phone, using a library called ncnn. The edges are then refined.

> **In general:** this kind of page finder works like colouring in. It decides which parts of the photo are "page" and which are "background". The border between them gives a rough outline. A second step makes that outline more exact.

This is hard when the page and the table look alike, which is why [white paper on a white table](03-testing.md#known-limits) is the hardest case.

The model started from the MakeACopy project ([credits](06-credits.md)). In version 1.7 it was trained on 99 of my own page photos.

## Step 2: Flatten it

The tilt is corrected and curved pages are straightened.

> **In general:** a page photographed at an angle looks like a lopsided four-sided shape. Perspective correction stretches it back into a rectangle, as if the camera had been straight above it. A curved book page needs more, because its lines of text bend too.

If the corners are wrong, you can drag them by hand.

## Step 3: Turn it upright

Sideways pages are found and rotated.

## Step 4: Clean it

Shadows and fingers are removed, and the chosen filter is applied.

> **In general:** paper should have about the same brightness everywhere. Shadow removal estimates how the light changes across the page and evens it out, so the paper looks clean and the ink stays dark.

Removing a finger cleans the page, but it can't bring back writing that the finger covered.

## Step 5: Prepare the export

Finished pages are made in the background, so saving is quick. This came in version 1.9.

## What it is built with

| Tool | What it is |
|---|---|
| Kotlin | Programming language for Android apps |
| Jetpack Compose | Toolkit for building Android screens |
| CameraX | Android camera library |
| C++ | Programming language often used for fast image work |
| OpenCV | Image-processing library |
| ncnn | Library that runs neural networks on phones |
| Google Drive API | Connection used for the optional backup |

---

Previous: [1. Features](01-features.md) · [Docs index](README.md) · Next: [3. Testing](03-testing.md)

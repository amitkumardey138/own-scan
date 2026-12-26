# 3. Testing

There are two kinds of testing. Claude ran the measured tests on a computer. I try versions on my phone, a CMF Phone 2 Pro, and report what is wrong. The numbers below come only from the computer tests.

## Results and what they mean

### General auto-crop (version 1.0)

**Result:** all four corners within 1% in about 96% of 1,000 labelled photos.

"Labelled" means the correct corners were already known, so the app's answer could be checked. These photos were not used for tuning, so this is a fairer test than my own book pages below.

### White paper on a white background (version 1.0)

**Result:** about 64%.

This is the hardest case. The page edge is difficult to see because both sides of it are white.

### Hard ID card photos (version 1.4)

**Result:** the card was found in 84 of 96 photos. It was missed in 12.

This was a set of hard photos. "Found" does not say how exact the crop was.

### My own book pages (version 1.8)

**Result:** 99 of 99 pages were cropped, and 43 sideways ones were turned.

This is **not an independent test**. The same 99 photos were used to train the page finder, so a good result on them is expected. It does not show how the app does on new pages.

## What the tests do not show

- Each result belongs to the version named. There is no measured result here for version 2.0.
- They are computer tests, so they do not show how the app feels to use on a phone.
- The tests use different photos, so their results should not be compared as one score.

## Known limits

- White paper on a white table is still the hardest case for auto-crop. You can drag the corners by hand.
- Writing hidden under a finger can't be recovered. The app suggests a retake.
- Version 1.8 takes about 50% longer per page than 1.7, because it also straightens curved pages. Version 1.9 then moved page preparation to the background.

---

Previous: [2. How it works](02-how-it-works.md) · [Docs index](README.md) · Next: [4. Versioning and releases](04-versioning-and-releases.md)

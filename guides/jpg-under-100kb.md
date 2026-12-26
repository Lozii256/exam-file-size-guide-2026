# JPG under 100 KB but still rejected? Check the saved dimensions

**A 98,650-byte JPG can pass a 100 KB limit and fail a pixel check.** In our test the long edge went from 3,508 to 2,631 pixels. A form asking for at least 3,508 pixels on that edge would reject the smaller copy.

We run PixBori. We used a made-up worksheet to test how file size and pixel limits interact. The numbers below illustrate an upload problem. No exam board or government agency supplied these limits.

![Compare the same small number on the original worksheet and the 100, 200 and 500 KB copies. Only the 100 KB copy has fewer pixels in this test.](examples/jpg-detail.png)

## Which setting should you change?

| What the form asks for | What to check before you attach the file |
|---|---|
| JPG up to 100 KB | Read the saved file’s byte count. A display rounded to 100 KB can hide a few extra bytes. Check for a minimum size too. |
| 100 KB and exact width and height | Start with a copy at the required dimensions. Check both values again after compression. A long-edge minimum alone cannot enforce an exact width and height. |
| 100 KB and a minimum long edge | Enter the required number of pixels before compressing. If the tool cannot meet both limits, keep the original and check what other export options the form allows. |
| Maximum 200 KB and the same pixel dimensions as the original | Try 200 KB with the original long edge as the minimum. Inspect the saved dimensions and fine print before submitting. |

If the form requires an unaltered file, submit the original. If it requires a live photo, use the form’s camera step.

PixBori treats 100 KB as a maximum of 100,000 bytes. If the form says **under 100 KB** and uses 1,000 bytes per KB, the largest allowed file is **99,999 bytes**. Use the portal’s own units if it specifies a different definition.

## One worksheet, two browsers

We started with the same 2,317,558-byte JPG at 2,480 × 3,508 pixels. Each new test started from that original. We reopened the downloaded images to check their actual sizes.

| Target | Minimum long edge | Chromium | WebKit | Saved pixels |
|---|---|---:|---:|---|
| 100 KB | Blank | 98,650 B | 99,351 B | 1,860 × 2,631 |
| 100 KB | 3,508 px | Skipped | Skipped | No file |
| 200 KB | 3,508 px | 198,696 B | 198,696 B | 2,480 × 3,508 |
| 500 KB | 3,508 px | 476,475 B | 476,475 B | 2,480 × 3,508 |

For this worksheet, the first row kept 75% of the width and 75% of the height. That leaves 56.25% of the original pixel count. The 200 KB and 500 KB copies kept the dimensions, but JPEG compression can still change thin strokes. Zoom in on the decimal point, the smallest date and any stamp.

## What to do when you see “Cannot meet both limits”

1. In the [PixBori image compressor](https://pixbori.com/en/compress-image/), choose a copy you are allowed to edit. The image is processed in your browser.
2. Pick the size your form allows. In **Minimum long edge (px)**, enter the pixel requirement. For this test we chose **100 KB**, entered **3508**, left **Keep original format** off and pressed **Start**.
3. The tool showed **Files skipped · 1**. No file was available to download. **If the cap really is 100 KB, stop here.** An export over the cap would fail. Check the permitted format and dimensions, or ask the issuer about an acceptable copy.
4. **Only if the form allows 200 KB**, choose **200 KB** on the same screen. Check that the minimum still reads **3508**. Press **Start**, then **Download**. Our result matched a fresh 200 KB run byte for byte.

We ran each case twice in Chromium 156 and WebKit 26.5 using a simulated mobile screen. The [20 test results](examples/jpg-limits.csv) include four skipped attempts and four retries. This is one worksheet. Results vary by file and browser. We did not test a live submission, a physical phone or text recognition.

[Back to common upload problems](../README.md#common-pitfalls)

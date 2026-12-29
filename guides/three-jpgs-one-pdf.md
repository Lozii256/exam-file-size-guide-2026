# Each JPG is under 500 KB. Why is the PDF over 1 MB?

**If the form asks for one PDF under 500 KB, set the limit when you create the PDF.** Three photos can each fit a 500 KB limit and still be too big together. If the form asks for separate JPGs, keep them separate.

We run PixBori. For this test we used [three copies of the same practice worksheet](jpg-under-100kb.md), exported with different file size limits. The smallest JPG also had fewer pixels. The JPGs were 98,650, 198,696 and 476,475 bytes. Together they came to 773,821 bytes. The PDF was even larger.

| Browser engine | PDF with No limit | PDF with 500 KB selected |
| --- | ---: | ---: |
| Chromium | 1,161,373 bytes | 467,413 bytes |
| WebKit | 1,217,620 bytes | 229,652 bytes |

Why the extra bytes? When the tool put the photos on pages, it re-encoded them. In the Chromium PDF with no size limit, the three images alone took up 1,159,638 bytes. The rest of the PDF accounted for just 1,735 bytes.

## How to check the size before you submit

1. Open [JPG to PDF](https://pixbori.com/en/jpg-to-pdf/) and select **Choose JPG photos**. Use the up and down buttons to put the pages in order.
2. Under **Maximum PDF size (under)**, change **No limit** to **500 KB**. Choose **Create PDF**. Read the result before downloading. The tool treats “under 500 KB” as 499,999 bytes or less.
3. Open the downloaded PDF. Count the pages and zoom in on the smallest amount or date. Compare it with the original. If a digit is unclear, go back to the original photos and retake the blurry page. Check whether the recipient allows a larger file or separate attachments.

**Want to practice without using your documents?** Choose **Try a sample** before selecting files. The example has two photos, one landscape and one portrait. In our tests the PDF was already below 25 KB. Choosing 500 KB left its size unchanged. Select **Clear files** before working with your own photos.

## What changed in the smaller file?

The tool can finish well below 500 KB. In the saved PDFs, the images were 1,555 × 2,200 pixels in Chromium and 1,096 × 1,550 in WebKit. The smaller file had fewer pixels for small print. Both files had three pages.

[Download the test results](examples/three-jpgs-one-pdf.csv) for the eight worksheet exports and four sample exports. We tested local copies of the tool on 29 December 2026, using desktop and simulated phone widths. Results vary with the photos and browser. We did not submit files to any agency.

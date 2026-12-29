# How to merge two PDFs under 500 KB and check that you can still search them

We run PixBori. In a test with two PDFs, we chose **Under 500 KB** and still got a **548,512-byte** file. Our merger let us download the oversize copy. **Read the size message beside the result before you submit it.**

If the form requires a digitally signed original, keep it intact. Merging can invalidate a signature. Ask the recipient how to submit the signed document.

## Check one word from each PDF

1. Pick a distinctive word or number in each original. Try finding it with **Ctrl+F** or **⌘F** before you merge. If a page is a picture of text, you may need the original document or a text recognition step approved by the recipient.
2. In our [English PDF merger](https://pixbori.com/en/merge-images-pdf/), add both PDFs in the order the form requires. Change **Maximum merged PDF size** from **No limit** to **Under 500 KB**. Choose **Merge and verify PDF size**.
3. Look for **Under 500 KB — size verified.** If the message says **Above the 500 KB limit**, check which original contains the largest scans. Try a smaller export from that source if the form allows it. Keep the originals.
4. Open the saved PDF. Check the page count and the order, then find both words again. Zoom in on the smallest numbers and compare them with the originals. Some viewers can recognize text in a picture automatically. If the form requires embedded text, a successful search in one of those viewers can be misleading.

## Try the same three pages

Put this [one-page checklist](examples/marksheet-limit-en.pdf) first and this [two-page worksheet](examples/split-500000.pdf) second. Find **MARKSHEET** on page 1 and **CEDAR** on page 3. The two practice PDFs total 532,701 bytes.

We also made image-only copies of the worksheet to see what would happen with scans. We kept the first PDF unchanged.

| Second document | Saved with Under 500 KB | Embedded words we found |
| --- | ---: | --- |
| Original worksheet | 72,143 bytes | MARKSHEET and CEDAR |
| Pictures of the pages at 190 dpi | 548,512–548,513 bytes | MARKSHEET only |
| Pictures of the pages at 150 dpi | 412,982 bytes | MARKSHEET only |

The 150 dpi copy already fit **before** compression. It still had no searchable text on pages 2 and 3. When we used image-only copies of **both** PDFs at 150 dpi, the result was over 730,000 bytes. A particular scan resolution cannot guarantee a file size. Follow the form’s resolution and legibility requirements.

The original worksheet has extra PDF comments to bring it to exactly 500,000 bytes for a separate test. Those comments compress unusually well. With **No limit**, the same two originals produced a file between 529,887 and 529,888 bytes.

[Compare 40 saved files in the test table](examples/merge-search-check.csv). We tested local copies of the English tool twice per setting in Chromium and Linux WebKit on 30 December 2026 (KST). We rendered the image copies as JPEGs at quality 90 and checked the saved PDFs with two text extractors, without automatic text recognition. In the table, 1 means the word was found on that page and 0 means it was missing. No documents were sent to a submission portal.

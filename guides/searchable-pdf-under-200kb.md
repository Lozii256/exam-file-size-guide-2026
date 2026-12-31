# Can you still search a PDF after compressing it below 200 KB?

Before uploading a marksheet, try finding a roll number in the **saved copy**. A clear-looking preview can hide a problem. A PDF made of page screenshots can look identical while having no selectable text.

We run PixBori. We tried the [200 KB PDF compressor](https://pixbori.com/en/compress-pdf-to-200kb/) and the 500 KB setting on the same two-page test document containing a photo and searchable text.

| File | Exact bytes | Pages | Pages containing searchable “Check 12345678” |
|---|---:|---:|---:|
| Original | 2,543,424 | 2 | 2 |
| 500 KB target | 366,182 | 2 | 2 |
| 200 KB target | 133,968 | 2 | 2 |

For a form asking for **50–200 KB**, only the last copy fits. For a 500 KB maximum, open the larger copy first and inspect the photo and any fine print. There’s no benefit to chasing 200 KB if the extra compression makes a stamp hard to read.

## Check your own file

1. Open the original. Search for a distinctive number on the last page. If the viewer finds nothing, try selecting a word. An image-only scan may need OCR if the recipient requires searchable text.
2. Save a compressed copy under a different name. Open it from Downloads and repeat the same search. On a phone, use the PDF viewer's magnifying glass.
3. If the original search worked and the new one fails, keep the original and check whether the export converted pages into images. If both searches work, still zoom in on the smallest printed digits and compare each page.
4. Check the size in bytes. For a strict “under 200 KB” field using decimal units, 200,000 bytes is already too large. Check any minimum as well.

Tested 31 December 2026 in Chromium mobile emulation using an offline copy of PixBori v103. This was one synthetic file. The search checked existing text, not text inside the photo. No application was submitted.

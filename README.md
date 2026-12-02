# Shop Scanner

A simple phone-friendly web app that scans barcodes with your camera and saves the results to Google Sheets. Built for small shops, mainly used on iPhone (Safari).

## What it does

- **Stock**: scan a barcode and save the product to a **Products** sheet (name, size, price, brand, source). Only name and size are required.
- **Sold**: scan a barcode to log a sale with the product, size, date and time in a **Sales** sheet. Scan again for more quantity.
- **Add by hand**: add a product without a barcode. If you scan an unknown barcode while selling, it opens the add form with the barcode filled in.

## Files

- `index.html`: the scanner web app (host it on any free static host such as GitHub Pages)
- `Code.gs`: Google Apps Script that reads and writes your Google Sheet

## Setup

1. Create a blank Google Sheet, then open **Extensions → Apps Script**.
2. Paste in `Code.gs` and change `TOKEN` to your own secret word.
3. Click **Deploy → New deployment → Web app**. Set Execute as **Me** and access to **Anyone**, then copy the web app URL.
4. Host `index.html` over `https` (GitHub Pages, Netlify or Cloudflare Pages).
5. Open the site on your phone, go to **Settings**, paste the URL and your secret word, then tap **Save and test**.
6. On iPhone, use Share → **Add to Home Screen** to use it like an app.

The **Products** and **Sales** tabs are created automatically on first use.

## Notes

- The web app URL and secret word are saved only in your phone's browser, not in this repo. Keep them private.
- Uses [html5-qrcode](https://github.com/mebjas/html5-qrcode) for scanning.

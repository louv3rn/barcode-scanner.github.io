# Shop Scanner

A simple phone-friendly web app that scans barcodes with your camera and saves the results to Google Sheets. Built for small shops, mainly used on iPhone (Safari).

## What it does

**Stock**: scan or type a barcode and save the product to a Products sheet (barcode, name, sell size, sell price, purchase size, purchase price, brand, source, category). Barcode, name and sell price are required. If the barcode already exists you can update it.

**Sold**: scan a barcode to log a sale (product name, size, sell price, date, time) in a Sales sheet. Move the barcode away and scan again for more quantity. Undo last removes a mistaken scan. If the barcode isn't in your list, the add form opens and the sale is recorded after saving.

**Today**: see everything sold on a day with a total. Edit or delete a sale; deleting also removes it from the Sales sheet.

**Find**: type any part of a name, barcode, brand, size, category or source to get close matches, with buttons to copy the name or barcode.

**Wanted**: a shopping list of items for your next purchase, saved to a Wanted sheet. Only the name is required.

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

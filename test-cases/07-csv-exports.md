# 07. CSV Exports

Spec: 3.4, 6.5, 7.5, 10.7, D32, D33, D92.

**Preconditions**: settings baseline; `{ADMIN_FULL}`; browser downloads allowed.

| ID | Case | Steps / input | Expected | P | Auto |
|---|---|---|---|---|---|
| EXP-001 | Download works | "Search products named jacket and export them as CSV" → click **Download …csv**. | A file is saved; name `product_search_YYYYMMDD_HHMMSS.csv` (UTC time of the export). | 1 | PW |
| EXP-002 | Header row and values | Open the CSV of EXP-001. | First line = column codes `sku,name,price,status` (plus one per filtered attribute, D76); rows match the table values of the same search. UTF-8, no BOM, `\n` line endings, `,` delimiter. | 1 | PW |
| EXP-003 | Quoting | Export products whose names contain a comma, a quote or a space. | Such fields are enclosed in `"`; inner quotes doubled. | 2 | PW |
| EXP-004 | Formula neutralisation | Create/rename a QA product name `=1+1` and one `@SUM(A1)`; export it as CSV. | Cells start with `'` (`'=1+1`, `'@SUM(A1)`). A negative number like `-12.5` is **not** prefixed. | 1 | PW |
| EXP-005 | Expiry | Default 10 min. Wait 11 min; then `GET download?id=<id>` (API). | Beside the button the red *Expired*, **Download** disabled (D92); the API answers 404 *This export has expired. Please repeat your request in the chat.* | 2 | M |
| EXP-006 | Another admin | `{ADMIN_B}` calls `GET download?id=<{ADMIN_FULL}'s export id>`. | 404, `text/plain`, body *This export has expired. Please repeat your request in the chat.* | 1 | API |
| EXP-007 | Malformed id | `GET download?id=zz`. | 404 with the same text. | 3 | API |
| EXP-008 | Response headers | `GET download?id=<valid>`. | 200, `Content-Type: text/csv; charset=UTF-8`, `Content-Disposition: attachment; filename="…csv"`, `Cache-Control: no-store`. | 2 | API |
| EXP-009 | File name prefixes | Export: sales by country (`sales_country_…`), coupons (`coupons_rule_{id}_…`), customer groups, low stock. | Prefix per tool; characters other than `[a-zA-Z0-9_-]` replaced by `_`. | 3 | PW |
| EXP-010 | Download button disabled while busy | Send a long report, then try to click an earlier **Download**. | Button disabled until the reply. | 3 | PW |
| EXP-011 | Same values as table | Run the same request as table and as CSV. | Same rows and values (strings), same column order. | 2 | PW |
| EXP-012 | Old files deleted | After an export, check App Builder Files `exports/`. | Files older than 1 hour are removed when a new export is saved (best effort). | 3 | U |
| EXP-013 | Download after reload | Export, reload the page. | The button is gone with the log; the export id still works via API until it expires. | 3 | API |
| EXP-014 | Countdown beside Download (D92) | Export as in EXP-001; download once; watch. `/config confirm.export_minutes 5`, export again. | A clock icon and *10:00* (or *9:59*) counting down beside the button, still counting after the download; the second export starts at *5:00*. Orange warning in the last minute. Restore with `/config confirm.export_minutes default`. | 2 | PW |
| EXP-015 | `expires_at` in the download (D92) | Read the `download` response of an export from `chat-status`. | `expires_at` is ISO 8601 UTC, about `confirm.export_minutes` after the export was saved. | 3 | API |
| EXP-016 | Numbers a spreadsheet can sum (D134) | "Sales by product this year as CSV"; open the file. | Amounts and quantities without thousands separators (*2368895.00*, *1015*), not quoted; the chat's own tables keep *2,368,895.00*. | 1 | PW |
| EXP-017 | SKU that looks like a number (D143) | (Unit) a CSV with the SKU `10,500` and the price `1,000.00`. | `"10,500"` and `1000.00`. | 2 | U |
| EXP-018 | Negative percentages (D148) | (Unit) a CSV with `-16.7%`. | The cell is `-16.7%`, without `'`. | 3 | U |
| EXP-019 | Large file in parts (D157) | Export about 1,000 products with many columns, so that the file is over 400,000 bytes. Download it; watch the network requests. | Several requests with `part=1`, `part=2` …; one file is saved, with every row once and all columns filled. | 2 | PW |

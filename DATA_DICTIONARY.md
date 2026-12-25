# Data dictionary — anchor_lockin_calendar.csv

| Column | Type | Tag | Definition |
|---|---|---|---|
| `id` | int | — | Row number (stable across versions) |
| `ipo_name` | text | Confirmed | Company name as listed |
| `segment` | text | Confirmed | `Mainboard` or `SME` |
| `anchor_book_inr_cr` | number | see next column | Total anchor allocation (₹ crore); blank if not stated |
| `anchor_book_tag` | text | — | `Confirmed` (exchange/company filing), `Reported` (media), `Calculated` (anchor shares from the exchange filing x issue price) or `Not stated` |
| `allotment_date` | date | — | Date of allotment in the IPO (the basis of allotment), from which SEBI counts both anchor lock-in periods. This is not the anchor allocation date, which comes one working day before the issue opens |
| `allotment_date_status` | text | — | `Finalised`, `Scheduled` or `Tentative`, as recorded from registrar/exchange notices |
| `unlock_50pct_30d` | date | Calc / Stated | Date 50% of anchor shares can be sold = allotment date + 30 calendar days |
| `unlock_30d_source` | text | — | `Calc` = worked out by IPO Scouter; `Stated` = given in the offer document |
| `unlock_remaining_50pct_90d` | date | Calc / Stated | Date the remaining 50% can be sold = allotment date + 90 calendar days |
| `unlock_90d_source` | text | — | As above |
| `issue_price_inr` | number/text | Confirmed | Final issue price (₹); the price band where the final price is not yet recorded |
| `listing_open_inr` | number | see `listing_open_tag` | Listing-day opening price on NSE (₹), or on BSE for the NSE IPO, which is listed on BSE only; blank if not yet listed |
| `listing_open_tag` | text | — | `Confirmed` (exchange) or `Reported` (media or broker, not yet checked on the exchange) |
| `status_as_of_2026_12_25` | text | Calculated | `Fully locked`, `50% unlocked` or `Fully unlocked` on 25 Dec 2026 |

All 49 rows were re-checked by script on 25 Dec 2026: every unlock date equals allotment + 30 / + 90 days, and every status matches that date.

`anchor_lockin_calendar.ics` holds two all-day events per IPO (98 events). Subscribe or import it into Google Calendar, Outlook or Apple Calendar.

# Data dictionary: listing_performance_brlm.csv

42 mainboard IPOs. `id`, `ipo_name`, `issue_price_inr`, `listing_open_inr` and `listing_open_tag` match `anchor_lockin_calendar.csv`.

| Column | Type | Tag | Definition |
|---|---|---|---|
| `open_vs_issue_pct` | number | Calculated | (listing open / issue price - 1) x 100, rounded to 0.1 |
| `lead_managers` | text | - | Book-running lead managers, separated by `;` |
| `registrar` | text | - | Registrar to the issue |
| `review_url` | text | - | IPO Scouter review page |

# Data dictionary: upcoming_unlocks.csv

One row per lock-in expiry dated 25 Dec 2026 or later, in date order.

| Column | Type | Tag | Definition |
|---|---|---|---|
| `lockin_expiry` | date | Calc / Stated | 30 or 90 calendar days after the IPO allotment date |
| `first_trading_session` | date | Calculated | First weekday on or after the expiry that is not a trading holiday (25 Dec 2026, and NSE's 2027 list: 26 Jan, 10 Mar, 22 Mar, 26 Mar) |
| `tranche` | text | - | `30-day (first 50%)` or `90-day (last 50%)` |
| `half_book_at_issue_price_inr_cr` | number | Calculated | Half the anchor book in ₹ crore, at issue price; blank if the book is not stated |
| `id`, `ipo_name`, `segment`, `anchor_book_inr_cr`, `anchor_book_tag`, `allotment_date_status` | | | As in `anchor_lockin_calendar.csv` |

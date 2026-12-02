# Data dictionary — anchor_lockin_calendar.csv

| Column | Type | Tag | Definition |
|---|---|---|---|
| `id` | int | — | Row number (stable across versions) |
| `ipo_name` | text | Confirmed | Company name as listed |
| `segment` | text | Confirmed | `Mainboard` or `SME` |
| `anchor_book_inr_cr` | number | see next column | Total anchor allocation (₹ crore); blank if not stated |
| `anchor_book_tag` | text | — | `Confirmed` (exchange/company filing), `Reported` (media) or `Not stated` |
| `allotment_date` | date | — | Date of allotment in the IPO (the basis of allotment), from which SEBI counts both anchor lock-in periods. This is not the anchor allocation date, which comes one working day before the issue opens |
| `allotment_date_status` | text | — | `Finalised`, `Scheduled` or `Tentative`, as recorded from registrar/exchange notices |
| `unlock_50pct_30d` | date | Calc / Stated | Date 50% of anchor shares can be sold = allotment date + 30 calendar days |
| `unlock_30d_source` | text | — | `Calc` = worked out by IPO Scouter; `Stated` = given in the offer document |
| `unlock_remaining_50pct_90d` | date | Calc / Stated | Date the remaining 50% can be sold = allotment date + 90 calendar days |
| `unlock_90d_source` | text | — | As above |
| `issue_price_inr` | number/text | Confirmed | Final issue price (₹); the price band where the final price is not yet recorded |
| `listing_open_inr` | number | Confirmed | Listing-day opening price on NSE (₹); blank if not yet listed |
| `status_as_of_2026_12_02` | text | Calculated | `Fully locked`, `50% unlocked` or `Fully unlocked` on 2 Dec 2026 |

All 33 rows were re-checked by script on 2 Dec 2026: every unlock date equals allotment + 30 / + 90 days, and every status matches that date.

`anchor_lockin_calendar.ics` holds two all-day events per IPO (66 events). Subscribe or import it into Google Calendar, Outlook or Apple Calendar.

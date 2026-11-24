# Data dictionary — anchor_lockin_calendar.csv

| Column | Type | Definition |
|---|---|---|
| `id` | int | Row number |
| `ipo_name` | text | Company name |
| `segment` | text | `Mainboard` or `SME` |
| `anchor_book_inr_cr` | number | Anchor portion in ₹ crore; blank if not stated |
| `anchor_book_tag` | text | `Confirmed` (filing/exchange), `Reported` (media) or `Not stated` |
| `allotment_date` | date | Anchor/IPO allotment date (YYYY-MM-DD) |
| `allotment_date_status` | text | `Finalised`, `Scheduled` or `Tentative` |
| `unlock_50pct_30d` | date | First 50% of anchor shares free to sell (allotment + 30 days) |
| `unlock_30d_source` | text | `Calc` (IPO Scouter arithmetic) or `Stated` (offer document) |
| `unlock_remaining_50pct_90d` | date | Remaining 50% free to sell (allotment + 90 days) |
| `unlock_90d_source` | text | `Calc` or `Stated` |
| `issue_price_inr` | text | Final issue price (₹); a band if not yet priced |
| `listing_open_inr` | number | Listing-day open (₹); blank if not yet listed |
| `status_as_of_2026_11_25` | text | `Fully locked`, `50% unlocked` or `Fully unlocked` on 25 Nov 2026 (calculated) |

# India IPO Anchor Lock-in Calendar (30-day and 90-day expiries)

Machine-readable calendar of **anchor investor lock-in expiry dates** for Indian mainboard and SME IPOs. It comes as a CSV and as an `.ics` file you can subscribe to in Google Calendar, Outlook or Apple Calendar.

- **Version:** v2026.11 (31 IPOs allotted 28 Sep – 23 Nov 2026; statuses as of 25 Nov 2026)
- **Maintainer:** IPO Scouter research desk ("Arjun Mehta" is the desk's disclosed editorial pen name)
- **Live tracker (filters, countdowns, updated as IPOs list):** https://iposcouter.com/anchor-lock-in-dates/
- **Licence:** CC BY 4.0. Free to use, including commercially, with attribution: *"Source: IPO Scouter (iposcouter.com)"* and a link to the live tracker.

## The rule

Anchor investors (large institutions) are allotted IPO shares one working day before an issue opens. Under SEBI's two-tier rule for issues opening on or after 1 April 2022:

- **50%** of anchor shares can be sold **30 days** after the allotment date.
- The **remaining 50%** can be sold **90 days** after the allotment date.

Both periods are counted from the **allotment date** (not the listing date) in calendar days. An unlock means anchors **may** sell. It does not mean they will.

## Upcoming expiries (from 25 Nov 2026)

| Date | Event |
|---|---|
| 25 Nov 2026 | Jio Platforms, Paras Healthcare: 30-day (50%) |
| 27 Nov 2026 | Core4 Engineers: 30-day |
| 28 Nov 2026 | EAAA India Alternatives: 30-day |
| 29 Nov 2026 | BLS Polymers, SFC Environmental Technologies: 30-day |
| 2–4 Dec 2026 | M.K. Sons Fine Jewels, Bombay Coated and Special Steels, Johnsoncab Electricals: 30-day |
| 23 Dec 2026 | Crystal Crop Protection: 30-day (allotment date tentative) |
| 27–30 Dec 2026 | Elevate Campuses, Swastika Infra, Armee Infotech, Moneyview, A-One Steels, Acevector (Snapdeal), Orient Cables, Runwal, German Green Steel, SRIT India, Shah Investors Home: 90-day (final 50%) |

## Files

| File | What it is |
|---|---|
| `anchor_lockin_calendar.csv` | One row per IPO |
| `anchor_lockin_calendar.ics` | Two all-day events per IPO (30-day and 90-day) |
| `DATA_DICTIONARY.md` | Column definitions |
| `CHANGELOG.md` | Version history |

## Method and labels

- **Allotment dates** are labelled *Finalised*, *Scheduled* or *Tentative* as recorded by IPO Scouter from registrar and exchange notices.
- **Unlock dates** are *Calc* (allotment date + 30 or 90 calendar days, worked out by IPO Scouter) or *Stated* (given in the company's offer document). Every row was re-checked: all dates equal allotment + 30 / + 90 days.
- **Anchor book size** (₹ crore) is *Confirmed* (exchange or company filing) or *Reported* (media). It is blank where not stated.
- `status_as_of_2026_11_25` is calculated for 25 Nov 2026. Use the dates, not the status, if you're reading this later.

## Disclaimer

For research and education only. **Not investment advice**: no buy, sell or apply recommendations. IPO Scouter is an independent website and is **not registered with SEBI** as an investment adviser or research analyst.

## Citation

> IPO Scouter (2026). *India IPO Anchor Lock-in Calendar, v2026.11.* https://iposcouter.com/anchor-lock-in-dates/

# India IPO Anchor Lock-in Calendar (30-day and 90-day expiries)

Machine-readable calendar of **anchor investor lock-in expiry dates** for Indian mainboard and SME IPOs. It comes as a CSV and as an `.ics` file you can subscribe to in Google Calendar, Outlook or Apple Calendar.

- **Version:** v2026.12.2 (48 IPOs with IPO allotment dates from 22 Sep to 22 Dec 2026; statuses as of 22 Dec 2026)
- **Maintainer:** IPO Scouter research desk ("Arjun Mehta" is the desk's disclosed editorial pen name)
- **Live tracker (filters, countdowns, updated as IPOs list):** https://iposcouter.com/anchor-lock-in-dates/
- **Licence:** CC BY 4.0. Free to use, including commercially, with attribution: *"Source: IPO Scouter (iposcouter.com)"* and a link to the live tracker.

## The rule

Anchor investors (large institutions) are allocated IPO shares one working day before an issue opens. Under SEBI's two-tier rule for issues opening on or after 1 April 2022:

- **50%** of anchor shares can be sold **30 days** after the date of allotment in the IPO.
- The **remaining 50%** can be sold **90 days** after that date.

Both periods are counted from the **IPO allotment date** (the basis of allotment, not the listing date and not the anchor allocation date) in calendar days. An unlock means anchors **may** sell. It does not mean they will.

## Upcoming expiries (from 23 Dec 2026)

NSE and BSE are closed on Friday 25 December 2026, so expiries dated 25 to 27 December first trade on Monday 28 December. The full list with first trading sessions is in `upcoming_unlocks.csv`.

| Date | Event |
|---|---|
| 23 Dec 2026 | Crystal Crop Protection: 30-day (50%) |
| 25 Dec 2026 | Mahanadi Coalfields: 30-day |
| 27-30 Dec 2026 | Elevate Campuses, Swastika Infra, Armee Infotech, Moneyview, A-One Steels, Acevector (Snapdeal), Orient Cables, Runwal, German Green Steel, SRIT India, Shah Investors Home: 90-day (final 50%) |
| 31 Dec 2026 | Foodlink F&B Holdings (India): 30-day |
| 3-21 Jan 2027 | Matangi Rubber, Monomark, Swara Baby, Encube, Integris Medtech, TMC Transformers, Travelstack, Milestone Gears, InCred, Veritas, Atomberg, PRISM (OYO), Svatantra Microfin, Carlsberg India: 30-day |
| 4-31 Jan 2027 | Shree TNB Polymers, HD Fire Protect, Vaibhav Vyapaar, Fusion CX, Ravita, Zetwerk, Bonfiglioli, Tonbo, Sahajanand Medical, Shellz India, Jio Platforms, Paras Healthcare, Core4, EAAA, BLS Polymers, SFC Environmental, M.K. Sons: 90-day |

**January 2027 in numbers (Calculated):** 31 expiries, 14 of them 30-day and 17 of them 90-day. Anchor book size is recorded for 20 of the 31. Half of those 20 books adds up to about ₹8,553 crore at issue price, and Jio Platforms alone is ₹4,055 crore of that. The other 11 are not in the total.

## Files

| File | What it is |
|---|---|
| `anchor_lockin_calendar.csv` | One row per IPO |
| `upcoming_unlocks.csv` | One row per expiry from 23 Dec 2026, in date order |
| `anchor_lockin_calendar.ics` | Two all-day events per IPO (30-day and 90-day) |
| `listing_performance_brlm.csv` | 40 mainboard IPOs: listing open vs issue price, lead managers, registrar (join on `id`) |
| `analysis.ipynb` | Python/pandas notebook: checks, unlocks by month, January 2027 schedule |
| `DATA_DICTIONARY.md` | Column definitions |
| `CHANGELOG.md` | Version history |

## Related pages and data

- [Anchor lock-in expiry tracker](https://iposcouter.com/anchor-lock-in-dates/): the live version of this calendar
- [IPO lead managers track record](https://iposcouter.com/ipo-lead-managers-track-record/): which banks managed each issue
- [Lead manager dataset](https://github.com/iposcouter/india-ipo-lead-managers-track-record): listing-day figures by lead manager, as CSV

## Method and labels

- **Allotment dates** are labelled *Finalised*, *Scheduled* or *Tentative* as recorded by IPO Scouter from registrar and exchange notices.
- **Unlock dates** are *Calc* (allotment date + 30 or 90 calendar days, worked out by IPO Scouter) or *Stated* (given in the company's offer document). Every row was re-checked by script: all dates equal allotment + 30 / + 90 days. Some brokers count one day less; we keep +30 / +90 throughout.
- **Anchor book size** (₹ crore) is *Confirmed* (exchange or company filing) or *Reported* (media). It is blank where not stated.
- `status_as_of_2026_12_22` is calculated for 22 Dec 2026. Use the dates, not the status, if you're reading this later.

## Disclaimer

For research and education only. **Not investment advice**: no buy, sell or apply recommendations. IPO Scouter is an independent website and is **not registered with SEBI** as an investment adviser or research analyst.

## Citation

> IPO Scouter (2026). *India IPO Anchor Lock-in Calendar, v2026.12.2.* https://iposcouter.com/anchor-lock-in-dates/

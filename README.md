# India IPO Anchor Lock-in Calendar (30-day and 90-day expiries)

Machine-readable calendar of **anchor investor lock-in expiry dates** for Indian mainboard and SME IPOs. It comes as a CSV and as an `.ics` file you can subscribe to in Google Calendar, Outlook or Apple Calendar.

- **Version:** v2027.01 (52 IPOs with IPO allotment dates from 22 Sep to 28 Dec 2026; statuses as of 1 Jan 2027)
- **Maintainer:** IPO Scouter research desk ("Arjun Mehta" is the desk's disclosed editorial pen name)
- **Live tracker (filters, countdowns, updated as IPOs list):** https://iposcouter.com/anchor-lock-in-dates/
- **Licence:** CC BY 4.0. Free to use, including commercially, with attribution: *"Source: IPO Scouter (iposcouter.com)"* and a link to the live tracker.

## The rule

Anchor investors (large institutions) are allocated IPO shares one working day before an issue opens. Under SEBI's two-tier rule for issues opening on or after 1 April 2022:

- **50%** of anchor shares can be sold **30 days** after the date of allotment in the IPO.
- The **remaining 50%** can be sold **90 days** after that date.

Both periods are counted from the **IPO allotment date** (the basis of allotment, not the listing date and not the anchor allocation date) in calendar days. An unlock means anchors **may** sell. It does not mean they will.

## Upcoming expiries (from 1 Jan 2027)

The full list with first trading sessions is in `upcoming_unlocks.csv`.

| Date | Event |
|---|---|
| 3-15 Jan 2027 | Matangi Rubber, Monomark, Swara Baby, Encube, Integris Medtech, TMC Transformers, Travelstack, Milestone Gears, InCred, Veritas, Atomberg, PRISM (OYO): 30-day (50%) |
| 20-27 Jan 2027 | Svatantra Microfin, Carlsberg India, Anjali LabTech, Supreet Chemicals, Krishna Buildspace, Sagar Defence Engineering: 30-day (50%) |
| 4-31 Jan 2027 | Shree TNB Polymers, HD Fire Protect, Vaibhav Vyapaar, Fusion CX, Ravita, Zetwerk, Bonfiglioli, Tonbo, Sahajanand Medical, Shellz India, Jio Platforms, Paras Healthcare, Core4, EAAA, BLS Polymers, SFC Environmental, M.K. Sons: 90-day (final 50%) |
| 1-23 Feb 2027 | Bombay Coated, Johnsoncab, Crystal Crop Protection, Mahanadi Coalfields: 90-day (final 50%) |
| 1-28 Mar 2027 | Foodlink and the 18 issues in the first two rows: 90-day (final 50%) |

**January 2027 in numbers (Calculated):** 35 expiries, 18 of them 30-day and 17 of them 90-day. Anchor book size is recorded for 25 of the 35. Half of those 25 books adds up to about ₹9,976 crore at issue price, and Jio Platforms alone is ₹4,055 crore of that. The other 10 are not in the total.

**Holi moves the first session in March:** NSE's 2027 holiday list closes the market on Monday 22 March. The final 90-day tranches of Svatantra Microfin (21 March), Carlsberg India (22 March) and Anjali LabTech (23 March) can therefore all first trade on Tuesday 23 March 2027.

## Files

| File | What it is |
|---|---|
| `anchor_lockin_calendar.csv` | One row per IPO |
| `upcoming_unlocks.csv` | One row per expiry from 1 Jan 2027, in date order, with the first trading session |
| `anchor_lockin_calendar.ics` | Two all-day events per IPO (30-day and 90-day) |
| `listing_performance_brlm.csv` | 46 mainboard IPOs: listing open vs issue price, lead managers, registrar (join on `id`) |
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
- **Anchor book size** (₹ crore) is *Confirmed* (exchange or company filing), *Reported* (media) or *Calculated* (anchor shares from the exchange filing x issue price). It is blank where not stated.
- `status_as_of_2027_01_01` is calculated for 1 Jan 2027. Use the dates, not the status, if you're reading this later.

## Disclaimer

For research and education only. **Not investment advice**: no buy, sell or apply recommendations. IPO Scouter is an independent website and is **not registered with SEBI** as an investment adviser or research analyst.

## Citation

> IPO Scouter (2027). *India IPO Anchor Lock-in Calendar, v2027.01.* https://iposcouter.com/anchor-lock-in-dates/

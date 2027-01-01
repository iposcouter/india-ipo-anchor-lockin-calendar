# Changelog

## v2027.01 - 1 Jan 2027
- 52 IPOs (was 49). Added Supreet Chemicals, Krishna Buildspace and Sagar Defence Engineering (IPO allotment 28 Dec 2026, listed 30 Dec 2026). Their anchor books are Calculated.
- Anjali LabTech: NSE listing open 807.40 on 28 Dec 2026 (Confirmed).
- Encube Ethicals: anchor book 846.60 crore added (Calculated: 1,28,85,843 anchor shares from the prospectus, p. 3, x 657).
- Listing opens of 11 IPOs moved from Reported to Confirmed after a check against the NSE daily price record, or the BSE record for the NSE IPO. No price changed.
- `allotment_date_status` is now `Finalised` for Core4 Engineers, EAAA India Alternatives, BLS Polymers, SFC Environmental Technologies, Johnsoncab Electricals and HD Fire Protect. Vaibhav Vyapaar is the only `Scheduled` row left.
- Status column renamed to `status_as_of_2027_01_01` and recalculated: 12 IPOs are now fully unlocked.
- January 2027 totals: 35 expiries (was 32) and about 9,976 crore for half of the 25 recorded books (was 8,718 crore for 21 books).
- `upcoming_unlocks.csv` now starts on 1 Jan 2027. `listing_performance_brlm.csv` now has 46 mainboard IPOs (was 42). ICS calendar now has 104 events.
- Known gap: Apar Advertisers (BSE SME) also had an anchor portion and is not in this file yet.

## v2026.12.3 - 25 Dec 2026
- 49 IPOs (was 48). Added Anjali LabTech (IPO allotment 23 Dec 2026; anchor book about 330 crore, Calculated as 61,22,447 anchor shares x 539).
- Carlsberg India: allotment 22 Dec 2026 now Finalised; NSE listing open 509 on 24 Dec 2026 (Confirmed).
- Svatantra Microfin: NSE listing open 112 on 23 Dec 2026 (Confirmed).
- `upcoming_unlocks.csv` now uses NSE's 2027 trading holiday list (circular NSE/CMTR/78111, 22 Dec 2026). Correction: the last tranches of Svatantra Microfin and Carlsberg India first trade on Tuesday 23 March 2027, not Monday 22 March, which is Holi.
- `listing_performance_brlm.csv` now has 42 mainboard IPOs (was 40).
- New value `Calculated` in `anchor_book_tag`.
- Status column renamed to `status_as_of_2026_12_25` and recalculated: Mahanadi Coalfields and Crystal Crop Protection moved to 50% unlocked.
- ICS calendar now has 98 events.

## v2026.12.2 - 22 Dec 2026
- 48 IPOs (was 45). Added National Stock Exchange of India (NSE), Svatantra Microfin and Carlsberg India.
- PRISM (OYO): anchor book 1,507 crore added (Reported).
- `allotment_date_status` is now `Finalised` for 11 issues that have since listed (ids 33 to 43).
- New file `upcoming_unlocks.csv`: every lock-in expiry from 23 Dec 2026 in date order, with the first trading session on or after it.
- New notebook `analysis.ipynb`: how the calendar is built, unlocks by month and the January 2027 schedule.
- `listing_performance_brlm.csv` now has 40 mainboard IPOs (was 35), and lead managers and registrar are filled for every row. The fuller version, with SME issues and scorecards, is in the lead manager repository.
- ICS calendar now has 96 events.
- All 48 rows were compared by script with the live tracker on 22 Dec 2026 and match.
- Correction, same day: `listing_performance_brlm.csv` now names all 19 lead managers of Jio Platforms (it had 5). No other row changed.

## v2026.12.1 - 22 Dec 2026
- 45 IPOs (was 33). Added 12 mainboard issues listed 8 to 18 Dec 2026: Matangi Rubber, Monomark Engineering, Swara Baby Products, Encube Ethicals, Integris Medtech, TMC Transformers, Travelstack Tech, Milestone Gears, InCred Holdings, Veritas Finance, Atomberg Technologies, PRISM (OYO).
- Foodlink F&B Holdings: issue price 191, listing open 192, anchor book 162 crore (Reported).
- New column `listing_open_tag` (Confirmed / Reported). Status column renamed to `status_as_of_2026_12_22`.
- New file `listing_performance_brlm.csv`: 35 mainboard IPOs with listing open vs issue price (Calculated), lead managers and registrar. Lead managers and registrar are blank where not recorded.
- ICS calendar now has 90 events. All unlock dates re-checked by script.
- Known gap: Lalbaba Engineering, Fibe (Social Worth) and other issues without an IPO Scouter review page are not included.

## v2026.12 — 2 Dec 2026
- 33 IPOs (was 31). Added Mahanadi Coalfields (IPO allotment 25 Nov 2026, anchor book ₹2,295.25 crore) and Foodlink F&B Holdings (India) (IPO allotment 1 Dec 2026, scheduled; anchor book not yet stated by us).
- Crystal Crop Protection: allotment date 23 Nov 2026 now Finalised; issue price ₹272; NSE listing open ₹278.
- Mahanadi Coalfields: issue price ₹136; NSE listing open ₹134.
- Status column renamed to `status_as_of_2026_12_02` and recalculated for 2 Dec 2026.
- ICS calendar now has 66 events.
- Data dictionary fix: `allotment_date` is the date of allotment in the IPO (basis of allotment), from which SEBI counts both lock-ins. The v2026.11 dictionary wrongly described it as the anchor allocation date; the dates in the data were already IPO allotment dates.
- All unlock dates re-checked by script: every one equals allotment + 30 / + 90 calendar days.
- Not added: SME issues from November whose anchor book (if any) is not stated in our reviews.

## v2026.11 — 25 Nov 2026
- First public release: 31 Indian IPOs with anchor allotments from 28 Sep to 23 Nov 2026.
- CSV + ICS calendar (62 events) + data dictionary.
- All unlock dates verified as allotment + 30 / + 90 calendar days.

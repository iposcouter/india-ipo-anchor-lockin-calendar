# Changelog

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

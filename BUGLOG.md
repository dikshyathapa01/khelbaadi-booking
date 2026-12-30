# Task 2: Booking Engine Bug Fixes

## Test Suite Summary (Certificate Track)

- **Failing tests before fixes:** 17 of 39
- **Failing tests after fixes:** 12 of 39 (5 failing tests fixed; 0 new failures)

## Bug Log

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar (`VN-C1`, `VN-C2`) only showed 17 slots ending at 10:00 PM on Fridays and Saturdays instead of showing the late 11:00 PM – 12:00 AM slot. | In `src/slots.js` (`openHours`), the code always used `venue.closes` (`"23:00"`) and ignored `venue.lateClose` (`{"days": ["Fri", "Sat"], "closes": "24:00"}`). | Updated `openHours` in `src/slots.js` to check `weekdayOf(date)` against `venue.lateClose.days` and use `venue.lateClose.closes` (`"24:00"`) on Fridays and Saturdays. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" and `test/pricing.test.js`: "the late 23:00 slot on a Saturday costs Rs 1,200" |
| 2 | C3 | A 5:00 PM (`17:00`) weekday box-cricket slot was charged the off-peak rate (Rs 800 / `80000` paise) instead of the peak rate (Rs 1,400 / `140000` paise). | In `src/pricing.js` (`priceFor`), peak pricing checked `if (hour > 17)` instead of `if (hour >= 17)`, excluding `17:00` from peak hours (`17:00–22:00`). | Changed `hour > 17` to `hour >= 17` in `src/pricing.js` so 5:00 PM uses peak pricing. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | Entering an Indian mobile number with `+91`, spaces, or hyphens (e.g., `+91 98260 12345`) failed with `"Please give a valid 10-digit Indian mobile number"`. | In `src/phone.js` (`normalisePhone`), the code only stripped spaces (`raw.replace(/ /g, '')`) and did not strip hyphens or leading `+91`, `91`, or `0` prefixes before checking `/^[6-9]\d{9}$/`. | Updated `normalisePhone` in `src/phone.js` to remove spaces and hyphens and strip leading `+91`, 12-digit `91`, or 11-digit `0` prefixes per `booking-rules.md` section 4. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## Screenshots (Before & After)

All 6 screenshots showing the issues before the fixes and the working behavior after the fixes are stored in `screenshots/`:
- `screenshots/before-c2-missing-11pm.png` & `screenshots/after-c2-11pm-slot.png`
- `screenshots/before-c3-wrong-price-5pm.png` & `screenshots/after-c3-price-5pm.png`
- `screenshots/before-c5-phone-plus91.png` & `screenshots/after-c5-phone-plus91.png`

## The migration I added

Not applicable (completed the Certificate Track in `START-HERE.md` covering C2, C3, and C5; database migrations in `db/migrations/` are part of the optional full version).

## Replay results

Not applicable (completed the Certificate Track in `START-HERE.md`; replay logs are part of the optional full version).

## One thing I learned

Comparing the written business rules (`docs/booking-rules.md`) directly against boundary conditions in the code (`>` vs `>=`, and checking `lateClose.days` in `venues.json`) makes it much easier to pinpoint off-by-one bugs and verify fixes with automated tests.

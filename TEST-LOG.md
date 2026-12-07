# TODO 12 · Test Log and Reflection

Name: King Andrew M. De Jesus  Section: COM242  Date: December 3, 2026

Device or emulator used (name and API level): Android Emulator (API 34)
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed.

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | Displayed event details with title "Campus Tech Expo", "Seats: 40", and venue "National University Manila". | Pass |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Displayed event details with "Seats: 0". | Pass |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | Showed error "Enter an event title" on title field and remained on form. | Pass |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | Showed error "Enter a whole number of 0 or more" on seats field and remained on form. | Pass |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Showed error "Enter a whole number of 0 or more" on seats field and remained on form. | Pass |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | Displayed "Seats unavailable" and "Venue unavailable", and disabled the map button. | Pass |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | Map application launched with query "National University Manila" (or fallback toast if no map app). | Pass |

Screenshots attached (file names): screenshot_main.png, screenshot_details.png

## Reflection (3–5 sentences)

Opening Event Details uses an explicit Intent because we want to launch a specific target component (`EventDetailsActivity`) internal to our app package. In contrast, opening the venue uses an implicit Intent because any external application installed on the device capable of viewing `geo:` URIs (such as Google Maps) can handle the action without hardcoding a specific target app. The receiver distinguishes `0 seats` from missing seat data by providing `-1` as the default value in `getIntExtra(..., -1)`; since `0` is a valid non-negative integer sent via the extra, any value `>= 0` indicates valid seat data, whereas `-1` signals that the extra was omitted.

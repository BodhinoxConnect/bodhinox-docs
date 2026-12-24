# Later fixes

Small things found while building. None is urgent. Remove a line when its pull request is merged.

| Found in | What |
|---|---|
| Wave 34 | A pay-now offer stopped by our own checks is listed as unclear although it was not sent |
| Wave 34 | The campaign list has no translated text for the `cost_cap` refusal |
| Wave 38 | The Booking apps card has no edit button, so the service can only be changed through the API |
| Wave 45 | An away reply that runs very late can make a new message in the next closed period count as answered |
| Wave 45 | `e2e/tasks.spec.ts` (deal open tasks count) failed once and passed on retry |
| Wave 47 | Before `CAMPAIGN_MEDIA_PER_PERSON_ENABLED`: "Retry failed" above 1,000 people that ends on a hold leaves the campaign in sending; Resume clears it |
| Wave 47 | After an hour of throttling, pending people wait for Resume; a quiet-hours corner can give a second completion notice |

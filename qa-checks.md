# QA checks

Run these before any event listing is published. A failed check means the draft stays a draft.

## Stale-year check

Event copy is often reused from last year. The headline date and the body year have to agree.

1. Read the event date.
2. Decide which new year the event is welcoming. For a December 31, 2026 party, that year is 2027.
3. Search the title, body, flyer text, and any pasted booking copy for year numbers.
4. Fail the check if the copy still says "Ring in 2026," "Celebrate into 2026," or any other year that does not match the event date.
5. Draft a corrected line, then ask the client to confirm it. Do not publish the old line, and do not silently rewrite a client's words without a flag.

In [example-input.md](example-input.md), this check fails. The date is December 31, 2026, but the pasted copy still celebrates 2026. See [example-output.md](example-output.md) for the flagged rewrite.

## Completeness

- [ ] Title, venue, and event date are present.
- [ ] Age restriction is present if the party has one (the example is 21+).
- [ ] Every ticket tier has a name, a price, and what is included.
- [ ] If dinner is offered, seating times are listed (the example has two seatings).
- [ ] Doors time and any midnight moment are listed when they were provided.
- [ ] Missing fields are marked missing, not filled in.

## Consistency

- [ ] Dinner seatings and party doors do not contradict each other.
- [ ] Combined tickets (dinner plus the party) are priced and described in line with the single-ticket tiers.
- [ ] Age rules are clear about whether they apply to dinner, the party, or both.
- [ ] Times all use the same time zone, or no zone is invented.

## Publishing readiness

- [ ] A public booking or ticket link is present, or the listing clearly says the link is coming.
- [ ] Go-live and unpublish dates are set, or flagged for confirmation.
- [ ] Images or flyers, if used, match the same year and ticket details as the listing.
- [ ] The owner has approved the exact listing text.

Nothing is published until every failed check is resolved and the owner says yes.

# Intake schema

Extract these fields from the event request. If a field is missing, mark it as missing. Do not invent it.

## Event

- title
- venue name
- venue location, if provided
- event date
- doors time, if any
- end time or special moment (for example, a midnight toast)
- age restriction (for example, 21+)
- short description, in the client's wording, after QA

## Tickets

For each tier:

- tier name
- price
- what is included
- any limits (age, capacity, sold out)

The example in this repo uses three tiers: party only, dinner only, and dinner plus the party.

## Dining, if the event includes a meal

- menu summary, if provided
- seating times (the example uses two dinner seatings)
- seating rules (reservation required, walk-in, or not stated)

## Entertainment, if provided

- act or DJ name
- room or stage

## Publishing

- requested go-live date
- requested unpublish date (often the day after the event)
- booking or ticket URL, if the client supplied one
- image or flyer, if attached
- points that need a client confirmation

## Source checks

- source year in the headline
- year language in the body copy
- whether the listing appears reused from a prior year

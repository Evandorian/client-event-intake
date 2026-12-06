# Client event intake

A worked example of how a Grok Bot at Dorian Media Group, [dorianmediagroup.com](https://dorianmediagroup.com), turns a client event-request email into a structured event listing, then runs a QA pass before anything is published.

The example is generic. It is not a real client, and it does not use real names, inboxes, or booking links.

The bot extracts the fields, drafts the listing, and flags problems. Nothing is published without the owner's yes.

## What's in here

- [intake-schema.md](intake-schema.md): the fields the bot extracts from the request.
- [example-input.md](example-input.md): an anonymized email about a venue's New Year's Eve party.
- [example-output.md](example-output.md): the structured listing the bot should produce.
- [qa-checks.md](qa-checks.md): the QA pass, including the stale-year check for reused copy that still celebrates the wrong year.

## How to use this

1. Point a teammate bot at the schema.
2. Paste a new event request.
3. Have the bot fill the schema, draft the listing, and run the QA checks.
4. Fix every failed check before you approve publish.

## License

MIT. See [LICENSE](LICENSE).

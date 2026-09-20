# Decisions

The ones worth remembering, and the reasoning rather than just the outcome.
The chronological record is in `PROGRESS.md` in the repository.

## Settled

**No backend.** Sessions 1 and 2 recorded Supabase as the choice; that is
superseded. The guide ships inside the app, saves live on the device, and a
real server is Phase 3b at the earliest — when somebody other than the founder
writes reviews. Because storage goes through protocols, that day costs one new
conformance rather than a rewrite.

**JSON, not SQLite, for the guide file.** At 150 places the whole guide is a
few hundred kilobytes and parses in milliseconds, so SQLite's advantages buy
nothing. Against that, the file has to diff cleanly in git, and a SQLite file
shows as "binary files differ" on every rebuild. The answer changes somewhere
around ten thousand places.

**Ids derive from natural keys, not randomly.** Two things depend on it: the
built file must be byte-identical for the same input, and a place saved on a
phone must still resolve after a guide update. With random ids every rebuild
renumbers every place and every saved entry silently points at nothing.

**Tags split into `Tag` and `TagAssignment`.** Provenance belongs to the
attachment, not the vocabulary — "romantic" can be a founder's judgement on
one place and a model's guess on another, and Phase 3 similarity compares tag
*sets*, so both must point at the same tag.

**`City` is a row, not an enum.** Adding Lisbon must never be a new switch
branch. Barcelona appears exactly once in the whole repo, in the test
fixtures.

**Four scores, not one.** So that "the food was superb and the service was a
shambles" survives into the data instead of averaging into a meaningless 6.
The mean is computed for display and never stored.

**SwiftData for personal data**, with the stored records as separate types
from the domain values. `SavedPlace` is a `Sendable` struct that crosses actor
boundaries and encodes to JSON; a `@Model` is a reference type owned by a
context. Conflating them would drag persistence through the whole domain.

**The chosen city is in `UserDefaults`, not SwiftData.** It says nothing about
the reader, losing it costs one tap, and keeping it out of the schema means it
never needs a migration.

## Rules about not losing things

These come up repeatedly and all point the same way.

- A guide update **never** deletes the reader's data. An entry that no longer
  resolves shows the name it was saved under, labelled, and starts working
  again by itself if the place comes back.
- Removing a place from a list does not unsave it. Deleting a list does not
  delete what was in it.
- `save(_:note:)` keeps an existing note when passed nil, so tapping the heart
  twice cannot wipe what you wrote. `setNote(_:on:)` is the separate editing
  path that can clear one.
- A reorder that would add or drop an entry is refused whole, so a stale
  screen cannot corrupt a list through a drag.
- A filter with nothing ticked shows everything, and walking distance with no
  location is ignored rather than emptying the guide — declining a permission
  should not look like a broken app.

## Still open

- **Where full-size photographs are hosted.** "Free static host" has been the
  plan since the backend was dropped; none is chosen, and the manifest needs a
  base URL before anything can fetch them.
- **Whether closed-down places ship.** They are currently dropped, so a saved
  place that closed reads as "no longer in the guide" rather than "permanently
  closed". Telling the two apart means shipping closed places in the file.
- **The house-style numbers.** A verdict caps at 90 characters, a write-up
  wants 40 words, four scores want a spread of 2. These were invented with one
  place in the guide. Fill in real content and the lint will say whether they
  are right — changing them is free now and expensive once screens are built
  around them.
- **Whether `google_maps_place_id` should be required.** See
  [Content pipeline](Content-pipeline) for why it matters.
- **Special and holiday dates** are supported by the model and honoured by the
  evaluator, but there is no column for them. They suit an admin screen better
  than a spreadsheet.
- **Remote guide updates.** The manifest, the decision and the verification
  are built and tested; the network call is not written.
- **No tests for the app layer.** The package has 299; the view models have
  none, because there is no app test target.

## Standing reminders

- Phase 4 (reservation "available now") needs the legal research written up
  and an explicit go-ahead before any integration code.
- Moderation tooling and a reporting flow before anyone else's reviews ship.
- A privacy policy before App Store submission, though with no accounts, no
  analytics and no required network there is very little to disclose.

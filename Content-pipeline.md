# Content pipeline

Everything starts from one spreadsheet plus one markdown file per write-up.
Run these from the repository root.

## The short version

```bash
swift run --package-path Packages/Oishii oishii-import places.csv --dry-run
swift run --package-path Packages/Oishii oishii-photos --in ./originals --out ./photos --csv places.csv
cp photos/photos.json Oishii/Resources/Photos/
cp photos/thumbnails/* Oishii/Resources/Photos/thumbnails/
swift run --package-path Packages/Oishii oishii-build places.csv --out Oishii/Resources/Guide.json
```

Then build the app. Dry-run first, always: it reads the whole file and reports
every problem at once rather than one per run.

## The spreadsheet

Start from `import-template.csv`, which carries one worked row demonstrating
every awkward format. Headers are matched forgivingly — case, spaces and
hyphens do not matter.

Things worth knowing:

- **Multi-value cells use semicolons**, so a comma inside a value never needs
  the cell quoted.
- **Spanish decimal commas are accepted** where they cannot be ambiguous. A
  single comma with no full stop is a decimal point. Both separators together
  is refused, because `1,234.5` and `1.234,5` mean the same number in
  different conventions and there is no way to tell which was meant.
- **Write-ups are a separate markdown file** named in the `review_file`
  column, in the same folder. A long prose column is miserable to edit and
  produces an unreadable diff. A place with a write-up must also give its four
  ratings and the visit date.
- **Fill in `google_maps_place_id`.** It is optional and load-bearing: a
  place's identity comes from it when present, and from a name-and-street
  fingerprint otherwise. Without one, **renaming a place renumbers it** and
  every saved entry pointing at it silently stops resolving.
- **Hours** look like `Tue-Fri 20:00-23:30; Sat 13:00-16:00 & 20:00-02:30; Sun closed`.
  A closing time earlier than the opening time means past midnight.
- **Closures** look like `08-01..08-31 August closure`. Without years it
  repeats annually, which is what an August closure actually is.

Import is **all or nothing**. If any row has an error, nothing is written: a
half-finished import of a curated guide is worse than none, because working
out which half landed is manual work.

Import **never removes tags**. It adds assignments but does not delete ones
absent from the file, because deleting on absence means one typo destroys
curation work. Removal is `GuideAdmin`, which has to be asked for by name with
`.admin` scope.

## Photographs

The `photos` column names files in your originals folder, semicolon
separated. **The first one is the primary**, and only primaries are bundled —
cropped to 3:4 at build time, because a landscape shot cropped at display time
loses its sides and the grid looks accidental. Set `photo_crop` to top,
bottom, left or right when centre cuts out the subject.

Output filenames are content-addressed, so an edited photograph gets a new
name and every cache picks it up. Re-running skips anything unchanged.

The full-size images in `photos/full/` belong on static hosting. **Nothing
fetches them yet** — no host has been chosen.

## Building the guide file

`oishii-build` refuses to write if any place that would ship is missing a
verdict, a primary photo or usable coordinates. The whole point of the step is
that a place missing its verdict fails loudly on your Mac rather than
rendering as a blank card on a phone in a basement.

The same spreadsheet always produces a **byte-identical file**, so the guide
diffs cleanly in git. That depends on two things: ids are derived from natural
keys rather than generated, and authoring timestamps are canonicalised out.

Every build prints statistics and style notes — verdict length, category
spread, score range. They are warnings, never failures. The point is to notice
a habit forming across 150 entries, not to argue about one of them.

## Getting it back out

```bash
swift run --package-path Packages/Oishii oishii-export --from Oishii/Resources/Guide.json --out ./backup
```

Writes `places.csv` plus one markdown file per write-up, at admin scope so
unlaunched cities are backed up too. Round-trip tested: import, export,
re-import, and nothing has changed.

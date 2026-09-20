# The guide feed

The app ships with the city index and Barcelona inside it, so it opens
instantly and works with no signal. Every other city is fetched the first time
somebody opens it, and kept afterwards — a city costs one download ever.

These files are the feed. They are served straight from this wiki.

| File | What it is |
| --- | --- |
| [cities.json](https://raw.githubusercontent.com/wiki/n0wh3r3-man/theoishiireview/cities.json) | The index: every city, its country, how many places it has, and the checksum of its file |
| `city-<name>.json` | One city's places, write-ups, photographs and tags |

## How a download is trusted

It is not, until it has proved itself. Each entry in the index carries the
exact size, the SHA-256 of the bytes as served, and the content version inside
the file. A download is refused if any of those disagree, and the app keeps
what it already had. A wrong guide replacing a good one is far worse than not
having it.

## Publishing a change

The files are generated, never edited by hand. From the app repo:

```bash
swift run --package-path Packages/Oishii oishii-build SampleContent/places.csv --split ../theoishiireview.wiki --base-url "https://raw.githubusercontent.com/wiki/n0wh3r3-man/theoishiireview/"
```

While the content is still the invented sample, that command refuses to run and
names the rows it is refusing over. Adding `--allow-placeholder` builds anyway,
for the simulator — a feed built that way should not be pushed here, because
this is what readers' phones download.

That writes every city and the index into the wiki. The app also carries the
index and Barcelona inside it, so copy those two across:

```bash
cp ../theoishiireview.wiki/cities.json ../theoishiireview.wiki/city-barcelona.json Oishii/Resources/Cities/
```

Then commit and push both. The same spreadsheet always produces the same bytes,
so a change shows as a readable diff rather than a whole new file — and a city
nobody touched shows no diff at all.

GitHub serves these with a five-minute cache, so a change takes a few minutes
to reach anybody.

## The content in them right now is not real

The cities are real. The restaurants are invented, and so are the verdicts,
the scores and the write-ups — placeholder data so the app can be built and
looked at across four cities. **It must be replaced before release.**

That is enforced rather than remembered: every one of those rows is marked in
the spreadsheet's `placeholder` column, and the build refuses to write a feed
containing one unless it is explicitly told to. The rows lose the mark as they
are replaced with real entries, and the guard goes quiet on its own once the
last one has.

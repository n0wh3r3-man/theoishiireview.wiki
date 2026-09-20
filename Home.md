# The Oishii Review

A curated restaurant guide for iOS. One city to start with, built to take
more. English, Spanish and Catalan.

The code lives at [n0wh3r3-man/oishii](https://github.com/n0wh3r3-man/oishii).

## What it is

Places we have eaten in, paid for and written up ourselves. Every entry leads
with a verdict — one sentence — and carries four scores judged separately,
opening hours the app can actually evaluate, and a write-up.

There is **no backend**. The guide ships as a file inside the app, built on a
Mac from a spreadsheet. Saved places, notes and lists stay on the device.
Running cost is zero and the guide works with no signal.

## Where to start

| If you want to | Read |
| --- | --- |
| Add places, write-ups or photographs | [Content pipeline](Content-pipeline) |
| Understand how the code is arranged | [Architecture](Architecture) |
| Change how it looks | [Design system](Design-system) |
| Know why something is the way it is | [Decisions](Decisions) |
| Get it into the App Store | [Shipping](Shipping) |

## State

Five screens are built and driven end to end: launch, first launch, the guide,
a place and the write-up, plus the map, the filter sheet and the saved screen.
Saved places, notes and lists persist in SwiftData.

299 tests pass in the package. The app builds with no warnings.

**Not done yet:** there are no photographs in the repo — the wiring is built
and verified but the images are still to come. Full-size photographs need a
static host, and none has been chosen. See [Shipping](Shipping) for what stands
between this and the App Store.

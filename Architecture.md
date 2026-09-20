# Architecture

Two rules hold the whole thing together. Everything else follows from them.

## The guide is published; saves are kept

The guide is replaced wholesale every time a new content file ships. The
reader's own data must survive that untouched. So they are two sets of
protocols with opposite lifecycles, not one.

- `GuideLibrary` — read-only. Cities, places, reviews, photos, tags,
  identifiers, users. **It has no member that can express a write**, so the app
  cannot modify the guide even by accident.
- `GuideStore` — the authoring side. Only the command-line tools use it.
- `PersonalDataStore` — saved places and lists, on the device.

A deliberate consequence: personal records hold guide ids they cannot
validate. A place dropped by an update leaves a reference that no longer
resolves, and that is **an expected state to handle, not corruption**.
`PersonalGuideReader` is the one place the two meet; it reports each entry as
resolved or not so the UI can say "no longer in the guide" rather than quietly
dropping something the reader kept.

`AppBoundaryTests` fails the build if app code ever names `GuideStore`,
`PlaceImporter`, `ContentBuilder` or friends. It was verified by planting a
violation and watching it go red, so it is a guard rather than a test that
passes because it found nothing.

## Views do not fetch and do not format

Each screen is an `@Observable @MainActor` view model that owns its state; the
view only binds. Display names and date formatting live in the app's
`Presentation` layer, never in `OishiiCore`, which also builds for the command
line and has no business knowing a reader's language.

One `CityViewModel` sits behind the guide, the map and the saved screen,
because they are three views of one set of facts. That is what makes a filter
narrow the list and the map at once, and a place saved on one screen saved on
the other.

## Layout

```
project.yml              xcodegen spec. The .xcodeproj is generated, not committed.
Tools/                   make-icon.swift — draws the app icon from the font.
Oishii/                  The iOS application.
  App/ Support/ Models/ ViewModels/ Presentation/ Views/ Previews/ Resources/
Packages/Oishii/         The Swift package. Builds and tests without Xcode.
  Sources/OishiiCore/    The domain. The app links this and nothing else.
  Sources/OishiiImport/  Authoring tooling. Never linked by the app.
```

## Conventions

- One view per file, folders by role.
- A `#Preview` on every view, backed by in-memory sample data so no preview
  depends on the built guide being present.
- No third-party packages. Foundation, SwiftData, MapKit, CryptoKit, and
  `sips` for the build tooling.

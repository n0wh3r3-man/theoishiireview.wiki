# Shipping

## Identifiers

| | |
| --- | --- |
| App Store name | The Oishii Review |
| Icon label | Oishii |
| Bundle ID | `eu.nowhereman.oishii` |
| Team | W37STSLM78 |
| Primary language | English |
| Deployment target | iOS 17.0 |

The icon label is the short form on purpose. iOS squeezes a long label's
letter spacing before it truncates, and "The Oishii Review" comes out as
`TheOishiiReview` under the icon. The label and the App Store name are
separate fields for exactly this reason.

`es.cutillas.Oishii` was the original and is **permanently spent** — a bundle
id that has ever belonged to an app record can never be reused, even after the
record is deleted. So is its SKU.

## Before the first upload

**Register the App ID.** `eu.nowhereman.oishii` is not registered yet, so it
will not appear in App Store Connect's Bundle ID dropdown. Either archive once
in Xcode, which registers it through automatic signing, or add it by hand at
developer.apple.com under Identifiers.

**Create the record** in App Store Connect with the values above and any
unused SKU. App creation is web-only: the App Store Connect API cannot do it,
which is why there is no script for this.

## Already handled

- **Privacy manifest** (`Oishii/PrivacyInfo.xcprivacy`). The app reads
  `UserDefaults` for the remembered city, which is on Apple's required-reason
  list. Without the manifest Apple emails after every upload and eventually
  rejects. It also declares what is true: nothing tracked, nothing collected.
- **`ITSAppUsesNonExemptEncryption: false`.** SHA-256 is a hash and https is
  exempt, so the honest answer is no — and declaring it stops the question
  being asked on every upload.
- **Version and build** are declared in `project.yml` rather than left to
  defaults, because every upload after the first needs a higher build number
  and bumping it should be an edit to a committed file.
- **Location usage description**, for the map and the walking-distance filter.
  When-in-use, low accuracy, nothing stored or sent.

## URLs App Store Connect asks for

| Field | URL |
| --- | --- |
| Privacy Policy URL | `https://github.com/n0wh3r3-man/theoishiireview/wiki/Privacy-Policy` |
| Support URL | `https://github.com/n0wh3r3-man/theoishiireview/wiki/Support` |
| Marketing URL (optional) | `https://github.com/n0wh3r3-man/theoishiireview/wiki` |

## Regenerating things

```bash
xcodegen generate        # after adding or removing any file
swift Tools/make-icon.swift   # after changing the palette or the display face
```

The `.xcodeproj` is generated and not committed: a pbxproj is a merge conflict
waiting to happen and unreadable in a diff, while `project.yml` is neither.

## Still standing between this and the App Store

- **No photographs.** The wiring is built and verified; the images are not in
  the repo. See [Content pipeline](Content-pipeline).
- **No real content.** One example place. Fill in the five real ones before
  judging the house-style numbers.
- **No host for full-size photographs.**
- **Screenshots and store metadata.**

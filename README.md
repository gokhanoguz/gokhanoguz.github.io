# gokhanoguz.github.io

Public studio site for **Oguz Games**.

Hosts the landing page plus per-game **Privacy Policy** and **Support** pages
that the App Store and Play Store require as publicly-accessible URLs.

The game source repos themselves stay private — only these static legal /
support pages are published here.

## Layout

```
.
├── index.html                # studio landing
└── deckstiny/
    ├── privacy.html
    └── support.html
```

## URLs

- https://gokhanoguz.github.io/                          → studio landing
- https://gokhanoguz.github.io/deckstiny/privacy.html    → Deckstiny privacy
- https://gokhanoguz.github.io/deckstiny/support.html    → Deckstiny support
- https://gokhanoguz.github.io/sesla/pt-br/ → Sesla's Brazilian Portuguese Android AAC walkthrough. iOS offers Speech Practice only.
- https://gokhanoguz.github.io/sesla/es-mx/ → Mexican Spanish Android AAC demo.
- https://gokhanoguz.github.io/sesla/tr/ → Turkish Android AAC demo with device speech and captions.
- https://gokhanoguz.github.io/sesla/sv/ → Swedish Speech Practice picture-naming demo.

## Adding a new game

### Dyslexia Reading Companion

- https://gokhanoguz.github.io/reading-companion/
- https://gokhanoguz.github.io/reading-companion/privacy.html
- https://gokhanoguz.github.io/reading-companion/support.html

The studio and app landing pages link directly to the
[App Store](https://apps.apple.com/app/id6835148156) and
[Google Play](https://play.google.com/store/apps/details?id=com.sesla.readingcompanion).
Screenshots in `reading-companion/images/` are web-sized WebP versions of
native Android captures with an isolated example reader, not real child data.
Keep the free/Plus descriptions and speech/billing privacy caveats consistent
with the store listing and the privacy/support pages.

### Block Shift (iOS and Android)

- https://gokhanoguz.github.io/block-shift/
- https://gokhanoguz.github.io/block-shift/privacy.html
- https://gokhanoguz.github.io/block-shift/support.html
- https://gokhanoguz.github.io/block-shift/terms.html

The studio and game pages link to the [App Store](https://apps.apple.com/app/id6827924493)
and [Google Play](https://play.google.com/store/apps/details?id=dev.gokhanoguz.block_shift).
These pages distinguish SDK-free Android28/iOS30 from SDK-enabled Android
advertising/purchase versions and private tests. The owner approved publication
of the November8 disclosures and deletion-request instructions ahead of the
monetized release. These disclosures do not announce a public rollout of the
monetized Android build.

1. Create a new folder `<game-slug>/`.
2. Copy `deckstiny/privacy.html` and `deckstiny/support.html` as templates.
3. Update content + the breadcrumb link.
4. Link the new folder from `index.html`.
5. Commit + push. GitHub Pages publishes within ~1 minute.

## Notes

- This repo MUST stay public — GitHub Pages from a private repo requires
  a paid Enterprise plan.
- Source of truth for the Deckstiny pages also lives in the private game
  repo under `docs/web/` (when synced).

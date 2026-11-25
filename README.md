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

## Adding a new game

### Dyslexia Reading Companion

- https://gokhanoguz.github.io/reading-companion/
- https://gokhanoguz.github.io/reading-companion/privacy.html
- https://gokhanoguz.github.io/reading-companion/support.html

The landing page links to the live Google Play listing. Add an App Store
download link only after public iOS availability is verified (app ID
`6835148156`); the last release configuration was manual.
Screenshots in `reading-companion/images/` are web-sized WebP versions of
native Android captures with an isolated example reader, not real child data.
Keep the free/Plus descriptions and speech/billing privacy caveats consistent
with the store listing and the privacy/support pages.

### Block Shift (Android)

- https://gokhanoguz.github.io/block-shift/
- https://gokhanoguz.github.io/block-shift/privacy.html
- https://gokhanoguz.github.io/block-shift/support.html
- https://gokhanoguz.github.io/block-shift/terms.html

These pages distinguish SDK-free Android28/iOS30 from SDK-enabled Android
advertising/purchase versions and private tests. The owner approved publication
of the November8 disclosures and deletion-request instructions ahead of the
monetized release. Website publication does not announce a public Android rollout;
that app submission remains separately controlled.
App-store availability depends on Google Play review and rollout status.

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

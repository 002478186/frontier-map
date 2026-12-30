# Contributing to Frontier Map

Thanks for stopping by the trail. Frontier Map is a free, open-source iOS map in a hand-inked parchment Western style — GPS navigation, place search, saved waypoints, offline areas, fog of war, and a spoken frontier guide. No account, no ads, no tracking; everything stays on the phone.

Contributions of all sizes are welcome: bug reports, map-style tweaks, guide dialogue, tests, docs, and features.

## Quick start

1. Fork the repo and clone your fork.
2. Follow **Install on your iPhone** (or the simulator path) in the [README](README.md). You will need Xcode 26+, `brew install xcodegen`, and a free [MapTiler](https://cloud.maptiler.com) API key in `Config/Secrets.xcconfig` (gitignored — never commit it).
3. Run the tests with ⌘U in Xcode. CI (`.github/workflows/ios.yml`) builds, tests, and runs a simulated drive on every pull request.

No Mac? You can still contribute guide lines, map-style JSON, docs, and issue reports.

## Finding something to work on

- Issues labelled **`good first issue`** are small, scoped, and a friendly first ride.
- Issues labelled **`help wanted`** are bigger and actively looking for a rider.
- For anything larger, open an issue first so we can agree on the approach before you spend hours on it.

## Making a change

1. Create a branch from `main` with a short, descriptive name.
2. Keep changes focused — one fix or feature per pull request.
3. Match the existing style: SwiftUI, small files by concern (see **Project layout** in the README), comments that explain *why*.
4. Add or update unit tests in `Tests/` when you change logic.
5. If you change the map style (`Sources/frontier-style.json`), include before/after screenshots in the PR.
6. Open a pull request describing what changed, why, and how you tested it. Screenshots or a short clip help a lot for UI changes.

## Ground rules

- **Privacy first.** No accounts, ads, analytics, or tracking. Data stays on the phone unless a feature truly cannot work otherwise — discuss it in an issue first.
- **Original style only.** The look is *inspired by* Western game maps. Do not add artwork, fonts, audio, names, or voices from Red Dead Redemption or any other game. Frontier Map is not affiliated with Rockstar Games.
- **Mind the licenses.** The code and map style are MIT. The bundled "Chinese Rocks" font is freeware, redistributable but not for profit, and Open-Meteo is free for non-commercial use — do not add anything that would break those terms, and note the license of anything new you bring in.
- **No secrets in git.** API keys and team IDs belong in `Config/Secrets.xcconfig`, which is gitignored.
- Be kind and patient. This is a personal project maintained in spare time; reviews may take a few days.

## Reporting bugs

Use the bug report template and include your iPhone model, iOS version, what you did, what you expected, and what happened. A screenshot or screen recording is gold. For map-data problems (a missing road, wrong speed limit), note the location — the data comes from OpenStreetMap, and fixing it there helps everyone.

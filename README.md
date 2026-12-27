# Apps by Vishwanath — marketplace

Static marketplace for the owner's Android apps:
**https://vishwanathghuge97.github.io/**

No build step, no dependencies, no JavaScript. This repo is the source of the
live root site; pushing `main` publishes it through GitHub Pages.

TwoSpace keeps chosen apps in a separate Android work profile.

## Apps listed

| App | Card icon | Download page | Source repo |
| --- | --- | --- | --- |
| Kable | `icon.png` | `/kable-download/` | [Kable](https://github.com/vishwanathghuge97/Kable) |
| callApp | `callapp-icon.svg` | `/callapp-download/` | [callApp](https://github.com/vishwanathghuge97/callApp) |
| TV Remote | `tvremote-icon.svg` | `/tvremote-download/` | tvRemote (private) |
| TwoSpace | `twospace-icon.svg` | `/twospace-download/` | [TwoSpace](https://github.com/vishwanathghuge97/twospace) |

The download pages are separate GitHub Pages repos:

- Kable: <https://github.com/vishwanathghuge97/kable-download>
- callApp: <https://github.com/vishwanathghuge97/callapp-download>
- TV Remote: <https://github.com/vishwanathghuge97/tvremote-download>
- TwoSpace: <https://github.com/vishwanathghuge97/twospace-download>

Their page sources stay with their apps:

- Kable download page: `phoneAndlaptop` repo, `v3-site` branch,
  `site/kable-download/`
- callApp download page: `callApp` repo, `download-site/`
- TwoSpace download page: `TwoSpace` repo, `download-site/` (source for the
  public `twospace-download` repo)

## Local preview

```sh
python3 -m http.server 8765
```

Then open <http://localhost:8765/>. The download links point at
`/kable-download/`, `/callapp-download/`, `/tvremote-download/` and
`/twospace-download/`, so those pages are only reachable on the published site
unless you also serve their repos.

## Publishing

Push to `main`. GitHub Pages serves the repository root as-is (`.nojekyll`).

The `404.html` is served for unknown paths, so it uses root-relative links
(`/`, `/kable-download/`) and works at any URL depth.

`latest.json` is **not** part of this repo. Each app's release tool generates
its own `latest.json` in its download repo; never create or edit one here.

## Icons and favicon

- `callapp-icon.svg` — callApp's launcher icon: white handset and two teal
  signal waves on the supplied deep-teal gradient tile. It mirrors callApp's
  `ic_launcher_foreground.xml` / `ic_launcher_background.xml`.
- `icon.png` — Kable's real app icon, copied from the Kable repo's
  `assets/kable_icon_512.png`.
- `tvremote-icon.svg` — TV Remote's app mark: a hand-drawn bow and three
  coral Wi-Fi arcs on a sky-blue tile, copied from tvRemote's
  `assets/tvremote.svg` / `download-site/favicon.svg`.
- `twospace-icon.svg` / `twospace-icon.png` — TwoSpace's app mark: overlapping
  indigo and translucent teal rounded squares on an ink tile, matching the
  launcher icon's `full.svg` / `full.png` artwork.
- `favicon.svg` / `favicon.png` — the site's own teal rounded square with the
  dark swap-arrows mark, not an app icon. Used by `index.html` and `404.html`.

## Related repositories

| Repo | Local checkout | Purpose |
| --- | --- | --- |
| `vishwanathghuge97.github.io` | `/home/vishwanath/Desktop/exp/AppMarketplace` | This marketplace |
| `Kable` | `/home/vishwanath/Desktop/exp/phoneAndlaptop` | Kable app and its download page source |
| `callApp` | `/home/vishwanath/Desktop/exp/callApp` | callApp app and its download page source |
| `tvRemote` | `/home/vishwanath/Desktop/exp/tvRemote` | TV Remote app, Rust core and its download page source |
| `TwoSpace` | `/home/vishwanath/Desktop/exp/TwoSpace` | TwoSpace app (fork of Shelter, source at `vishwanathghuge97/twospace`) and its download page source |

The marketplace used to live inside the Kable repo's `v3-site` branch under
`site/`. It was moved here so the marketplace is its own project; Kable keeps
only `site/kable-download/` there.

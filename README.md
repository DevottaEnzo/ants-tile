# Langton's Ant Lab — web tile

A [web tile](https://webtil.es/) version of Langton's Ant Lab: a little machine with twelve three-way switches (L / off / R) that set the ant's rule, a speed knob, and a screen that zooms out as the trail grows.

The tile itself is the [`tile/`](tile) folder:

- `manifest.json` — name, description, icon, screenshot, sizing
- `index.html` — the whole app, one self-contained file, no network requests
- `icon.png`, `screenshot.png`

## Try it

Open https://make.webtil.es/, choose **Watch tile dir…** and pick the `tile` folder.

## Publish

Publish the `tile` folder, not the repo root (the root has `.git`):

```sh
npx @dasl/atile login your-handle.bsky.social   # asks for an app password
npx @dasl/atile publish -s ./tile
```

`-s` keeps the same tile record when you publish again.

## Updating

`tile/index.html`, `icon.png` and `screenshot.png` are generated from the main project by its `make_tile.py`; edit the app there, not here. `manifest.json` is edited by hand.

# Atelier Sync — MPL 2.0 Source Modifications

This repository publishes the source code modifications for **Atelier Sync**, the Roblox Studio plugin bundled with [Atelier](https://atelierforge.tech).

Atelier Sync is a fork of [Rojo v7.7.1](https://github.com/rojo-rbx/rojo/tree/v7.7.1) licensed under the **Mozilla Public License 2.0 (MPL 2.0)**. See [`LICENSE.txt`](./LICENSE.txt) for the full license text.

## Included Files

- `atelier-sync.patch` — Complete 4-commit `git format-patch` series on top of Rojo `v7.7.1` (`26b6cc6`):
  1. `Atelier Sync: branding, theme, settings, 127.0.0.1 default and i18n (en/fr/es/pt)`
  2. `Atelier Sync: directory discovery, place linking and script import modules`
  3. `Atelier Sync: edit-mode Studio bridge with deadline cancellation and safe insert_asset`
  4. `Atelier Sync: App integration (single-poll directory watch, safe removal confirmation, bridge lifecycle)`
- `LICENSE.txt` — Original Rojo MPL 2.0 license file.

## Reproducing the Modified Source & Building the Plugin

```bash
git clone --depth 1 --branch v7.7.1 --recurse-submodules --shallow-submodules \
  https://github.com/rojo-rbx/rojo.git rojo-atelier
cd rojo-atelier
git checkout -b atelier
git am /path/to/atelier-sync.patch

# Build AtelierSync.rbxm using Rojo 7.7.1
rojo build plugin.project.json -o AtelierSync.rbxm
```

## License Scope

In accordance with Section 3.3 of the Mozilla Public License 2.0, only the Covered Software (the modified Rojo plugin source files in `atelier-sync.patch`) is governed by MPL 2.0. The rest of the Atelier desktop application (`atelierforge.tech`) is separate proprietary software.
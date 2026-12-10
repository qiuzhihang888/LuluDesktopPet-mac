# Lulu Desktop Pet for macOS

A macOS-ready build of Lulu Desktop Pet, with free placement, adjustable size, optional always-on-top, multiple pets, a Lulu menu bar icon, focus mode, and mini-games.

## Download

Open the repository's Releases page and download `LuluDesktopPet-mac.dmg`. The matching source archive is attached to the same release. Open the DMG and drag `LuluDesktopPet.app` to Applications.

## Run from source

Requires macOS 14 or later and Python 3.11+.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m lulu_pet
```

Settings and records are stored in `~/Library/Application Support/LuluDesktopPet/`.

The release build is x86_64 and runs on Apple Silicon through Rosetta.

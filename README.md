# Hand Receipt: Atropia Windows playtest

Public offline playtest builds of **Hand Receipt: Atropia** for the EXPLe Arcade launcher.

[Playtest releases](https://github.com/GeorgeQLe/hand-receipt-atropia-downloads/releases)

## Install

Install and play through the EXPLe Arcade launcher, which downloads the build from this repository's releases, checks every file's SHA-256 and keeps your saves across updates. No Node.js, database or internet connection is needed to play once installed.

This is an **unsigned early playtest** of the Windows x64 desktop edition. Windows may show a SmartScreen or Smart App Control prompt. Saves live in `%APPDATA%\Hand Receipt Atropia` and are separate from browser and iOS saves.

## Release layout

- `hand-receipt-atropia-<buildId>`: one prerelease per build with `manifest.json` and `pack-*.bin`. Never edited.
- `hand-receipt-atropia-channel-playtest`: the launcher's channel pointer, `hand-receipt-atropia.playtest.json`. Do not delete.

Each build's `manifest.json` names the build and lists SHA-256 checksums for every file and chunk.

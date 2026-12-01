# Current release

- Status — Local package verified.
- Package — NightsOfTerror 0.1.6
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — NightsOfTerror-0.1.6.zip
- ZIP SHA-256 — b15d0597c85125e4f5027f7fe8bfb495988479173f2f820d1b5b9217edf718ec
- DLL SHA-256 — 874b3aff9af1503d8248519bbcf7910cda5f5bacdc867927830c939bdd5a65b3
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../NightsOfTerror.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision 5d0212001ddaa5e3980a7c70332d2a39c878c248. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.

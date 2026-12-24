# Cutout add-ons

The add-ons for [Cutout](https://github.com/FrancescoMaca/cutout). Cutout reads `index.json` from this repo
(Settings > Add-ons) and installs from the releases here. Every add-on is a zip of a signed `.cutoutaddon`
bundle, listed with its SHA-256; Cutout checks both the checksum and the signature before loading it.

Add-on sources live in Cutout's repo under `Addons/`. `sh addons.sh` builds them and writes `index.json`.

To publish a version: build, create a release tagged `<name>-<version>` (for example `spotlight-1.0.0`)
with the zip as its asset, then commit the new `index.json`.

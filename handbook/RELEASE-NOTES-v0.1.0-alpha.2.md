---
title: "Release Notes — v0.1.0-alpha.2"
apk_build: 1038
edition: "v0.1.0-alpha.2"
content_build_date: "2026-12-05"
---

# Release Notes — v0.1.0-alpha.2

This unofficial community alpha documents Poweramp Player build 1038. The evidence comes from `build-1038-bundle-play-mod1` (versionCode `1038009`). Universal-build parity is unverified. The last published edition, [alpha.1](RELEASE-NOTES-v0.1.0-alpha.1.md), used build 1031.

## Settings coverage

The reference covers 42 screens, 520 screen/key declarations and 472 unique keys. Compared with build 1031, 20 unique keys were added, none were removed and 13 changed. The additions include adjustable controls, companion information and a grant action.

- Added declarations cover UI Scale, list backgrounds, visualization, tracker interpolation, save frequency, DSD Remaster Gain, USB hardware-volume restoration and Shizuku controls.
- Current rating language uses Dislike. The notification action still uses stored value `5` and the visualization key remains `milk_hide_unliked`.
- Build 1038’s Wait For Storage description gives a wait of up to 45 seconds. The effective timeout still needs measurement.
- The visualization opacity control declares a dependency on Show Top Visualization Panel. UI Scale declares a Feature Pack #1 marker. Runtime behaviour and entitlement enforcement remain open.

## Developer-reported changes and limits

The handbook paraphrases relevant items from the in-app changelog’s 1026–1032 group and its group starting at build 1033. Behavioural claims based on those entries are labelled **RESEARCH SUPPORTED**. Audio Analysis entitlement, a Nothing-specific workaround, and any general wired-output rename remain unverified. The main EQ preamp statement does not change the declared ReplayGain bounds.

The [Runtime Verification Register](RUNTIME-VERIFICATION-REGISTER.md) retains all 59 original questions and adds 27 open questions. Device testing for the new questions remains open. Defaults or values absent in the XML still require observation.

The handbook's third-party exclusions apply. App resources and full hints are not distributed, and the existing short-excerpt review remains open. See the [Cover](00%20Front%20Matter/00%20Cover.md) and [About This Edition](00%20Front%20Matter/02%20About%20This%20Edition.md) for evidence and affiliation details.

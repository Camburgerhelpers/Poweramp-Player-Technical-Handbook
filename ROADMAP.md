# Roadmap

This is a planning document, not a release schedule. Work is ordered by evidence and user impact; version names beyond the first alpha are deliberately not promised.

## Gate 1 — First public alpha (APK build 1031)

- [x] Preserve the original manuscript and prepare a separate release copy.
- [x] Correct instructions that may cause accidental data loss (rescan, reset, import).
- [x] Qualify inferred preference defaults and unverified Android behavior.
- [x] Fix misleading audio-routing statements and documented inconsistencies.
- [x] Complete the public README, release notes, and navigation.
- [x] Resolve the editorial licensing decision and reduce bulk verbatim application descriptions; review of any remaining short third-party references is ongoing.
- [ ] Validate all chapters, appendices, links, metadata, and release archive.
- [ ] Publish **v0.1.0-alpha.1** only after an explicit final review.

## After alpha — Reliability and usability

- Record reproducible runtime observations against specific devices, Android releases, and output paths.
- Improve the chapter index, glossary, quick-start, and settings-to-chapter navigation.
- Review reported mistakes and publish corrections with a clear changelog.
- Replace assumptions about preference value mappings with direct evidence where available.
- Improve explanations of DVC, ReplayGain, EQ, sample-rate conversion, and Bluetooth audio.

## Poweramp Player build 1038 (v0.1.0-alpha.2)

- [x] Compare the declared settings against the build 1031 baseline. The evidence comes from `build-1038-bundle-play-mod1` (versionCode `1038009`). Universal-build parity is unverified.
- [x] Prepare a draft with the 20 added keys and 13 changed keys plus attributed changelog notes.
- [x] Review the candidate and document deferred device claims. Follow up on remaining brief excerpts in [issue #2](https://github.com/Camburgerhelpers/Poweramp-Player-Technical-Handbook/issues/2).
- [x] Obtain owner approval before publication.

## Possible future additions

- Tested hardware notes (Bluetooth headphones, USB DACs, Android versions).
- A guide to interpreting audio-path readouts and avoiding misleading "fidelity scores."
- Troubleshooting decision trees and safe baseline configurations.
- Community-supplied reproducible test cases.
- A **separate** Poweramp Equalizer reference, if enough trustworthy source material is available.

## Out of scope for the initial alpha

- Claiming comprehensive support for every Poweramp or Android version.
- Publishing the Poweramp APK, decompiled assets, or proprietary resource dumps.
- Providing a universal EQ preset or claiming one audio configuration is objectively best.
- Replacing official Poweramp support or guaranteeing device-specific audio behavior.

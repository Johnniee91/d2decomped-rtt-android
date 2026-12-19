# Android development status

**2026-12-19:** The most recent privately shared APK is C13.1. The repository front page also shows work from later internal builds. No Android source changes or APK have been published on this fork.

| Area | Verified so far | Still open |
| --- | --- | --- |
| Setup | Host tests exercise guided setup, archive validation with synthetic MPQs, one-finger scroll and normal tap activation. | End-to-end import of owned files on Android, recovery and update checks, and successful live official 1.14d patch retrieval. |
| Launcher art and controls | C13.1 has the restored carved modules, static ember banner and approved home-screen icon. A later internal build animates the banner and pauses when hidden or motion is disabled. Host outputs are not physical-phone screenshots. | On-device motion, input, accessibility and final visual review. |
| Touch, controllers and zoom | Internal previews have Classic and Reforged touch options, independent Classic globe/inventory toggles and world-only zoom. | Physical touch, controller pairing, remapping, zoom picking and gameplay checks. |
| Graphics and sound | Internal builds have CPU perspective, local interpolation and positional audio. The opt-in GPU floor pass matched CPU output in host tests. | Device GPU and pacing checks, fuller scene composition and headset routing. No D2GL v1.3.3 parity claim. |
| Offline enhancements | Native fixtures passed for selected toggles including optional paid Akara respec. | On-device and save-reload checks; additional BaseMod features are not complete. |
| Smart Loot | Initial natively implemented PD2-style filter subset and Always Show Loot. | Wider filter compatibility, alerts and in-game validation on Android. Not a complete PD2 port. |

A compiled and signed APK is not a public release. Public release requires physical-device validation, scope review and provenance checks for source and artwork.

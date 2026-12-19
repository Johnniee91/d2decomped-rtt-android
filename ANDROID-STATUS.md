# Android development status

**2026-12-19:** The GitHub fork exists; no Android source changes or APK have been published on this fork. The latest privately shared build is C12, a development-signed ARM64 preview for Android 9 and up.

| Area | Verified so far | Still open |
| --- | --- | --- |
| Setup | Host tests exercised guided setup with synthetic archives and small layouts. | Import licensed files end to end on Android and verify the official 1.14d download route on-device. |
| Touch and controllers | Preview includes Classic and Reforged overlays with updated touch glyphs. | Physical touch, controller pairing, remapping and gameplay checks. |
| Graphics and sound | Preview includes experimental perspective, frame interpolation and positional audio. The opt-in GPU floor pass matched CPU output in host tests. | Verify Android GPU output, pacing and headset routing. No claim of D2GL v1.3.3 parity. |
| Offline enhancements | Native tests passed for optional paid Akara respecs, including price and eligibility rules. | On-device and save-reload checks; additional BaseMod features are not complete. |
| Smart Loot | Initial natively implemented PD2-style filter subset and Always Show Loot in the preview. | Wider filter compatibility, alerts and in-game validation on Android. |

A compiled and signed APK is not a public release. The release also needs real-device validation and a review of source and asset provenance.

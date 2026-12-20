# Android development status

**Private Android testing is underway.** Signed test APKs are shared privately and install alongside earlier builds. There is no [public Android release](https://github.com/Johnniee91/d2decomped-rtt-android/releases) yet. Host tests and package checks are not a substitute for playing on an Android phone.

| Area | Verified so far | Still open |
| --- | --- | --- |
| Setup | Host tests exercise guided setup, archive validation with synthetic MPQs, one-finger scroll and normal tap activation. | End-to-end import of owned files on Android, recovery and update checks, and successful live official 1.14d patch retrieval. |
| Launcher art and controls | Private previews retain the carved modules, ember banner and project icon. Import progress is shown in the Game Files panel. Screenshots in the showcase were rendered on a desktop test host. | On-device motion, input, accessibility and final visual review. |
| Touch, controllers and zoom | Private previews have Classic and Reforged touch options, a dedicated Run/Walk button, and a live slider for world-only zoom. The stamina bar is display-only. | Physical touch, controller pairing, remapping, zoom picking and gameplay checks. |
| Graphics and sound | Internal builds have CPU perspective, local interpolation and positional audio. The opt-in GPU floor pass matched CPU output in host tests. | Device GPU and pacing checks, fuller scene composition and headset routing. No D2GL v1.3.3 parity claim. |
| Offline enhancements | Host tests cover selected BaseMod options and save/reopen with an expanded Backpack for new, native offline Expansion characters. | Phone checks for fifth-row inventory, Bank and save/reopen. This is not a full BaseMod or PlugY port. |
| Smart Loot | Initial natively implemented PD2-style filter subset and Always Show Loot. | Wider filter compatibility, alerts and in-game validation on Android. Not a complete PD2 port. |

Public release requires physical-device validation, an in-place update test that retains settings, scope review, and provenance checks for source and artwork. Side-by-side previews do not test in-place updates.

<div align="center">
  <img src="assets/showcase/app-icon.png" alt="Return to Tristram app icon: an ember-lit Android beneath a red hood, above a flaming D II." width="256" height="256">

  <h1>Return to Tristram</h1>
  <p>Diablo II: Lord of Destruction on Android, built on D2Decomp.</p>
  <p><strong>Development preview</strong> · Android 9+ · ARM64 · Bring your own game files</p>
  <p><a href="#play-on-android">Features</a> · <a href="#reforged-sprite-atlas">Sprite atlas</a> · <a href="ANDROID-STATUS.md">Release status</a> · <a href="ATTRIBUTION.md">Credits</a></p>

  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/showcase/ember-banner.png">
    <img src="assets/showcase/ember-motion.gif" alt="" width="780">
  </picture>
</div>

## Play on Android

**From install folder to Play.** Import your own Diablo II: Lord of Destruction data, check the required files, and then choose optional enhancements. The launcher keeps its main action in view. The carved slate modules are back, with an unframed ember banner above them. In the later internal build, the D II glow and embers animate without moving the title.

<p align="center">
  <img src="assets/showcase/launcher-ready.png" width="320" alt="Return to Tristram launcher with the ember banner, carved Game Files and Enhancements panels, and a pinned Play button.">
</p>

<p align="center"><sub>Actual launcher widgets rendered on a desktop test host.</sub></p>

**Touch, controller, or Classic.** Reforged or Classic overlay controls; independent Classic globe and inventory appearance options; and camera zoom that doesn’t enlarge your HUD. Phone and controller checks are still part of the release plan.

**Keep the drops you want to see.** Always Show Loot, Show All, and a native subset of Project Diablo 2/BH filter behavior. Pickup is still your choice. Optional offline BaseMod-style controls cover selected pickup, item, vendor and character conveniences.

**Choose how Sanctuary looks and sounds.** Native display filters, local motion interpolation, experimental perspective, and positional sound with conditional headphone HRTF. These are native features under development, not a complete D2GL or BaseMod port.

## Reforged sprite atlas

<p align="center">
  <img src="assets/showcase/reforged-atlas.png" width="596" height="1140" alt="All 36 original Reforged HUD sprites, labeled on dark tiles; includes menu, loot, trade, movement, skill bank and directional icons.">
</p>

The runtime set is shown as a contact sheet. It’s original project artwork, not an in-game screenshot or a download of Blizzard or PD2 assets. See [asset notes](assets/showcase/README.md).

## Release status

**The first public Android release is not available yet.** The feature showcase includes internal preview work alongside privately shared builds. Check the [development status](ANDROID-STATUS.md) for what is implemented, what still needs phone testing, and what is not yet a full port. The fork doesn’t distribute game files or third-party mod binaries.

## Built on community work

[**D2Decomp**](https://github.com/psi29a/d2decomped) is our upstream engine. [**BaseMod**](https://www.moddb.com/mods/basemod), [**D2GL**](https://github.com/bayaraa/d2gl), and [**Project Diablo 2 / BH**](https://github.com/Project-Diablo-2/BH) are references for native functionality.

**Additional mod references (Android ports in development):** **d2colorbeams 1.0** by **M.D. / MagicMatze**, and **Treasure Goblins Plugin v1.0** by **Nizari and Jetaman** (Jetaman led the animation work). Credit is for the original projects; this fork does not redistribute their archives or extracted assets.

[Credits and attribution](ATTRIBUTION.md) · [Code license](LICENSE) · [Upstream documentation](https://github.com/psi29a/d2decomped#readme)

Unofficial and not affiliated with Blizzard Entertainment or the mod teams credited here.

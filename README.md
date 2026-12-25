<a name="top"></a>

<h1 align="center"><img src="demos/banner.jpg" alt="Villain Wear: create a character, anywhere in the game" width="100%"></h1>

<h3 align="center">A Create-A-Character studio you can open anywhere in the game.<br>Clothing, hair, face, body, makeup, tattoos and fursuits on a live preview, native on Windows and Linux.</h3>

<p align="center">
  <a href="https://github.com/Villain-GH/Villain-Wear/releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20%7C%20Linux-c8a96a?style=for-the-badge&labelColor=14161a" alt="Download for Windows or Linux" height="44"></a>
</p>

<p align="center">
  <a href="https://github.com/Villain-GH/Villain-Wear/releases/latest"><img src="https://img.shields.io/github/v/release/Villain-GH/Villain-Wear?style=for-the-badge&label=latest&color=b91c1c" alt="Latest release"></a>
  <a href="https://github.com/Villain-GH/Villain-Wear/releases/tag/v0.2.4"><img src="https://img.shields.io/badge/stable-v0.2.4-2f855a?style=for-the-badge" alt="Stable release v0.2.4"></a>
  <a href="https://github.com/Villain-GH/Villain-Wear/releases"><img src="https://img.shields.io/github/downloads/Villain-GH/Villain-Wear/total?style=for-the-badge&label=downloads&color=2f855a" alt="Downloads"></a>
  <a href="https://github.com/Villain-GH/Villain-Wear/stargazers"><img src="https://img.shields.io/github/stars/Villain-GH/Villain-Wear?style=for-the-badge&color=ffd678" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-8a5cff?style=for-the-badge" alt="License: GPL-3.0-or-later"></a>
  <br>
  <img src="https://img.shields.io/badge/game-1.0.2.1-1f1f2e?style=for-the-badge" alt="Game version 1.0.2.1">
  <img src="https://img.shields.io/badge/runs%20on-Windows%20%7C%20Linux-1f1f2e?style=for-the-badge" alt="Runs on Windows and Linux">
  <a href="https://ko-fi.com/villaininthisgame"><img src="https://img.shields.io/badge/support%20me-1f1f2e?style=for-the-badge&logo=kofi&logoColor=ff5e5b" alt="Support me on Ko-fi"></a>
</p>

<p align="center"><b>
  <a href="#what-you-can-do">Features</a> ·
  <a href="#see-it-in-action">Demos</a> ·
  <a href="#quick-install">Install</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="https://github.com/Villain-GH/Villain-Wear/issues">Report a bug</a> ·
  <a href="#source-code">Source</a> ·
  <a href="https://github.com/Villain-GH/NSFWear">NSFWear</a>
</b></p>

---

Try everything on a live preview, then press **Wear** to put the look on.

## What you can do

<p align="center"><img src="demos/features.jpg" alt="Before and after: hair, makeup, tattoos, clothing, fursuits, eyes and skin" width="100%"></p>

| | |
|---|---|
| **Characters** | Edit Lucia or Jason, wear another character's look, or play as someone else. Random looks, undo and redo, and export and import between installs. |
| **Clothing** | The game's clothes as cards, with every colour and pattern that shows on your body. Dye each piece, adjust its fit, wear NPC outfits and save your own. |
| **Face and body** | Body sliders with presets for any character, bounce sliders, 34 face controls, skin tones and custom eye colours. |
| **Hair, makeup and nails** | Hairstyles and facial hair with a colour wheel, 103 full-face makeup looks, lipstick, eyeshadow, brows, lashes and nails. |
| **Accessories and tattoos** | Hats, masks, glasses, jewellery, bags, gloves, grillz, and tattoos by body zone. |
| **Fursuits** | Fox, Cat, Wolf and German Shepherd, as full sets or single pieces, fitted to Lucia and Jason, with fur colour wheels. |
| **Modesty guard** | The preview is never left bare. Only the optional NSFWear add-on turns this off. |

## See it in action

| Characters and Random | Face, hair and makeup |
| :---: | :---: |
| ![Characters and Random](demos/demo-characters-and-random.gif) | ![Face, hair and makeup](demos/demo-face-hair-makeup.gif) |

| Clothing | Headwear and tattoos |
| :---: | :---: |
| ![Clothing](demos/demo-clothing.gif) | ![Headwear and tattoos](demos/demo-headwear-and-tattoos.gif) |

| Fursuits | Skin tone |
| :---: | :---: |
| ![Fursuits](demos/demo-fursuits.gif) | ![Skin tone](demos/demo-skin-tone.gif) |

## Download

**[Latest release](https://github.com/Villain-GH/Villain-Wear/releases/latest)** or **[stable release](https://github.com/Villain-GH/Villain-Wear/releases/tag/v0.2.4)** (v0.2.4)

| System | File |
|---|---|
| Windows | `Villain-Wear-v<version>.zip` |
| Linux | `Villain-Wear-v<version>-Linux.tar.gz` |

## Quick install

### Windows
1. Close the game and extract the zip anywhere.
2. Run **`install.bat`** and point it at your **`mods`** folder. Your settings are kept.
3. **Optional:** accept the prompt for HD card pictures, or run `download-assets.bat` later. Without them, cards show their names.
4. Start the game and press **`F3`**.

<details>
<summary>Manual install, no <code>mods\</code> loader, or upgrading from 0.1.9 and older</summary>

- **By hand:** copy `villain-wear.dll`, `villain-wear-render.txt` and the folders `villain-wear-meshpatch-fur` and `villain-wear-furcopies` into `mods\`. When updating, keep your own `villain-wear-render.txt`.
- **No `mods\` loader:** rename `villain-wear.dll` to `winmm.dll` in `bin\`, or to `villain-wear.asi` in your ASI loader's `plugins\` folder.
- **From 0.1.9 or older:** delete the old Villain Wear `winmm.dll` from `bin\`, so the mod doesn't load twice. `install.bat` offers to do this and never touches another mod's `winmm.dll`.

</details>

### Linux
1. Close the game.
2. Open your mods folder, usually `~/.local/share/PengVIn/mods`. Delete its `villain-wear` folder if there is one, then extract the archive there. Your saved looks and settings are stored elsewhere and are kept.
3. Switch Villain Wear on in the **Mods** tab if it isn't on yet.
4. Start the game and press **`F5`**.

<details>
<summary>Requirements, custom mods folder, and going back to the built-in version</summary>

- **Needs** an x86-64-v2 CPU and glibc 2.35 or newer (Ubuntu 22.04, Fedora 36, Arch and newer).
- **Custom mods folder:** it is set in `~/.config/PengVIn/config.toml` (`[title] mods = ...`).
- **v0.2.3-beta.7 and older:** run the `install.sh` in the archive instead of step 2.
- **Built-in version:** delete `<mods>/villain-wear`, then switch Villain Wear on again in the **Mods** tab.

</details>

## Controls

| | Keyboard and mouse | Controller |
|---|---|---|
| Open or close | `F3` on Windows, `F5` on Linux | Hold `RB`, then press `D-pad Left` |
| Change tab | Click | `LB` / `RB`, then `A` |
| Preview | Hover | Highlight |
| Keep a piece | Click | `A` (with variations: `A` opens them, `A` again picks one) |
| Combine with what you wear | Hold click | |
| Revert | Right click or `Esc` | `B` |
| Undo / redo | `[` / `]` | `X` / `Y` |
| Put the look on | **Wear** button | Hold `Menu` |

On Linux, `F5` can be changed in the mod settings of the **Pause** menu.

**Animation wheel (optional):** set `anim_wheel_mode = standalone` in `villain-wear-render.txt`, then hold `LB` and press `D-pad Up`.

## NSFWear add-on
Optional adult content, as a separate mod: **[latest NSFWear release](https://github.com/Villain-GH/NSFWear/releases/latest)**. Its content is off until you turn it on in **Settings > NSFW content**. Without it, Villain Wear stays SFW.

## Troubleshooting
> [!TIP]
> Found something broken? [Report it](https://github.com/Villain-GH/Villain-Wear/issues) with your log: that is what gets it fixed.

- **Windows blocks the DLL:** before extracting, right-click the zip, choose **Properties** and tick **Unblock**. You can check the files against `SHA256SUMS.txt`. If Defender still blocks it, add your `mods\` folder to its exclusions.
- **Your log:** on Windows, run `diagnose.bat` in `mods\` and attach `villain-wear-diag.txt`. On Linux, attach `<mods>/.pengvin/logs/villain-wear.log`.
- **Fursuits don't fit:** check that the folders `villain-wear-meshpatch-fur` and `villain-wear-furcopies` are beside the mod's file.

## Source code
The full Rust source is in this repository and attached to each release as `villain-wear-<version>-source.tar.gz`. `PROVENANCE.txt` has the commit, build steps and hashes.

v0.2.1 has one source archive per system, each with its own `PROVENANCE.txt`. In `SOURCES.md` and `NOTICE.md`, `dll/src/` means `mods/villain-wear/src/` here, and the other crates are under `mods/villain-wear/cac-menu/`.

## License and credits
By Villain ([Villain-GH](https://github.com/Villain-GH)). GNU General Public License v3.0 or later (`GPL-3.0-or-later`).
Credits: `NOTICE.md`, `NOTICE-Z-ROX.md` and `SOURCES.md`. Third-party licenses: `THIRD-PARTY-LICENSES.txt` and `RUST-STD-COPYRIGHT.txt`.

<p align="center"><a href="#top">Back to top</a></p>

# Cuphead DS Lite

A homebrew demake of **Cuphead: Don't Deal With the Devil!** built in C (`devkitARM` + `libnds`) to run natively on **Nintendo DS Lite** hardware (4 MB RAM, 60 FPS).

*Developed by BabyJimbo.*

---

## Downloads

Download the latest `.nds` build from the **[Releases](https://github.com/BabyJimbo00/Cuphead-DS-Lite/releases)** tab.

### How to Play
- **Real Nintendo DS / DS Lite (Primary Target):** Copy the `.nds` file to your flashcart microSD and launch it directly via Wood R4, YSMenu, TWiLight Menu++, or older flashcart kernels with DLDI (automatic NitroFS SD fallback included). Saves to `fat:/cuphead.sav`.
- **Nintendo DSi & Nintendo 3DS (TWiLight Menu++):** Copy the `.nds` file to your SD card and launch it via **TWiLight Menu++**. Saves automatically to `sd:/cuphead.sav` (or `fat:/cuphead.sav` if forced to DS mode).
- **Emulators:** Tested on **DeSmuME** and **melonDS**.

---

## Current Features (V1.1 — Hotfix)

- **Latest Hotfix (DSi / 3DS / DS):**
  - **Fixed `.sav` saving & loading on Nintendo DSi and Nintendo 3DS (TWiLight Menu++):** Automatically detects `sd:/` on DSi/3DS SD cards and `fat:/` on DS/DS Lite flashcarts, eliminating duplicate FAT initialization while keeping full **Nintendo DS / DS Lite** compatibility.
  - **Old flashcart kernel compatibility:** Automatic NitroFS SD fallback when a flashcart kernel does not pass `argv[0]`.
  - **Clean exit handling on DSi/3DS:** Cleanly stops audio, music streaming, and DMA when exiting back to the menu.
- **Inkwell Isle I (Complete):**
  - All 5 bosses (**The Root Pack**, **Goopy Le Grande**, **Ribby & Croaks**, **Hilda Berg**, **Cagney Carnation**) across **Simple**, **Regular**, and **Expert** difficulties.
  - Both Run & Gun stages (**Forest Follies**, **Treetop Trouble**) with coins and **Pacifist (P)** rank.
  - **Mausoleum I** + Super Art I, **Elder Kettle's House**, **Tutorial**, **Aeroplane Tutorial**, **Porkrind's Emporium**, and **King Dice's Die House**.
  - Playable **Cuphead** & **Mugman**, full Overworld with NPCs, shops, achievements, multi-slot save (`cuphead.sav`), grades up to **S / P**.
- **Inkwell Isle II:** Currently in active development.

---

## Controls (Nintendo DS)

| Action | Button |
|---|---|
| Move / Aim | D-Pad |
| Jump | `B` |
| Shoot | `Y` |
| Dash | `X` (or `R`) |
| EX / Super | `A` |
| Lock / Aim in place | `R` |
| Switch Weapon | `L` |
| Pause | `START` |
| Equip Menu (Overworld) | `SELECT` / `X` |
| Swap Top/Bottom Screen | `L + R + Up/Down` |

---

## Bug Reports & Contributing

- **Found a bug?** Open an issue in the **[Issues](https://github.com/BabyJimbo00/Cuphead-DS-Lite/issues)** tab using the **Bug Report** template. Please include the build version, hardware/emulator used, and steps to reproduce.
- **Want to help develop or test?** The source code is kept in a **private repository** to keep collaboration organized. Open a **Collaborator Request** issue explaining your experience (C / NDS homebrew / pixel art / testing) and we will get in touch.

---

## Legal Disclaimer

This is an **unofficial, 100% free, non-commercial fan project** created for educational and hobbyist purposes.  
**Cuphead** and all related characters, artwork, and audio are the property of **Studio MDHR Entertainment Inc.**  
This project is not affiliated with, endorsed by, or monetized in any way (no donations, no ads, no paywalls). If Studio MDHR requests removal, this repository will be taken down immediately.

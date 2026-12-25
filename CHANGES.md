# Changes from the original

## Version 1.1.0: update to VISF `v0.1.33-wip`

Version **1.1.0**, 2026-12-25. Based on VISF `v0.1.33-wip` (commit `22cf346b156fc13e710edbd44a53eeb64b3e4e7d`, 2026-12-24). The fork changes of 1.0.0 stay, and the code now has what the original changed from `v0.1.25-wip` to `v0.1.33-wip`.

### From the original, now included
- **Siren for Lucia**: a phone app with 10 dancers to book and women to invite for free. In this fork Dates has 49 women, not 50; see below. (`fappages/siren.rs`, new)
- **More than one guest**: a second guest can stay, and with two compatible guests **Spend Time** or **Quick Start** asks for **Pair**, **Trio** or **Cancel**. (`bootycall.rs`, `lib.rs`, `native_ui.rs`, `guest_fit.rs`, new)
- **54 more positions in 10 new packs**: 196 positions in 25 packs (`release/intimacy/packs/foot_*`, `pair_ff`, `threesome_*`). `public_wall/pack.json` is the newer file of the original.
- **Vocal Intensity** setting (`audio.rs`).
- **Breast and butt physics sliders** 0 to 200 in steps of 5 (`lib.rs`, `src/switches.rs`, `src/native_screen.rs`).
- **Ambient NPC Propositions**, off by default, with checks that skip mission and script-owned people (`ambient.rs`, `ambient/guard.rs`, new; `flirt.rs`, `escort.rs`).
- **Strangers** finds the game folder from the command line, `LARP_GAME_DIR`, `game-dir.txt` or `launcher-config.json` (`strangers_textures.rs`).
- **Lucia's phone** no longer gets stuck after it is closed (`phone.rs`).
- Wall alignment in `skeleton.rs`, `furniture.rs`, `pack.rs`, and guest look loading in `undress.rs`.

### How the fork changes meet the new code
- The dialog now pins the person it is about (`native_ui.rs`). Every new way in from the original pins that person the same way: the Pair/Trio guest dialog, Siren bookings, "Spend Time" and the options on a focused person.
- Before a scene every actor is checked. For a trio the second guest is now checked too (`lib.rs`). Ambient offers are checked when a person is chosen, when she starts to walk over, and when she arrives (`ambient.rs`, `flirt.rs`).
- The Pester profile the game marks as a child's was already emptied in 1.0.0. Siren's Dates list now leaves that profile out as well, so Dates has 49 women, not 50 (`fappages/siren.rs`).
- The two sides had given the same numbers to different things. The fork's options on a focused person now use text IDs `0xBEBE_5055..5058` and dialog kind 11; the original's guest dialog keeps `0xBEBE_5050..5054` and kind 10.
- The save code that changes only the lines you changed now also writes sliders and kept choices (`src/switches.rs`).
- The VISE chat photo hook moved into the shared chat opener, so Siren chats use it too (`phone.rs`).
- Fork tests were changed where the original's new function arguments or return values touched them: `adult.rs`, `after_scene.rs`, `bootycall.rs`, `car_rows.rs`, `flirt.rs`, `focus.rs`, `undress.rs`, `lib.rs`, `src/native_screen.rs`.

### What was checked
- Type check for `x86_64-pc-windows-msvc` with Rust 1.100.1 passes for the root crate, `mods/intimacy`, `loader` and `payload`, with and without the test code.
- The update was not played in the game. The `release/visf.dll` is still the 1.0.0 build: build it again on Windows from this source before you use the update. `release/SHA256SUMS.txt` lists the files of `release` as they are now.

## Version 1.0.0

Version **1.0.0**, 2026-12-22.

Version 1.0.0 was a modified version of VISF `v0.1.25-wip` (commit `0cc2b84e7786a29900968e08cdf11bfa5c71e434`, 2026-12-21). Its changes were made on **2026-12-22**. In the code, comments that start with "Fork:" mark them. The switches are off by default unless it says otherwise.

## Starting next to other mods
- VISF starts when another mod, such as Custom Radio, has already hooked the game's text function. It only stops if another copy of VISF is loaded. (`payload/src/double_load.rs`, new; `payload/src/self_bootstrap.rs`)
- The log starts when the DLL is loaded and says each step. (`payload/src/lib.rs`)
- With VISE, Pester, Fappages and Strangers are registered in its phone pages. Without VISE they work as before. (`vise_phone.rs`, new)
- `intimacy.pause_menu`: the settings page works even if other mods use the same menu. The page and its row are now called "VISF Settings". (`src/pause_entries.rs`, `src/native_screen.rs`, `src/host.rs`)
- Saving the settings only changes the lines you changed; comments, order and unknown keys stay. (`src/switches.rs`, `keybinds.rs`)
- A ready-to-use `mods.ini` is included in `release`. It turns VISF and the new options on.

## Animations
- The animation packs of VISF are included without changes, in `release/intimacy/packs`. Version 1.0.0 had the 15 packs of `v0.1.25-wip`; version 1.1.0 has the 25 packs of `v0.1.33-wip`.

## Adults only (no switch)
- One check, closed by default, before every partner, flirt, undress and scene. (`adult.rs`, new)
- The one Pester profile whose model the game marks as a child's is never shown. In this repository its texts, outfit, body data and picture are also removed.

## Fixes (no switch)
- Clothes, hair and head come back after a scene. (`undress.rs`)
- The right stick turns the camera in Game Camera too. (`stick_look.rs`, new)

## New options
- `intimacy.focus_prompts` and `intimacy.focus_direct`: options on the person you focus, by keyboard and controller, and in a parked car. While an option is on screen, what its key or button does in the game is held back. After a scene in the seats both sit in them again. (`focus.rs`, `car_rows.rs`, `after_scene.rs`, new; `prompt.rs`)
- `intimacy.flirt_hold`: the person stands still during the talk. (`flirt.rs`)
- `intimacy.street_follow`: direct orders for people met on the street. (`street_follow.rs`, new)
- `intimacy.scene_prompts` and `intimacy.scene_panel`: the controls on screen during a scene, with your own keys or buttons. (`scene_prompts.rs`, `scene_panel.rs`, new)
- `intimacy.modal_names`: the person's name in the partner dialog. (`native_ui.rs`)
- `intimacy.pester_photos`: pictures and icons through VISE, without changing game files. (`photos.rs`, new)
- `intimacy.scene_refill`: health and special ability after a scene. (`after_scene.rs`)
- New keys, all of which can be changed: E, C and Shift on a focused person, Numpad `.` to fold the panel, and three controller buttons. (`keybinds.rs`, `gamepad.rs`)

## Tests
- A simulated game in memory and a simulated pause menu. (`sim.rs`, `payload/src/pause_menu_tests.rs`, new)

Smaller edits to connect all this are in `lib.rs`, `rva.rs`, `mandy_sink.rs`, `bootycall.rs`, `escort.rs`, `strip_club.rs`, `furniture.rs`, `fappages.rs`, `pester.rs`, `phone.rs`, `dualsense.rs`, `Cargo.toml` (all in `mods/intimacy`) and `payload/src/larp_loader.rs`. `loader` is unchanged.

Files without a folder above are in `mods/intimacy/src`. Prices and odds are the original's.

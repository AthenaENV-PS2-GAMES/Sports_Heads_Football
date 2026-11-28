# Sports Heads Football - PS2 / AthenaENV

A PlayStation 2 port of Sports Heads Football, rebuilt from the original Flash game. The ELF runs JavaScript on AthenaENV; the art and audio come from the original SWF and the physics run on the native Box2D module.

The original SWF is not part of this repository.

## Running

Run `athena.elf` with `main.js`, `athena.ini`, `game` and `assets` kept together. On PCSX2, enable HostFS to run the folder directly. `dist/` holds the disc image (`BREW_000.02.Sports Heads Football.iso`) and its OPL art (`dist/ART`): copy the ISO to `DVD/` and the art to `ART/` on the OPL drive.

## Controls

| Action | DualShock 2 |
|---|---|
| Move | D-pad / left stick |
| Jump | X / up |
| Kick | Square / R1 |
| Confirm / start | X / START |
| Pause / resume | START |
| Back / quit while paused | Circle |
| Change head on the selection screen | L1 / R1 |
| Achievements from the opponent selection | Triangle |
| Music / sound effects | L1 / R1 in the menu, L2 / R2 on other screens |
| Leave the match for the selection screen | SELECT |

## Gameplay

- The game opens with the original Mousebreaker intro animation (about 7 seconds, played as an MPEG-2 video; X or START skips it), then shows the instructions screen. X or START opens the menu.
- In single player the player stands on the right. In two-player mode P1 is on the left and P2 on the right; each pad picks its own head with left/right and P1 confirms. Disconnecting a pad during a match pauses it.
- There are ten opponents and fields with sequential unlocking, AI, odd-numbered 60-second matches with sudden death, even-numbered matches played to seven goals, 18 power-ups and 17 achievements.
- The menus, level selection, achievements page and match cards use the art from the SWF. The control hints were adapted to the DualShock 2.
- The clock keeps the original's quirk: one second is 40 updates, although the SWF declares 30 FPS. A match runs three physics steps of 1/96 s per update.
- The original ads, external links and online leaderboards were left out.

## Saving

Progress, results and achievements are stored in `mc0:/SPORTSHEADS` when a memory card is in slot 1. The game works without a card. "New Game" restarts the current campaign.

The memory card icon is the default head (head 1) extruded into a 3D slab, using the sprite as its texture.

## Binary

`athena.elf` is built from AthenaENV with these modules: `box2d`, `archive`, `video`, `cdrom`, `usbmass`, `graphics`, `color`, `draw`, `thread`, `font`, `gamepad`, `image`, `imagelist`, `mutex`, `iop`, `loop`, `memcard`, `screen`, `sound`, `system` and `timer`.

## Project layout

| Path | Contents |
|---|---|
| `main.js` | Entry point |
| `game/` | Game code: runtime and rendering, rules, physics, levels, achievements, save data, sprite atlas map |
| `assets/` | Textures (`textures.zip`, `atlas/`, `flash/`), intro video, audio, font and the memory card icon |
| `dist/` | Disc image and OPL art |

## Credits and license

Original game: Sports Heads Football by Mousebreaker / kChamp. Music credited in the SWF to Hades. The art, music and sound effects belong to their original authors; this is a non-profit fan port.

The source code in this repository is released under the MIT License (see [LICENSE](LICENSE)). The original game's assets, the font, and AthenaENV are not covered by it; see [NOTICE](NOTICE) for the full attribution and for the terms that apply to each.

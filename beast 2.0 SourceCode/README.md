# Gears of War 3 — Beast 2.0 (Source Code & Modding Toolkit)
**by A Witty Senpai** — *Sharing is caring! Feel free to learn from, inspect, and build on these scripts.*

Complete source code, configuration overrides, UE3 bytecode patchers, Scaleform GFx AS2 patchers, and Xbox 360 LZX package tools used to build the final **Beast 2.0** (`BeastModeElite`) release for Gears of War 3 (COGBox), with full Online Co-op & LAN client/host parity.

## Folder Layout
- `mod.ini` — COGBox mod manifest (`name = Beast 2.0`, `version = 2.0`, `side = everyone`).
- `config/beast_elite.ini` — Coalesced INI overrides for:
  - `[Engine.PackagesToFullyLoadForDLC]` preloading all 6 Beast packages (`GEARGAMEHORDE`, `HORDESET_Queen`, `HORDESET_Savage`, `HORDESET_LambentWithZerker`, `RAAM_Beast`, `PalaceGuard_Beast`) across all 25 base + DLC/TU MP maps plus `GameType_PostLoadClass`, using case-unique `+Package=` entries so COGBox's `Coalesced_INT.bin` merger does not deduplicate packages off maps #2–#25.
  - Roster entries, prices (`$75–$6000`), tier unlocks (`1500 / 4000 / 7500`), weapon tuning, bot difficulty/combat distances, Lambent Zerker `9000` HP across `PhaseInfoDefaults[0..4]`, and 1-only meatshield-stolen grenades (Incendiary/Frag/Smoke).
- `tools/`
  - `patch_gearstart_menu.py` — Patches `GearStart.xxx` (native `BEAST > PRIVATE` 7-row menu + Pregame Lobby `BEAST 2.0` / `BEAST` map card).
  - `patch_siege_ui.py` — Patches `GEARGAMESIEGE_SF.xxx` (5x4 character grid, 11 custom 64x64 Xbox 360 XG-tiled DXT5 portraits, `SiegeCharListItem.draw()` blank-slot fix for Standard Beast) and invokes `patch_beast_bots.py`.
  - `patch_beast_bots.py` — Injects/patches UE3 UnrealScript bytecode in `GEARGAMESIEGE_SF.xxx` (mode-locked rosters, retail individual `PRI.Score` tier unlocks, online `DrawHUD` refresh gating + `OpenScreen` `UpdateCharList()`, allied AI bots with dynamic `Min(BotCount, 5 - Humans)` slot clamping, max-`1` giant boss bot cap for `Berserker` / `Lambent Zerker`, Mercy Boomer unstuck, AI Serapede steering, ally meatshield protection, `bAlwaysAllowAwards = true` for Solo/Private Beast ribbons, Lambent Berserker mutation HUD).
  - `patch_gameplay_fixes.py` — Patches `GEARGAMEHORDE_SF.xxx`, `HORDESET_LambentWithZerker_SF.xxx` (Polyp, Former, Lambent Drone dive roll, Lambent Zerker `9000` HP + `50%` DR + `600` max dmg/hit cap + `901` auto-mutation threshold + manual RMB/LT mutation), `RAAM_Beast_SF.xxx`, and `PalaceGuard_Beast_SF.xxx`.
  - `patch_polyp_spit_damage.py` — Re-applies Polyp spit projectile damage balance (`200.0 -> 65.0`) on `HORDESET_LambentWithZerker_SF.xxx`.
  - `patch_raam_balance.py` — Patches `RAAM_Beast_SF.xxx` (General RAAM 2-life cycle: 1 solo-safe Kryll self-revive -> Blade-Only Rage, hit-reaction/flinch immunity, `ShouldPreventTargeting` disables RMB Kryll aim in Blade-Only Rage).
  - `patch_horde_ribbons.py` — Sets `bAlwaysAllowAwards = true` on `Default__GearGameHorde` in `GEARGAMEHORDE_SF.xxx` (Solo/Private Horde ribbons).
  - `deploy_v1.ps1` — Copies built `mod_src/BeastModeElite/` into COGBox's mod folder (pass `-CogBoxMods "D:\...\COGBox\Gears3\mods\Beast"`).
  - Reverse-engineering / packing utilities: `ue3_lzx.cs`, `repack_siege_lzx.py`, `dump_gfx_as2.py`, `inspect_gfx_tiles.py`, `inspect_upk.py`, `extract_uc.py`, `unpack_coalesced.py`.

## Rebuild Order
Requires Python 3 and clean uncompressed Gears of War 3 TU6 Xbox 360 packages in `build/uncompressed/`:
1. `python tools/patch_gameplay_fixes.py` *(run first — base package rebuild)*
2. `python tools/patch_polyp_spit_damage.py` *(must run after `patch_gameplay_fixes.py`)*
3. `python tools/patch_horde_ribbons.py` *(must run after `patch_gameplay_fixes.py`)*
4. `python tools/patch_raam_balance.py` *(must run after `patch_gameplay_fixes.py`)*
5. `python tools/patch_gearstart_menu.py`
6. `python tools/patch_siege_ui.py` *(automatically runs `tools/patch_beast_bots.py`)*
7. `powershell -ExecutionPolicy Bypass -File tools/deploy_v1.ps1 -CogBoxMods "<path-to-COGBox>\Gears3\mods\Beast"`

## Notes for Fellow Modders
- **Never overlay startup-hashed packages** (`GearGame.xxx`, `Engine.xxx`, `Core.xxx`, `Startup.xxx`) in COGBox.
- **Keep `DependsMap` offset at `0`** when appending new exports inside `TotalHeaderSize` so existing offsets stay unshifted.
- **Both host and client must install the exact same Beast 2.0 zip** so COGBox co-op/System Link mod fingerprints match.
- **Known COGBox emulator issue (outside mod scope):** Mid-match Join-in-Progress in `gow3.exe` (Dec 10 2026 build) can stall the host main thread for ~16 s inside `CogboxPrivateMatchAllowLogin` → `RestorePrivateMatchChanges` → `VirtualQuery`; invite dropped players from the **lobby** instead.

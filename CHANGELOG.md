# Changelog

All notable changes to this project will be documented in this file.

## [1.8-26.4] - 2026-12-09

### Changed
- **Minecraft 26.4** — the mod now targets Minecraft 26.4 (Fabric API `0.169.2+26.4`, NeoForge `26.4.0.0-beta`). No gameplay changes.
- Ported to the 26.4 command rework: command arguments and tab suggestions use vanilla `StringArgument`/`IntegerArgument`, `SuggestLiteralString` and a `PermissionProviderCheck` (26.4 rejects plain Brigadier arguments, lambda suggestions and lambda permission predicates at startup), the per-world GameRules use the new `BooleanArgument`/`IntegerArgument` types, and the config screen detects the server command through the client's `SuggestionBox`.
- Minimum Minecraft version raised to 26.4 on both loaders; 26.3 players keep using 1.7-26.3.

### Release
- Releases are also attached to GitHub Releases with a `SHA256SUMS.txt`, and each platform (GitHub, CurseForge, Modrinth) now publishes independently, so one failing upload no longer blocks the others.

### Technical
- Gradle 9.8.2, Fabric Loom 1.19, Fabric Loader 0.20.1.

## [1.7-26.3] - 2026-11-23

### New Features
- **Per-world GameRules** — added five native `nocroptrample:*` GameRules (`prevent_empty_trampling`, `prevent_player_trampling`, `prevent_mob_trampling`, `min_feather_falling_level`, `max_safe_fall_distance`) saved per world in `level.dat`, while `config/nocroptrample.json` stores defaults for new worlds and `/nocroptrample reload`.
- **Same-session Create World seeding** — editing defaults on the Title Screen immediately seeds newly opened `CreateWorldScreen` worlds via `CreateWorldDefaultsHelper` without needing a restart.
- **Survival balance options** — added `minFeatherFallingLevel` (`0–4`) and integer `maxSafeFallDistance` (`0–100` blocks, `0` = unlimited, with `15/16` farmland depth tolerance).
- **Mounted player support** — entities with a controlling player (`entity.getControllingPassenger() instanceof Player`) now follow player rules, including the Feather Falling check.
- **Datapack tags** — added `#nocroptrample:protected_crops` (includes `minecraft:torchflower` by default), `#nocroptrample:trample_exempt_entities`, and `#nocroptrample:always_trample_entities`.
- **Optional config sync & localized Config Screen** — added optional one-way S2C `nocroptrample:sync_config` payload (read-only live view on multiplayer servers, notice on legacy/unmodded servers) and localized all UI + GameRule entries across 10 languages (`en_us`, `tr_tr`, `de_de`, `es_es`, `fr_fr`, `pt_br`, `ru_ru`, `zh_cn`, `ja_jp`, `ko_kr`).

### Improvements & Bug Fixes
- **Command upgrades** — added `/nocroptrample featherfalling [0-4]`, `/nocroptrample falldistance [0-100]`, `/nocroptrample reset`, clickable toggle/step controls for player OPs in `/nocroptrample status`, `Permissions.COMMANDS_GAMEMASTER` gating, prefix-filtered tab suggestions via `SharedSuggestionProvider`, and non-destructive `/nocroptrample reload` when JSON fails to parse.
- **Config safety & atomic writes** — guarded `ModConfig` with `IO_LOCK`, volatile snapshots, atomic temp-file swap moves, no-op write skipping, overflow-safe `Math.clamp(long, int, int)`, and safe handling of malformed/non-numeric fall distance strings.
- **UI & slider polish** — fixed `FallDistanceSlider` writing on every drag pixel (now commits on release, blur/confirm, or screen close; supports `0–100` with keyboard `±1` arrow stepping), prevented keyboard-edited slider resets from restoring stale values, added async singleplayer GameRule sync without render-thread races, and compacted small-viewport layouts.
- **Networking hardening** — fixed an NPE inside Fabric `ClientboundPlayChannelEvents.REGISTER` by replying via `PacketSender#sendPacket`, coalesced multi-rule updates to one broadcast per server tick (`END_SERVER_TICK` / `ServerTickEvent.Post`), and added session-generation guards + proxy reconfiguration clearing on clients.

### Technical
- Short-circuited hot-path checks in `TrampleRules#shouldPreventTrampling` to skip block/crop and enchantment lookups when earlier conditions decide the outcome.
- Expanded `TrampleRulesTest` and `ResourcesValidationTest` covering tags, language key/placeholder parity across all 10 locales, integer overflow, malformed reload preservation, no-op save skipping, and atomic writes.

## [1.6-26.3] - 2026-09-16

### New Features
- **NeoForge support** — the mod now builds for both Fabric and NeoForge from one repository. NeoForge uses the native `BlockEvent.FarmlandTrampleEvent` instead of a mixin, so it isn't affected by Mojang renaming `FarmlandBlock`'s internal methods.

### Bug Fixes
- **Fixed the FarmlandBlock mixin failing to apply on Minecraft 26.3** — Mojang renamed the static `turnToDirt` method to an instance method `turnToBaseBlock`; the mixin target is updated accordingly. This affected only the Fabric build.
- **Fixed a corrupted config file crashing mod initialization** — malformed JSON in `nocroptrample.json` threw an uncaught `JsonSyntaxException`; it's now caught and the mod falls back to default settings instead.
- **Fixed modded crops not recognized as planted** — farmland below a block tagged `minecraft:crops` (but not extending the vanilla `CropBlock`/`StemBlock`/`AttachedStemBlock` classes) was misclassified as empty and governed by the wrong config option.

### Technical
- Ported to Minecraft 26.3, Fabric Loader 0.19.5, Fabric API 0.160.5+26.3, Mod Menu 21.0.0-beta.1.
- Restructured into `common`/`fabric`/`neoforge` Gradle subprojects — shared logic (config, commands, the trampling decision, the config screen) lives in `common`; each platform keeps only its own entrypoint and event/mixin glue.
- Wired up the mod icon in `fabric.mod.json` and `neoforge.mods.toml` — the file existed in the jar but was never referenced by either.

## [1.5-26.2] - 2026-06-22

### Bug Fixes
- **Fixed `/nocroptrample status` displaying wrong value for "Empty" row** — The status output was showing the player-trampling flag for the empty-farmland row; it now correctly shows `preventEmptyTrampling`.
- **Fixed `/nocroptrample empty` (no argument) displaying wrong label and value** — The command was rendering "Player trampling prevention" with the player flag instead of "Empty farmland trampling prevention" with the empty flag.
- **Fixed `preventEmptyTrampling` having no effect when player and mob prevention are both disabled** — The flag now independently cancels trampling on empty farmland regardless of the player/mob settings.
- **Fixed `AttachedStemBlock` (grown pumpkin/melon stem) not recognized as a crop** — Farmland beneath a fruit-bearing stem was incorrectly treated as empty; `AttachedStemBlock` is now included in the crop check.
- **Fixed OP level check ignoring `REQUIRED_OP_LEVEL`** — Permission gating now uses `LevelBasedPermissionSet` to properly enforce level 2 (Gamemaster); previously any OP regardless of level could use admin commands.
- **Fixed potential config default mismatch on upgrade** — GSON now uses an `InstanceCreator` for `ConfigData`, ensuring field initializers (all default to `true`) run even when loading a config file that predates a field.

## [1.4-26.2] - 2026-06-22

### Bug Fixes
- **Fixed `preventEmptyTrampling` not persisting across restarts** — `save()` was missing the assignment of `preventEmptyTrampling` to `ConfigData`; the field defaulted to `true` on every save, silently discarding the user's setting.

## [1.3-26.2] - 2026-06-21

### Technical
- **Ported to Minecraft 26.2** — Bumped `minecraft_version` to `26.2`, `loader_version` to `0.19.3`, `loom_version` to `1.17-SNAPSHOT`, `fabric_api_version` to `0.152.2+26.2`.
- **Gradle wrapper upgraded to 9.5.0** — Required by Fabric Loom 1.17 which mandates `org.gradle.plugin.api-version` 9.5.0.
- **`Minecraft#setScreen` renamed to `Minecraft#setScreenAndShow`** — Updated `ModMenuIntegration#onClose` accordingly.
- **Mod Menu bumped to 20.0.0-beta.1** — `18.0.0-alpha.8` called `I18n#exists(String)` which was removed in 26.2, causing a `NoSuchMethodError` crash on the title screen.

## [1.2.1] - 2026-04-06

### Technical
- **Minecraft 26.1 Compatibility Fix** — Updated the Mod Menu config screen API to support the new `GuiGraphicsExtractor` and `extractRenderState` systems. This fixes compilation errors where `GuiGraphics` and `render` were no longer available.

## [1.2.0] - 2026-03-17

### New Features
- **Empty Farmland Protection** — Added a new option to prevent trampling on unplanted farmland. When enabled, walking over empty farmland (with no crops or stems above) won't turn it back to dirt. Configurable via Mod Menu or the `/nocroptrample empty [on|off]` command.
- **Stem Block Detection** — Pumpkin and melon stems are now recognized as planted crops, so farmland with stems is no longer considered "empty."

### Bug Fixes
- **Fixed empty trampling toggle button** — The Mod Menu button for "Empty Trampling" was incorrectly toggling the player trampling setting instead of the empty trampling setting.
- **Fixed Mod Menu button layout** — Buttons are now properly spaced and arranged in the config screen.

### Technical
- Added `/nocroptrample empty [on|off]` subcommand
- Added `StateName` enum for cleaner command state handling
- Config file now includes `preventEmptyTrampling` option (defaults to enabled)

### Credits
- Thanks to **VacantTarnished** for contributing the empty farmland trampling prevention feature!

## [1.0.0] - 2025-12-19

### Added
- Initial release for Fabric 1.21+
- Player trampling prevention (configurable)
- Mob trampling prevention (configurable)
- In-game commands: `/nocroptrample`
  - `status` - View current settings
  - `player <on|off>` - Toggle player trampling
  - `mob <on|off>` - Toggle mob trampling
  - `reload` - Reload config from file
- ModMenu integration with GUI config screen
- JSON configuration file (`config/nocroptrample.json`)
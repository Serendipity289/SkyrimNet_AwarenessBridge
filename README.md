# SkyrimNet Awareness Bridge

Start-game-enabled quest with a player alias so it reboots after save load.  
No world objects. No Creation Kit required. Does not install OStimNet.

Current pack: **1.2.0** (ESP filename is still `SkyrimNet_AwarenessBridge.esp`).

Install this folder as a Vortex/MO2 mod (`ESP` + `Scripts\*.pex` + `SKSE\Plugins\SkyrimNet\external`) and Deploy.  
Enable `SkyrimNet_AwarenessBridge.esp` after `SkyrimNet.esp` and `OStim.esp`.

## Requirements

Tested on Skyrim Special Edition **1.6.1170**.

### Required

| Mod | Why |
| --- | --- |
| [SKSE64](https://skse.silverlock.org/) matching the game version | Papyrus plugin load |
| [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444) | SKSE plugin common requirement |
| [powerofthree's Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854) | Followers, swim/underwater/in-water, active animation names |
| [SkyrimNet](https://github.com/FatelessAI/SkyrimNet-GamePlugin/releases) **0.25+ / 0.30+ (latest)** | External plugin layer (`external/`), YAML actions, `RegisterDecorator`, `RegisterPersistentEvent`, `RegisterShortLivedEvent`, `DirectNarration` |

### Optional

These are looked up at runtime. Missing them only drops that one fact.

| Mod | Extra fact |
| --- | --- |
| [OStim Standalone](https://www.nexusmods.com/skyrimspecialedition/mods/98163) **7.3.4+** | Nearby OStim scene start/end, actor list, scene name/tags/actions |
| [OTracker - Thread Actors Recordkeeping](https://www.nexusmods.com/skyrimspecialedition/mods/108264) **2.0.1+** & [PapyrusUtil SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048) | Actor-list fallback on OStim thread end |
| [Loki's Wade in Water](https://www.nexusmods.com/skyrimspecialedition/mods/42854) or [Wade in Water Redone](https://www.nexusmods.com/skyrimspecialedition/mods/71418) | Extra wading check (`0xD65`) |
| [Dynamic Looting and Harvesting Animations](https://www.nexusmods.com/skyrimspecialedition/mods/114547) | Player looting (`LootingAnimations.esp` / `LA_AnimTrigger`) |
| [EVG CLAMBER - Slope Animations](https://www.nexusmods.com/skyrimspecialedition/mods/114753) | Steep terrain facts |
| [SeverActions](https://github.com/Severause/SeverActions) **4.9.x+** | Fully compatible; companion follow-guard recognizes SeverActions 4.9 action names (`WaitForPlayerHere`, `StopFollowing`, `ResumeFollowing`, `TagAlong`, `SitOrLayDown`, etc.) |
| Extra OStim animation packs | Richer scene names/tags for mood lines |

Load order for the ESPs (when optional mods are present): `SkyrimNet.esp`, then `OStim.esp`, then `OTracker.esp`, then `SkyrimNet_AwarenessBridge.esp`.

Not required: SkyUI, OStimNet, CHIM, a sequences pack.

## What changed in 1.2.0 (Latest SkyrimNet + SeverActions 4.9.x compatibility)

- **Native YAML actions (`actions/bundle_up.yaml`, `actions/unbundle.yaml`)**: Migrated `Bundle_Up` and `Unbundle` out of legacy Papyrus `RegisterAction` calls into SkyrimNet's external plugin `actions/` root (matching SeverActions' pattern), gated by built-in decorators (`is_plugin_loaded`, `is_player`, `is_in_combat`) and custom decorators (`ab_can_bundle_up`, `ab_can_unbundle`) so they show up cleanly in the SkyrimNet Dashboard Content Library.
- **SkyrimNet 0.30 prompt-caching & render-mode safety**: `0751_awareness_reaction.prompt` is now guarded by `render_mode == "full"`, `is_plugin_loaded`, and `not is_player(npc.UUID)` so it never leaks into `thoughts`, `transform`, or `book` prompts.
- **One-shot reaction expiry & JSON escaping**: `ReactionJson` now consumes reactions once spoken, expires unread reactions after 25s, and escapes quotes/backslashes in actor or location names.
- **SeverActions 4.9.x & SkyrimNet companion guard**: Protects following/mounted companions against both SkyrimNet built-ins (`WaitHere`, `StopAccompanying`, `AccompanyTarget`) and SeverActions 4.9 actions (`WaitForPlayerHere`, `StopFollowing`, `ResumeFollowing`, `TagAlong`, `Companionship`, `DismissFollower`, `FollowerLeaves`, `SitOrLayDown`).
- **Updated external manifest & recompiled `.pex`**: Updated `manifest.json` metadata (`mods`, `tags`, `icon`, `version: 1.2.0`) and recompiled all `.pex` scripts against the latest `FatelessAI/SkyrimNet-GamePlugin` `SkyrimNetApi.psc`.

## What it sends to SkyrimNet

Uses `RegisterPersistentEvent` for history and `RegisterShortLivedEvent` for live scene context.

### OStim, nearby only (same cell or within 5000 units)

- Start/end nearby line, plus one personal line per involved NPC
- Mood comes from the playing scene name/tags/actions (kiss, embrace, cuddle, dance, tender, heated). Default is a private/intimate moment
- Location is appended when the cell has a name, for example `at The Bannered Mare`. Otherwise `nearby`
- End is `ostim_thread_end` only. OTracker is used to recover the actor list when loaded

### Player and followers, checked every 10 seconds

Engine facts (the same ones that fire the animation packs):

- Swimming: `IsSwimming` / underwater
- Wading: in water, not swimming (Wade In Water / EVG wade)
- Injured / exhausted / clutching their head: EVG health/stamina/magicka thresholds
- Cold / shield-in-rain: EVG weather facts
- Looting: LootingAnimations `LA_AnimTrigger` (player)
- Hug / eat / dance / cheer from active animation names  
  e.g. `Lydia and the Dragonborn are hugging.`  
  OStim scenes are not also reported as hugs
- Steep terrain (EVG Clamber): climbing / scrambling down a steep slope

### YAML actions NPCs may choose

- `Bundle_Up` (`actions/bundle_up.yaml`): when outdoors in cold/snow weather, equip one non-torso warmth piece
- `Unbundle` (`actions/unbundle.yaml`): when indoors or out of snow, take off the piece `Bundle_Up` put on

### Unprompted reaction (comment you can hear)

On each confirmed start (not every 10s of the same swim):

- Nearest follower who is not in the OStim scene gets a one-shot speaking turn via `DirectNarration("", speaker, player)`
- Followers keep following (this plugin does not issue Wait / Sit / Follow)
- Same fact will not fire again for 45 seconds
- OStim participants still get Event lines. They do not get this extra speaking turn. Observers may.

Does not command NPCs into OStim. No LLM scene control.

## After updating

Replace the old mod files in Vortex/MO2, Deploy, and check **Plugins > Installed Plugins** in the SkyrimNet dashboard to confirm **SkyrimNet Awareness Bridge 1.2.0** appears with an **External** badge and no warnings.

If Events stay empty on an existing save, open the console once:

```
startquest SkyrimNet_AwarenessBridgeQuest
```

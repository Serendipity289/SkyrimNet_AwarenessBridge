SkyrimNet Awareness Bridge 1.2.0
================================
Start-game-enabled quest with a player alias so it reboots after save load.
No world objects. No Creation Kit required. Does not install OStimNet.

Install this folder as a Vortex/MO2 mod (ESP + Scripts + SKSE\Plugins\SkyrimNet\external) with Replace, then Deploy.
Enable SkyrimNet_AwarenessBridge.esp after SkyrimNet.esp (and OStim.esp / OTracker.esp if installed).

Required (tested Skyrim SE 1.6.1170)
  - SKSE64 matching the game version
  - Address Library for SKSE Plugins (Nexus 32444)
  - powerofthree's Papyrus Extender (Nexus 22854)
  - SkyrimNet 0.25+ / 0.30+ (github.com/FatelessAI/SkyrimNet-GamePlugin)

Optional (missing only drops that fact)
  - OStim Standalone 7.3.4+ (Nexus 98163)
  - OTracker 2.0.1+ (Nexus 108264) & PapyrusUtil SE (Nexus 13048)
  - Loki's Wade in Water (Nexus 42854) or Wade in Water Redone (Nexus 71418)
  - Dynamic Looting and Harvesting Animations (Nexus 114547)
  - EVG CLAMBER - Slope Animations (Nexus 114753; steep terrain facts)
  - Extra OStim animation packs (richer mood names/tags)
  - SeverActions 4.9.x+ (github.com/Severause/SeverActions)

Not required: SkyUI, OStimNet, CHIM, a sequences pack.

What changed in 1.2.0
  - Migrated Bundle_Up and Unbundle to native SkyrimNet YAML actions under
    SKSE\Plugins\SkyrimNet\external\awarenessbridge.ranker\actions\
    gated by built-in + custom decorators (ab_can_bundle_up, ab_can_unbundle).
  - Added render_mode == "full", is_plugin_loaded, and not is_player guards to
    0751_awareness_reaction.prompt for SkyrimNet 0.30 prompt caching & thoughts/transform modes.
  - ReactionJson now consumes reactions once read, expires unread reactions after 25s,
    and JSON-escapes quotes/backslashes.
  - Updated companion keep-follow protection for SeverActions 4.9.x action names
    (WaitForPlayerHere, StopFollowing, ResumeFollowing, TagAlong, Companionship,
    DismissFollower, FollowerLeaves, SitOrLayDown) alongside SkyrimNet built-ins.
  - Recompiled all .pex scripts against latest FatelessAI/SkyrimNet-GamePlugin SkyrimNetApi.psc.

After updating, verify "SkyrimNet Awareness Bridge (1.2.0)" under Installed Plugins
in the SkyrimNet dashboard. If Events stay empty on an existing save, run once in console:
  startquest SkyrimNet_AwarenessBridgeQuest

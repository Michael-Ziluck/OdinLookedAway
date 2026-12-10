# Changelog

## 1.0.1 - 2026-12-09

- Fix world loading on Valheim 1.0.32 by using the current ZDOExtraData.GetData API.
- Copy live record views before cleanup so removing markers cannot skip entries as storage compacts.
- Support item-save format 110, including serialized inventories and item stands outside loaded areas.
- Check payload cleanup against the installed game's own item/inventory serializer and loader.
- Refresh the game-reference cache used by GitHub builds.

Automated checks passed against Valheim 1.0.32. Live gameplay and achievement regression tests have not been repeated for this version.

## 1.0.0 - 2026-10-06

- Reject linked save or backup paths before copying and include hidden save files.
- Use Valheim's hash function for serialized item keys and cooking slots.
- Share inventory flag clearing and remove an unused entry point.
- Separate packed and legacy payload readers without changing accepted formats or error handling.
- Add tests for supported item keys, truncated payloads, and incoming inventory items.

- Override the current cheat-bypass getter and achievement eligibility gate.
- Suppress audited item, drop, and character cheat-field writes, including damage-based item marking.
- Clean loaded inventories, serialized item/container data, entity markers, and production queues at storage, load, save, and network boundaries.
- Preserve cheat-command execution without repeated confirmation; prevent new cheat-counter increments and clear the character cheat flag.
- Remove the achievement disqualification warning while preserving achievement objectives, statistics, and difficulty requirements.
- Include reproducible builds, offline checks, automated GitHub/Thunderstore/Hexium releases, and save-aware deployment/rollback tools.

In-game verification, including achievement behavior, passed according to the maintainer's testing.

# Night Shift Salvage

Unreal Engine 5.8 game. The player pilots a small sub into dark shipwrecks, grabs salvage before oxygen runs out, sells it, and buys upgrades.

**Status: choosing the first wreck's layout.** Once the user picks one, block it out with simple shapes only. Don't build anything beyond what the user asks for.

Full design: `docs/DESIGN.md`. Read it before working on gameplay. If a rule changes, update both files together.

## Confirmed
- Core loop: dock, dive, grab salvage, escape, sell, upgrade.
- Oxygen is the time limit on every dive.
- Wrecks are dark. Darkness is part of the challenge.
- First person, always.
- Controls: arrow keys tilt the nose up/down and turn left/right; left click forward; right click backward; Space straight up; Ctrl straight down. Space and Ctrl ignore the sub's tilt.
- Look: deep teal, murky water with weathered wrecks and a thin instrument-style HUD (see `docs/DESIGN.md`).

## Proposed (defaults until the user says otherwise)
- Oxygen is the only survival resource. No health bar; hard collisions cost oxygen.
- Zero oxygen ends the dive and loses that dive's cargo. Money and upgrades are always kept.
- Diving is free, so the player can never get stuck without money.
- Cargo space is limited by slots, and the best salvage is furthest from the exit.
- Four upgrades: oxygen tank, cargo hold, headlight, hull. Hull unlocks deeper wrecks.
- Hold E to grab salvage. The sub leans slightly in turns but has no manual roll.
- Three hand-built wrecks with salvage re-rolled from placed spawn points.
- Autosave at the dock only.
- PC with gamepad support.

Check `docs/DESIGN.md` for open questions, and ask before building something that depends on one.

## Scope
- Build Milestone 1 first: one grey-box wreck with the basic loop. Prove it's fun before adding content or final art.
- Don't add multiplayer, enemies, procedural wrecks, crafting, diver-on-foot play or water simulation unless asked.

## Working rules
- Keep tunable numbers (oxygen, prices, slots, speeds) in data assets or tables, never hardcoded.
- Set up Git LFS for `.uasset` and `.umap` before committing any Unreal content.
- Don't commit `Binaries/`, `Intermediate/`, `Saved/` or `DerivedDataCache/`.
- Check 5.8 documentation or engine source when unsure of an API. Don't assume older-version behaviour.
- Say plainly when something hasn't been compiled or playtested.

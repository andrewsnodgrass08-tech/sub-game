# Night Shift Salvage: Design Doc

Status: draft, nothing built yet. Engine: Unreal Engine 5.8.

Items marked **(proposed)** are suggestions to confirm or change. All numbers are starting points for playtesting.

## Pitch

You work the night shift as a salvage pilot. Take a small sub into a dark shipwreck, grab what you can, and get out before the oxygen runs out. Sell the haul, upgrade the sub, go deeper.

The feeling we want is **"one more item, then I'll leave."** Every feature should make that decision more tempting or more tense.

## Core loop

1. **Dock:** pick a wreck, buy upgrades.
2. **Dive:** pilot into the wreck. Oxygen starts draining.
3. **Grab:** find salvage and load it into limited cargo space.
4. **Escape:** get back to the exit before oxygen hits zero.
5. **Sell:** cargo becomes money. Return to step 1.

Target dive length: 3 to 5 minutes. **(proposed)**

## Rules

### Oxygen
- Oxygen is the dive timer and the only survival resource. There is no separate health bar. **(proposed)**
- It drains steadily throughout the dive. Hard collisions knock off an extra chunk. **(proposed)**
- Warnings at 50%, 25% and 10%, through both sound and cockpit lighting.
- Starting tank: 180 seconds. Hard collision: -10 seconds.

### Failure
- At zero oxygen the dive ends and all cargo from that dive is lost. Money and upgrades are kept. **(proposed)**
- Diving is always free, so a player can never be too broke to continue. **(proposed)**

### Sub
- First-person cockpit view.
- Controls are listed below. The sub drifts slightly when you let go. **(drift proposed)**
- Weighty but responsive. Tight spaces should be the challenge, not the controls.
- The headlight is always available and costs nothing to use. **(proposed)**

### Controls

| Input | Action |
|---|---|
| Up / Down arrows | Tilt the nose up / down |
| Left / Right arrows | Turn left / right, leaning slightly into the turn **(lean proposed)** |
| Left click (hold) | Move forward, the way the nose points |
| Right click (hold) | Move backward |
| Space (hold) | Rise straight up, whatever the tilt |
| Ctrl (hold) | Sink straight down, whatever the tilt |
| E (hold) | Grab the salvage in the centre of the view **(proposed)** |

### Salvage
- Point the sub at an item in range and hold the grab key. Bigger items take longer. **(proposed)**
- Items can be dropped to make room for better ones.
- The best items sit deepest in the wreck, furthest from the exit.

| Size | Cargo slots | Grab time | Value |
|---|---|---|---|
| Small | 1 | 1 s | $50 |
| Medium | 2 | 2 s | $140 |
| Large | 4 | 4 s | $400 |

The starting hold has 4 slots.

### Upgrades **(proposed)**

Each line has two tiers: $300, then $900.

| Upgrade | Start | Tier 1 | Tier 2 | What it changes |
|---|---|---|---|---|
| Oxygen tank | 180 s | 240 s | 300 s | How long you can stay |
| Cargo hold | 4 slots | 6 slots | 8 slots | How much you can carry |
| Headlight | Short beam | Medium | Long | How well you can plan a route |
| Hull | Wreck 1 | Wreck 2 | Wreck 3 | Which wrecks you can enter |

The first upgrade should take about two successful dives.

### Wrecks **(proposed)**
- Three hand-built wrecks, each deeper, larger and more valuable than the last.
- Salvage is re-rolled each dive from hand-placed spawn points, so layouts can be learned but hauls vary.

### Saving **(proposed)**
- The game autosaves at the dock only. Quitting mid-dive returns you to the dock without that dive's cargo.

## Look and sound

- Reference: the user's screenshot of a submarine combat game. Take from it the deep teal water, murky distance, drifting particles, rocky seabed, weathered metal hulls and thin, clean instrument-style HUD.
- Don't take its third-person camera (this game is first person). Its weapons, teams and touch controls are assumed not to apply. **(proposed)**
- Darkness is the main visual tool. The headlight, a few emergency lights and glints off salvage guide the player.
- Dark must still be readable: getting lost is fine, being unable to see the wall in front of you is not.
- Sound carries the tension: hull creaks, muffled engine, and breathing that quickens as oxygen drops.

## First version

**Milestone 1, is it fun?** One grey-box wreck, sub movement, oxygen, grabbing, selling, and the oxygen tank upgrade. Placeholder art only. Move on only when playtesters choose to dive again unprompted.

**Milestone 2, full loop:** all four upgrades, saving, warnings, and one wreck with finished art and sound.

**Milestone 3, content:** wrecks 2 and 3, balancing, menus and settings.

**Not planned:** multiplayer, combat or enemies, procedural wrecks, crafting, leaving the sub, and realistic water simulation. **(proposed)**

## Open questions

1. Is losing all cargo on failure right, or should the player keep some?
2. Are there really no threats beyond oxygen and collisions?
3. PC only, or consoles too? The draft assumes PC with gamepad support.
4. Is there an ending, or do players simply keep diving?

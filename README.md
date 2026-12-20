# Gunsaw Dig — R1.0.0

*Designer: [Commissioner Johnny](https://github.com/CommissionerJohnny) — Code: Claude (Sonnet 5.5)*

Source and releases: https://github.com/CommissionerJohnny/Gunsaw-Digging-and-Building-Mod

A BepInEx 5 mod for **Gunsaw** that lets you carve the level apart and build it back up.

- Swing a digging tool, or shoot a digging gun, and the ground, ice, platforms, ladders, doors and props in front of you break away cell by cell.
- Every few carved cells turn into a **brick** that you can pick up, carry in a backpack and **place again**.
- Pools of water **drain, fill, pour and cascade** as the ground around them is opened or closed, and you can swim in whatever is left.
- It works in **multiplayer** (the host is the hub). Everyone running the mod sees the same holes, placed bricks and water.

Everything is configurable. Out of the box **nothing digs until a weapon is told to** (see *Making a weapon dig*), and explosions do not dig until you switch that on.

---

## Requirements

| | |
|---|---|
| **Required** | Gunsaw (developed and tested on the Itch.io demo, *Orsoniks Gunsaw Demo 12*) and **BepInEx 5**. |
| Optional | **CustomWeapons framework**: needed for digging with *melee* tools (a sledgehammer, a pickaxe) and for putting the dig lines in a weapon's own `.txt`. Guns, including vanilla guns, dig without it. |
| Optional | **CustomAccessories**: the backpack you wear sets how many bricks you can carry, and each bag keeps its own bricks. Without it you can carry `[Drops] CarryCapacity` bricks (default 30). |
| Optional | The **Gunsaw multiplayer mod** (tested with 0.5.4): digging, building and water are then shared in lobbies. Without it everything works in single player. |

## Install

1. Install BepInEx 5 into the game folder if you have not already (run the game once so it creates its folders).
2. Copy the `GunsawDig` folder from this zip into `BepInEx\plugins\`, so you end up with
   `BepInEx\plugins\GunsawDig\GunsawDig.dll`.
3. Start the game. `BepInEx\config\jc.gunsawdig.cfg` is created on the first start; every setting in it has a one-line description.

To update, replace `GunsawDig.dll`. To uninstall, delete the `GunsawDig` folder. You can delete `jc.gunsawdig.cfg` at any time to go back to the defaults.

**Multiplayer:** everyone in a lobby should run the same version of this mod (and the same version of the multiplayer mod).

---

## Making a weapon dig

A weapon digs when it has a `DigTool` entry. There are two ways to give it one.

### 1. An override file (works for any weapon, vanilla or modded)

Create a small text file in `BepInEx\plugins\GunsawDig\Tools\`. Any sub-folder will do (the usual layout is `Tools\<Author>\<Weapon>.txt`); the folder is only for tidiness. Example, `Tools\Orsoniks\PDW.txt`:

```
Name: PDW
DigTool: true
DigRange: 12
DigStrength: 5
```

| Line | Meaning |
|---|---|
| `Name:` | The weapon's name exactly as the game knows it. If the line is missing, the file name is used. |
| `DigTool:` | `true` makes the weapon dig. `false` switches digging off for a weapon whose own `.txt` turned it on. |
| `DigRange:` | How far it digs, in world units (one tile is a little over 2 units). For a melee tool this is the reach from the body; for a gun it is how far the shot digs. Leave it out to use the weapon's own swing or shot. |
| `DigStrength:` | Damage per hit to a spot of ground. A spot has `[Dig] DefaultHealth` (20) health, ice has 12, and spots near doors are much tougher, so `DigStrength: 7` takes about three hits on stone. Leave it out and every hit breaks its spot at once. For a gun use a **low** strength with a **long** range, or every shot would blast a hole. |
| `BuildTool:` | `true` makes the weapon **place** a brick with its fire button instead of digging. |
| `BuildRange:` | How far from the player that weapon can place a brick (default `[Build] Range`). |

Lines that start with `//` are comments. Changes are read at game start.

### 2. In the weapon's own `.txt` (CustomWeapons framework)

Put the same lines (`DigTool: true`, `DigRange: ...`, `DigStrength: ...`) into the weapon's pack file. The framework ignores lines it does not know. An override file wins over the weapon's own lines.

**In a lobby the host's tool list is used** (see *Multiplayer*): your own entries only count in single player and when you host.

**NPCs dig too.** A character that is not a player digs with a weapon that has a dig entry: a gun where it shoots, a melee tool where it swings (along the swing, not toward a cursor). Give an enemy such a weapon and give the entry a low `DigStrength`. Only the host (or a player on their own) carves for NPCs, and the digs are shared like any other; `[Dig] NpcsDig = false` turns it off. The same campaign lock and lobby rules apply as for a player.

### Finding a weapon's exact name

Turn on `[Debug] VerboseLogging`, pick the weapon up (or watch an NPC fire it: those are logged as `NPC weapon:`) and look in `BepInEx\LogOutput.log` for
`weapon in hand: '<name>' -> digs / does not dig`. The name in quotes is the one to use.

The log also lists every digging and building tool found at start-up (`digging tools: ...`).

### Testing without a tool

`[Keys] DebugDigEnabled = true` lets you hold **F6** to carve under the cursor with no weapon. This is only for testing, and it does not work for a player who has joined a lobby (the host's tool list rules there).

---

## Controls

| Key | What it does | Setting |
|---|---|---|
| Fire / swing a digging tool | Digs where the tool hits or points | per-weapon lines above |
| **Middle mouse button** (hold, aim, release) | Places the selected brick. Works with empty hands or any tool. | `[Keys] PlaceBrick` |
| **Left Ctrl** + middle mouse (held) | Places bricks continuously | `[Keys] AutoPlaceModifier` |
| **C** / **Z** | Next / previous carried material | `[Keys] NextMaterial` / `PreviousMaterial` |
| **Left Alt** + mouse wheel | Changes the selected material | `[Keys] ScrollMaterialModifier` |
| Fire (when holding a `BuildTool: true` weapon) | Places a brick | |
| **F5** | Restores every carved block and all the water in the level to how the level made it. In a lobby only the host can use it, and it restores the level for everybody. | `[Keys] RestoreAll` |
| **F6** | Carve under the cursor (only with `DebugDigEnabled`, and not for a player who has joined a lobby) | `[Keys] Dig` |
| *(off)* | Cycles how carved blocks are drawn (development diagnostic, off by default; set a key such as `F4` to use it) | `[Keys] MaskTest` |
| *(off)* | Writes a terrain report to a `TerrainProbe` folder next to the dll (development diagnostic, off by default; set a key such as `F7` to use it) | `[Diagnostics] TerrainProbeKey` |

Every key can be rebound, or set to `None` to switch it off.

---

## Digging

- **What can be dug:** ground blocks, ice, one-way platforms and ladders. Secret doors can be dug for looks only (the hole shows an ordinary door panel and the collision stays, so digging can never skip a puzzle).
- **Line of sight:** you can only dig where a straight line from you (or from the gun's barrel) to the target is not cut by another block or prop. (`[Dig] RequireLineOfSight`)
- **Damage and cracks:** a tool with a `DigStrength` needs several hits on the same spot. The explosion-crack sprite shows on a damaged spot, and a spot that is left alone for 6 seconds is forgotten.
- **Props:** crates and pallets break the way they do when shot, barrels break (explosive ones explode), lamps smash, golf carts and go-karts are wrecked. Safety rails and chain-link fences pop off, and also break loose if what they were attached to is dug away. Background lockers break once nothing is left behind or under them. Props never drop bricks.
- **Your own cart is safe:** a cart you are sitting in, as driver or passenger, is never wrecked by your digging (a digging gun can shoot past it).
- **Doors are protected:** blocks within 3 units of any door (secret, regular or hazard) are much tougher, most of all right at the door. (`[Doors]`)
- **Ledges:** a player hanging from a ledge that gets dug away lets go after a quarter of a second.
- **Clean-up:** bullet holes, blood splatters and cobwebs on a block are removed when the block under them is dug away. A decorative pipe that ended against a dug block gets a broken stub. Fire pinned to a surface by an explosion burns out when the surface under it is dug away.
- **Underground fill:** a hole dug in a floor, wall or ground shows the building's background wall, or the ground's own tile, instead of the sky. It starts a little below the surface of the block, so a shallow dig still shows what is really behind it. Ice leaves a plain tile there, not an ice look. One-way platforms, ladders, small or thin pieces (under `[Underground] MinSize`, 1 unit) and largely see-through sprites leave nothing behind when dug: the hole simply shows what is behind them.
- **Ladders** are cut into one block per rung the first time you hit them, so each rung can be carved away.

## Bricks, backpacks and building

- Every `[Drops] CellsPerBrick` (4) carved cells make one brick drop. Bricks fly to you when you are near and are picked up on contact. **You can only pick up bricks while wearing a bag** (CustomAccessories), or up to `[Drops] CarryCapacity` bricks if CustomAccessories is not installed.
- An uncollected brick rests for 40 seconds, then slowly sinks through the floor. `[Drops] LingerSeconds`
- **Ice melts:** dug ice, on the ground or in the pack, is gone after two minutes. Ice you have placed stays. `[Drops] Perishable`
- **Wood:** broken crates and pallets drop 2–4 planks, which you can carry and place as wood blocks. `[Wood]`
- **Placing:** a brick is a 2×2-cell block that has to touch something solid (or sit in front of a background wall). A preview shows green where it can go and red where it cannot. Placed bricks can be dug again. Doors, lamps, ladders, rails, fences and decals do not count as something to build against (one-way platforms do, by default; see `[Build]`).
- With CustomAccessories installed the count of the selected material shows on the bag row of your HUD (the Back row for a backpack, the Tail row for a satchel).
- A dropped bag takes its bricks with it and hands them to whoever picks it up, even another player (CustomAccessories). CustomAccessories R1.2.0 and newer also keeps the weapon from the bag slot inside the dropped bag (in a lobby only while every player runs it; otherwise the weapon falls to the ground as before).
- Carried bricks reset when the level restarts or changes.

## Explosions (off by default)

`[Explosions] Enabled = true` makes explosions dig. Explosive barrels, exploding vehicles, grenades, rockets and any weapon's explosive ammo blow a hole of 2 to 5 "chops" radius with a ragged, dithered rim, and can destroy doors (all three kinds), conveyor belts, crate spawners, incinerators and sawblades. The cart you ride is protected from projectile explosions but not from a barrel blowing up next to it. It needs a game restart to change. In multiplayer only the host's setting counts.

---

## Water

Water that sits next to ground you dig out or blow open now behaves like water:

- It **spreads into the hole**, its surface drops, and it **collects in the lowest flat or bowl-shaped place it can reach**, up to `[Water] Reach` (10 units, growing up to `MaxReach` 40 for long tunnels and deep shafts).
- Water that runs over a lip **falls as a waterfall**; on flat ground it **runs** along the floor. A big hole blown into the side of a pool lets the water **collapse out** in steps. A tunnel that climbs above the water keeps an **air pocket**.
- Water **fills holes you dig below it** and drains out of the bottom of the map when there is a way down.
- Water nobody dug next to, and loose water bits floating in the air, are never touched. The level's own water stays exactly as its author made it until you dig beside it.

### Swimming

The water is drawn as pieces, but a pool at rest shares one swim volume, so you swim through it as through the level's own water. A pool whose surface is at different heights (a pool with a shallow channel running off it) gets one volume per level. Waterfalls and runs are real water: you can wade and swim in them, and a waterfall pushes a swimmer downward.

### Performance

Working out where water goes is done in **small slices** (about 6 ms per frame) rather than in one freeze, and a burst of digging is merged into one settle (half a second of quiet, at most 1.5 s from the first dig). A very big body of water therefore shows its new shape a moment after the last dig. The result is the same. These are `[Water] SettleDelay`, `SettleMaxWait` and `SettleSliceMs` (0 = do it all at once).

To turn the water system off completely, set `[Water] Enabled = false`: all the water then stays exactly as the level made it.

---

## Multiplayer

- Install the same GunsawDig version on every machine. Everyone needs the multiplayer mod, as usual.
- The **host is the hub**: every dig and every placed brick, whoever made it (a player, the host, or an NPC digging with its weapon, which only the host does), is sent to all players running the mod, and the same goes for explosion holes, broken lamps, doors, rails, vehicles and wood; late joiners get the whole history. **Water is not sent**: each machine settles it from the same digs and arrives at the same result. As a check, the host sends a short summary of each water body after it settles and every other player compares it with their own. A difference is written to the log as `[Net] ... DIFFERENT WATER`; it normally disappears on its own once the water finishes settling.
- Drops and the bricks you carry stay personal to your machine. The one exception is a dropped bag (CustomAccessories): it takes its bricks to whoever picks it up.
- **Lobby switches:** the host has two toggles in the lobby settings panel under CHEATS, `GUNSAWDIG: DIGGING ALLOWED` (`[Lobby] DiggingAllowed`) and `GUNSAWDIG: BUILDING ALLOWED` (`[Lobby] BuildingAllowed`). With digging off, nobody digs: not players, not NPCs, not explosions. With building off, nobody places bricks. Joined players see the host's settings and cannot change them.
- **Players without the mod:** a third toggle, `GUNSAWDIG: FILL ONLY WITHOUT MOD` (`[Lobby] FillOnlyWithoutMod`, on by default), overrides the two above: while anyone in the lobby is not running GunsawDig, holes can only be one chop deep and building may only fill an existing hole, even with both switches on. The mod finds out who runs it from a short hello every player sends.
- **The tool values are the host's.** When you join a lobby, the host's tool list (which weapons dig or build, and their `DigRange`, `DigStrength` and `BuildRange`) replaces the one on your machine until you leave, so a weapon file edited on one machine cannot dig harder or farther than the host allows. A weapon the host has no entry for does not dig or build for the players who joined. The F6 debug dig does not work for joined players either. This protects against edited settings; it is not a defence against a modified copy of the mod.
- Only the host can use **F5** (restore all).

## Campaign levels

So that digging cannot be used to skip a campaign level before you have beaten it, digging and building are **switched off in a campaign level until you have finished it with rank U or better**. (`[Campaign] LockUntilRanked`, `MinScore`)

Type **`/freedig`** in the chat to lift the lock until you close the game (type it again to lock again), or set `[Campaign] FreeDig = true` to lift it for good. In a lobby `/freedig` needs the lobby's CHEATS setting. The command is offered by the chat's Tab suggestions and listed in its `/help`. It is GunsawDig's own: it needs the multiplayer mod's chat box, but no other mod.

**A level finished with the lock lifted saves no rank and unlocks no level.** If `/freedig` (or `[Campaign] FreeDig`) is on at any moment while you play a campaign level you have not ranked U in yet, finishing it saves neither its rank nor the unlock of the next level, even if you switch `/freedig` off again before the end (restart the level to play it normally). The finish screen says so. Levels you have already ranked U or better are not affected, since the lock never applied there.

---

## Settings

All settings are in `BepInEx\config\jc.gunsawdig.cfg`. The sections are:

| Section | What is in it |
|---|---|
| `[Debug]` | `VerboseLogging` |
| `[Keys]` | all the keys above |
| `[Dig]` | brush size (`RadiusCells`), spot health and cracks, what is diggable (`DiggableTags/Sprites/Surfaces`), line of sight, ladders and platforms, ledge drop, clean-up of holes, blood and webs, `OneChopDeep` / `MaxDepthCells` depth limit |
| `[Drops]` | bricks per cell, magnet and pick-up radius, how long drops linger, carry limits, melting ice |
| `[Build]` | placing: range, preview, how much a brick may overlap, what counts as something to build against |
| `[Wood]` | planks from crates and pallets |
| `[Props]` | props, vehicles, lamps, rails and fences, lockers |
| `[Doors]` | how much tougher the blocks around doors are |
| `[Explosions]` | explosion digs (off by default), radius, ragged rim, doors and machines |
| `[Pipes]` | broken pipe stubs |
| `[Underground]` | background fill for holes in floors, walls and ground, `MinSize` (smaller pieces get no fill) |
| `[Water]` | the water system: reach, flow rate, waterfalls, collapse, swimming, settle timing |
| `[Campaign]` / `[Lobby]` | the campaign lock, `/freedig` and the lobby rules |
| `[Player]` | two small tolerances for ground contact over dug terrain |
| `[Sound]` | the clink on undiggable things, the placement thud |
| `[Diagnostics]` | the terrain probe key and the switch that turns on the stencil buffer (sprite masks need it) |

The water section also has a few **test aids** that are off by default: `DebugTint`, `DebugFlowTint`, `DebugUnlit` (draw the water pieces in different colours, or unlit, so a screenshot shows where they are) and `Diagnostics`.

---

## Troubleshooting and bug reports

- **Nothing digs.** Check that the weapon has `DigTool: true` (see *Making a weapon dig*) and that its name matches. Look in the log for `digging tools:`. Check that you are not in a campaign level you have not ranked yet (you get a *Locked here* message), or that the lobby host has not switched digging off. In a lobby the host's tool list is used, so the host needs an entry for the weapon too (the log line `this lobby uses the host's tool list` shows what you got).
- **A tile will not dig.** It may be a different material. With `VerboseLogging` on the log lists each kind of tile a dig could not cut (`not diggable: ...`, the first 40 kinds). Some terrain, and anything that is not on the ground layer, is meant to be indestructible. Add a tag or sprite name to `[Dig] DiggableTags` or `DiggableSprites` to try it.
- **Water or swimming looks wrong.** Set `[Debug] VerboseLogging = true` and `[Water] Diagnostics = true`, restart the level, reproduce it, and keep `BepInEx\LogOutput.log`. The log records every settle, every swim volume that was made (and why one was not), and in multiplayer the host-versus-client comparison. If you suspect the shared swim volumes, `[Water] MergedSwim = false` turns them off.
- **Lag.** Please report it with the verbose log. Slow settles are written as `slow water settle ...` lines. `SettleSliceMs` (lower = smaller slices) and `SettleDelay` (higher = more digs merged) trade responsiveness for smoothness.
- **Digging in a lobby behaves differently for a friend.** Check that both of you run the same GunsawDig version. The log says `[Net] Multiplayer mod found` when the link to the multiplayer mod was made.

Leave `VerboseLogging` off for normal play; it logs every dig, drop and placement. Warnings and errors are always logged.

## Known limitations

- While water is being rearranged (right after a big dig, or while you keep digging beside it) the pieces cannot share one swim volume, so for a moment you swim through individual strips. It settles to a single volume once the water is at rest.
- Water in unusual terrain shapes (steep diagonal tunnels, a ledge feeding a bowl, a nearly vertical stream) can occasionally look off while it drains, for example a stream that does not draw back right away. If you find one, a verbose log helps a lot.
- The first hit on a ladder cuts it into rungs, which can cost a brief hitch (about 0.4 s) once per ladder.
- Digging a very large hole under a big pool makes the old water thin out while the new water appears. `[Water] RetireHold` keeps the old water in place for a few seconds to hide it; `0` switches that off.
- In multiplayer, drops and carried bricks are per player, not shared (a dropped bag with its bricks excepted).

## Disclaimer

Gunsaw Dig lets players change the level and build with bricks. In multiplayer, every player running the mod can dig and build, and the host's lobby settings (see Multiplayer) are the only limits. The authors of this mod are not responsible or liable for anything that other players build, shape or destroy in a server, including structures that are offensive, inappropriate, or that spoil a level or a run. What players build is their own responsibility, and moderating a server is up to its host.

The mod is provided "as is", without warranty of any kind. Use it at your own risk.

## AI disclaimer

The code of this mod was written by an AI: **Claude (Sonnet 5.5)**, made by Anthropic, working from [Commissioner Johnny](https://github.com/CommissionerJohnny)'s design and from his play-testing and bug reports. The mod has been tested in play, but AI-written code can contain mistakes, so keep a backup of anything you care about and report bugs (with a verbose log, see Troubleshooting) rather than assuming they are intended.

## License

Gunsaw Dig is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** license (CC BY-NC-SA 4.0), Copyright (c) 2026 Commissioner Johnny.

In short: you may share and adapt it, as long as you give credit (including the credit to Claude (Sonnet 5.5) above), link to the license and say if you changed anything, do not use it commercially, and release anything you build from it under the same license. The license text is the only binding version: <https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode>. A summary and the license links are also in `LICENSE.txt`.

## Credits

Designer: **[Commissioner Johnny](https://github.com/CommissionerJohnny)**. Code: **Claude (Sonnet 5.5)**, an AI model by Anthropic. Gunsaw is made by Orsoniks. The CustomWeapons framework, CustomAccessories and the multiplayer mod are separate mods by their own authors.

The source code is in `GunsawDig_Source.zip`. Repository: https://github.com/CommissionerJohnny/Gunsaw-Digging-and-Building-Mod

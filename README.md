# ZERO HUB

**Blox Fruits automation hub with its own interface.**
**Dev: RealRyzu**
**GitHub: https://github.com/erenxkuki/Zero-Hub**

---

## Load

Main hub - **one file, one GET, no workspace files**:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/erenxkuki/Zero-Hub/main/ZeroHub.lua"))()
```

Standalone farmers (each is its own single file; no extra UI download):

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/erenxkuki/Zero-Hub/main/DungeonFarmer.lua"))()
loadstring(game:HttpGet("https://raw.githubusercontent.com/erenxkuki/Zero-Hub/main/DarkbeardFarmer.lua"))()
```

## Files

| File | What it is |
| --- | --- |
| `ZeroHub.lua` | Blox Fruits hub - own window, all feature sections |
| `DungeonFarmer.lua` | Multi-account Sea 3 dungeon farmer, Zero Hub window |
| `DarkbeardFarmer.lua` | Sea 2 Darkbeard farmer, Zero Hub window |

All three are single-file builds of Zero Hub. Everything (interface library,
loader, modules) is inside each file; nothing else needs to be downloaded.

## Requirements

- A Roblox executor that exposes `game:HttpGet`, `getgenv` and `loadstring`.
- `hookmetamethod` - only for the Visual cosmetics. Without it those controls
  are no-ops and everything else keeps working.
- No `readfile` / workspace files needed.

## What is in the hub

The window has pages for Home, Page and About, and tabs grouping features:

- **Combat** - Auto Farm (range, height offset, weapon, interval, Auto Buso,
  Kill Aura count), Fast Attack + Attack Delay, Auto Skills (Z/X/C/V
  cooldowns), Hit While Skills Cool Down, Dodge Mob Skills, Bring Mobs To
  Target, ESP (enemies, bosses, NPCs, chests, fruits, players; names, health,
  distance, colors, tracers, FPS/ping, Low Effects), Auto Chest + Chest Magnet
  + Chest Spawn Alert, Fruit Finder / Collector / Store / Auto Buy, Stats
  allocation, Bring Mob, Server Hop, Rejoin.
- **Quest** - Auto Quest (Level Farm / Current Quest / Specific NPC), Skip
  Boss Quests, Auto Skip Stuck Quest, Auto New World, Travel Third Sea.
- **Boss** - boss selection, Auto Boss, Farm All Bosses, Drop Filter, Spawn
  Alert, Boss Hop, Bring Mobs, Boss Interval.
- **Haki** - Auto Haki (Buso, Observation purchase), Keep Ken, Buy Observation
  V2, Keep Buso, Ken In Combat, Farm Observation EXP, Auto Observation V2,
  Auto Rainbow Haki, Buy Aura Recipe, Print Observation Level.
- **Sea Events** - sea beast / shark / ship / ghost ship / Leviathan farming,
  kind and range, Priority Threat, Dodge Terrorshark, Leviathan Info, Scan.
- **Raid** - Auto Raid, Raid Type, chip purchase, awaken after raid, stop at
  fragments, raid queue, hop when no chip, Auto Castle Raid.
- **Race** - Auto Race Upgrade, Auto Trial, Turn V3 At Door, Auto V4, Auto V4
  Temple, Auto Reroll, Auto Reset After Trial, Multi Trial, Auto Buy Race Gear,
  Auto Draco Quest/Trial, Switch To Draco.
- **Visual** - client-side fake title, title color, showcase filler.
- **Misc** - Print Status. **Dungeon** - start / stop the dungeon farmer.

## Dungeon Farmer configuration

Set before executing on each account:

```lua
getgenv().DungeonConfig = {
    Owner = "OwnerAccount",                      -- starter account
    Joins = { "JoinAccount1", "JoinAccount2" },  -- up to 3 (owner + 3 = 4 players)
    Difficulty = "Normal",                       -- "Normal" | "Hard" | "Challenge"
    Weapon = "Melee",                            -- "Melee" | "Sword" | "Blox Fruit"
    AuraFruit = false,
    ReturnToHub = true,
    SpeedTween = 190,
}
```

## Darkbeard Farmer configuration

```lua
getgenv().Settings = {
    Team = "Marines",
    Tool = "Melee",
    TweenSpeed = 260,
    MaxChestsBeforeHop = 40,
    UseMethodTeleport = false,
    SuperFixLag = true,
    FastAttack = false,
    AttackSpeed = 0.15,
    MultiTarget = true,
    GunSupport = true,
}
```

## Notes

- The window is Zero Hub's own interface library, shared by every script.
- If a load fails, check the repository is reachable and the executor allows
  `game:HttpGet`; the error message names the failed file.
- Zero Hub is a game automation project for Roblox and Blox Fruits, developed
  by RealRyzu. Use automation tools at your own risk.

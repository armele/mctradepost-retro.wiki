The Trade Post mod introduces **Wishing Well Rituals**, a colony-wide magical system centered around the Marketplace building. By constructing a valid wishing well structure and offering coins plus a companion item, players can invoke powerful effects that influence the world, the colony, or its enemies.

Rituals are fully data-driven and can be extended or customized via datapacks.

## Overview
A Wishing Well Ritual is triggered when a valid wishing well structure exists in a colony with a Marketplace and one or more Trade Post coins are thrown into the well along with a matching companion item. When all requirements are met, the ritual:
* Consumes the required coins
* Applies the ritual’s effect
* Plays visual and sound effects
* Grants a colony advancement (Make a Wish)

If requirements are not met, the system safely ejects items back out of the well.

## Valid Wishing Well Structure
A wishing well is automatically detected if it matches the following layout:
* Center (2×2): Water source blocks
* Surrounding ring (4×4): Mixed Stone blocks.  ("Mixed Stone" is a specific new building block added by Trade Post.)

## Example
[Example video](https://youtu.be/CCMtXFoTr8M)
Thanks to Ilariona for the video!

## Supported Ritual Effects
1. Slay Rituals - Removes entities of a specific type within a radius (or globally). Example: Zombie Purge – Removes nearby zombies 
2. Summon Rituals - Teleports or gathers entities near the well. Example: Raid Summon – Pulls active MineColonies raiders to the well location. (Currently only raiders can be summoned; this will be expanded for other use cases.)
3. Weather Rituals - Controls the weather for the remainder of the day. Example: Clear Skies – Ends rain and storms 
4. Transform Rituals - Converts large quantities of an item into a new Trade Post resource. Examples: End Stone → End Mortar 
5. Community Rituals - Applies effects to every citizen in the colony. Examples: Wish of Plenty – Fully feeds and heals citizens, grants happiness 
6. Outpost Ritual - Claims a remote Outpost location for the colony. Example: Outpost Claim Ritual 
7. Knowledge Ritual - Provides a boost to research in progress
8. Resurrection - Revives a dead citizen who was successfully buried in the Graveyard using the "Wish You Were Here" wish.

The details of Wishing Well Rituals can be viewed in the JEI, if you have that installed.

## Datapack
Rituals can be configured via datapack via files placed in `src\main\resources\data\mctradepost\rituals`. The most obvious use cases for these would be for slay rituals and transform rituals.  Here are examples:

### Slay
`
{
  "companion_item": "minecraft:rotten_flesh",
  "companion_item_count": 1,
  "effect_type": "slay",
  "target" : "minecraft:zombie",
  "radius": 100,
  "coin_cost": 1,
  "coin_type": "mctradepost:mctp_coin"
}
`

### Transform
`
{
  "companion_item": "minecraft:wheat_seeds",
  "companion_item_count": 64,
  "effect_type": "transform",
  "target" : "mctradepost:stew_seasoning",
  "radius": -1,
  "coin_cost": 1,
  "coin_type": "mctradepost:mctp_coin"
}
`
**# Changelog for Mage Flame 1.20.1

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.3] - 2026-12-22

### Fixed

- Summons keep the lifespan they had left when you log out and back in, instead of starting over with a full one.
- Summons keep their owner and remaining lifespan when they are unloaded and loaded again. They used to die a minute later.
- Ember Hounds now help every time you attack something, instead of only after something has hurt you.
- Flames fade out gradually during their last minute instead of dropping straight to the lowest light level.
- Glowglobs fade out during their last minute. They used to stay at full brightness until they disappeared.
- Bubble Flame has its own `bubbleFlameLifespan` config setting. It was sharing Mage Flame's `mageFlameLifespan`. If you had changed that value, set the new one as well.
- Ember Hounds expire after `emberHoundLifespan` when `isEmberHoundLifespanInfinite` is turned off. They used to live forever either way.
- A summon that was out of range when you cast a new one no longer counts toward your summon limit, and is removed when it loads again.

## [3.0.2] - 2026-12-20

### Fixed

- Joining a world no longer crashes the game (`NoClassDefFoundError: DynamicLightsInitializer`) with Sodium Dynamic Lights 2.0 or newer.

## [3.0.1] - 2026-12-20

### Fixed

- Scrolls and Glowglob Balls now turn up in vanilla loot: dungeon, mineshaft, temple and other chests, and more rarely from fishing (junk and treasure catches), blazes and witches. The loot modifier was never registered, so it was skipped with a "Could not decode GlobalLootModifier" error.
- Winged Torch, Ember Hound and Bubble Flame scrolls are added one at a time instead of in a random-sized stack.
- Loot is now added to large underwater ruin chests (the loot table name was misspelled).
- Fishing only adds loot to junk and treasure catches, not to fish.

## [3.0.0] - 2025-10-07

### Changed

- Updated to be compatible with Treasure2 v4.0.0+
- 
## [2.1.0] - 2025-02-25

### Changed

- Fixed Bubble Flame's default attributes.
- Included Glowglob in loot modifiers.
- Included fishing/junk and fisining/treasure loot tables for loot modifiers.
- Fixed Ember Hounds light adjustment when wounded.
- Updated Treasure2 integration loot tables to include Bubble Flame scroll, Ember Hound scroll and Glowglob Ball.

### Added

- Bubble Flame glow layer


## [2.0.0] - 2025-01-26

### Changed

- Dynamic lighting is now powered by LambdAurora's LambDynamicLights
- Enabled multiple light entities per player at the same time
- Improved player-light entity registration. All entities are restored on world load with correct lifespan remaining
- Removed entity shadows from entities (mage flame etc)
- Updated Scroll item textures
- Changed scroll texture for Winged Torch
- Fixed spelling/text for scroll tooltips
- Replaced changelog.txt with CHANGELOG.md
- Replaced manual asset and data files with datagen

### Added

- Bubble Flame entity (can go underwater)
- Ember Hound entity
- Glowglob entity (throwable)
- Lifespan display HUD on entities when hovered over
- Command to remove summoned entities
- Datagen generated asset and data files
- Patchouli support and entries

## [1.6.0] - 2024-09-13
- Add Patchouli entries


## [1.5.0] - 2024-02-20

### Changed

- Fixed Update URL
- 
### Added

- Built-In Treasure2 integration. ie. scrolls/items will be injected into Treasure2 loot.
- Patchouli book support. Added to your inventory on first join.

# Mob Capturing Tool (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Mob Capturing Tool in the game](./docs/cover.webp)

![before](./docs/before.webp)

![released](./docs/released.webp)
<!-- /pictures -->

An unofficial Marrow port of [Mob Capturing Tool](https://github.com/Matyrobbrt/MobCapturingTool) by Matyrobbrt for Minecraft `26.4.1`, written new in Blood after the behaviour of the upstream mod.

Not made by, endorsed by, or affiliated with Matyrobbrt or the upstream Mob Capturing Tool project.

## Install

In the Marrow launcher, or `marrow add mobcapturingtool`.

## Status

Its in-game test, [`tests/e2e/mobcapturingtool.json`](./tests/e2e/mobcapturingtool.json), passes in the real Minecraft 26.4.1.

Tested with `SimHost` tests and a fuzz run against Marrow SDK `v0.3.18`. The tests stand in for the game when a mob is saved and spawned, so that a real villager, horse or chested donkey comes back complete has been worked out from the host's code, not seen.

## What it does

Craft the tool from six leather, two glass and a diamond (leather rows above and below, glass, diamond, glass between).

- Right-click a mob to take it into the tool, with everything saved on it: health, name, trades, owner, saddle, chest contents, lead.
- Right-click a block to let it out next to that face.
- A dispenser does both: it takes the mob in front of it, or lets its mob out two blocks ahead.
- A filled tool shows the mob's name and health, and its dots take the mob's colours.

The tool is needed on the server and on every player's game.

## Settings

| Setting | Default | |
|---|---|---|
| `blacklisted_entities` | `minecraft:ender_dragon` | Entity ids that cannot be caught, separated by commas |
| `blacklisted_mods` | empty | Namespaces whose entities cannot be caught, separated by commas |
| `enable_dispenser_behaviour` | `true` | Whether dispensers use the tool |

Data packs can also forbid a mob, with the entity type tag `c:capturing_not_supported` or a file `data/<namespace>/mobcapturingtool/capturing_predicate/<path>.json`, as upstream.

## Better than the original

- **A release that fails keeps the mob.** Upstream empties the tool before it adds the mob to the world, so when the game refuses the mob it is gone. Here the tool is emptied only once the mob is there.
- **Peaceful difficulty does not delete caught monsters.** Upstream lets them out and the game removes them at once. Here they stay in the tool.

## Limits

- A mob whose saved data is larger than 64,000 bytes, or nested too deeply to be read back, stays where it is and the player is told. A chest animal full of filled shulker boxes can reach this.
- A hostile mob cannot be let out in peaceful difficulty. It stays in the tool.
- A mob let out has a new UUID. Anything another mod remembers about the old one is not carried over.
- A tool that burns, falls into the void or despawns takes its mob with it, as upstream. So does removing this mod, which removes its items.

See [PARITY.md](PARITY.md) for every feature and difference.

## Licence

The new code is MIT (`LICENSE`). The upstream mod is MIT, copy in `LICENSE-UPSTREAM`.

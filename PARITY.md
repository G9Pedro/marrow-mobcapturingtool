# Parity with Mob Capturing Tool

Upstream: `Matyrobbrt/MobCapturingTool`, commit `05479896c7d25c7dca478e00768d4b0c26baed15`.

| Upstream | Here |
|---|---|
| Item stacks to one, uncommon, same recipe | Same |
| Right-click a living entity that is not a player to take it, before trading or mounting | Same |
| The click is used up also when the tool is full or the mob is refused | Same |
| Spectators cannot use it; dead mobs are not taken | Same |
| Refuses a mob that cannot change dimension | Not ported: the game's check of this refuses no living entity in 26.4. The wither can be caught unless it is listed or tagged. |
| `blacklisted_entities` (ender dragon), `blacklisted_mods`, message in the action bar | Same, as Marrow settings with comma separated lists instead of a JSON file |
| Capturing predicates from data packs (`true`, `false`, `not`, `check_tag`) | Same files and types. A file that cannot be read counts as `check_tag`. |
| Tag `c:capturing_not_supported` | Same |
| The whole entity is kept, without the sleeping position | Without the sleeping position, the UUID, passengers, and also position, motion, rotation, fall distance and portal cooldown |
| Passengers get off and stay | Same |
| No size limit | 64,000 bytes of saved data; a larger mob is not taken |
| Released with the same UUID | A new UUID: the host gives every spawned entity one |
| Released in the block next to the clicked face, facing south, no room check | Same. Spawn protection and the world border are respected. |
| Release in peaceful: the mob appears and vanishes | It stays in the tool, with a message |
| Removing the mob counts as a death for potion effects (oozing, weaving, wind charged) | The mob is removed without them |
| Name "Mob Capturing Tool (mob)", tooltip with entity id and health | Same |
| Dots tinted with the spawn egg colours | The game no longer has those numbers. The two commonest colours of each 26.4 egg texture are used; a mob without a vanilla egg leaves the dots white. |
| Dispenser takes or releases; droppers throw the tool out | Same. A mob taken by a dispenser is made invulnerable and still for the part of a tick until it is gone. |
| Config file is watched and reloaded | Settings are read once, and again after a config reload |

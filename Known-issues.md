**As of Magical Addons `v0.1.0`**

- Spells have an unusual tendency to backfire
- Absorbing sonic boom spell from warden deals damage to player
- Invisible spiders do not have glowing eyes (can be fixed with a mob AI simulation)
- Automaton shadow is not visible due to model height (can be fixed with a mob AI simulation)
- Golden oak leaves do not drop their loot when shears break (can be fixed by using double slabs, but decay algorithm currently relies on block entities)
- Spawners set with commands remain invisible until the chunk is reloaded (can be fixed by running `/function magical_addons:dev/reload_sub_chunk` which restores invisible spawners at local sub-chunk)
- Sculk spider and Automaton spawn eggs have `missingno` textures
- Double slabs briefly display custom block textures when placed
- Perforated custom blocks cannot be waterlogged (won't fix, spawners aren't waterloggable yet)

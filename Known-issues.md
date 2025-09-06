**As of Magical Addons `v0.0.1`**

- Invisible spiders do not have glowing eyes
- Diffused light from glowing ores shrinks with low FOV or when looking away from its center (billboard culling)
- Diffused light from glowing ores mix with colours that conceal it at the center of the screen (alpha is restored in post shaders to hide the light marker when Fabulous graphics are off)
- Spawners set with commands are invisible until the chunk they are in is reloaded (use `/function magical_addons:dev/reload_sub_chunk` to restore invisible spawners at local sub-chunk)
- Perforated custom blocks (e.g. Golden oak leaves) cannot be waterlogged
- Perforated blocks  (e.g. Golden oak leaves) cull nearby unperforated block faces when players cannot reach them (performance)
- Golden oak leaves do not drop their loot when shears break
- Double slabs (e.g. Oak slab) briefly display custom block textures when placed
- Commanding spell does not control custom blocks
- Bonemeal does not interact with Golden oak sapling
- Spells have an unusual tendency to backfire

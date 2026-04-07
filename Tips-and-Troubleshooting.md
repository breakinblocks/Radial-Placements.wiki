# Tips and Troubleshooting

## Structures Not Appearing

**Include multiple biome variants.** A structure silently skips its node if the target chunk has an incompatible biome. For villages, include all five variants (plains, desert, savanna, snowy, taiga) so at least one can generate.

**Increase `spread_tolerance`.** The default of 3 gives a small scatter radius. For biome-restricted structures, try 5-10 to give the game more room to find a valid chunk.

**Check the log.** The mod logs all computed node positions at `INFO` level the first time a ring is evaluated. Look for lines starting with `[RadialPlacements]` to verify nodes are where you expect.

## Structures Overlapping

**Use unique `salt` values.** Every structure set needs a different salt. Reusing salts causes rings to stack on the same positions. The only exception is round-robin sets, which must share the same salt intentionally.

## Ring Looks Irregular

**`distance_variance` adds randomness.** The default of 50 blocks means each node can be up to 50 blocks closer or farther than `distance`. Set `distance_variance` to `0` for a perfect geometric circle.

**`spread_tolerance` also shifts positions.** Even with zero variance, spread tolerance scatters the final chunk position by a few chunks. Set both to `0` if you want exact placement.

## Round-Robin Not Working

**All shared parameters must match exactly.** If `salt`, `distance`, `count`, `distance_variance`, `spread_tolerance`, `center_x`, `center_z`, or `fixed_angle` differ between round-robin files, the node positions will desynchronize.

**`structure_index` must be sequential.** For `total_structures: 3`, use indices 0, 1, and 2. Skipping an index leaves those nodes unoccupied.

## Performance

**Keep `count` reasonable.** Every node is evaluated for every chunk that generates. Under 128 nodes per ring is recommended. Multiple small rings are better than one massive ring.

## Pack Format

For Minecraft 1.21.1, use `pack_format: 48` in your `pack.mcmeta`.

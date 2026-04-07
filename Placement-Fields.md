# Placement Fields

The placement type is `radial_placements:equidistant_ring`. All fields go inside the `"placement"` object of a structure set JSON file.

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Must be `"radial_placements:equidistant_ring"` |
| `salt` | int (>= 0) | Unique seed salt. Use a different value per structure set to avoid overlap. |
| `distance` | int | Radius in blocks from center to ring nodes. |
| `count` | int | Number of structures evenly spaced around the ring. |

## Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `label` | string | `"unnamed"` | Identifier shown in log output. Helps distinguish placements when debugging. |
| `spread_tolerance` | int | 3 | Chunk scatter radius around each target node. Higher values help structures find valid biomes nearby. |
| `distance_variance` | int | 50 | Max block deviation from `distance`. Each node shifts randomly closer or farther by up to this amount. Set to `0` for a perfect geometric circle. |
| `center_x` | int | 0 | Ring center X in block coordinates. |
| `center_z` | int | 0 | Ring center Z in block coordinates. |
| `fixed_angle` | float | -1.0 | Starting angle in degrees. If negative, ring rotation is randomized per world seed. Set to `0.0` or above to lock orientation. |
| `frequency` | float (0-1) | 1.0 | Probability each node actually attempts generation. |
| `frequency_reduction_method` | string | `"default"` | One of: `default`, `legacy_type_1`, `legacy_type_2`, `legacy_type_3`. |
| `locate_offset` | [x, y, z] | [0, 0, 0] | Offset applied to `/locate` command results. |
| `exclusion_zone` | object | none | Prevents spawning near another structure set. Format: `{ "other_set": "<structure_set_id>", "chunk_count": <int 1-16> }` |

## Round-Robin Fields

These fields are only needed when using [[Round Robin Mode]].

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `total_structures` | int | 1 | How many different structure sets share this ring. |
| `structure_index` | int | 0 | Which slice of nodes this placement handles (0-based). |

## Inherited Fields

The fields `frequency`, `frequency_reduction_method`, `salt`, `locate_offset`, and `exclusion_zone` are inherited from vanilla's `StructurePlacement` base class. They work identically to how they work in vanilla placement types like `random_spread`.

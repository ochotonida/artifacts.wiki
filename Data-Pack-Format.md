This page lists the data pack object types/serializers that are added by Artifacts. Unless you want to know something specific about the data pack that comes with the mod, you probably don't need these.

## Features

#### `artifacts:campsite`

   The Artifacts campsite. Uses an empty feature config.

## Placement Modifiers

- `artifacts:campsite_count`

  Similar to `minecraft:count`, but reads the count value from the config.

- `artifacts:campsite_height_range`

  Similar to a uniform `minecraft:height_range` placement. The minimum and maximum Y-levels are read from the config.

- `artifacts:ceiling_height_filter`
  - `max_height`: the maximum distance between the current block and another solid block above it.

  Used to prevent too many campsites from spawning in large, open caves.

### Loot Conditions

- `artifacts:configurable_random_chance`
  - `default_probability`: the probability that this loot condition succeeds when `artifactRarity` is set to 1.

  Similar to `minecraft:random_chance`, but the actual probability used is weighted closer to 0 or 1 depending on the `artifactRarity` value in the Artifacts config.
  The actual probability used is *p* ÷ (*p* + *r* - *p* × *r*), where *p* is the `default_probability` field and *r* is the `artifactRarity` value set in the config.
  This loot condition always fails if the `artifactRarity` value in the config is greater than 9999.

- `artifacts:everlasting_beef_chance`

  Succeeds if a randomly generated number between 0 and 1 is smaller than the `everlastingBeefChance` value set in the config.

### Loot Modifiers (Forge/NeoForge Only)
- `artifacts:roll_loot_table`
  - `lootTable`: the loot table that loot is generated from.
  
  Used in combination with the `forge:loot_table_id`/`neoforge:loot_table_id` loot condition to add loot to existing loot tables.

  Note: due to how the `loot_table_id` loot condition works, items will only be added to the generated loot if the target loot table is the actual loot table being rolled. If a loot table references other loot tables, only the top-level loot table will have its loot modified, the loot from any referenced loot tables will remain unchanged.
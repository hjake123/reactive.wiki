New Materials can be added to a world manually using a datapack.

# Placing the file
To get started, you'll need a datapack with a valid `pack.mcmeta` file.

Once this is made, create a JSON file at (your datapack's name)/things/(any namespace)/reactive/materials/(material id).json. (any namespace) can be the same as (your datapack's name), but doesn't have to be. The resulting power will be located at (any namespace):(material id).

For example, this path would create a Material called testpack:testpack:

testpack/things/testpack/reactive/power/testpack.json

# Material format
Here's an example material file, showcasing optional fields:
```json
{
  "name": "Firestone Example",
  "properties": {
    "reactive:color": {
      "red": 127,
      "green": 80,
      "blue": 0
    },
    "reactive:model_name": "squares",
    "reactive:magma_step": {},
    "reactive:light": 15,
    "reactive:fire_source": {}
  },
  "original_formula": {
    "base_material": "reactive:salt_block",
    "powers": {
      "reactive:blaze": 301,
      "reactive:verdant": 423
    }
  }
}
```

To understand how to make your own, let's break this down by section.
## `name` (optional)
The name field chooses a default name for the Material. If you define a name here, it will be what appears instead of "Undiscovered Material" when the Material's name is asked for before it is discovered. The material can still be renamed, but the new name may be overwritten if you run `/reactive material reload`. Specifying the name as `""` has the same effect as not including it at all.

## `properties` (mandatory)
The `properties` block defines what the material does and how it looks. It is comprised of a map of Property ids to values. Each value must be aligned with the proper type for that Property, or data pack loading will fail.

### `reactive:color`
Determines the tint applied to the block. It is an RGB-8 value, specified like so:
```json
"reactive:color": {
    "red": <number from 0 to 255>,
    "green": <number from 0 to 255>,
    "blue": <number from 0 to 255>
}
```
If this property is absent, a fully white color is used.

### `reactive:model_name`
The model name property decides which model (texture and sound) the block uses. There are nine valid models:
```
salt
cracked
gel
streaked
smooth
circles
squares
static
wool
```
If the model is `gel`, the block will be able to be moved through similarly to Powder Snow; no other model has a gameplay effect. If this property is absent, the `salt` model is used by default.

Defined like so:
```json
"reactive:model_name": "wool"
```

### `reactive:blast_resistance`
Determines how hearty the block is against being exploded. For reference, Obsidian has a blast resistance of 1200, and most blocks have a hundred or less. If this property is absent, the block has a blast resistance of 1.

Defined like so:
```json
"reactive:blast_resistance": 1.0
```

### `reactive:break_strength`
Determines how difficult the block is to break. The player's dig speed is divided by this value / 0.75 when the game checks how much progress to make while digging -- high values make the block harder. Since no tool is effective on Materials, ensure this isn't too high!

Defined like so:
```json
"reactive:break_strength": 1.0
```

### `reactive:enchant_power`
When present, makes the block function as a source of enchant power for the Enchanting Table. For reference, a bookshelf offers 1.0 enchanting power.

Defined like so:
```json
"reactive:enchant_power": 1.0
```

### `reactive:fire_source`
When present, makes the block infinitely sustain Fire blocks on top of itself, like Netherrack does. 

Defined like so:
```json
"reactive:fire_source": {}
```

### `reactive:flammability`
When present, makes the block be ignited and eventually consumed by fire. The provided value is how quickly that happens, on a scale of 1 to 300.

Defined like so:
```json
"reactive:flammability": 10
```

### `reactive:friction`
Sets the block's internal "friction" value. This value is somewhat finicky, but I've found that it works best in the range of about 1.0 to 0.8 or so. Values outside that range are allowed, but... well, your mileage may vary.

Defined like so:
```json
"reactive:friction": 1.0
```

### `reactive:intangible`
When present, the block cannot be collided with at all. Entities will pass through as if it was not there. Doesn't affect the hitbox for breaking the block or placing others.

Defined like so:
```json
"reactive:intangible": {}
```

### `reactive:light`
Defines a light emission for the block. When placed, the block's state will be set to emit that much light. As a consequence, this is one of the two properties (alongside model_name) that cannot be changed for already placed blocks just by updating the material definition. The value must be between 0 and 15.

Defined like so:
```json
"reactive:light": 13
```

### `reactive:magma_step`
When present, living beings stepping on (or standing inside of) the block will be hurt by fire damage unless they're sneaking.

Defined like so:
```json
"reactive:magma_step": {}
```

### `reactive:redstone`
When present, the block will emit a redstone signal of the specified strength at all times.

Defined like so:
```json
"reactive:redstone": 13
```

### `reactive:redstone_melting`
When present, the block, upon receiving a redstone signal, change its model temporarily to the `gel` model. Recall that the `gel` model allows entities to pass through the block.

Defined like so:
```json
"reactive:redstone_melting": {}
```

### `reactive:self_defense`
When present, the block will zap players who attempt to break it repeatedly, dealing the specified amount of damage with each hit.

Defined like so:
```json
"reactive:self_defense": 2.0
```


### `reactive:semitangible`
When present, the block will act as a solid block except for entities that are sneaking, who will be allowed to drop through. If present alongside intangible, it will not have any effect.

Defined like so:
```json
"reactive:semitangible": {}
```

### `reactive:warping`
When present, the block will periodically teleport to an adjacent unoccupied space.

Defined like so:
```json
"reactive:warping": {}
```
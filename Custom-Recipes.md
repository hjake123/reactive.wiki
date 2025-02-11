# Specifying Powers
Whenever you need to write a Power into one of the following recipes 
(in the 'reagent' sections), you may use any of the following values:
```
reactive:body
reactive:blaze
reactive:caustic
reactive:curse
reactive:light
reactive:mind
reactive:soul
reactive:verdant
reactive:vital
reactive:warp
reactive:esoteric_x
reactive:esoteric_y
reactive:esoteric_z
reactive:omen
reactive:flow
reactive:astral
```

# Specifying Reactants
Reactants are the input ingredients for these recipes. They can be specified as an item or tag, like so:
```
"reactant": {
    "item": "namespace:input_item"
 }
```
```
"reactant": {
    "tag": "namespace:tag"
}
```
Note that you don't need to use the '#' character when specifying a tag.

# Specifying Products
Products are the output items for these recipes. They are specified in standard item stack notation, like so:
```
"product": {
    "id": "namespace:output_item"
}
``` 
Note that you can add a count or components to this output.

# Power Release Recipes
```json
{
  "type": "reactive:dissolve",
  "reactant": {
    "item": "namespace:input_item"
  },
  "product": {
    "id": "namespace:output_item"
  },
  "needs_electricity": false
}
```
These recipes do not require that an item is a power source; they simply happen when any quantity of the reactant is added to the Crucible.

"needs_electricity" causes the recipe to require that electrical charge is present in the Crucible for the recipe to work. If it is omitted, false will be assumed by default.

Note that if "needs_electricity" is true and an item is a power source, non-electrified Crucibles will **still break down the item**! It would simply not return any byproduct.

# Transmute Recipes
```json
{
  "type": "reactive:transmutation",
  "reactant": {
    "item": "namespace:input_item"
  },
  "product": {
    "id": "namespace:output_item"
  },
  "reagents": ["reactive:power1", "reactive:power2", ...],
  "min": 1300,
  "cost": 1000,
  "needs_electricity": false
}
```
These recipes are like Dissolve recipes, but they have a Power requirement.

"min" refers to the minumum total power balance that must be present for the transmutation to occur.

"cost" refers to the amount of power used (split between the reagents) by each operation.

"needs_electricity", as above, makes the recipe require that the Crucible is electrified.

# Precipitation Recipes
Though the mod doesn't describe them in JEI, there are also Precipitation Recipes, which cause items to be generated without a catalyst item. Their format is:
```json
{
  "type": "reactive:precipitation",
  "product": {
    "id": "namespace:output_item"
  },
  "reagents": ["reactive:power1", "reactive:power2", ...],
  "min": 750,
  "cost": 250,
  "reagent_count": 2,
  "needs_electricity": false
}
```
"min" and "cost" are the same as for transmutation.

"reagent_count" is the number of reagents from the list that are chosen. Which ones are required can therefore be made world-specific. If this value is equal or higher than the number of reagents given, all will be required. Note that adding too many of these recipes would be bad for performance and might make some reactions hard or impossible to cause.

"needs_electricity" is as above.

All recipes support item stack definitions with "count" greater than 1.
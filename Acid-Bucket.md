Acid Buckets place Acid Blocks, dangerous red-colored blocks.

![acid puddle](https://github.com/hjake123/reactive/assets/5803666/28af34a0-5598-43a7-a9b9-5e0297c7999c)

Acid Blocks behave much like Powder Snow, but have the following effects on entities and the block below them:

| Type | Effect of Acid|
|---|---|
| Living Entity | Takes constant burning damage and is slowed |
| Item Stack | Items are removed from the stack (1 / tick) |
| Item with Durability | Durability is degraded (3 points / tick) |
| Dirt or Grass Derivative Block | Transformed into Coarse Dirt |
| Leaves and Plants | Acid moves down and overwrites the block immediately |
| Log, Plank, Wool, Carpet, or Dripstone | Acid occasionally moves down and overwrites the block |
| Copper | Weathering process is accelerated |

Any blocks in the ```acidImmune``` tag are not subject to these effects.


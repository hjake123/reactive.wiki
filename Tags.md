# Block Tags
The ```reactive:acid_immune``` block tag decides which blocks are immune to being dissolved by [blocks of acid](https://github.com/hjake123/reactive/wiki/Acid-Bucket).

The ```reactive:can_be_generated``` block tag decides which blocks are created spontaneously by [[Unformed Matter]]. The reaction to create this is hard to start, but can be made maintained with renewable resources.

The ```reactive:do_not_displace``` block tag is a deny list for blocks that don't behave when [displaced](https://github.com/hjake123/reactive/wiki/Displacement). This includes multi-part blocks like doors and piston heads, since displacement can cut them in half. Blocks above the configured hardness are already immune.

The ```reactive:do_not_make_fall``` block tag is a deny list for blocks that do not fall when adjacent to a Motion Salt Block. Blocks above the configured hardness are already immune.

The ```reactive:displacement_conductive``` block tag defines which blocks are allowed to act as a bridge between Framed Motion Salt Blocks during displacement. These blocks are immune to displacement as a side effect.


# Power Source Item Tags
Any item can be added as a power source by adding it to one of these following tags:
```
reactive:body_sources
reactive:caustic_sources
reactive:curse_sources
reactive:light_sources
reactive:mind_sources
reactive:soul_sources
reactive:verdant_sources
reactive:vital_sources
reactive:warp_sources
reactive:omen_sources (Game version 1.21.1+ only)
reactive:flow_sources (Game version 1.21.1+ only)
```
Note that blaze sources cannot be added.
To specify that an item is "high potency", i.e. that it should return substantially more power than normal, assign it to the tag ```reactive:high_potency```.
Please take care not to replace my tag definition unless you want to overwrite my assignments of items to powers.
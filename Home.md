# Deep Resonance

This wiki is about the Deep Resonance power generation mod for Minecraft 1.7.10. For now this mod doesn't exist yet so you cannot find real documentation here currently.

## Current plans

Here is a description of the current plans for this mod. The basic idea is that you find Resonating Crystal Ore in the world and use the machines implemented in this mod to generate crystals from that. These crystals can then be used to geenrate power.

### Worldgen:

This mod will add two types of worldgen:  
 **1.** Resonating Crystal ore. At redstone level and slightly more common then diamond (but not much).  
 **2.** Almost nearly empty and not very pure crystals in caves. These are rare.

### Pollution:

If you generate power from unpure crystals (more on this later) you will have a chance of polluting the environment. Depending on how long this goes on, how powerful the crystal is and how many crystals you have this can affect a larger or smaller area. It is important to try to make your crystals as pure as you can. After an area is polluted and no new pollution is generated it will slowly start 'cleaning up' again after some time. In a strongly polluted area all living things will die (plants + animals) and you will get various effects like poison, hunger, ...

### Resonating Crystal Liquid:

This most important feature of this mod is the Resonating Crystal Liquid (RCL in short). You will generate this liquid from the ore and then refine, infuse and crystallize it using various machines provided in this mod. This liquid has several attributes:

* Quality: this basic attribute of a liquid controls the quality and is determined at the time the liquid is generated. A low quality liquid can never be purified or enhanced beyond various levels.
* Purity: the purity of a liquid is an important attribute which controls how much pollution a crystal made from this liquid will add to the world.
* Power: the power factor controls how much RF/t can be generated from a crystal made from this liquid. You can change this by infusing the liquid with various materials.
* Lasting time: this factor controls how long this crystal will be able to generate power. You can again change this by infusing the liquid with various materials.
* Crystallizing time: it takes a while to crystallize the liquid into crystals. This factor can reduce that time and is again influenced by infusing various materials.

Because regular fluid tanks have no idea on the specific attributes that RCL has Deep Resonance provides its own tank. This will be a multiblock that supports all liquids but has specific support for RCL by 'mixing' the attributes. For example, if you have a thank containing 1000mB of 70% pure liquid and you add another 1000mB of 90% pure liquid you will end up with 2000 mB of 80% pure liquid. The same for the other attributes of a liquid.

This mod will also provide fluid pipes which also support the RCL attributes.
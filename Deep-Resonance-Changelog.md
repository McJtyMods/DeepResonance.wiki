### 0.2.2:
* Fixed a dependency on a version of ElecCore that hasn't been released yet.

### 0.2.1:
* Fixed a compatibility issue with WAILA.

### 0.2.0:
* Needs McJtyLib 1.3.0.
* Needs ElecCore 1.4.130.
* The first usable release of Deep Resonance. In this version the powergen works but you can only use naturally spawned crystals since it is not yet possible to make your own crystals. So do not expect a lot of power with this right now (about 104 RF/tick maximum with a naturally spawned crystal).
* **Warning:** all powergen, radiation, and explosion strength values in this version of Deep Resonance are not guaranteed to remain as they are now. This is still work in progress and things may be rebalanced in various directions.
* Note that if you had crystals of DR 0.1.0 then these will be upgraded because I made the power level too small. This is done automatically for all crystals that are on the ground. If you have a mined crystal in a chest then putting it down will upgrade it.
* Crystals explode (violently) when another explosion triggers near them. This depends on the strength and power of a crystal. Naturally spawned crystals are not as bad.
* Exploding crystals as well as generating power from dirty crystals (which includes the naturally spawned crystals) will generate radiation. This radiation will cause various bad effects like hunger, poison and so on. The radiation of natural crystals is limited in radius and strength. There are no ways yet to counter this radiation. Turning off a generator will slowly remove the radiation (can take a while).
* Implemented a radiation meter. This is capped to radiation of strength 200000 which you will normally never encounter with the crystals you can get right now.
* Implemented the generator multiblock. This multiblock needs one or more generators, one energy collector (only one will work correctly, in the future it will be made sure that you can only use one), and one generator controller to turn the generator on (with redstone). A generator block can handle up to two crystals as well as up to 10000RF/tick. For more crystals you need more generators.
* Internally Elec332 did a lot of work on the fluid system and the smelter. Since this is not ready yet these blocks have not been enabled. That's for a future release.
* 'nanakisan' contributed a better looking crystal model.

### 0.1.0:

* First release. This version is only about oregen. Both for the resonating ore as well as the crystals. Nothing else can be done with this mod. As such this mod is not useful unless you want to make a new world that already contains the ores for later.
* Deep Resonance also requires McJtyLib 1.1.0 (this implies that if you have RFTools and wants to add Deep Resonance you must upgrade RFTools to 3.21).
* Note the ore is relatively rare (a bit more common then diamond but spawns between 2 and 30 so might be harder to find). The crystals are very rare. They only spawn in caves and you will be lucky if you find one :-)
* Implemented retrogen. I have tested this and it appears to work but use at your own risk! Don't come complaining to me if your base is suddenly replaced with resonating ore. Make backups first in any case. Retrogen is disabled by default. You can enable it in the config (config/deepresonance/main.cfg).
* Made sure RFTools adds a dimlet for resonating ore and also configures it to rarity 5.
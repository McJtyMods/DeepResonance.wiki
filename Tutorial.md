In this tutorial I will go in detail over the entire process as presented in this screenshot:

![](http://i.imgur.com/bYo5W7h.png)
(full screen link: http://i.imgur.com/bYo5W7h.png)

The numbers used on the screenshot will also be mentioned in the tutorial below.

## Introduction

First a bit of information about the numbers. RCL (resonating crystal liquid) and crystals have three important attributes in common:
* Purity: this is how pure the crystal is. Purity has an effect on the total power and RF/t (see below) as well as how much radiation (pollution) will be generated when the crystal is generating power. It is very important to get purity as high as you can as this reduces radiation as well as increases power efficiency.
* Strength: this is a number between 0 and 100% and it indicates the total amount of RF that this crystal can produce (given optimal purity). A crystal with strength 100% (and purity 100%) would produce 500 million RF total.
* Efficiency: this is a number between 0 and 100% and it indicates how efficient the crystal is at producing that RF. In other words, this number corresponds to the RF/t. A crystal with 100% efficiency (and purity 100%) would produce 20000 RF/t.

In addition to those three attributes a crystal also has a total amount of power that is left. A crystal that is freshly created will have 100% power. A depleted crystal will have 0% power.

RCL also has an additional attribute which is the quality. The quality of a liquid is a very important attribute that is determined at the very first stage when the liquid is first created (by the smelter). It is important to have this quality at 100% as otherwise all further stages of the RCL processing will be affected negatively. For example, it will not be possible to purify bad quality RCL as high and future (not implemented) enhancing processes will also not work as effecitvely.

## The Smelter

The smelter (2) is where it all starts. This machine needs a little bit of RF to melt resonating ore into RCL. In addition to RF this machine also needs a tank filled with lava below the smelter (1). It is important that the tank contains between 40 and 60% lava! Here is what happens depending on the amount of lava in the tank:
* Below 25%: nothing happens. No RCL is produced, no ore is wasted.
* Between 25 and 40%: RCL is produced but with reduced quality and at slower speeds
* Between 40 and 60%: RCL is produced with best quality (quality equal to 100%). Closer to 60% will make it produce RCL faster but be careful not to exceed 60%
* Between 60 and 75%: RCL is produced at higher speeds but strongly reduced quality. Avoid this at all costs!
* Beyond 75%: the ore is simply wasted. It is melted but no liquid is procuded

To get a lava tank constantly filled between 40 and 60% you can use a vanilla comparator on the tank (and some other redstone logic) or you can use the RFTools liquid monitor.

If all goes well the smelter will produce RCL of quality 100%, efficiency 10%, strength 10% and purity 10% and insert it in the tank above the smelter (3).
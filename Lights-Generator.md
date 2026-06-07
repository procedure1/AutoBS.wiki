## Auto Lights Generator

`Auto Lights` automatically adds basic lighting events to maps that don't have them. This only works older environments before Weave and the 360 environment. Modern GLS environments are not supported. Thanks to Loloppe (based on their ChroMapper-AutoMapper)! I made many changes so anything crappy is my fault :) The 360 environment is very low-key with dim, narrow lasers compared to modern environments. Since the 360 environment doesn't work with v3 `GLS` lights (Group Lighting System), new `OST maps` converted to 360 have no lights in the 360 environment without `Auto Lights`. You can choose to add `boost` lighting events as well. And 360-environment lasers are fat and bright to enliven the boring 360 environment. Human-crafted lights are best, machine-made lights are OK, no lights suck! (I am considering adding automatic lighting for GLS environments as well in the future.)

- Note: Aeroluna's `Technicolor` mod is awesome with 360fyer if you play a lot of 360 maps.

<p align="center"><img src="https://github.com/procedure1/AutoBS/blob/bs-1.42/AutoBS-Big-Lasers-Big-Walls-Technicolor.gif" alt="Aeroluna's Technicolor mod "></p>


| Option                       | Description                                                                                                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Big 360 Lasers**           | Default: **True**. Scales up laser sizes in 360 environments. The stock 360 environment has small, weak lasers without this.                                                                |
| **Bright 360 Lights**        | Default: **True**. Brightens low-key lights in 360 environments. The base 360 environment laser set is fairly dim without this.                                                                |
| **Boost Lighting Events**    | Default: **True**. Adds “boost” lighting events to maps that don’t have them, giving lights another set of colors. Use Beat Saber **COLORS → OVERRIDE DEFAULT COLORS** to set boost colors. |
| **Enable Auto Lights** | Uses note-based automatic lighting for maps without lights. Based on ChroMapper-AutoMapper by Loloppe (tweaked for AutoBS; any issues are my fault!).  This only works for 360 and the older environments before Weave.  ***Modern GLS environments are not supported.***                |
| **Strobe Multiplier**     | Default: **1**. Lower this to reduce the number of strobe sessions. 0 is OFF. |
| **Strobe Max Duration**     | Default: **5s**. Lower this for shorter strobe sessions. |
| **Strobe Brightness Mult**     | Default: **1**. Controls the brightness of strobe lights. |
| **All Lights Frequency Multiplier**     | Default: **1.0**. Scales how frequently auto light events are placed. Lower this to reduce the number of events. |
| **All Lights Brightness Multiplier**    | Default: **1.0**. Scales the brightness of auto lights. Increase to make the overall light show brighter.   |
| **Light Style**              | Default: **Med Flash**. Chooses the auto lighting style. Styles lower in the list are less and less strobe-like. This is not related to 'strobe lights' which set above separately. |
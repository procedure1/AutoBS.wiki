## Mixed Reality Portals

Create circular or rectangular portals to see Beat Saber through a floating mixed reality window. There is a ring-style portal for 360 maps. 

<p align="center"><img src="https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/Beat-Saber-AutoBS-Mod-Mixed-Reality-Portals.gif" alt="AutoBS Auto Mixed Reality Portals"></p>

- <a href="https://youtu.be/hWK7pK1p87s" target="_blank">Video Tutorial</a>

### NOTE: Requires `ALVR` or `Virtual Desktop App`.
- `Virtual Desktop App` -- Turn on Streaming > VR Passthrough > Environment checkbox. 

Configure Virtual Desktop's VR Passthrough setting: Pure Green Color (red:0, green:255, blue:0), Similarity: 10%, Smoothness: 25%, Opacity: 50%. These settings work well for me but feel free to play with them. It's best to use Beat Saber custom color schemes to avoid pure green in your maps. (The AutoBS config file has 'MixedRealityGreenScreenColor' which lets you change the passthrough color if you prefer another color besides green.)

| | |
|--|--|
| ![AutoBS Beat Saber Automation Mod Mixed Reality Portal Setup](https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/Virtual-Desktop-Configuration-1.jpg) |  ![AutoBS Beat Saber Automation Mod Mixed Reality Portal Setup](https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/Virtual-Desktop-Configuration-2.jpg) |

- `ALVR Streamer App` (ALVR Dashboard.exe) -- Go to Settings > Video > Turn on Passthrough > Use RGB Chroma Key

Configure Red => 0, Green => 255, Blue => 0. Distance Threshold => 40 or greator. Feathering => 50 or greator. These settings work well for me but feel free to play with them. It's best to use custom Beat Saber color schemes to avoid pure green in your maps. (The AutoBS config file has 'MixedRealityGreenScreenColor' which lets you change the passthrough color if you prefer another color besides green.)

<p align="center"><img style="width: 600px !important;" src="https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/ALVR - Settings-Video-Passthrough.jpg" alt="ALVR Settings>Video>Passthrough"></p>


# AUTOBS Menus

| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Portal Shape** | Default: **Round**. Choose whether the portal aperture is ROUND or RECTANGULAR for Standard maps. |

***Round Portals***
| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Diameter** | Default: 4.2m. Diameter of the round portal. Set to 0 to disable portal. |
| **Height from Floor** | Default: **0.2 m**. Set the distance from the floor to the bottom of the portal. |
| **Forward Offset** | Default: **3 m**. Moves the portal forward or backwards. |

***Rectangular Portals***
| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Width** | Default: 3.8m. Width of the rectangular portal. Set to 0 to disable the portal. |
| **Height** | Default: 3.1m. Height of the rectangular portal. Set to 0 to disable the portal. |
| **Height from Floor** | Default: **0 m**. Set the distance from the floor to the bottom of the portal. |
| **Forward Offset** | Default: **3 m**. Moves the portal forward or backwards. |

***360/90 Map Portals***
| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Diameter** | Default: 10m. Diameter of the portal. Set to 0 to disable the portal. |
| **Ceiling Height** | Default: **3.5 m**. Set the height of the ceiling opening. Set to 0 to disable the ceiling. |

***Menu Portals***
| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Menu Portal Style** | Choose the menu environment mixed reality portal style. |
| **Style3 Forward Offset** | Default: **0.3 m**. Moves the STYLE3 portal forward or backward in the menu environment. |
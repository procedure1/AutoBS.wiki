## Camera Alignment Tool for Mixed Reality Recording

- NOTE: If you use the LIV app, then this tool is NOT really relevant.

`Mixed Reality Portals` and the `CameraPlus` mod together allow a new way, in my opinion, to help record mixed reality videos using green screen to place your physical body into the virtual Beat Saber environment. For your virtual sabers to line up with your hands and controllers in the real world, your virtual camera must line up perfectly with your real camera. This tool can make aligning the cameras a little easier. But this technique is a lot more work than the automated process provided by LIV.

## Step 1 

A JSON config file setting is provided to display a configurable grid in Beat Saber that can be used to help align the cameras. 
Edit the `Beat Saber/UserData/AutoBS.json` config file in Notepad or other text editor. Set `EnableCameraAlignmentGrid1` = true to display the grid. `CameraAlignmentGrid1OriginFeet` defaults to grid axis origin x,y,z at 0,0,0. 

This will show a grid centered at the exact location where you stand when you reset your center space in Beat Saber when holding the meta button on your controller for Quest devices. The 2nd grid (`EnableCameraAlignmentGrid2`) should be placed closer or further from the camera to provide additional perspective.

Optionally set `CameraAlignmentGridDisplayLines` = true to show full grid lines or false to show grid intersection markers only. 

`CameraAlignmentGridUnitSizeFeet` defaults to 3 feet as the grid unit spacing size.

A more advanced and cleaner option to grids exists called `Vertical Marker Sets`. Set `EnableCameraAlignmentVerticalMarkerSet1` to display the first marker set. Up to 3 sets are available. These remove a lot of the clutter from the grids but are more likely to need repositioning based on your camera position and play space size.

| | |
|--|--|
| ![AutoBS Mod Camera Alignment Grids](https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/AutoBS%20Camera%20Alignment%20Grid%20-%20no%20tripods.jpg) |  ![AutoBS Mod Camera Alignment Marker Sets](https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/AutoBS%20Camera%20Alignment%20Grid%20%20-%20Marker%20Sets%20Only.jpg) |

## Step 2

Stand exactly where you plan to record yourself. Mark your feet with tape and place a mark on the wall or greenscreen at the point you are staring at so that you can reset your play space again to this exact position in the future.

## Step 3

Using `AutoBS Mixed Reality Portals`, you can see the grid floating in your apartment. You can then place light stands (or similar objects) with tape marks lined up with the virtual grid intersection markers. I place one stand at the left grid edge and a second light stand at one of the grid lines from the 2nd grid. I also put a tape mark on the floor under each light stand. 

## Step 4

Then using `CameraPlus` Mod (easier than using Camera2 Mod for this particular use case), you can position your virtual camera on top of your real camera which you can also see in the AutoBS Mixed Reality Portal. 

## Step 5

Then in `Virtual Desktop`, observe `OBS` (or whatever recording software you use to composite your greenscreen with Beat Saber). You can see the light stands with tape marks and your virtual grid markers together. You need to see OBS and Beat Saber at the same time in Virtual Desktop. Now in Virtual Desktop, right click Beat Saber to get CameraPlus camera settings to pop-up, where you can manipulate your virtual camera's FOV, rotation and position in precise increments until the light stand tape marks line up with the virtual grid markers. Your virtual and real camera are now aligned!

| | |
|--|--|
| ![AutoBS Mod Camera Alignment Grids](https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/AutoBS%20Camera%20Alignment%20Grid%20-%20Both%20Tripods.jpg) |  ![AutoBS Mod Camera Alignment Marker Sets](https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/AutoBS%20Camera%20Alignment%20Grid%20live.jpg) |

## Step 6

Now you can turn off the grid and use the floor and wall tape marks to reset your space if needed when you are ready to record.

Video tutorial link coming soon. 

AutoBS.json file default settings:
```json
"EnableCameraAlignmentGrid1": false,
  "CameraAlignmentGrid1OriginFeet": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "EnableCameraAlignmentGrid2": false,
  "CameraAlignmentGrid2OriginFeet": {
    "x": 0.0,
    "y": 0.0,
    "z": -3.0
  },
  "EnableCameraAlignmentVerticalMarkerSet1": false,
  "CameraAlignmentVerticalMarkerSet1OriginFeet": {
    "x": -3.0,
    "y": 0.0,
    "z": 0.0
  },
  "EnableCameraAlignmentVerticalMarkerSet2": false,
  "CameraAlignmentVerticalMarkerSet2OriginFeet": {
    "x": 0.0,
    "y": 0.0,
    "z": -3.0
  },
  "EnableCameraAlignmentVerticalMarkerSet3": false,
  "CameraAlignmentVerticalMarkerSet3OriginFeet": {
    "x": 3.0,
    "y": 0.0,
    "z": -3.0
  },
  "CameraAlignmentGridDisplayLines": true,
  "CameraAlignmentMarkerDiameterFeet": 0.02,
  "CameraAlignmentGridUnitSizeFeet": 3.0,
```
## Table Of Contents:
1. [How To Enable A Fog Crosshair:](https://github.com/xJeebsx/SakiHUD/wiki/Enabling-a-HUD-Crosshair#how-to-enable-a-fog-crosshair)
2. [How To Enable A Knuckles Crosshair:](https://github.com/xJeebsx/SakiHUD/wiki/Enabling-a-HUD-Crosshair#how-to-enable-a-knuckles-crosshair)
3. [How To Enable A Garm3n Crosshair:](https://github.com/xJeebsx/SakiHUD/wiki/Enabling-a-HUD-Crosshair#how-to-enable-a-garm3n-crosshair)
4. [How To Change HUD Crosshair Colours:](https://github.com/xJeebsx/SakiHUD/wiki/Enabling-a-HUD-Crosshair#how-to-change-hud-crosshair-colours)

## How To Enable A Fog Crosshair:
1. Navigate to your HUD located under __Steam/steamapps/common/Team Fortress 2/tf/custom/SakiHUD__ and open up the _scripts_ folder. Inside of this folder is a folder labelled _crosshairs_.
2. Inside of the crosshairs folder is a set of .res files that represent the 3 different crosshair packs that are currently available for HUDs. There are .png files inside to show which label text represents which crosshair. Open _fog_crosshairs.res_.
3. Inside of this .res file there is a bunch of definitions for different styles and different sizes of crosshairs. Simply scroll to the one that you want (they all have comments on them describing what they are) and change the _labelText_ field to the character represented in the .png file for the crosshair you want to enable.
4. After that, change the _visible_ field from __0__ to __1__ and save the .res file.

## How To Enable a Knuckles Crosshair:
1. Navigate to your HUD located under __Steam/steamapps/common/Team Fortress 2/tf/custom/SakiHUD__ and open up the _scripts_ folder. Inside of this folder is a folder labelled _crosshairs_.
2. Inside of the crosshairs folder is a set of .res files that represent the 3 different crosshair packs that are currently available for HUDs. There are .png files inside to show which label text represents which crosshair. Open __knuckles_crosses.res__.
3. Inside of this .res file there is a single definition for the crosshair. Change the _labelText_ field to the character represented in the .png file for the crosshair you want to enable.
4. After that, change the _visible_ field from __0__ to __1__ and save the .res file.

## How To Enable A Garm3n Crosshair:
1. Navigate to your HUD located under __Steam/steamapps/common/Team Fortress 2/tf/custom/SakiHUD__ and open up the _scripts_ folder. Inside of this folder is a folder labelled _crosshairs_.
2. Inside of the corsshairs folder is a set of .res files that represent the 3 different crosshair packs that are currently available for HUDs. There are .png files inside to show which label text represents which crosshair. Open __garm3n_crosshairs.res__.
3. Inside of this .res file there is a bunch of definitions for the different crosshairs this crosshair back has to offer. They are all pretty clearly labelled for what they are so scroll down to the one you want to enable and change the _visible_ field from __0__ to __1__ and save the .res file.

## How To Change HUD Crosshair Colours
1. Inside of the .res file for the crosshair you just enabled in the previous steps, there is going to be a field labelled __fgcolor__ with a bunch of numbers assigned to it. These numbers follow the rgba format (in HTML). Change the first three numbers (R G B) to your desired colour.
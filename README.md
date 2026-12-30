# Death Effects Revamped v1.1

By RetchERezzed

> Death Effects Revamped for Titan Quest Anniversary Edition with growing corpse pools and installation instructions

**[Download the latest version](https://github.com/RetchERez/Death-Effects-Revamped/releases/latest)**

Titan Quest Anniversary Edition

## Blood Pools Need One Copy Step

Subscribe to receive the mod and its GameFolder files  
Copy the three files inside GameFolder beside TQ.exe once to enable pools  
Steam downloads the files but does not perform this copy

Full download and instructions  
https://github.com/RetchERez/Death-Effects-Revamped/releases/tag/v1.1

Death Effects Revamped v1.1 brings the original Death Effects visuals to the  
Anniversary Edition campaign and expansions and adds pools
that spread beneath fallen creatures. Original effects include blood spray,
insect fluid, feathers from crows, harpies and vultures, and creature-specific
effects such as demonic flames and djinn dispersal.

## Features

* Original effects restored on 1,885 creature records, including 59 with feathers
* Death spray particles are 15% larger
* Pool coverage for 3,168 eligible creature records across the campaign and expansions
* Creature-specific pool colors for beasts, insectoids, crustaceans, demons and undead
* One pool per eligible corpse, growing outward over about a second and a half after it lands
* Pool footprints are 25% wider and longer across all creature types
* Pool cleanup tied to the game's corpse removal
* Automatic activation with no hotkey

Coverage counts refer to game records, including creature variants. They
overlap because a creature can have an original effect and an added pool.  
Pool colors follow creature anatomy. Liquid spray colors follow the same
color families where both effects are present. Plants and solid elementals
can keep their death visuals without an added pool. Protected scripted deaths
retain their native behavior.

## Installation For Workshop Subscribers

1. Subscribe and wait for the download to finish then close Titan Quest
2. In Steam right click Titan Quest Anniversary Edition and choose Manage then Browse local files
3. Keep that game folder open and open a second Explorer window at the same location
4. In the second window go up twice to steamapps then open the folder below

workshop\content\475150\3837913849\Death Effects Revamped v1.1\GameFolder

5. Copy these three files from GameFolder into the game folder beside TQ.exe

BGR_Landing_v114.asi  
BGR_Landing_v114_payload.dll  
winmm.dll

6. Start Titan Quest and enable Advanced Effects in video settings

Activate Death Effects Revamped v1.1 through Custom Quest  
Accept the bounce mod message then choose Play Titan Quest and load your character

Activate the Custom Quest again after restarting the game or returning to the main menu

If pools already work from v1.0 the installed helper files remain compatible  
If the Workshop folder still says v1.0 wait for the v1.1 update to download  
If you already use an ASI loader follow the loader note below

## Manual Install Without Workshop

Download Death_Effects_Revamped_v1.1.zip from the release page and choose Extract All  
Close Titan Quest  
Copy Death Effects Revamped v1.1 into Documents\My Games\Titan Quest - Immortal Throne\CustomMaps  
Create CustomMaps if needed  
Copy the three files from GameFolder beside TQ.exe  
Launch through Custom Quest as described in step 6 above

## Existing ASI Loader

If you already use a compatible ASI loader keep it and skip the bundled winmm.dll  
Place BGR_Landing_v114.asi and BGR_Landing_v114_payload.dll together where your loader can find the ASI file

## Removing The Helper

Close Titan Quest  
Remove BGR_Landing_v114.asi and BGR_Landing_v114_payload.dll from the game folder  
Remove the bundled winmm.dll only if you installed it for this mod and no other mod needs it

## Compatibility

Supported game version is Titan Quest Anniversary Edition 2.10.21415 on  
Windows, Steam public build 19471007. The included pool helper is verified
against the 32-bit Game.dll and Engine.dll from this build.

Supported campaign content

* Titan Quest base campaign
* Immortal Throne, included in Anniversary Edition
* Ragnarök
* Atlantis
* Eternal Embers

The game still controls corpse lifetime and the shared decal budget. A pool
can be skipped if the game cannot find suitable ground beneath the body.  
After 16,383 tracked pools in one game session, new pools appear at full size
and use the game's decal cleanup until you restart.

## Changelog

Version 1.1

* Included all three pool helper files inside the Workshop mod folder
* Added subscription installation instructions with the exact Workshop item path
* Added a GitHub release download for manual installs
* Retained the tested v1.0 gameplay assets and helper binaries

Version 1.0

* Restored compatible Death Effects particles and textures in the Anniversary Edition database
* Retained original creature effects and extended compatible spray coverage to eligible campaign and expansion creatures
* Added creature-specific pools with centered growth and corpse-linked cleanup
* Increased pool width and length by 25% for every pool type
* Increased death spray particle size by 15% and aligned insectoid, crustacean and demon spray colors with their pools
* Set detached imported emitters to play once
* Added fallback spray for eligible creatures whose original frost-blood assets were missing

## Credits

Death Effects was created by i.n.s.a.n.e. The Anniversary Edition port
and updated effects are by nargil66. Retch assembled Death Effects Revamped v1.1
and added the pool system. Special thanks to nargil66 for granting Retch
permission to release this version.

Original release  
https://titanquestfans.net/index.php?topic=581.0

Permission discussion  
https://titanquestfans.net/index.php?topic=581.15#msg21831

## Loader Credit

The included winmm.dll is Ultimate ASI Loader by ThirteenAG and contributors.
https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/tag/v10.0.2

MIT License

Copyright (c) 2023 ThirteenAG

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR  
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,  
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE  
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER  
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,  
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE  
SOFTWARE.

## Legal

Unofficial fan mod. You need your own copy of the game. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch

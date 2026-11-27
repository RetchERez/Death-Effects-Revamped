Death Effects Revamped v1.1
Titan Quest Anniversary Edition

GETTING BLOOD POOLS

Workshop subscribers receive the mod and all three GameFolder files together
Steam downloads them into Workshop storage
Pools need one additional copy step so Titan Quest can load the helper

Subscribe
Open the downloaded mod folder and its GameFolder folder
Copy the three files inside GameFolder beside TQ.exe
Activate the mod through Custom Quest

The full release is also available here
https://github.com/RetchERez/Death-Effects-Revamped/releases/tag/v1.1

Death Effects Revamped v1.1 brings the original Death Effects visuals to the
Anniversary Edition campaign and expansions and adds pools
that spread beneath fallen creatures. Original effects include blood spray,
insect fluid, feathers from crows, harpies and vultures, and creature-specific
effects such as demonic flames and djinn dispersal.

FEATURES

- Original effects restored on 1,885 creature records, including 59 with feathers
- Death spray particles are 15% larger
- Pool coverage for 3,168 eligible creature records across the campaign and expansions
- Creature-specific pool colors for beasts, insectoids, crustaceans, demons and undead
- One pool per eligible corpse, growing outward over about a second and a half after it lands
- Pool footprints are 25% wider and longer across all creature types
- Pool cleanup tied to the game's corpse removal
- Automatic activation with no hotkey

Coverage counts refer to game records, including creature variants. They
overlap because a creature can have an original effect and an added pool.
Pool colors follow creature anatomy. Liquid spray colors follow the same
color families where both effects are present. Plants and solid elementals
can keep their death visuals without an added pool. Protected scripted deaths
retain their native behavior.

INSTALLATION

Workshop subscribers

1) Subscribe to Death Effects Revamped v1.1 and wait for Steam to finish downloading
2) Close Titan Quest
3) In your Steam Library right click Titan Quest Anniversary Edition
4) Choose Manage then Browse local files
5) Keep this game folder open because it contains TQ.exe
6) Open a second Explorer window at the same game folder
7) Go up two folders to steamapps
8) Open workshop then content then 475150 then 3837913849
9) Open Death Effects Revamped v1.1 then GameFolder
10) Copy the three files listed below into the first window beside TQ.exe

BGR_Landing_v114.asi
BGR_Landing_v114_payload.dll
winmm.dll

Copy the files inside GameFolder directly into the game installation folder
The pool files come with the subscription and do not require another download
Steam cannot perform this copy automatically
Perform it once and repeat it when an update instructs you to replace the helper

If Steam is still downloading or updating wait for it to finish before opening
the Workshop item folder
If the folder still shows v1.0 the v1.1 update has not arrived yet

Full ZIP without a Workshop subscription

Download Death_Effects_Revamped_v1.1.zip from the release page above
Right click the ZIP and choose Extract All before continuing

1) Close Titan Quest
2) Copy Death Effects Revamped v1.1 into Documents\My Games\Titan Quest - Immortal Throne\CustomMaps
3) Copy the three files inside GameFolder into the game installation folder beside TQ.exe

Create CustomMaps if needed
Choose the subscribed copy or the manually installed copy when activating the mod

Existing ASI loader users

If you already use a compatible ASI loader keep it and skip the bundled winmm.dll
Place BGR_Landing_v114.asi and BGR_Landing_v114_payload.dll together where your
loader can find the ASI file

Launching the mod

1) Start Titan Quest and enable Advanced Effects in the video options
2) Activate Death Effects Revamped v1.1 under Custom Quest
3) Click OK on the expected bounce mod notice
4) Choose Play Titan Quest and load your character

Repeat Custom Quest activation after restarting the game or returning to the main menu
Growing pools appear beneath eligible corpses after they land

UPDATING FROM v1.0

Workshop subscribers receive the v1.1 mod folder through Steam
The three helper files are the same binaries used by v1.0
If you already installed them and pools work the same files remain compatible
Activate the v1.1 Custom Quest entry
Manual installs can move the older mod folder outside CustomMaps to avoid duplicate entries

REMOVING THE POOL HELPER

Close Titan Quest
Remove BGR_Landing_v114.asi and BGR_Landing_v114_payload.dll from the game folder
Remove the bundled winmm.dll only if you installed it for this mod and no other mod needs it
Unsubscribe or remove the Custom Quest folder to remove the database effects

COMPATIBILITY

Supported game version is Titan Quest Anniversary Edition 2.10.21415 on
Windows, Steam public build 19471007. The included pool helper is verified
against the 32-bit Game.dll and Engine.dll from this build.

Supported campaign content

- Titan Quest base campaign
- Immortal Throne, included in Anniversary Edition
- Ragnarök
- Atlantis
- Eternal Embers

The game still controls corpse lifetime and the shared decal budget. A pool
can be skipped if the game cannot find suitable ground beneath the body.
After 16,383 tracked pools in one game session, new pools appear at full size
and use the game's decal cleanup until you restart.

CHANGELOG

Version 1.1

- Included all three pool helper files inside the Workshop mod folder
- Added subscription installation instructions with the exact Workshop item path
- Added a GitHub release download for manual installs
- Retained the tested v1.0 gameplay assets and helper binaries

Version 1.0

- Restored compatible Death Effects particles and textures in the Anniversary Edition database
- Retained original creature effects and extended compatible spray coverage to eligible campaign and expansion creatures
- Added creature-specific pools with centered growth and corpse-linked cleanup
- Increased pool width and length by 25% for every pool type
- Increased death spray particle size by 15% and aligned insectoid, crustacean and demon spray colors with their pools
- Set detached imported emitters to play once
- Added fallback spray for eligible creatures whose original frost-blood assets were missing

CREDITS

Death Effects was created by i.n.s.a.n.e. The Anniversary Edition port
and updated effects are by nargil66. Retch assembled Death Effects Revamped v1.1
and added the pool system. Special thanks to nargil66 for granting Retch
permission to release this version.

Original release
https://titanquestfans.net/index.php?topic=581.0

Permission discussion
https://titanquestfans.net/index.php?topic=581.15#msg21831

LOADER CREDIT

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

# Rise of Civilizations: stage 7, eight ages and national towns

Open `index.html` in Chrome or Edge. It works offline. To host it, upload `index.html` to htdocs.

## Folders
- `index.html`: the complete game in one file
- `characters/`: 24 dressed villagers and a monk as GLB models on your new man and woman, with two pictures of them all
- `pictures/`: people and towns of every age, the halls, houses, temples and markets of all eight nations, and siege engines
- `SOUND-CREDITS.md`: where every sound recording comes from
- `unreal/`: the same island, ready for Unreal Engine
- `source/`: the code. To rebuild: `npm install`, then `node build.mjs`; the result is `dist/index.html`

## New in this stage
- **Ages:** Stone, Bronze, Iron, Classical, Medieval, Gunpowder, Industrial, Modern. Older saved games are converted.
- **Turning things:** drag while placing a building, or use T and R (hold Shift for small steps). T and R also turn a finished building or a platoon. With people selected, drag the right button: they go there and face that way. The middle button turns the camera.
- **Buildings:** every nation has its own architecture, in six steps over the ages. New: market, school, healing house, mill and siege works.
- **Halls:** four or more foot soldiers at the door take a fallen hall. If you lose your last hall you have 4 minutes to finish another.

## Check before a public or paid release
The body pack and the tree pack you sent have no licence file. Find out where they came from and what is allowed.
The words in the eight languages are short game words. Ask a speaker to check them; they are in `nations.js`.

## Code layout
- `arch.js`: all national buildings. Colours and roof types for each nation are in the `ST` table at the top.
- `siege.js`: catapult, trebuchet, cannon, field gun and howitzer
- `core.js`, `sim.js`, `economy.js`, `nav.js`, `war.js`: the island, animals, village rules, pathfinding and war, with no graphics code. This is the part to port to Unreal C++.
- `economy.js` holds every cost, build time and harvest in the `DEFS`, `UPGRADES` and `RATE` tables. Change numbers there to rebalance.
- `war.js` holds every soldier's strength, cost and speed in the `TROOPS` table, and the rival king's behaviour in `king()`
- `folk.js`: the workers' jointed bodies, tools and every work pose
- `nations.js`: the eight nations, their rulers, colours and strengths, and how soldiers change with the ages. No graphics code, so it can move to Unreal too. Change names and numbers there.
- `dress.js`: national clothes, armour, helmets, crowns and royal robes
- `menu.js`: the opening screen
- `sound.js`, `sounds.json`: the sound engine and the recordings
- `wardrobe.js`: every outfit, hairstyle, beard and hat, made to fit your character model (`body.json`, `faces.webp`). Add clothes or colours in `OUTFITS`.
- `AGES` in `economy.js`: the cost, people needed and time for each age
- `editor.js`, `maps.js`: the scene creator and saved maps
- `army.js`: horses, elephants, banners, arrows, bullets and smoke
- `models.js`, `village.js`: fields, boats, horses and how the village is shown
- `source/asset-tools/`: the scripts that turned your body and tree files into game files
- `hud.js`: selecting, orders and the build menu
- `land.js`, `plants.js`, `life.js`, `build.js`: how things look in the browser
- `camera.js`, `main.js`: camera, panels, day and night, main loop

## Characters
Each GLB stands with its arms out. It has no skeleton: in the game, the bending is done by the game's own code. To animate one in Unreal or Blender, rig it there first. The separate parts are named Skin, Face, Cloth, Trim, Details and Hair, so colours are easy to change.

## Your maps
Maps are saved in the browser you made them in. In the offline or hosted game, use the File button in Maps to download one and share it. If you clear the browser's data, saved maps and games are deleted, so keep files of the ones you like.

## Importing the island into Unreal
1. Landscape mode > New > Import from File > `heightmap_1009.r16`.
2. Set Scale and Location to the values under `landscape` in `world.json`.
3. Add a water plane at Z = 0 for the sea, and one at the `wewa` height.
4. Trees, buildings, river and roads are listed in `world.json` in centimetres. A small script places them.

These values follow Unreal's landscape format, but the import has not been tried inside Unreal yet.

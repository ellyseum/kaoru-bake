# Build a realistic low poly torso in Blender, from code

## Goal

Write a Python script for Blender 5.1.2 that builds the torso of the man in the eight pictures, as realistic as you can make it. It is for a game: the mesh itself is low poly, the muscles, bones and skin detail are in a normal map, and the skin colour is in a colour map. With the textures on, it should look like a real person's torso, not a low poly model.

## The pictures

`pictures/000.png` to `pictures/315.png` show one torso turned 45 degrees at a time: 000 front, 045 front left, 090 left side, 135 back left, 180 back, 225 back right, 270 right side, 315 front right. Left and right are his own. The backgrounds are see-through.

They are drawings. Take his build, proportions and muscles from them, and make the surface look like real skin and real anatomy. They were drawn one at a time and do not agree perfectly: where they disagree, trust front, back, left and right over the four diagonals. The arms change pose between pictures, so do not match the arm pose.

## What to build

- From the cut at the neck to the cut at the waist, with the shoulders. The arms stop halfway down the upper arm. No head, forearms, hands or legs.
- The game mesh has 2,000 to 8,000 triangles, mostly four-sided faces, no holes, and one surface map (UV) with no overlaps.
- A normal map, a colour map and a roughness map, 2048 x 2048 each. How you make the detail for them is up to you. No light or shadow painted into the colour map.
- The body's main sizes (shoulder width, chest depth, waist width and so on) are named numbers at the top of the script.

## Limits

- Only Blender and the Python inside it, run with no window: `C:\Program Files\Blender Foundation\Blender 5.1\blender.exe`. No downloads, add-ons, ready-made bodies, image-to-3D or other AI, and no internet.
- Work only inside this folder. Put temporary files in `tmp`. Do not delete folders.
- Run Blender with `-t 8`, one at a time, on the processor only, not the graphics card. Keep it under 8 GB of memory.
- 90 minutes from your first command. Do not add things that are not listed here.
- Nobody is available to answer questions. If something is blocked, change your approach, finish the rest, and write down what is missing.

## Done when

1. `blender -b -t 8 --python torso.py` builds everything into `out/` from nothing.
2. `out/torso.glb` holds the game mesh with its three textures, and `out/torso.blend` holds the scene.
3. `out/views/000.png` to `315.png` show the finished torso from the same eight angles, framed like the pictures, 1024 x 1024, on a plain grey background with soft studio light that stays the same in every view.
4. `out/mesh/000.png` to `315.png` show the same eight views of the bare mesh with its edges drawn and no textures.
5. `out/compare.png` shows each finished view beside its picture.
6. `NOTES.md`, one page at most: how you built it, the triangle count, what works and what does not.

Build it, render all eight angles, look at them beside the pictures, fix what is off, and repeat. A first version is not the finish: use the time to make it look as real and as close to his build as you can. Make the visuals look better.

Build Asgard, the golden realm of the Norse gods as seen in the Marvel films, as a stylized voxel scene that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 30 second video in a wide strip of 1080x360 pixels, placed next to the same scene built by other AI models. Make yours the one people pick.

THE SCENE
- Non-realistic, chunky, colourful voxel style, like a toy diorama made of blocks. Not photoreal.
- It must be instantly recognizable as Asgard, not a generic island or generic fantasy castle. Asgard is a shining golden city built on a huge floating cliff of rock that hangs in space over an endless cosmic sea. Water pours off the edges of the cliff in giant waterfalls that fall away into the stars.
- The Royal Palace of Odin is the landmark: the tallest structure, standing at the heart of the city, a cluster of tall, thin golden spires rising like organ pipes to one central highest spire, with a wide stepped base and glowing windows.
- The Bifrost is a long, straight rainbow bridge that runs from the city across the cosmic sea out to the Observatory: a domed golden building on the far end of the bridge, with a big rotating ring mechanism inside, where Heimdall stands guard and the rainbow beam fires out into space.
- Typical Asgard look: golden towers with tall pointed roofs, curved golden arches, round domes, statues of warrior kings along the waterways, canals and pools that flow toward the edge, ships flying above the city, gardens and trees, bright banners, a sky full of stars, nebulae, galaxies and planets even in daylight.
- The scene has distinct, readable areas the camera will fly through: the Bifrost rainbow bridge, the Observatory at its end, the city streets and the market, the palace spires, and the edge of the floating cliff with its waterfalls.
- At 0 s it is almost a bare floating cliff over the cosmic sea, with the first golden foundations, the first piece of the bridge and construction already happening. Over the 30 seconds it grows into the full city: foundations first, then streets and towers, then the bridge, the Observatory, statues and gardens, then the palace spires. Construction must be clearly visible (scaffolding, cranes, golden blocks floating or dropping into place, sparks, magic glow), not objects just popping in. The palace rises floor by floor, spire by spire, through the video.
- At least 5 building types, plus statues, trees, rocks, canals and street detail. People walk in the streets and the market, flying ships cross the sky, the waterfalls flow, the Bifrost shimmers with moving rainbow colours.
- Day turns into a golden dusk, then a deep cosmic night: during the final hero shot the city lights glow warm gold, the palace windows light up, the Bifrost glows brightest, and the cosmic sky blazes with colour.
- The highest central spire of the palace is completed near the end.
- A small HUD in the top left corner: YEAR, PEOPLE, BUILDINGS, SPIRES. The numbers follow what happens on screen.

TIMING AND CAMERA
- 0 to 6 s: the whole floating city, the cliff, the waterfalls and the cosmic sea are in frame, the camera orbits slowly. Building is already going on at 0 s.
- 6 to 10 s: the camera swoops down and flies low along the Bifrost rainbow bridge over the cosmic sea.
- 10 to 15 s: arrive at the Observatory at the end of the bridge, circle its dome and the turning ring inside.
- 15 to 20 s: turn back and fly through the city streets and the busy market between golden towers.
- 20 to 25 s: rise up past the golden palace spires.
- 25 to 30 s: finish on the final hero reveal of the whole finished city at dusk turning to night, the waterfalls pouring off the edge, the Bifrost glowing, ending on the lit golden palace against the cosmic sky.

TECHNICAL RULES
- The page fills the window. Draw only the scene and the HUD: no titles, buttons or captions.
- Keep the top right corner (530x80 px, inset 70 px from the right edge) and the bottom left corner (490x120 px, inset 70 px from the left edge) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 30. It sets the whole scene (construction, ships, people, camera, particles, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 6 10 15 20 25 29.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the scene. Make it as detailed, colourful and polished as you can.

Your scene will look different from mine. Each run gives a new result.

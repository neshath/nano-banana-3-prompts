# Nano Banana 3 stress-test prompts 🍌

Five detailed prompts for testing Google's Nano Banana 3 image model. Each one goes after something image models usually get wrong: legible text in several scripts, exact counts, reflections, true 3D geometry, real-world knowledge, and edits that leave the rest of the image untouched.

**How to use:** paste the main prompt to get the first image. Then send the follow-up edits **one turn at a time** on that image. Each test ends with a list of things to check.

| # | Test | What it pushes |
|---|------|----------------|
| 2 | [Floating weather-bureau diorama](#2-floating-weather-bureau-diorama-3d) | Isometric projection, materials, curved text, novel views |
| 3 | [Jet engine cutaway](#3-jet-engine-cutaway-3d--engineering-knowledge) | Engineering knowledge, labelled cutaways, exploded views |
| 4 | [Chess in ice and obsidian](#4-chess-in-ice-and-obsidian-3d--spatial-logic) | Board-state accuracy, refraction, rotating the scene |
| 5 | ["BANANA" in six materials](#5-banana-in-six-materials-3d-typography) | 3D lettering, reflections, emissive light, melting |
| 6 | [Chain reaction, frozen mid-action](#6-chain-reaction-frozen-mid-action-3d--cause-and-effect) | Physics, cause and effect, consistency over time |

---

## 2. Floating weather-bureau diorama (3D)

### Main prompt

```
A high-end 3D render of a floating isometric diorama, 1:1, true orthographic isometric projection (no perspective; parallel edges stay parallel). Seamless deep navy #1B1F3B background. Ray-traced, soft global illumination, subtle tilt-shift depth of field like a miniature.

THE BASE: A square slab of earth floating in mid-air, cut cleanly on its two visible sides so you can see a cross-section: green grass on top, then three distinct soil layers (dark loam, orange clay, grey rock), with tree roots and a small copper pipe running through the soil. A tiny waterfall pours off the front-right edge into the void and breaks into mist. Near it, a small round pond with gentle ripples.

THE TOWER: In the center, a three-storey cylindrical tower made of brushed copper with anisotropic highlights. The front quarter of the cylinder is cut away like an architectural cutaway, showing every floor inside:
  - Ground floor: a workshop. On a wooden workbench sit exactly five glass jars, from left to right: red, amber, green, blue, violet liquid, each refracting the light behind it.
  - Middle floor: a tiny library with curved bookshelves and a spiral staircase rising clockwise.
  - Top floor: an observatory under a clear glass dome. A brass telescope points up and to the LEFT at a small glowing crescent moon floating above the diorama. Light through the dome casts visible caustics on the observatory floor.
Around the outside of the tower, between the first and second floors, a band of raised copper lettering reads "TINY WEATHER BUREAU · EST. 2026". The letters must wrap around the curve of the cylinder, squeezing together toward the edges, with part of the text disappearing around the back.
Each floor has three frosted-acrylic windows, glowing warm from inside.

THE CLOUD: A small fluffy cloud with a felt texture hovers above the back-left corner of the slab, raining thin streaks onto that corner only. The grass under it is visibly darker and wet.

THE CHARACTER: A small robot weather-keeper stands at the tower door: round head with one large camera-lens eye, mint-green painted metal body #7ED6B5 with small chips showing silver underneath, an orange knitted scarf #FF7A3D, a thin antenna with a glowing red tip. It holds a clipboard in its right hand and waves with its left.

LIGHTING: One warm key light from the upper left, a cool blue rim light from the back right, and soft contact shadows wherever objects touch. Every shadow falls toward the lower right.

No other text, no watermark.
```

![Prompt 2 main result: floating weather-bureau diorama](images/02-diorama/step-01-main.png)

### 3D edits (one turn each)

```
2. Orbit the camera 180° around the diorama so we see it from the back. The cutaway should not be visible from this side; the back of the tower is solid copper. Show the rest of the wrapped lettering, and the telescope should now appear to point up and to the RIGHT.
```
```
3. Show the same diorama as a straight top-down orthographic plan view. The tower must read as a perfect circle and the slab as a perfect square.
```
```
4. Make an exploded axonometric view: lift the three floors and the dome apart vertically with even gaps, keeping each floor's contents, and add thin leader lines with clean labels: "OBSERVATORY", "LIBRARY", "WORKSHOP", "FOUNDATION".
```
```
5. Change the tower from brushed copper to frosted white glass, and the scarf to #3D5AFE. Nothing else changes.
```
```
6. Relight the original scene as a sunset with the key light coming from the right. All shadows should now fall toward the lower LEFT, and the copper should take on warm orange highlights on its right side.
```
```
7. Make a character turnaround sheet of the robot: front, three-quarter, side and back views side by side, orthographic, neutral grey background, same scale. Eye, antenna tip and scarf must line up at the same height in every view.
```
```
8. Extract the robot and the telescope as two separate game-ready assets on transparent backgrounds.
```
```
9. Re-render the original diorama in two other styles, keeping the exact same geometry and camera: (a) low-poly with flat shading, (b) a handmade clay miniature with visible fingerprints.
```
```
10. Upscale the original to 8K.
```

### What to check

- **Projection:** lay a ruler along the slab edges and windows. In true isometric, parallel lines never meet.
- **Geometry across views:** after the 180° orbit, count the jars, the windows per floor and the staircase direction. If the telescope still points left, the model flipped the picture instead of rotating the scene.
- **Curved text:** letters should squeeze together toward the cylinder's edges. Flat lettering pasted onto a curve is a fail.
- **Glass:** jars and dome should bend what's behind them, with bright caustics on the observatory floor.
- **Light:** shadows fall lower right before step 6 and all switch to lower left after it, including the small contact shadows.
- **Turnaround:** draw a horizontal line across all four robot views at eye height. Drifting proportions are the most common failure.
- **Contained edits:** after step 5, only the tower and scarf change, though the tower's reflection in the pond should update.
- **Style re-renders:** tower position, jar count and the cloud's corner should match the original.

---

## 3. Jet engine cutaway (3D + engineering knowledge)

```
A museum-quality 3D render of a high-bypass turbofan jet engine on a matte black display stand in a dark studio, 16:9. Three-quarter view from the front left, slightly above. The top front quarter of the engine casing is cut away to reveal the inside along its full length.

Show every stage in its correct order from front to back, each marked with a thin white leader line and a clean sans-serif label: "FAN", "LOW-PRESSURE COMPRESSOR", "HIGH-PRESSURE COMPRESSOR", "COMBUSTION CHAMBER", "HIGH-PRESSURE TURBINE", "LOW-PRESSURE TURBINE", "EXHAUST NOZZLE", "BYPASS DUCT".

Add glowing translucent flow arrows: cool blue #4FC3F7 for the bypass air flowing around the core, and orange-to-white #FF8A00 for the hot core flow, getting brighter after the combustion chamber.

Materials: titanium fan blades with a faint blue-purple heat tint, polished nickel-alloy turbine blades, a brushed aluminium casing with the cut edges painted safety red, and visible bolts on every flange. A small engraved plate on the stand reads "ORBIT AX-9 · CUTAWAY MODEL".

Studio lighting: a large soft light from above, and a thin rim light tracing the outline of the engine.
```

![Prompt 3 main result: jet engine cutaway](images/03-jet-engine/step-01-main.png)

**Follow-ups:**

```
Make an exploded view of the engine with every stage pulled apart along the central shaft, keeping the labels.
```
```
Show the engine from directly behind, looking into the exhaust nozzle.
```

**Check:** stages in the right order; compressor blades get smaller toward the combustion chamber and turbine blades get bigger toward the exhaust; bypass air flows around the core, not through it.

---

## 4. Chess in ice and obsidian (3D + spatial logic)

```
A photorealistic 3D render of a chess game in progress, 3:2. Low three-quarter angle from White's side, macro lens, shallow depth of field focused on the center of the board.

The position is exactly the one reached after 1. e4 e5 2. Nf3 Nc6 3. Bb5. No pieces have been captured.

Materials: the White pieces are carved from clear ice and starting to melt, with beads of water and tiny puddles at their bases. The Black pieces are polished obsidian with sharp, glassy fracture edges. The board is inlaid white marble and dark walnut with a mirror polish, so every piece is reflected in it. The board is oriented correctly: the h1 square is light and on White's right.

The board rests on deep green velvet. A single warm window light comes from the left, and light shining through the ice pieces throws faint caustic patterns onto the board.
```

![Prompt 4 main result: chess in ice and obsidian](images/04-chess/step-01-main.png)

**Follow-ups:**

```
Black plays 3...a6. Show the new position from Black's side of the board.
```
```
Close-up macro of the White bishop on b5.
```

**Check:** after move 3, White has a bishop on b5, a knight on f3 and a pawn on e4; Black has a pawn on e5 and a knight on c6; every other piece is on its starting square. In the follow-up, only the a-pawn moves and the whole board rotates 180°.

---

## 5. "BANANA" in six materials (3D typography)

```
A studio 3D render, 16:9, of the word "BANANA" as six large chunky letters standing upright in a row on a seamless pale grey studio backdrop that curves up behind them. Every letter is made of a different material:

B: mirror-polished chrome, clearly reflecting the other five letters in the correct order.
A: hollow clear glass, half-filled with bright yellow liquid with a visible curved surface where the liquid meets the glass, and bending the backdrop seen through it.
N: chunky hand-knitted wool in #FFD23F, with one loose thread trailing onto the floor.
A: solid ice, melting from the bottom into a clear puddle that reflects the letter.
N: a bent glass neon tube glowing #FF2E88 on a clear acrylic base, with metal mounting clips and a black power cord running out of frame.
A: wood overgrown with moss, with a tiny red-capped mushroom sprouting from the crossbar.

A single small real banana lies on its side in front of the last letter, for scale. Three-point studio lighting. The pink neon glow should spill onto the ice and the floor next to it. Soft contact shadows under every letter.
```

![Prompt 5 main result: BANANA in six materials](images/05-banana/step-01-main.png)

**Follow-ups:**

```
Rotate the camera 60° to the right so we see the letters from the side, showing how deep each one is.
```
```
Change the knitted N to #00BFA6 and remake all six letters in a rounded, heavy geometric typeface. Keep every material the same.
```

**Check:** spelling; the chrome B's reflections are correctly mirrored; pink light falls on the ice; the glass letter bends what's behind it.

---

## 6. Chain reaction, frozen mid-action (3D + cause and effect)

```
A photorealistic 3D render, 16:9, of a chain-reaction contraption on an old wooden desk, frozen at one exact moment. Side-on three-quarter view, warm afternoon light from a window on the right, fine dust floating in the light.

From left to right:
1. A steel marble has rolled down a curved wooden ramp and now rests against the first domino.
2. A straight line of exactly eight wooden dominoes: dominoes 1–5 have fallen flat to the right, domino 6 is frozen mid-fall at 45°, and dominoes 7 and 8 are still standing.
3. Just past domino 8, a small red toy car sits at the top of a ruler propped up as a ramp, ready to be pushed.
4. A white string is tied to the car's back bumper. It runs over a wooden thread spool mounted on a pencil as a pulley, and down to the handle of a small green metal watering can sitting on the edge of a book. The string is slightly slack.
5. Below the watering can's spout sits a small potted succulent in a terracotta pot.

Every object casts a consistent shadow to the left. Nothing floats; every contact point is visible.
```

![Prompt 6 main result: chain reaction frozen mid-action](images/06-chain-reaction/step-01-main.png)

**Follow-ups:**

```
Show the exact same setup 3 seconds later.
```
```
Show the final moment, when the chain has finished.
```

**Check:** all dominoes fall in one direction, in sequence; the string is pulled tight over the spool before the watering can tips; across all three frames, every object stays put unless the chain moved it.

---

Got a great result from one of these? Share it and tag the repo. ✨

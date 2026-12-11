# Spore on New 3DS

Cell Stage is playable in my New Nintendo 3DS XL port of Spore. The custom runtime reads data from the PC game. **No public build yet.**

https://github.com/user-attachments/assets/dc2c5bd5-c4e4-4c33-9332-b084e1e40f4e

[Watch on YouTube](https://youtu.be/QZuwGS53K_0)


## Cell Stage

Pick a planet, start as a herbivore or carnivore, and spend the DNA you earn on parts. I put the Cell Editor’s original 12-part palette on the touchscreen, with the cell preview on the top screen.

## Next milestone

I’m finishing the meteor opening and the transition out of the pond before moving on to Creature Stage. I’m also matching the PC game’s feeding and mating cues and the gold tokens used to unlock parts. The goal is to bring over all five stages.

## Design notes

- **Clean-room and data-driven.** No Spore code is used. The engine reads meshes, textures and animations converted from your own PC copy. A parity build fails when a required original asset is missing, so stand-in content can’t slip in.
- **A fixed memory budget.** The New 3DS gives an app about 124–178 MB. Every linear allocation is tracked, and the texture cache flushes or falls back to VRAM when space runs short.
- **The lower screen redraws only when needed.** The touchscreen has no depth buffer and throttles its redraws, which leaves GPU time for the stereo top screen.
- **Built for the stylus.** The Cell Editor lives on the touchscreen, with part placement, mirroring, rotation and scaling, paint and undo. The target for Cell Stage is 60 FPS in stereoscopic 3D.

## Azahar screenshots

| Cell Editor | Cell Stage |
| --- | --- |
| ![The cell preview above the editor’s part palette](screenshots/cell-editor.jpg) | ![Cell Stage with health and DNA on the lower screen](screenshots/cell-stage.jpg) |

Use **Watch → All Activity** on GitHub to get updates.

[Spore on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=spore) · [tsvetanski.com](https://www.tsvetanski.com/)

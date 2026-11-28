<img width="2557" height="1522" alt="image" src="https://github.com/user-attachments/assets/e11daa57-1315-4590-850d-d1e6e691e9e0" />


Used Blender Python to build the 3D structure of Laie Hawaii Temple from the satalite photo by computer vision to detect the edge and color to place trees, plants, building, road, and parking lot. 

<img width="1400" height="700" alt="Laie_Hawaii_Temple_v02_ground_preview" src="https://github.com/user-attachments/assets/e7a62f14-f068-4f2c-9468-48978f0f87a5" />


Added reusable modules for:
- Curved, tapered palm trunks
- Drooping fronds with individual leaflets
- Branched tropical trees and shrubs
- Reflective water with procedural ripples
- Tiered fountains with central and arcing sprays
The file contains 120 linked asset instances, so individual modules can be refined globally.

<img width="1400" height="560" alt="Laie_Hawaii_Temple_v04_site_aerial" src="https://github.com/user-attachments/assets/4e7a692d-591a-4c34-b335-b27f5eb1b997" />

Key corrections:
- Removed the four incorrect spires
- Replaced the narrow block with a broad, low complex
- Added deep asymmetric wings and flat parapet roofs
- Built two stepped central tower stages
- Added repeated vertical windows and a five-door portico
- Added realistic roof equipment and concrete variation

Added 132 detailed objects covering:
- Layered central planting island
- Four landscaped splitter islands
- Curbs, lane dashes and yield triangles
- Direction arrows and crosswalks
- Curved temple-entry walks
- Symmetrical entrance lawns and hedges
- Parking-edge islands, stalls and lamps

- <img width="1100" height="1100" alt="Laie_Hawaii_Temple_v06_roundabout_close" src="https://github.com/user-attachments/assets/c98ac077-2d75-4ce7-a6b3-89c064c6aef0" />


Completed the first-person temple walking game.
- Start: [start_game.bat](C:/Users/leekw/Documents/Codex/2026-11-25/use-x20/outputs/LaieTempleWalkGame/start_game.bat)
- Instructions: [README.txt](C:/Users/leekw/Documents/Codex/2026-11-25/use-x20/outputs/LaieTempleWalkGame/README.txt)
- Portable package: [LaieTempleWalkGame.zip](C:/Users/leekw/Documents/Codex/2026-11-25/use-x20/outputs/LaieTempleWalkGame.zip)

- Added Facebook sharing, Open Graph preview, mobile touch controls, responsive layout, and reduced the model from 30.3 MB to 4.35 MB.

It still requires a public HTTPS host before Facebook can share it. Once hosted, run configure_facebook.ps1 with its public URL. Meta’s sharing system attaches the hosted game link to

Fixed the long loading delay.
- Model reduced from 4.35 MB to 1.34 MB
- Scene reduced to 76 nodes
- Facebook initialization and 3D loading now run simultaneously
- Music downloads only after gameplay starts
- Mobile rendering and shadows are lighter

Fixed both problems:
- Restored all 57 materials and correct colors.
- Replaced distorted optimized geometry with the faithful Blender scene.
- Added smooth acceleration, deceleration, camera interpolation, and improved FPS mouse handling.
- Verified the packaged EXE launches successfully.


# GTA UAE — Open City Prototype

A browser-based 3D open-city prototype built with Three.js.

## Play locally
Open `index.html` in a modern browser with an internet connection. Three.js is loaded from jsDelivr.

## Controls
- **WASD** — move
- **Mouse** — rotate camera (click the scene to lock pointer)
- **Shift** — sprint
- **Space** — jump
- **E** — interact with the gym or nearby car
- **T** — open command chat
- **Esc** — close chat / release pointer

## Chat commands
- `/help` — show commands
- `/fly` — toggle flying
- `/speed 20` — set movement speed (1–60)
- `/jump 12` — set jump strength (1–35)
- `/car` — enter or leave the nearby red car
- `/heal` — restore health
- `/money 5000` — set local prototype cash
- `/tp 10 5` — teleport to x/z coordinates
- `/day`, `/night` — change lighting
- `/gym` — workout when standing near the gym

## Current prototype
Procedural city blocks, third-person movement, a drivable placeholder car, gym interaction, HUD, and local command chat. Cash and stats currently live only in the browser session; this is not a multiplayer server and commands are not server-secured.

## Publish with GitHub Pages
In the repository, open **Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**, then save. GitHub will provide the Pages URL after deployment.

## Next milestones
Vehicle handling, enterable buildings, missions, NPCs, map/minimap, save data, mobile controls, and optional multiplayer backend.

# Urban Reign — GTA-style Open World Browser Prototype

A modular Three.js open-world prototype designed for testing on GitHub Pages.

## What already works
- Large procedural 3D map with two cities, suburbs, countryside, mountains and beach
- Roads, buildings, windows, trees, water and landmarks
- Three playable characters + switching
- Third-person movement and camera
- Traffic vehicles, entering/exiting and driving
- Pedestrians with basic roaming/reactions/conversation lines
- Wildlife
- Dynamic day/night
- Dynamic clear/cloudy/rain/fog/storm weather
- Wanted levels and pursuing police cars
- Health, armour and economy
- Shops / clothing / garage / property purchasing hooks
- Yellow mission markers and multi-stage missions
- In-game phone with contacts/messages/camera/internet/jobs/bank/stock-market view
- Circular minimap + full map + GPS waypoint
- Radio station switching
- Boat, plane and helicopter world props
- Activity hooks for racing, golf, tennis, darts, bowling, parachuting and stunt jumps
- Modular systems for heists, properties, interiors and cutscenes

## Controls
- WASD — move / drive
- Shift — sprint
- Mouse — camera
- F — enter/exit vehicle
- E — interact / start mission / talk
- C — character wheel
- P — phone
- M — map
- Q — cycle weapon
- R — radio while driving
- Space — jump/climb test
- 1 — add wanted level (debug)
- 0 — clear wanted level (debug)

## Run locally
Because this uses JavaScript modules, use a tiny local server:
```bash
python -m http.server 8000
```
Then open http://localhost:8000

## GitHub Pages
Upload the entire folder to a repository, open Settings → Pages, choose your main branch and `/ (root)`.

## Important
This is a prototype / foundation, not a finished AAA GTA replacement. Browser games cannot realistically reproduce every GTA IV/V system at Rockstar-scale without custom art, animation, audio, networking, huge asset libraries and a full production team. The project deliberately uses procedural geometry so it runs immediately and gives you a base to extend.

## Suggested next upgrades
1. GLTF character and vehicle models
2. Navmesh/pathfinding
3. Real collision/physics library
4. Animation state machine
5. Interior streaming
6. Traffic lights and lane graph
7. Gun raycasting and cover
8. Save/load using IndexedDB
9. Mission editor JSON
10. Real sound, radio and voice system

## Update
- Added ENTER GAME button on loading screen
- Added SPACE key to skip loading
- Loading screen auto-enters after 4 seconds

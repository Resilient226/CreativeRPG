# Creative RPG — Google 3D Tiles playable preview

This is a standalone static browser prototype for the first Creative RPG real-world 3D test in Castleberry Hill, Atlanta.

## Deploy with Cloudflare Pages

This folder is intentionally self-contained and does not require Node, npm, a bundler, or a build step.

In Cloudflare Pages, connect the GitHub repository `Resilient226/CreativeRPG` and choose branch `cesium-google-tiles`.

Set:
- Root directory: `google-tiles-playable`
- Framework preset: `None`
- Build command: leave blank
- Build output directory: `.`

Deploy. Cloudflare will provide a `*.pages.dev` hostname.

## Google Cloud key

The app asks for the Google Maps Platform API key at runtime. The key is not stored in this repository or browser local storage. Before testing, add the exact Cloudflare hostname to the key's HTTP referrer restrictions and keep the API restriction set to Map Tiles API. Do not share the key or commit it to GitHub.

The key is visible to the browser while in use; referrer and API restrictions are essential.

## Controls

- Left joystick: move.
- Hold Sprint: move faster.
- Drag the map: rotate the follow camera.
- Zoom buttons: change camera distance.
- Avatar slider: adjust height from 12 to 18 meters.
- Discover: collect a nearby prototype discovery and earn XP.
- Journal: view discovery progress.

## Important limitations

- The city geometry is requested live from Google Photorealistic 3D Tiles. If the API key, billing, referrer restrictions, tile coverage, or network fails, the app reports an error and does not generate substitute buildings.
- The avatar is assembled from Cesium ellipsoid entities. It is a placeholder humanoid, not a rigged/animated character.
- This is a first-playable integration test, not a finished game.
- Ground clamping is used to sample the rendered 3D surface. It does not provide reliable wall collision or pedestrian pathfinding. The player can potentially cross building geometry; do not treat it as collision-safe.
- Discovery locations are provisional coordinates and labels, not verified cultural landmarks.
- Keep Google/Cesium attribution visible. Do not cache, extract, trace, reconstruct, or redistribute Google 3D Tiles.

The next milestone after the first live test is reliable player navigation and a proper animated character.

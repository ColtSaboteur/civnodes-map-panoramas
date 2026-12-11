# CivNodes Panoramas

Step inside the world of [CivNodes Map](https://civ-nodes-map.com/). This repository holds the cube faces and locations for its Photospheres layer.

![A view inside the Anguish government building](anguish-govbuilding-interior/panorama_0.png)

*One face of the Anguish government building interior photosphere, at X −557, Z 466.*

## Add a photosphere

1. Create a uniquely named folder containing six square cube-face images.
2. Add an entry to [`panoramas.json`](panoramas.json) with a unique `id`, display `name`, `uploadedAt` date (`YYYY-MM-DD`), X/Z `coordinates`, and six image paths relative to the manifest. List the faces in **front, right, back, left, up, down** order.
3. Preview it on the map with **Show photospheres** enabled. Turn through all six faces to check orientation and seams.
4. Commit the images and manifest together, then push `main` before deploying the map.

The [website deployment](https://github.com/ColtSaboteur/civnodes-map) checks out this repository into `site/panoramas/`. Changes appear on the next map deployment. For local preview, see the [update guide](https://github.com/ColtSaboteur/civnodes-map/blob/main/docs/updating.md#update-photospheres).

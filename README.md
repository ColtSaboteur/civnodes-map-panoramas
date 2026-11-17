# CivNodes panoramas

360° images and locations for the CivNodes map's Photospheres layer.

## Add a photosphere

1. Create a folder with a short, unique name and put the six square cube-face images inside it.
2. Add an entry to `panoramas.json` with a unique `id`, display `name`, `uploadedAt` (the date the panorama is added, in `YYYY-MM-DD` format), `coordinates` (`x` and `z`), and six `faces` paths relative to this file. List faces in **front, right, back, left, up, down** order.
3. Preview it on the map. Turn through all six faces to check orientation and seams.
4. Commit the images and manifest together. Publish this repository's `main` branch before deploying a map version that needs the new data.

The map's deployment checks out this repository into `site/panoramas/`, like its map tiles. Changes here appear on the next map deployment.

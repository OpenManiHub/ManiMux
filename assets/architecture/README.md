# README architecture animation

A schematic of RoboGUI, the ManiMux runtime, policy serving and a robot station
interacting with a changing physical world. The rotating sphere and moving dots
are illustrative, not live telemetry or a measured timing diagram.

- `manimux-architecture.gif`: 1440 × 540, 120 frames, 9.6-second seamless loop.
- `manimux-architecture.png`: static alternative linked from the project README.

The [original rendering tools](https://github.com/OpenManiHub/ManiMux/tree/1f6f57a17b3080e2c99527998d235efb21372d95/scripts/media)
are available in the project history. The font is the bundled
[Manrope](../../website/assets/Manrope.ttf), under its
[OFL license](../../website/assets/Manrope-OFL.txt).

## Earth model provenance

The globe uses the mesh and UV coordinates from NASA's
[Earth with Clouds 3D Model](https://science.nasa.gov/resource/earth-with-clouds-3d-model/),
credited to NASA Visualization Technology Applications and Development (VTAD).
The compact `earth-clouds.glb` retains the original geometry, reduces the color
texture to 2048 × 1536 JPEG, removes the normal map and uses a non-metallic material.
The diagram adds local illumination and a thin atmospheric rim. Source and
output SHA-256 hashes are recorded in `earth-source.json`.

NASA media usage terms apply to the model and derived imagery; they are not
relicensed under the repository's MIT license. See
[NASA's media usage guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/).
Use here does not imply NASA endorsement.

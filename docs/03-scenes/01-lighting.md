# 03.1 Scenes: Lighting

Scenes 0–2: how surfaces react to light, and how models get in.

- pick a scene in the `Select Scene` menu or with `active_scene` in [config.yaml](../../config/config.yaml)
- `g` opens the options, e.g. camera and light values
- entries describe the code as it is; differences from the intent are under **state** and in [04 Known issues](../04-known-issues.md)

## The lighting model

Used, with variations, by most scenes. Reference: [2.3-multiplelights_lit-frag.glsl](../../shaders/2.3-multiplelights_lit-frag.glsl).

- **ambient**: a small constant, so unlit sides aren't black; a stand-in for bounced light
- **diffuse**: `dot(normal, to_light)`, brightest when the surface faces the light
    - independent of the camera
- **specular**: how closely the mirrored light direction points at the camera, raised to `shininess`
    - moves with the camera; a higher shininess makes a smaller highlight
- **emission**: added on top, needs no light
- textures change these per pixel: colour, specular and emission maps

| Light | Direction | Weaker with distance | Example |
| :-- | :-- | :-- | :-- |
| directional | same everywhere | no | sun |
| point | away from a position | yes | bulb |
| spot | away from a position, inside a cone | yes | torch |

- distance: `1 / (1 + 0.09 d + 0.032 d²)`
- spot edge: full inside 15°, fading to nothing at 20°, so the edge is soft

## 0 Test scene

- **for**: the first lit scene; textures, lights and emission together
- **how**: two textured cubes swing and spin over a ground plate
- **notice**
    - the cubes glow and fade in a pulse
        - why: a sine drives the emission factor; the shader ignores its negative half
    - the three point lights add little
        - why: they all stay at the origin, inside the ground plate
- **try**: give each light its own position in `loadData()`
- **state**: only reachable with `active_scene: 0`, not in the menu
- **code**: [1.0_testscene.cpp](../../data/_scenes/1.0_testscene.cpp) · earlier steps: [phong](../../_display/0.39_phong_shading_2023-06-12.gif), [materials](../../_display/0.40_phong-shading-materials_2023-06-18.gif), [emission](../../_display/0.41_lightmaps-emission_2023-06-20.gif)

## 1 Multiple lights

- **for**: several lights of different types on one surface
- **how**: one directional light, three circling point lights with changing colours, one yellow spot from above; the shader adds up their results
- **notice**
    - overlapping colours mix, e.g. red + green gives yellow
        - why: light is additive, each light's result is simply summed
    - the metal of the crates shines, the wood doesn't
        - why: the specular map is bright on metal and dark on wood
    - the coloured pools fade with distance, the overall base light doesn't
        - why: point lights have attenuation, the directional light has none
    - the yellow circle in the middle has a soft edge: the spot's inner and outer angle
- **try**: `g`, then change a point light's brightness; its position and colour are overwritten each frame by `update()`
- **code**: [2.0_multiplelights_testscene.cpp](../../data/_scenes/2.0_multiplelights_testscene.cpp) · [gif](../../_display/0.44_multiple-lights_fixed_2023-07-11.gif)

## 2 Import model

- **for**: geometry from a file instead of float arrays
- **how**: Assimp reads the file, `Model::processNode` walks its node tree, and each mesh gets its own buffers
- **notice**
    - flat faces with sharp edges between them
        - why: a corner is stored once per face, each copy with that face's normal
    - models and ground react to the lights in the same way
        - why: they share the `MultipleLights` shader
    - the models cast no shadow: this shader has no shadow code
- **try**: add `"models/testobject10_suzanne/testobject.obj"` to `model_paths` to load another model
- **code**: [2.3_importmodel_testscene.cpp](../../data/_scenes/2.3_importmodel_testscene.cpp), [asset_import.cpp](../../source/libs/asset_import.cpp) · [gif](../../_display/0.45_assimp-model-import-illuminated.gif)

## Changes

- 2026-12-26 — first version, written from the code; the scenes were not run for it

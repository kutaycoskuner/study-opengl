# 02 Frame Walkthrough

What this renderer does from `main()` to the pixels in the window.

- needs: the terms from [01 OpenGL basics](01-opengl-basics.md)
- unless another file is named, functions are in [renderer.cpp](../source/core/renderer.cpp)

## Program flow

1. **Config**: [main.cpp](../source/main.cpp) reads `config/config.yaml` next to the exe, else the one in the repository.
2. **Tests**: `test()` runs at every start.
3. **`initialize`**: window, OpenGL functions, UI and all framebuffers.
4. **`load`**: active scene, shaders, uniform buffer, textures, built-in meshes.
5. **`mainLoop`**: draws frames until the window closes or another scene is picked.
6. **`unload`**: cleans up the scene. After a scene change, back to step 4.

- the scene comes from `active_scene` in [config.yaml](../config/config.yaml) (0–21) or the `Select Scene` menu (1–21)

## What a scene is

- a class with two functions, in [data/_scenes/](../data/_scenes/)
    - `loadData()`: runs once; fills lights, objects, model paths, texture names and flags
    - `update()`: runs every frame; animates lights, objects or the camera
- a scene doesn't draw; the renderer reads its data and its flags ([scene_state.h](../source/headers/abstract/scene_state.h))
- two kinds of objects
    - `predefined_scene_elements`: built-in shapes, each with its own shader, texture and transform
    - `model_paths`: imported files, which share one shader per scene (`model_shader_id`)

## One frame

1. `processInput`: keys, camera movement
2. `updateUI`: builds the ImGui menus
3. `updateScene`: runs the scene's `update()`
4. `drawScene`: everything in the diagram
5. `drawUI`, then a buffer swap shows the finished image

```mermaid
flowchart TD
    S[Shadow passes<br>depth from the light] --> Q{use_deferred_shading<br>or use_ssao?}
    Q -- no --> F[Forward<br>light markers, primitives, models, skybox]
    Q -- yes --> G[Geometry pass<br>position, normal, colour]
    G -- deferred --> D[Lighting]
    G -- ssao --> A[Occlusion, blur, lighting]
    D --> M[Copy depth, draw light markers]
    A --> M
    F --> P1
    M --> P1[Resolve MSAA into HDR texture]
    P1 --> P2[Extract bright pixels]
    P2 --> P3[Gaussian blur, 10 passes]
    P3 --> P4[Add bloom, tone map, gamma]
    P4 --> W[Window]
```

## Shadow passes

- run when the scene has the light type and `display_shadows` is on, which is the default
    - so most lit scenes pay for them, even when their shader ignores the result
- `drawShadowMap`: directional light 0, orthographic, one 1024×1024 depth texture
- `drawShadowCubemap`: point light 0, six 90° views, one depth cubemap
- only built-in shapes are drawn into them; imported models cast no shadow

## Forward path

- each object is lit while it is drawn: cost grows with objects × lights
- **used by**: every scene except 20 and 21
- order: light markers, primitives, models, skybox
    - skybox last: it is only drawn where nothing else is, so hidden pixels cost nothing

## Deferred path

- first store the surface data, then light each screen pixel once: cost grows with pixels × lights
- **used by**: [scene 20](03-scenes/03-advanced-lighting.md#20-deferred-shading) and [scene 21](03-scenes/03-advanced-lighting.md#21-ssao)
- the **G-buffer** holds position, normal and colour + specular
- the depth is copied back afterwards, so the light markers are hidden correctly behind objects
- the cost: more memory, and no simple transparency, as each pixel stores only one surface

## Post-processing

- `drawBackbuffer` runs for every scene
- the last step is [3.4-framebuffer-frag.glsl](../shaders/3.4-framebuffer-frag.glsl): bloom, exposure tone mapping, gamma
    - tone mapping: `1 - exp(-colour * exposure)` squeezes any brightness into 0–1
- consequence: every scene gets tone mapping, even those written before it existed
    - the same goes for bloom, which is on by default (`use_bloom`)

## Framebuffers

| Framebuffer | Holds | Used for |
| :-- | :-- | :-- |
| `fbo_shadow[0]` | depth, 1024² | directional shadows |
| `fbo_shadow_cube[0]` | depth cubemap, 1024² per face | point light shadows |
| `g_buffer` | position and normal (16F), colour + specular (8 bit), depth/stencil | deferred path |
| `fbo_ssao`, `fbo_ssao_blur` | one channel | ambient occlusion |
| `fbo_illumination_msaa` | multisampled colour (16F), depth/stencil | lit scene, both paths |
| `fbo_illumination_hdr` | two colour textures (16F) | [0] resolved scene, [1] bright pixels |
| `fbo_bloom[2]` | colour (16F) | blur, alternating between the two |
| `fbo_backbuffer` | colour (16F) | input of the final pass |
| 0 | window | final image and UI |

## Texture units

| Unit | Texture | Uniform |
| :-- | :-- | :-- |
| 0 | colour (or skybox) | `material.diffuse_map1` |
| 1 | specular | `material.specular_map1` |
| 2 | normal | `material.normal_map1` |
| 3 | emission | `material.emission_map1` |
| 4 | directional shadow map | `shadow_map` |
| 5 | point shadow cubemap | `shadow_cubemap` |
| 6 | displacement | `material.depth_map1` |

- these are for materials; the full-screen passes reuse the low units for their own inputs

## Adding a shader or a scene

- **shader**
    1. files in [shaders/](../shaders/), named `<chapter>-<name>-<vrtx|frag|geo>.glsl`
    2. an entry in the `ShaderID` enum in [shader_data.h](../source/headers/data/shader_data.h)
    3. its paths in [shader_paths.cpp](../data/_paths/shader_paths.cpp)
    4. matrix uniforms named `world_mat`, `view_mat`, `projection_mat`, as the renderer sets them
- **scene**
    1. a class in [scene_data.h](../source/headers/data/scene_data.h)
    2. `loadData` and `update` in a new file in [data/_scenes/](../data/_scenes/)
    3. a number in `Renderer::loadSceneData`
    4. a menu item in [ui.cpp](../source/core/ui.cpp)

## Changes

- 2026-12-26 — first version

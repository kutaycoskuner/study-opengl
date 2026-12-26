# 03.3 Scenes: Advanced Lighting

Scenes 12–21: better highlights, correct colour, shadows, surface detail and multi-pass rendering.

- controls and conventions: [03.1 Lighting](01-lighting.md)

## 12 Blinn-Phong / Phong

- **for**: comparing two ways to compute the highlight
- **how**: the shader switches every second
    - Phong: angle between the view direction and the mirrored light direction
    - Blinn-Phong: angle between the surface normal and the halfway vector, midway between light and view
- **notice**
    - with Phong, the highlight can end in a visible edge
        - why: beyond 90° the dot product is negative and is cut to 0; with a low shininess (here 1) it hasn't faded out by then
    - real Blinn-Phong has no such edge, as the halfway angle stays below 90° for visible, lit surfaces
- **state**
    - the Blinn-Phong shader compares the halfway vector with the view direction instead of the normal, so it isn't real Blinn-Phong yet
    - the names mislead: `BlinnPhong` is the Phong shader, `BlinnPhong2` the Blinn-Phong one
- **try**: use the normal in that dot product, then raise the shininess
    - Blinn-Phong needs about 2–4× the value for a highlight of the same size
- **code**: [4.1.blinnphong_testscene.cpp](../../data/_scenes/4.1.blinnphong_testscene.cpp) · [the Phong edge](../../_display/0.69_phong-shading-problem.png)

## 13 Gamma correction

- **for**: why light has to be computed in linear colour ([background](../01-opengl-basics.md#linear-and-srgb-colour))
- **how**: gamma correction and a `1/d²` falloff switch on and off together every second
- **notice**
    - dark areas change far more than bright ones
        - why: the gamma curve lifts dark values most
    - the shape of the light pools changes too, as the falloff is switched as well
- **state**: neither half is right today
    - the final pass now applies gamma to every scene, so "on" is corrected twice
    - the ground texture is never converted to linear
- **try**: remove the gamma step from [4.2-gamma-frag.glsl](../../shaders/4.2-gamma-frag.glsl) and convert the colour texture with `pow(c, 2.2)`
- **code**: [4.2_gammacorrection_testscene.cpp](../../data/_scenes/4.2_gammacorrection_testscene.cpp)

## 14 Directional light shadows

- **for**: shadow mapping
- **how**
    1. draw the scene from the light and keep only the depth
    2. when lighting a pixel, compute its depth from the light; if the map holds something closer, it is in shadow
- **notice**
    - shadows sweep around as the light circles; a marker follows its position
    - shadow edges are slightly soft
        - why: the shader averages a 3×3 neighbourhood of the map (PCF)
    - only the middle of the ground can have shadows
        - why: the light's view is a 20×20 box, while the ground is 50×50
    - no striped pattern (shadow acne) on lit surfaces
        - why: a small bias, larger at grazing angles; too much bias detaches the shadow from its object
- **state**: only one of the three cubes receives shadows
    - `loadData()` sets the shader of element 1 three times; the other two keep `MultipleLights`, which has no shadow code
- **try**
    - fix the indices to 2 and 3
    - set the bias to 0 in the shader to see the acne
- **code**: [4.3_shadows_testscene.cpp](../../data/_scenes/4.3_shadows_testscene.cpp), [4.3-light_shadow-frag.glsl](../../shaders/4.3-light_shadow-frag.glsl) · [gif](../../_display/0.90.3_dynamic-directional-light_20241107.gif)

## 15 Point light shadows

- **for**: shadows in all directions from one light
- **how**: a depth cubemap; a geometry shader sends each triangle to all six faces in one draw (`gl_Layer`), storing distance / far plane
- **notice**
    - shadows fall in every direction and grow as the light nears a cube
        - why: the rays spread from a point; with the directional light they were parallel
    - no seams between the cube faces, as the lookup is by direction
    - soft edges: 20 samples around the direction
    - shadows are never fully dark: each sample adds at most 0.6
- **state**: only correct while the light's Z is 0
    - two cubemap faces are swapped, and the shader mirrors the pixel's world Z to compensate; that only cancels out at Z = 0
- **try**: `g`, move the light along Z and watch the shadows go wrong; X and Y are animated, Z isn't
- **code**: [4.4_point-shadows_testscene.cpp](../../data/_scenes/4.4_point-shadows_testscene.cpp), [4.4-shadowmap_pl-geo.glsl](../../shaders/4.4-shadowmap_pl-geo.glsl), [4.4-plight_shadow-frag.glsl](../../shaders/4.4-plight_shadow-frag.glsl) · [gif](../../_display/0.90.6_point-light-shadows_20241116.gif)

## 16 Normal map

- **for**: surface detail without extra geometry
- **how**
    - a texture stores a normal per pixel, relative to the surface (tangent space), which is why normal maps look blue
    - the **TBN matrix** (tangent, bitangent, normal) turns it into world space
- **notice**
    - walls with the same texture, each in a different base colour
        - why: the image shows world-space normals as colours: +X red, +Y green, +Z blue; the TBN matrix rotated the same map differently per wall
    - walls facing a negative direction are mostly dark: negative values are cut to 0
    - surface detail shows as colour changes on perfectly flat walls
    - the moving light changes nothing
- **state**: a debug view; the lighting is computed, then the normal is output instead
- **try**: in [4.6-normal02-frag.glsl](../../shaders/4.6-normal02-frag.glsl) output `illumination` instead of `surface.normal`; the detail now reacts to the moving light
- **code**: [4.5_normal-map_testscene.cpp](../../data/_scenes/4.5_normal-map_testscene.cpp), `compute_QuadVrtxTangents` · [gif](../../_display/0.91.2_normal-map-tangents_20241207.gif)

## 17 Parallax mapping

- **for**: apparent depth on a flat surface
- **how**: walk along the view ray through a depth texture in 10 steps, find where it goes below the surface, and use the texture from there (parallax occlusion mapping)
- **notice**
    - parts of the surface cover other parts, which a normal map alone can't do
    - the silhouette is ragged
        - why: shifted coordinates outside the texture are discarded
    - layers or smearing at steep angles
        - why: only 10 steps, with a height scale of 0.2
- **try**
    - raise `num_layers` in the shader, compare quality and frame time
    - lower `prlx_height_scale` in `setUniforms` to 0.05
- **code**: [4.6_parallax_testscene.cpp](../../data/_scenes/4.6_parallax_testscene.cpp), [4.7-parallax-frag.glsl](../../shaders/4.7-parallax-frag.glsl) · [gif](../../_display/0.92_parallax-mapping_20241217.gif)

## 18 High dynamic range

- **for**: brightness above 1.0
- **how**: Sponza with one white light 100× as bright as the three coloured ones; lit in floating point, then squeezed into 0–1 by exposure tone mapping
- **notice**
    - surfaces near the bright light can keep some detail
        - why: without HDR, everything above 1.0 becomes the same white
    - the coloured lights are hard to see: next to a value of 100, a value of 1 hardly counts
- **state**: colour textures are converted to linear twice, so the scene is darker than it should be
- **try**: set `scene_state.exposure` in `loadData()` to 0.1 and 5.0: low shows detail near the light, high shows the dark corners
- **code**: [4.7_hdr_testscene.cpp](../../data/_scenes/4.7_hdr_testscene.cpp), [4.8-hdr-frag.glsl](../../shaders/4.8-hdr-frag.glsl), tone mapping in [3.4-framebuffer-frag.glsl](../../shaders/3.4-framebuffer-frag.glsl)

## 19 Bloom

- **for**: a glow around very bright things
- **how**: keep only pixels brighter than 1.0, blur them, add them back
    - the blur alternates horizontal and vertical passes: far fewer texture reads than a square kernel, for the same result
- **notice**
    - whether a light glows depends on its colour, not only its brightness
        - why: the threshold uses perceived brightness, where green counts 72%, red 21% and blue 7%; a pure blue light of brightness 10 only reaches 0.72
    - the glow spreads over the background: it is added to the finished image, not to objects
- **state**: only light markers are visible; the ground and all models are commented out
- **try**: enable the ground in `loadData()` to see lit surfaces and glow together
- **code**: [4.8_bloom_testscene.cpp](../../data/_scenes/4.8_bloom_testscene.cpp), [4.9-bloom-frag.glsl](../../shaders/4.9-bloom-frag.glsl), [gaussian_blur-frag.glsl](../../shaders/post_process/gaussian_blur-frag.glsl) · [gif](../../_display/0.94.6_bloom_20250120.gif)

## 20 Deferred shading

- **for**: many lights at a bearable cost ([how the path works](../02-frame-walkthrough.md#deferred-path))
- **how**: the geometry pass stores position, normal and colour; one full-screen pass then loops over the lights
- **notice**
    - many coloured lights blend across the objects
    - most light markers don't light anything nearby
        - why: 200 lights are created, but the shader's array holds 32
    - a light's brightness changes its marker, not the surfaces: the lighting pass isn't given it
- **state**: the specular channel samples the colour texture, because its sampler is never set and falls back to unit 0
- **try**: raise `NR_LIGHTS` in [4.10.2-deferred_lighting-frag.glsl](../../shaders/4.10.2-deferred_lighting-frag.glsl) in steps and watch the frame time
    - at some point the driver's uniform limit is reached; a UBO or a texture holds more
- **code**: [4.9_deferred-shading_testscene.cpp](../../data/_scenes/4.9_deferred-shading_testscene.cpp), [4.10.1-deferred_geometry-frag.glsl](../../shaders/4.10.1-deferred_geometry-frag.glsl) · [image](../../_display/0.95.0_deferred-shading_20250305.png)

## 21 SSAO

- **for**: screen space ambient occlusion: darker creases and contact areas
- **how**
    1. geometry pass, with positions in view space
    2. per pixel, test 64 points in a half sphere above the surface; count those hidden behind other geometry
    3. rotate the points with a small repeating noise texture, then blur the 4×4 pattern away
    4. multiply the ambient light by the result
- **notice**
    - press `o` to switch it: only the ambient part changes
        - why: occlusion is about indirect light; direct light has shadows for that
    - darkening where objects touch or fold, little on open surfaces
    - everything is light grey on purpose: a flat 0.95 replaces the textures, so the effect stands out
    - occlusion can be missing near the screen border: only what is on screen is known
- **state**
    - positions are in view space but normals in world space, so the darkening should shift when you turn
    - the noise tiling assumes an 800×600 window
- **try**: in [4.11.1-ssao_geometry-vrtx.glsl](../../shaders/4.11.1-ssao_geometry-vrtx.glsl) use `mat3(view_mat * world_mat)` for the normal matrix, then compare while turning
- **code**: [4.10_ssao_testscene.cpp](../../data/_scenes/4.10_ssao_testscene.cpp), [4.11.2-ssao_draw-frag.glsl](../../shaders/4.11.2-ssao_draw-frag.glsl), [4.11.4-ssao_lighting-frag.glsl](../../shaders/4.11.4-ssao_lighting-frag.glsl) · [gif](../../_display/0.96.0-ssao-20250326.gif)

## Changes

- 2026-12-26 — first version, written from the code; the scenes were not run for it

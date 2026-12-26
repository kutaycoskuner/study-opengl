# 03.2 Scenes: Advanced OpenGL

Scenes 3–11: what the pipeline can do besides lighting.

- controls and conventions: [03.1 Lighting](01-lighting.md)

## 3 Outliner

- **for**: the stencil buffer, used to outline objects like a selection in a 3D editor
- **how**, per object
    1. draw it normally and mark its pixels in the stencil
    2. draw it again, slightly larger, in a flat colour, only where the stencil is not marked
    3. clear the stencil for the next object
- **notice**
    - every object has its own outline, also where two overlap on screen
        - why: step 3; without it, overlapping objects would share one outline
    - an outline disappears behind objects in front of it
        - why: the second draw is still depth tested
    - gaps at the corners of hard-edged models
        - why: models grow along their normals, and a hard corner has several normals that pull apart
    - the ground plate has closed corners
        - why: it is scaled from its centre instead, which only works for simple, centred shapes
- **try**: comment out `clearStencil()` in `drawSceneNodes_models` and compare overlapping objects
- **code**: [3.0_outliner_testscene.cpp](../../data/_scenes/3.0_outliner_testscene.cpp), outline by [scale](../../shaders/3.1-stenciltesting-vrtx.glsl) and by [normals](../../shaders/3.1-stenciltesting02-vrtx.glsl) · [gif](../../_display/0.48_stencil-test-outline-per-item_2023-08-03.gif), [methods compared](../../_display/0.47_stencil-test-methods-problems_2023-07-29.gif)

## 4 Blending

- **for**: transparency, in two forms
- **how**
    - grass: nearly transparent pixels (alpha below 0.1) are thrown away with `discard`
    - windows: mixed by alpha with what is already in the framebuffer
    - all objects are sorted by distance to the camera, far to near
- **notice**
    - windows behind windows stay visible and tint each other
        - why: the far one is drawn first, so there is something to mix with
    - the grass turns to face you, the windows don't
        - why: `update()` rotates the grass by the camera's yaw (billboarding)
    - the ground may be missing behind far windows
        - why: it is sorted along with them, so windows farther away than its centre are drawn before it
        - the usual order: opaque objects first, then the sorted transparent ones
- **try**: turn the sorting off and watch the windows while the camera circles
- **state**: the camera orbits on its own
- **code**: [3.2_blending_testscene.cpp](../../data/_scenes/3.2_blending_testscene.cpp), [3.2-blending-frag.glsl](../../shaders/3.2-blending-frag.glsl) · [gif](../../_display/0.48_blending_2023-08-09.gif)

## 5 Face culling

- **for**: skipping triangles by the side they face
- **how**: a large rotating cube, with `glFrontFace(GL_CW)` reversing which side counts as the front
- **notice**
    - you look into the cube: the near walls are missing and the far walls show their inside
        - why: with the front reversed, the outside faces count as back faces and are culled
    - the lights inside the cube are visible
    - normally culling removes the far, hidden faces: about half the triangles of a closed object, with no visible change
- **try**: change `GL_CW` to `GL_CCW` in `drawSceneNodes_primitive`; the cube looks solid again
- **code**: [3.3_faceculling_testscene.cpp](../../data/_scenes/3.3_faceculling_testscene.cpp) · [gif](../../_display/0.49_face-culling_2023-09-14.gif)

## 6 Frame buffer

- **for**: drawing into a texture and processing the whole image afterwards
- **how**: the scene goes into a texture, then one full-screen shape draws that texture with [3.4-framebuffer-frag.glsl](../../shaders/3.4-framebuffer-frag.glsl)
- **notice**
    - there is nothing special to see at first
        - why: the effects sit below a `return;` in the shader; only bloom, tone mapping and gamma run
    - this pass runs for all scenes, so an effect enabled here appears everywhere
- **try**
    - remove that `return;`: the edge detection kernel becomes active
        - why it finds edges: its weights add up to 0, so even areas turn black and only differences remain
    - swap in the sharpen or blur kernel; their weights add up to 1, so brightness is kept
- **code**: [3.4_framebuffers_testscene.cpp](../../data/_scenes/3.4_framebuffers_testscene.cpp) · [gif](../../_display/0.61_framebuffer_2024-02-13.gif)

## 7 Cube map

- **for**: a skybox, and objects that refract it like glass
- **how**
    - skybox: a cube looked up by direction, with the translation removed from the view matrix
    - glass: the view direction is bent with a ratio of 1.00 / 1.52 (air to glass) and used to look up the skybox
- **notice**
    - the sky turns with the camera but never gets closer
        - why: without translation it behaves as if infinitely far away
    - the sky never covers an object, although it is drawn last
        - why: `xyww` in its vertex shader puts it at the maximum depth
    - intended: the glass objects show a shifted piece of the sky, not each other, because only the cubemap is sampled
- **state**: the models are most likely invisible
    - [3.6-cubemaplit-vrtx.glsl](../../shaders/3.6-cubemaplit-vrtx.glsl) expects `world_matrix` and `view_proj_matrix`, but models are given `world_mat`, `view_mat` and `projection_mat`
    - how it should look: [gif](../../_display/0.62_skybox_2024-02-18.gif) (with an older sky)
- **try**: rename the uniforms in that shader, using `projection_mat * view_mat`
- **code**: [3.5_cubemap_testscene.cpp](../../data/_scenes/3.5_cubemap_testscene.cpp), `drawScene_skybox` in [renderer.cpp](../../source/core/renderer.cpp)

## 8 Advanced GLSL

- **for**: uniform buffer objects: data shared by several shaders
- **how**: four cubes with four different programs read projection and view from one `Matrices` block, through binding point 0
- **notice**
    - all four cubes follow the camera, although each has its own program
        - why: they read the same buffer; without it, both matrices would be set four times
    - each still has its own position: `world_matrix` stays a normal uniform, as it differs per object
    - red is at +X but appears on the left
        - why: the camera is on the -Z side, looking back
- **try**: swap `projection` and `view` in one shader's block; only that cube breaks
    - why: the block layout (`std140`) must match what C++ writes
- **code**: [3.8_advglsl_testscene.cpp](../../data/_scenes/3.8_advglsl_testscene.cpp), [3.8-advglsl_red-vrtx.glsl](../../shaders/3.8-advglsl_red-vrtx.glsl)

## 9 Geometry shader

- **for**: changing geometry on the GPU, one whole triangle at a time
- **how**: the model is drawn twice
    1. exploding: each triangle moves along its own normal, computed from its three corners
    2. normal lines: triangles go in, short yellow lines come out
- **notice**
    - triangles come apart but keep their shape
        - why: all three corners move together; a vertex shader never sees the whole triangle
    - the normal lines stay in place while the mesh explodes
        - why: the second draw uses its own shaders, without the explosion
    - the direction of the explosion depends on the camera
        - why: the normal is computed after projection, in clip space, not in world space
    - the motion has four stages, from a timer in `update()`
- **try**: increase `MAGNITUDE` in [3.9-normal-geo.glsl](../../shaders/3.9-normal-geo.glsl) for longer lines
- **state**: the lighting is unreliable; the fragment shader reads a position and normal that the geometry shader never passes on
- **code**: [3.9_geoshader_testscene.cpp](../../data/_scenes/3.9_geoshader_testscene.cpp) · [gif](../../_display/0.64_geometry-shaders_2024-03-18.gif)

## 10 Instancing

- **for**: drawing many copies with one draw call
- **how**: 50,000 world matrices are uploaded into a buffer; a divisor of 1 advances it per instance instead of per vertex
- **notice**
    - the frame time (`g`), for that many objects
        - why it helps: 50,000 separate draws would mostly cost CPU time for the calls; here it is one call per mesh
    - every rock is the planet model with another transform
        - why: instances share the geometry; only the per-instance data differs
    - the rocks have strange colours: their shader shows the UV coordinates, not a texture
- **try**
    - change the number of instances in the scene file and compare the frame time
    - read the four earlier attempts, kept as comments in `drawSceneNodes_models`
- **state**: the camera orbits on its own
- **code**: [3.10.instancing_testscene.cpp](../../data/_scenes/3.10.instancing_testscene.cpp), [3.10-instance02-vrtx.glsl](../../shaders/3.10-instance02-vrtx.glsl) · [gif](../../_display/0.66_instancing_2024-04-01.gif)

## 11 Anti-aliasing

- **for**: smooth edges with multisampling (MSAA)
- **how**: each pixel stores several depth and colour samples, which are averaged when copied to a normal texture; the fragment shader still runs once per triangle and pixel
- **notice**
    - the slanted edges of the green and pink planes: a staircase without MSAA, blended steps with it
    - MSAA only helps at triangle edges, not with flickering inside a texture or a highlight
- **state**: effectively off, as `sample_count` is 1
- **try**: set `sample_count = 4` in [renderer.h](../../source/headers/abstract/renderer.h), rebuild and compare zoomed-in screenshots
- **code**: [3.11.antialiasing_testscene.cpp](../../data/_scenes/3.11.antialiasing_testscene.cpp) · [image](../../_display/0.67_anti-aliasing_2024-04-07.jpg)

## Changes

- 2026-12-26 — first version, written from the code; the scenes were not run for it

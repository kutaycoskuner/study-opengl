# 01 OpenGL Basics

How OpenGL turns numbers into pixels, and where each idea lives in this project.

- read next: [02 Frame walkthrough](02-frame-walkthrough.md), which puts these pieces in order

## What & why

- **OpenGL**: a specification for talking to the GPU; the graphics driver implements it
    - why: the same calls work on every vendor's GPU
- **Context**: all OpenGL state of one window; here version 3.3 core
    - core profile: no fixed-function drawing, every draw needs a shader and a vertex array
- **GLFW**: creates the window and the context, delivers keyboard and mouse input
- **GLAD**: looks up the OpenGL function addresses in the driver at startup
    - why: the functions live in the driver, so their addresses are only known at runtime
- where: `Renderer::initialize` in [renderer.cpp](../source/core/renderer.cpp)

## State and objects

- OpenGL is a **state machine**: calls change the current state, and a draw call uses whatever is set at that moment
    - e.g. `glEnable(GL_DEPTH_TEST)` stays on for every later draw until it is disabled
    - consequence: a pass that forgets to set its state inherits it from the pass before
- GPU resources are **objects** named by an integer: generate, bind, then work on what is bound

    ```cpp
    glGenTextures(1, &texture);              // 1. get a name
    glBindTexture(GL_TEXTURE_2D, texture);   // 2. make it current
    glTexImage2D(GL_TEXTURE_2D, ...);        // 3. acts on the current one
    ```

- each object type has its own numbering: texture 5 and framebuffer 5 are unrelated
    - mixing them up compiles fine, since both are `unsigned int` (a real case: [04 Known issues](04-known-issues.md#render-views-and-window))

## The pipeline

```mermaid
flowchart LR
    A[Vertex buffer] --> B[Vertex shader]
    B --> C[Geometry shader<br>optional]
    C --> D[Clipping and<br>rasterization]
    D --> E[Fragment shader]
    E --> F[Stencil, depth,<br>blending]
    F --> G[Framebuffer]
```

- **vertex shader**: runs once per vertex, must output a clip-space position in `gl_Position`
- **geometry shader**: receives a whole primitive, can move, add or drop vertices
    - used here for exploding meshes, normal lines and point light shadows
- **rasterization**: finds the pixels a triangle covers and interpolates the vertex outputs across them
    - why normals are normalized again in fragment shaders: interpolated unit vectors get shorter
- **fragment shader**: runs once per covered pixel, outputs one or more colours
- **tests and blending**: decide whether and how that colour reaches the framebuffer

## Vertex data

- **VBO** (vertex buffer): raw bytes, here interleaved floats such as position, normal, UV
- **VAO** (vertex array): remembers how to read those bytes
    - per attribute: location, component count, stride, offset
- **EBO** (element buffer): indices, so shared vertices are stored once
- the location in C++ must match the one in the shader

    ```cpp
    glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, stride, offset);
    ```

    ```glsl
    layout (location = 1) in vec3 normal;
    ```

- two sources of geometry
    - built-in shapes: float arrays in [predef_vertex_data.cpp](../data/_predefs/predef_vertex_data.cpp), layouts in [predef3d_namemap.cpp](../data/_maps/predef3d_namemap.cpp), uploaded by `loadMeshData`
    - imported models: read by Assimp, uploaded by `Mesh::setupMesh` in [asset_import.cpp](../source/libs/asset_import.cpp)

## Shaders and uniforms

- a **program** is a linked vertex + fragment (+ geometry) shader, compiled from text at runtime by [shader.h](../source/headers/abstract/shader.h)
- a **uniform** is a value set from C++ that is the same for every vertex and fragment of a draw
    - it is found by name, so C++ and GLSL must spell it the same way
    - a name that doesn't exist is ignored silently, and a uniform never set is zero
    - why it matters: a matrix that is all zeros draws nothing and reports no error
- a **uniform buffer (UBO)** shares one block of uniforms between programs ([scene 8](03-scenes/02-advanced-opengl.md#8-advanced-glsl))

## Textures

- a texture is bound to a numbered **unit**; the sampler uniform holds the unit number, not the texture name
- this project keeps fixed units for materials: [texture units](02-frame-walkthrough.md#texture-units)
- **filtering**: `GL_NEAREST` takes one texel, `GL_LINEAR` blends the neighbours
- **mipmaps**: smaller copies for distant surfaces, which prevent shimmering
    - generated for all textures, but only model textures use a mipmap filter
- **cubemap**: six images looked up by direction instead of UV, used for the skybox and point light shadows

## Coordinate spaces

```mermaid
flowchart LR
    L[Local] -- world matrix --> W[World]
    W -- view matrix --> V[View]
    V -- projection matrix --> C[Clip]
    C -- divide by w --> N[NDC -1..1]
    N -- viewport --> S[Screen pixels]
```

- in the shader, read right to left: `projection * view * world * vec4(position, 1.0)`
- **world**: places the object; built as translation * rotation * scale, so scale is applied first
- **view**: moves the world so the camera is at the origin looking down -Z ([camera.cpp](../source/scene/camera.cpp))
- **projection**: perspective makes distant things smaller; orthographic doesn't, and is used for directional shadows
- conventions here: right-handed, Y up, -Z forward
- the matrices are self-written and stored row by row, while OpenGL expects columns
    - so `setMat4` uploads with `GL_TRUE` (transpose)
    - data that bypasses `setMat4` is transposed by hand: the UBO and the instance matrices
- **normals** use `transpose(inverse(mat3(world)))`
    - why: a non-uniform scale would tilt them away from the surface
- two vectors can only be compared in the same space; mixing spaces is a common source of lighting bugs

## Depth, stencil and blending

- **depth test**: keeps the fragment closest to the camera, so draw order doesn't matter for opaque objects
- **stencil test**: a per-pixel integer mask; draw where the mask has, or doesn't have, a value
    - used for outlines ([scene 3](03-scenes/02-advanced-opengl.md#3-outliner))
- **blending**: mixes the new colour with the existing one by alpha
    - draw order does matter here: back to front, after the opaque objects ([scene 4](03-scenes/02-advanced-opengl.md#4-blending))
- **face culling**: skips triangles by winding order, clockwise or counter-clockwise on screen ([scene 5](03-scenes/02-advanced-opengl.md#5-face-culling))

## Framebuffers

- a framebuffer is a set of attachments to draw into: colour textures plus a depth/stencil buffer
- framebuffer 0 is the window
- why draw elsewhere first: the result becomes a texture that a later pass can read
    - shadows, bloom, deferred shading and SSAO are all built on this
- floating-point attachments (`GL_RGBA16F`) keep values above 1.0, which HDR and bloom need

## Linear and sRGB colour

- colour images and monitors use **sRGB**, which spends more values on dark tones
- light only adds up correctly in **linear** colour, so the order is
    1. colour textures: sRGB to linear, roughly `pow(c, 2.2)`
    2. lighting, bloom and tone mapping in linear
    3. once, at the very end: linear to sRGB, roughly `pow(c, 1/2.2)`
- data maps (normal, roughness, displacement) are not colours and are never converted
- here step 3 is in the final pass, but step 1 is missing in most shaders: [04 Known issues](04-known-issues.md#colour)

## Changes

- 2026-12-26 — first version

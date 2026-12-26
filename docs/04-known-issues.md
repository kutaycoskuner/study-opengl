# 04 Known Issues

Where the code differs from its intent, and what that means for the architecture revision and PBR.

- found by reading the code; not yet confirmed in a running build
- after a fix: delete the entry here and update the scene's **state**

## Scenes

| Scene | Issue | Where |
| :-- | :-- | :-- |
| [4](03-scenes/02-advanced-opengl.md#4-blending) | ground is sorted with the transparent objects | sorting |
| [7](03-scenes/02-advanced-opengl.md#7-cube-map) | matrices never reach the refraction shader, models most likely invisible | `3.6-cubemaplit-vrtx.glsl` |
| [9](03-scenes/02-advanced-opengl.md#9-geometry-shader) | fragment shader reads inputs that the geometry shader never writes | explode shaders |
| [11](03-scenes/02-advanced-opengl.md#11-anti-aliasing) | `sample_count` is 1 | `renderer.h` |
| [12](03-scenes/03-advanced-lighting.md#12-blinn-phong--phong) | halfway vector compared with the view direction, not the normal | `BlinnPhong2` shader |
| [13](03-scenes/03-advanced-lighting.md#13-gamma-correction) | gamma applied twice | `4.2-gamma-frag.glsl` |
| [14](03-scenes/03-advanced-lighting.md#14-directional-light-shadows) | wrong index: two cubes don't receive shadows | `loadData()` |
| [15](03-scenes/03-advanced-lighting.md#15-point-light-shadows) | mirrored Z, only correct while the light's Z is 0 | `4.4-plight_shadow-frag.glsl` |
| [16](03-scenes/03-advanced-lighting.md#16-normal-map) | outputs normals instead of lighting | `4.6-normal02-frag.glsl` |
| [18](03-scenes/03-advanced-lighting.md#18-high-dynamic-range) | textures converted to linear twice | `4.8-hdr-frag.glsl` |
| [19](03-scenes/03-advanced-lighting.md#19-bloom) | no objects in the scene | `loadData()` |
| [20](03-scenes/03-advanced-lighting.md#20-deferred-shading) | 200 lights, 32 used; specular sampler not set | `4.10.1`, `4.10.2` shaders |
| [21](03-scenes/03-advanced-lighting.md#21-ssao) | positions in view space, normals in world space; noise fixed to 800×600 | `4.11.1`, `4.11.2` shaders |

## Colour

- only the `Diffuse` and `HDR` shaders convert colour textures to linear, and `HDR` does it twice
- all others light sRGB values as if they were linear, and the final pass then brightens them

## Resources

- **per frame**: in scene 21, `createSSAOSampleKernel` appends 64 samples and `createSSAONoiseTexture` creates a new texture every frame
    - memory grows while the scene runs; both are needed only once
- **per scene change**: all shaders are compiled again, and old programs, textures and meshes are never deleted
- **per resize**: old textures and renderbuffers are not freed; some are passed to `glDeleteFramebuffers`, which deletes framebuffers with those numbers instead
- **out of bounds**
    - `buffer_count` is 10, but `predef3d_namemap` has 11 shapes
    - shapes are drawn with 36 vertices, though some have 6
    - `glDrawElements` gets a size in bytes where it expects a number of indices, 4× too many

## Render views and window

- the render view called `SSAO` selects `COLOR`, whose code binds a texture name as a framebuffer
- after a resize, the buffers use the previous window size
    - why: the resize callback runs before `display_width` and `display_height` are updated
- `display_axes` has no effect: `drawHelper_axes` is never called

## Hidden dependencies

- the deferred path never enables the depth test; it works because the shadow passes before it do
    - a deferred scene with `display_shadows` off would draw without it
- the shadow pass sets front-face culling while culling is disabled, so it has no effect
- imported models ignore the position of their scene node; only scale and rotation are applied

## For the architecture revision

What the points above have in common:

- **one class does everything**: `Renderer` (about 2,500 lines) owns window, resources, passes and scene selection
    - separate passes that declare their inputs, outputs and state would remove the hidden dependencies
- **nobody owns GPU resources**: small wrapper types that delete in their destructor would fix the leaks
    - distinct types would also catch texture/framebuffer mix-ups at compile time
- **the light code is copied** into many shaders, so each fix is needed many times
    - GLSL has no `#include`; joining files before compiling is enough
- **uniform names are plain strings**, and a wrong one fails silently (scene 7)
    - a warning when a name isn't found would have shown it; names the compiler optimized away are reported too, so expect some noise

## Before PBR

PBR assumes physically meaningful input, so these come first:

1. **Linear colour**: convert each colour texture exactly once, encode once at the end
    - simplest: load colour textures as `GL_SRGB8`, so the GPU converts on sampling
2. **One space for lighting**: position, normal, light and view all in world or all in view space
3. **Material data**: PBR uses base colour, metallic, roughness, normal and AO
    - `TextureSet` has a roughness slot that is loaded but never bound; there is no metallic or AO slot
    - the planks and paving materials pass their roughness map as specular, which is the inverse: rough areas shine most
    - the model importer reads colour, specular, normal and emission only
4. **Light falloff**: `1/d²` instead of constant/linear/quadratic
5. **Image-based lighting**, as a second stage: needs HDR environment maps and float cubemaps with mipmaps
    - `data/yurt/textures_hdri` already exists; the current loader reads 8-bit images only

Already in place: HDR buffers, tone mapping, tangents for normal maps, and a G-buffer to extend.

## Changes

- 2026-12-26 — first version

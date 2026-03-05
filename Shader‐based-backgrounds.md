# Custom Shader Backgrounds

This mod allows you to replace the standard static background with fully procedural, animated GLSL shaders. You can create dynamic backdrops like moving stars, nebulas, grids, or animated patterns that react to zooming and scrolling within the quest interface.

First of all enable shader background in config (`/certain-questing-additions config`).

## 📁 File Location

To customize default shader background, you need to change the **Resource Pack**.
The files are located in:

`assets/certain_questing_additions/shaders/core/`

If you need to use a separate shader for each tab, create a config for shaders using any resource loader, such as KubeJS, for example, `kubejs/assets/certain_questing_additions/chapter_shader.json`:
```json
{
  "default": "certain_questing_additions:custom_background",
  "chapters": {
    "ABCD1234": "your_namespace:my_space_shader",
    "EF567890": "your_namespace:my_nether_shader"
  }
}
```

`ABCD1234` is the Chapter ID, which you can find in `.snbt` files of quest.

It is necessary to use a standard `.json` config for each `.fsh` shader. Review how the default one is structured; essentially, you only need to change the path to your `.fsh` shader in yours.

---

## 🔬 Shader Logic Breakdown

If you are new to GLSL or just want to tweak the existing shader, this section explains how the [default code](https://github.com/HollowHorizon/CertainQuestingAdditions/blob/master/src/main/resources/assets/certain_questing_additions/shaders/core/custom_background.fsh) works.

### 1. The Coordinate System & Zooming
The most complex part of a GUI shader is handling the **Zoom** and **Aspect Ratio** correctly. We don't want the background to just stretch; we want it to feel like a window into a world.

```glsl
    vec2 fragCoord = texCoord0 * size;
    vec2 center = size / 2.0;
    float scale = zoom / 16.0; // Base zoom scale
    
    // 1. Center the coordinates
    vec2 relative = fragCoord - center;
    // 2. Apply zoom
    relative /= scale;
    // 3. Move coordinates back
    vec2 zoomed_frag = relative + center;
    
    // Normalize to 0.0 - 1.0 range for texture lookups
    vec2 base_uv = zoomed_frag / size;
    
    // Fix Aspect Ratio (so circles stay circular)
    float aspect = size.x / size.y;
    base_uv.x *= aspect;
```
*   **What to change:** Generally, **do not touch this block** unless you are rewriting the logic entirely. It ensures the background zooms towards the center of the screen, not the top-left corner.

### 2. Colors
Colors in GLSL are defined as `vec4(red, green, blue, alpha)`. The values range from `0.0` (none) to `1.0` (full brightness).

**Base Background Color:**
```glsl
fragColor = vec4(0.07, 0.09, 0.21, 1.0); // Deep Dark Blue
```
*   **How to edit:** Change the numbers to change the sky color.
    *   *Red:* `vec4(1.0, 0.0, 0.0, 1.0)`
    *   *Black:* `vec4(0.0, 0.0, 0.0, 1.0)`

**Cloud Color:**
```glsl
vec4(0.29, 0.76, 1.00, 1.0) // Light Blue
```

### 3. Parallax & Movement (Scrolling)
"Parallax" means objects in the distance move slower than objects close to the camera. We achieve this by adding the `scrollOffset` to the coordinates.

```glsl
// Calculate generic scroll position (0.0 to 1.0)
vec2 scrollPos = vec2(0.0);
if (scrollSize.x > 0.0) scrollPos.x = scrollOffset.x / scrollSize.x;
if (scrollSize.y > 0.0) scrollPos.y = scrollOffset.y / scrollSize.y;
```

**Applying the Movement:**
Look at how the `clouds` and `stars` use `scrollPos`:

```glsl
// For Clouds (slower movement)
vec2 clouds_uv = zoomed_uv + (scrollPos * 0.01 * parallaxIntensity) / scale;

// For Stars (faster movement inside the loop)
vec2 coord = ... + (scrollPos * vec2(c2, c2) * parallaxIntensity) / scale;
```
*   **How to edit:** Change the multiplier (e.g., `0.01`).
    *   **Higher number:** The layer moves *faster* when you scroll.
    *   **Lower number:** The layer moves *slower* (appears further away).
    *   **Zero:** The layer stays static relative to the quest tree.

### 4. The Star Loop
The stars are generated procedurally using a loop. Instead of drawing one texture, the code mathematically calculates where stars should be.

```glsl
for (float starsize = 3.0; starsize > 0.0; starsize -= 0.5) {
   // ... math ...
}
```
*   **`starsize = 3.0`**: The size of the largest stars.
*   **`starsize -= 0.5`**: The step size.
*   **How to edit:**
    *   Increase `3.0` to `5.0` for bigger stars.
    *   Change `-= 0.5` to `-= 0.2` to create *more layers* of stars (heavier on performance).

---

## 📜 Full Shader Code (`custom_background.fsh`)

```glsl
#version 330

// Intensity of the parallax effect when scrolling
#define parallaxIntensity 5.0

uniform mat4 ModelViewMat;
uniform mat4 ProjMat;
uniform vec2 size;          // Screen resolution
uniform vec2 scrollOffset;  // Current scroll X/Y
uniform vec2 scrollSize;    // Total scrollable area
uniform float time;         // Game time
uniform float zoom;         // Current zoom level

in vec2 texCoord0;
out vec4 fragColor;

// --- Noise Functions (Math for randomness) ---
uint hash(uint x) {
    x += (x << 10u);
    x ^= (x >> 6u);
    x += (x << 3u);
    x ^= (x >> 11u);
    x += (x << 15u);
    return x;
}
uint hash(uvec2 v) { return hash(v.x ^ hash(v.y)); }

float floatConstruct(uint m) {
    const uint ieeeMantissa = 0x007FFFFFu;
    const uint ieeeOne = 0x3F800000u;
    m &= ieeeMantissa;
    m |= ieeeOne;
    float f = uintBitsToFloat(m);
    return f - 1.0;
}

float random(vec2 v) { return floatConstruct(hash(floatBitsToUint(v))); }
vec2 random2(vec2 v) {
    return vec2(
    floatConstruct(hash(floatBitsToUint(v))),
    floatConstruct(hash(floatBitsToUint(v * 2.0)))
    ) * 2.0 - 1.0;
}

// 2D Noise function
float noise(vec2 st) {
    vec2 i = floor(st);
    vec2 f = fract(st);
    vec2 u = f * f * (3.0 - 2.0 * f);
    return mix(
        mix(dot(random2(i + vec2(0.0, 0.0)), f - vec2(0.0, 0.0)),
            dot(random2(i + vec2(1.0, 0.0)), f - vec2(1.0, 0.0)), u.x),
        mix(dot(random2(i + vec2(0.0, 1.0)), f - vec2(0.0, 1.0)),
            dot(random2(i + vec2(1.0, 1.0)), f - vec2(1.0, 1.0)), u.x),
        u.y
    ) * 0.40 + 0.02;
}

// Fractal Brownian Motion for clouds
float clouds(vec2 uv) {
    vec2 pos = vec2(2.0 * uv);
    return (
    noise(pos) +
    0.5 * noise(pos * 2.0) +
    0.25 * noise(pos * 4.0) +
    0.125 * noise(pos * 8.0)
    ) / 1.875;
}

void main() {
    // --- 1. Coordinates Setup ---
    vec2 fragCoord = texCoord0 * size;
    vec2 center = size / 2.0;
    float scale = zoom / 16.0;
    
    vec2 relative = fragCoord - center;
    relative /= scale;
    vec2 zoomed_frag = relative + center;
    vec2 base_uv = zoomed_frag / size;
    
    float aspect = size.x / size.y;
    base_uv.x *= aspect;
    vec2 zoomed_uv = base_uv;
    
    // --- 2. Scroll Calculations ---
    vec2 scrollPos = vec2(0.0);
    if (scrollSize.x > 0.0) scrollPos.x = scrollOffset.x / scrollSize.x;
    if (scrollSize.y > 0.0) scrollPos.y = scrollOffset.y / scrollSize.y;
    
    // --- 3. Base Color (Background) ---
    fragColor = vec4(0.07, 0.09, 0.21, 1.0);
    
    // --- 4. Render Clouds ---
    vec2 clouds_uv = zoomed_uv + (scrollPos * 0.01 * parallaxIntensity) / scale;
    // Mix the cloud color based on noise intensity
    fragColor += clamp(vec4(0.29, 0.76, 1.00, 1.0) * clouds(clouds_uv), 0.0, 1.0);
    
    // --- 5. Render Stars (Procedural Loop) ---
    vec4 stars = vec4(0.0);
    // Iterate from large stars (3.0) to small stars (0.0)
    for (float starsize = 3.0; starsize > 0.0; starsize -= 0.5) {
        float cellsize = starsize * 100.0;
        float ratio = starsize / cellsize;
        
        // Random offsets to make layers distinct
        float c1 = random(vec2(starsize)) * 500.0;
        float c2 = 50.0 * starsize;
        
        // Star coordinates with Parallax applied
        vec2 coord = zoomed_frag + vec2(c1, c1) + (scrollPos * vec2(c2, c2) * parallaxIntensity) / scale;
        
        // Cell logic creates the grid of stars
        vec2 luv = mod(coord, cellsize) / cellsize;
        vec2 cell = floor(coord / cellsize);
        
        float r1 = random(cell + vec2(1.0));
        float r2 = random(cell);
        
        // Draw the star shape
        vec2 col = luv - clamp(vec2(r1, r2), ratio, 1.0 - ratio);
        col /= ratio * 0.7;
        float lensq = dot(col, col);
        float core = exp(-lensq); // Bright center
        float glow = 1.0 / (1.0 + lensq); // Soft glow
        float intensity = core + 0.3 * glow;
        
        stars += vec4(vec3(intensity), 1.0);
    }
    fragColor += stars;
}
```

---

## ⚙️ JSON Configuration (`custom_background.json`)

**Note:** You generally **do not need to edit** this file unless you are an advanced user adding new custom uniforms.

```json
{
  "blend": {
    "func": "add",
    "srcrgb": "one",
    "dstrgb": "zero"
  },
  "vertex": "minecraft:position_tex",
  "fragment": "certain_questing_additions:custom_background",
  "samplers": [],
  "attributes": ["Position", "UV0"],
  "uniforms": [
    { "name": "ModelViewMat", "type": "matrix4x4", "count": 16, "values": [ 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0 ] },
    { "name": "ProjMat", "type": "matrix4x4", "count": 16, "values": [ 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0 ] },
    { "name": "size", "type": "float", "count": 2, "values": [1920, 1080]},
    { "name": "scrollOffset", "type": "float", "count": 2, "values": [0, 0]},
    { "name": "scrollSize", "type": "float", "count": 2, "values": [0, 0]},
    { "name": "time", "type": "float", "count": 1, "values": [0]},
    { "name": "zoom", "type": "float", "count": 1, "values": [16.0]}
  ]
}
```
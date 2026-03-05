# Dev Log

**Date:** 2026-03-05

## Chunk Render Distance Optimization (Square vs Circular)

When rendering chunks in the voxel world, only chunks within a defined
**render distance** from the player are drawn.

Initially, the render distance was implemented using a **square area
check**.

### Square Render Distance Implementation

``` java
private boolean isWithinRenderDistance(Chunk chunk) {
    int playerChunkX = getPlayerChunkX();
    int playerChunkZ = getPlayerChunkZ();

    int dx = Math.abs(chunk.getChunkX() - playerChunkX);
    int dz = Math.abs(chunk.getChunkZ() - playerChunkZ);

    return dx <= renderDistance && dz <= renderDistance;
}
```

This method checks whether the chunk lies within a square centered on
the player.

Example:

-   `renderDistance = 16`
-   Total chunks rendered: **1089**

This happens because the rendered region is a **(2r + 1) × (2r + 1)
grid**:

    (2 * 16 + 1)^2 = 33^2 = 1089 chunks

While simple to compute, this approach renders many chunks that lie far
away diagonally and are often unnecessary.

------------------------------------------------------------------------

### Circular Render Distance Optimization

To improve efficiency, the render check was changed to a **circular
distance test** using the squared distance formula.

``` java
return dx * dx + dz * dz <= renderDistance * renderDistance;
```

This uses the equation of a circle:

    x² + z² ≤ r²

Benefits of this approach:

-   The rendered area more closely matches the actual visible distance
    from the player.
-   Diagonal chunks outside the circular radius are no longer rendered.
-   No expensive square root calculation is required (squared distance
    comparison).

------------------------------------------------------------------------

### Result

With the same render distance:

-   `renderDistance = 16`

Chunk count reduced from:

    1089 chunks (square)

to approximately:

    ~797 chunks (circle)

This significantly reduces the number of rendered chunks and therefore:

-   lowers draw calls
-   reduces mesh processing
-   improves overall rendering performance

------------------------------------------------------------------------

### Conclusion

Using a **circular render distance check** instead of a square grid
reduces the number of rendered chunks by roughly **27%** while
maintaining the same effective viewing radius.

This is a simple but effective optimization for voxel engines and
chunk-based worlds.

<img width="1920" height="1080" alt="grafik" src="https://github.com/user-attachments/assets/3a75dd71-51f4-47ad-bd87-0c2afcbd661a" />

<img width="1920" height="1080" alt="grafik" src="https://github.com/user-attachments/assets/ed52be1f-e710-4648-9ab3-77e2e66a6bd6" />

**Date:** 2025-01-27

## Procedural Textures

Let’s talk a bit about the textures I’m currently using.

To keep things simple, I decided to create all block textures procedurally. For this, I’m using a texture atlas. Each block type is assigned a base color, and each block gets its own row in the atlas. Within each row, six different brightness levels of the block texture are generated. This allows each face of a block to be assigned a specific texture, simulating directional lighting.

Additionally, there’s an option to render an informational overlay that displays the row, column, and block type. This makes debugging UV coordinates and face-to-texture assignments much easier.

There’s also an option to add a 16x16 noise overlay to the textures, which adds a bit more detail. For now, this means I don’t need to worry too much about designing textures; I simply choose a color.

The texture size is flexible, and I’m currently using 128px x 128px for each block texture, with the noise overlay being 16x16 and scaled accordingly. The following image shows an example scene with noise and the informational overlay enabled.

![procedural_textures_1](https://github.com/user-attachments/assets/f33a14fc-13f9-45e7-bcb7-89177152c939)

In the next image, we can see a scene without the noise overlay.

![procedural_textures_2](https://github.com/user-attachments/assets/e63dc249-8197-4d35-a6dc-bae9480a03c2)

The brightness variations of the individual block textures are created using an alpha overlay:

```java
// Fake light
g2d.setColor(new Color(0, 0, 0, 255 / 6 * col));
g2d.fillRect(baseX, baseY, tileSize, tileSize);
```

To make things visually more appealing, I’m planning to experiment with hue shifting for the shadows today. Is it necessary? Not really, but it’s a nice-to-have feature, and it’s fun—so why not? Let’s see where this goes!

**Initial Approach**

We start with a simple approach: shifting the hue values by a specific degree for each column.
Currently, the hue is shifted by 15 degrees per column.

```java
private Color shiftHue(Color color, float shiftDegrees) {
    float[] hsb = Color.RGBtoHSB(color.getRed(), color.getGreen(), color.getBlue(), null);
    float shiftedHue = (hsb[0] + shiftDegrees / 360f) % 1f;
    return Color.getHSBColor(shiftedHue, hsb[1], hsb[2]);
}
```
The following image shows the result. Compared to the original textures without hue shifting, there is already a significant visual difference.

![procedural_textures_3_hue_shifting](https://github.com/user-attachments/assets/67dbf508-2022-4025-9d14-abb89100e7a0)

This approach is effective but still quite basic, as we are only shifting in one direction.
Anyone familiar with the technique of hue shifting, commonly used in pixel art, knows that shifting typically occurs in both directions from the base color. This depends on whether the color is being adjusted for highlights/bright areas or for darker/shadowed areas. Additionally, saturation and brightness are often incorporated into the process for more nuanced results.

We currently use six steps, one for each side of the cube:

```
0 1 2 3 4 5
```

This means that our base color lies somewhere in between, ideally in the center.
For columns 0, 1, 2, the hue is shifted toward yellow on the color wheel,
and for columns 3, 4, 5, the hue is shifted toward purple.

0 1 2 <- Hue towards yellow (base color) Hue towards purple -> 3 4 5

The final image demonstrates hue shifting in two directions with adjustments to both brightness and saturation. While this is still in the experimental phase and requires further fine-tuning and customization, it's a promising start and was an enjoyable process.

![procedural_textures_4_hue_shifting](https://github.com/user-attachments/assets/c811a09a-204e-4829-9323-883d2852b101)

**Date:** 2025-01-27

## Why All This? The Inspiration Behind

Minecraft has always been more than just a game to me—it was a creative playground where I could build, experiment, and push the limits of what’s possible. While the game’s sandbox kept me hooked, I quickly found myself drawn to coding plugins and tools that could enhance the building experience. I became part of two large build teams, collaborating on massive projects and learning how to optimize workflows in the builder scene. 

Over time, procedural content creation became my obsession. I was fascinated by how automation could speed up map generation and bring complex terrains and structures to life. When I hit limitations in tools like *drububu*, I didn’t stop—I coded my own voxelizer capable of processing massive OBJ-based terrains, scaling up to 4k maps and beyond. This journey has taught me so much, and I’ve built a personal library of tools, plugins, and knowledge over the years.

Now, I feel it’s time to bring all of this together. My goal is to create a voxel engine and build tool that combines everything I’ve learned—procedural generation, large-scale voxelization, and workflow optimization—to turn ambitious ideas into reality.

**Date:** 2025-01-24

## Adding Backface Culling to the Voxel Engine

Today, I continued optimizing the voxel engine and added backface culling to improve rendering performance. 

Backface culling is a technique in 3D graphics where polygons (or faces) of an object that are not visible to the camera (i.e., their "back side") are not rendered. This reduces the number of faces processed by the GPU and helps improve performance, especially in complex scenes.

Processing does not provide direct access to this feature, so I utilized the `PGL` graphics context to implement it myself. To make it reusable, I added two new methods to my custom graphics context:

```java
void enableFaceCulling();

void disableFaceCulling();
```

The Processing-specific implementation looks as follows:

```java
public void enableFaceCulling() {
    PGraphicsOpenGL pgl = (PGraphicsOpenGL) g;
    pgl.pgl.frontFace(PGL.CCW); // Counter-clockwise winding order for front faces
    pgl.pgl.enable(PGL.CULL_FACE); // Enable face culling
    pgl.pgl.cullFace(PGL.BACK); // Cull back faces
}

public void disableFaceCulling() {
    PGraphicsOpenGL pgl = (PGraphicsOpenGL) g;
    pgl.pgl.disable(PGL.CULL_FACE); // Disable face culling
}
```

By enabling face culling, only the outer faces of the objects are rendered, significantly reducing the number of rendered polygons. This is especially useful in voxel-based systems where many internal faces are hidden and unnecessary for rendering.

https://forum.processing.org/one/topic/disable-backface-culling.html

![engine_voxel_24_01_2025_1](https://github.com/user-attachments/assets/3c7e7fac-b3cc-491e-a3fa-4b9bbd73e689)

![engine_voxel_24_01_2025_2](https://github.com/user-attachments/assets/c7cf3ff0-09af-498f-ba4d-ff1191e13b65)

**Date:** 2025-01-24

## Showcase

![engine_voxel_24_01_2025_3](https://github.com/user-attachments/assets/9e2dddec-611e-4b38-8f9b-9dcdb3fced4b)

![engine_voxel_24_01_2025_4](https://github.com/user-attachments/assets/d483b895-9d82-4850-a75e-21c42c6c8877)

![engine_voxel_24_01_2025_5](https://github.com/user-attachments/assets/acdcfccc-6d84-4562-85af-7fb336285647)


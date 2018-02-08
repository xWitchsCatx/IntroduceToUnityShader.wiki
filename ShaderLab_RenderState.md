# Render State

When the GPU does the rendering job, It also has a lot of setting which we can call **Render State**. We can see when each setting takes place in the rendering pipeline [here](https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview).

Example :
```glsl
Cull Off
ZTest LEqual
ZWrite On
```

## Common Setting

### Cull
Every **triangle** that we draw has front and back face and we can specify if we want to draw front face or back face or both. In 2D game, it's often set to **Cull Off**. [More](https://learnopengl.com/Advanced-OpenGL/Face-culling)

### ZTest, ZWrite
Addition to color buffer, we have depth buffer which store current depth of the pixel. It uses for correctly rendering object order to camera. [Here](https://www.youtube.com/watch?v=yhwg_O5HBwQ) is a good video demonstrating how it works.

### Blend
This use for rendering transparent image. In Opaque mode, if a new fragment color is returned, it will replace any color at that pixel. However, using Blending can merge the color of the new fragment which the color currently in color buffer.
[More](https://docs.unity3d.com/Manual/SL-Blend.html).
#### Common Blend Mode
- SrcAlpha OneMinusSrcAlpha : Alpha blending
- One One : Additive


More at : https://docs.unity3d.com/Manual/SL-Pass.html
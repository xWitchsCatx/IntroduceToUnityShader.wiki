#Render State

When the GPU does the rendering job, It also has a lot of setting which we can call **Render State**.

```glsl
Cull Off
ZTest LEqual
ZWrite On
```

### Common Setting
- Cull : every **triangle** that we draw has front and back face and we can specify if we want to draw front face or back face or both. In 2D game, it's often set to **Cull Off**. [More](https://learnopengl.com/Advanced-OpenGL/Face-culling)
- ZTest, ZWrite : addition to color buffer, we have depth buffer which store current depth of the pixel. It uses for correctly rendering object order to camera. [Here](https://www.youtube.com/watch?v=yhwg_O5HBwQ) is a good video demonstrating how it works.
- Blend

More at : https://docs.unity3d.com/Manual/SL-Pass.html
# Rendering pipeline

>Below you'll find an abstract representation of all the stages of the graphics pipeline. Note that the blue sections >represent sections where we can inject our own shaders.
>
>![a](https://learnopengl.com/img/getting-started/pipeline.png?w=500)
>
>As you can see the graphics pipeline contains a large number of sections that each handle one specific part of converting >your vertex data to a fully rendered pixel. We will briefly explain each part of the pipeline in a simplified way to give >you a good overview of how the pipeline operates.

We can understand it simple as 3 steps and we're good to go.

1. **Vertex Shader** : Run on every vertices we passed in.Usually 3 vertices will form a triangle.

2. **Rasterization** : GPU broken down each individual triangle into discrete elements called Fragments, based on the sample coverage of the triangle.

3. **Fragment Shader** : Run on every Fragments that have been rasterized above.

We can call this process **A Draw Call**.

Fully understanding rendering pipeline takes time, you can read more at links below.

More at :
- https://learnopengl.com/Getting-started/Hello-Triangle
- https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview
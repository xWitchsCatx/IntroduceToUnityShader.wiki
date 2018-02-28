# Optimize memory

Beside atlas, there're somethings we can do to reduce the overall memory usage of the game.
- Reduce texture size to desire quality : Textures comes from artists are often bigger than needed, reduce its size saves us a lot of memory.
- Keep in mind different platforms, different screen sizes when we choose texture sizes. We may want to override setting for each platform supported in Unity.
- Some gradient textures is better with small-size RGBA uncompressed rather than big-size compressed.
- Consider using [master texture limit](https://docs.unity3d.com/ScriptReference/QualitySettings-masterTextureLimit.html) when dealing with low-end devices.


### Setting in Unity

![CompressFormat](https://i.imgur.com/YhZaCYa.png)

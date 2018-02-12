## Atlas

[Texture atlas](https://docs.unity3d.com/Manual/SpritePacker.html) is an image containing a collection of smaller images, usually packed together to reduce the atlas size.

![AtlasWindow](https://i.imgur.com/WXdMNa6.png)

### Pros
* Reduce overall texture size.
* Batching.

### Cons
* It can be hard to fit in power of 2 texture size.
* It makes shader effect using uv more complex.

### Notes
* We should pack things that they're used at the same condition to load and unload them flexibly. Example : All textures of a theme in to one atlas.
* We should use small uncompressed texture for gradient color instead of big compressed texture.

## Batching

Unity dynamic batching combines multiple object into one. You can read more [here](https://docs.unity3d.com/Manual/DrawCallBatching.html).
![DynamicBatching](https://i.imgur.com/nquiOyy.png)

Statistics.

![Statistics](https://i.imgur.com/oea3zwd.png)
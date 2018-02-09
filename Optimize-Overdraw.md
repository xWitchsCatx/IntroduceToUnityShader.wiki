# Optimize Overdraw

### Draw more Opaque objects first

This is the basic of reducing overdraw, the more opaque we draw first, the less fragments have to be processed.

![Drawing](https://i.imgur.com/S5NdEeH.gif)

### Use tight mesh whenever possible

[Tight Mesh](https://i.imgur.com/BJ7ia30.png) helps us changing a transparent draw call into a nice opaque draw call.
We can even separate some texture which only transparent few pixel at the edge into 2 textures. Keep in mind that we may increase total draw call.

![TightMesh](https://i.imgur.com/JF8qGlI.png)
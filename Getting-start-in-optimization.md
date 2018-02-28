# Getting start in optimization

## Ideally Target for Small Mobile Game

Those numbers are just ideally about a small mobile game so it can run on a wide range of devices.

- Total Vertices : ~100k.
- Total Draw Calls : ~80.
- Total Overdraw : ~2.5.
- Fragment Shader Complicate : ~ 2 Tex Sampler (rough).

## Thought about Optimization

**1. When building up the game**
 * Keep optimization in mind when we implement features.
 * Don't allocate memory at run time.
 * Keep us up to date with Unity best practice. Example : [here](https://docs.unity3d.com/Manual/BestPracticeGuides.html) and [here](https://www.gamasutra.com/blogs/HermanTulleken/20160812/279100/50_Tips_and_Best_Practices_for_Unity_2016_Edition.php)

**2. When we got performance hit**
 * Use profiling to make sure what is the cause of the problem.
 * Make a cheaper version, script as well as shader.
 
More at : [Unity 2017 Optimization](https://www.amazon.com/Unity-2017-Game-Optimization-performance-ebook/dp/B076T4TW9G). This may outdate soon so we have to **keep us up to date**
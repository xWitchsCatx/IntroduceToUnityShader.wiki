# Optimize Animation

There's many way we can make animation in Unity. We try to specify when to use each type but we should keep in mind this is just for reference, choose one that fit our need.

|Animation Types|Pros|Cons|
|---------------|----|----|
|BoneAnimation(Anima,Spine)|Allow mesh and Bone animation. Good for making character that has a lot of animation.|It's expensive either CPU calculation every frame or memory if we use baked animations.|
|FrameByFrame|Good for animation that every frame is different.|Cost a lot of artist's time and effort.|
|SimpleCodeAnimation|Good performance for simple animation.|Limited in variety.|

Bone Animation

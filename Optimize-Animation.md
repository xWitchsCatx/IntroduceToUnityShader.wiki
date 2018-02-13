# Optimize Animation

There's many way we can make animation in Unity. We try to specify when to use each type but we should keep in mind this is just for reference, choose one that fit our need.

|Animation Types|Pros|Cons|
|---------------|----|----|
|BoneAnimation(Anima,Spine)|Allow mesh and Bone animation. Good for making character that has a lot of animation.|It's expensive either CPU calculation every frame or memory if we use baked animations.|
|AnimationClip|FrameByFrame for complex movement.|Cost more than code animation. We have to disable it if it goes out of view for a long time.|
|SimpleCodeAnimation|Good performance for simple movement.|Limited in variety.|

#### Bone Animation

![Bone](https://i.imgur.com/9TFCpFL.gif)

#### AnimationClip

![Clip](https://i.imgur.com/HBawHnf.gif)

#### Code Animation

![Code](https://i.imgur.com/Umg4QHX.gif)
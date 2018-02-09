# Before Writing Shader Code

This section is about shader that use in small mobile game which I found interesting.

Before writing shader, we should take with us this those thing

1. Common Variables : float, float2, float3, float4, float4x4. More [here](http://developer.download.nvidia.com/CgTutorial/cg_tutorial_chapter02.html) and [here](http://developer.download.nvidia.com/CgTutorial/cg_tutorial_chapter03.html).
2. Common Functions : tex2D, abs, lerp, clamp, step, min, max. More [here](http://developer.download.nvidia.com/CgTutorial/cg_tutorial_appendix_e.html)
3. Unity build-in shader Variables : _Time, unity_ObjectToWorld. [More](https://docs.unity3d.com/Manual/SL-UnityShaderVariables.html)
4. Shader platform differences : UNITY_UV_STARTS_AT_TOP. [More](https://docs.unity3d.com/Manual/SL-PlatformDifferences.html)

Small note that we should install [Shader Lab VS Code](http://www.amlovey.com/shaderlabvscode/installation/) plugin if we use visual studio code. It helps a lot.: ">

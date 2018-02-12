# Profiling

[Unity page](https://docs.unity3d.com/Manual/ProfilerWindow.html) has a good explanation.

![Profile](https://docs.unity3d.com/uploads/Main/ProfilerWindow2.png)

We can add more sample by this [function](https://docs.unity3d.com/ScriptReference/Profiling.Profiler.BeginSample.html).

```C#
using UnityEngine;
using System.Collections;
using UnityEngine.Profiling;

public class ExampleClass : MonoBehaviour
{
    void Example()
    {
        Profiler.BeginSample("MyPieceOfCode");
        Profiler.EndSample();
    }
}
```

### Some approaches to performance analysis
* Verifying the target Script is present in the Scene the correct number of times by using t:<MonoBehavior> in Hierarchy.
![TypeInHierarchy](https://i.imgur.com/vsWBxaa.png)
* Minimizing ongoing code changes. If we have to add a lot of things to find out where is the problem, we should revert everything before making actually changes.
* Minimizing internal distractions.
* Minimizing external distractions.

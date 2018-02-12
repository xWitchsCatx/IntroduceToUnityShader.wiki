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


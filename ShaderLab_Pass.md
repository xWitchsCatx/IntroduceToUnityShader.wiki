# Pass

### Example Pass code

Finally, the execution section.

There's some type of pass as well as how they're written. We're working with a regular pass and [classic vertex and fragment shader (unlit shader)](https://docs.unity3d.com/Manual/SL-VertexFragmentShaderExamples.html) which useful in 2D game.

We can see a short explanation for our **solid shader** below.

```glsl
Pass
{
	CGPROGRAM                          //starting of a cg program
	#pragma vertex vert                //specify that we use function named "vert" for vertex shader
	#pragma fragment frag              //specify that we use function named "frag" for fragment shader
	
	#include "UnityCG.cginc"           //include common functions use by unity

	struct appdata                     //vertex data struct
	{
		float4 vertex : POSITION;  //position of the vertex
		float2 uv : TEXCOORD0;     //uv of the texture
	};

	struct v2f                         //fragment data struct
	{
		float2 uv : TEXCOORD0;     //uv of the texture
                float4 vertex : SV_POSITION;  //output vertex position
	};

	sampler2D _MainTex;                //declaration of texture variable
	
	v2f vert (appdata v)               //vert function
	{
		v2f o;
		o.vertex = UnityObjectToClipPos(v.vertex); //transform model position to Normalized Device Coordinates
                                                           //see transform vertex below
		o.uv = v.uv;                //uv pass from vertex to fragment
		return o;                   //return calculated data
	}
	
	fixed4 frag (v2f i) : SV_Target     //frag function
	{
		fixed4 col = tex2D(_MainTex, i.uv);//a function that get color from texture at i.uv position
		return col;                 //return that color
	}
	ENDCG                               //end of cg program
}
```

### Semantic

One special syntax we don't usually see in C language is
```glsl
float4 vertex : POSITION;
```
The POSITION here called semantics. The GPU has predefined slots for data so we much specify which slot you're going to use to each data pass. Even though we won't use for that purpose, for example : we use POSITION slot for uv data and vice versa. We can see all of the SEMANTIC [here](https://msdn.microsoft.com/en-us/library/windows/desktop/bb509647.aspx).

### Vertex Transformation
we see

```glsl
o.vertex = UnityObjectToClipPos(v.vertex);
```

which we can see in [unity shader source code](https://unity3d.com/get-unity/download/archive)

```glsl
// Tranforms position from object to homogenous space
inline float4 UnityObjectToClipPos(in float3 pos)
{
    // More efficient than computing M*VP matrix product
    return mul(UNITY_MATRIX_VP, mul(unity_ObjectToWorld, float4(pos, 1.0)));
}
```

This [page](https://learnopengl.com/Getting-started/Coordinate-Systems) does the explaination job really well that I just copy here. You can also read another good page [here](http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/).

># **The global picture**
>To transform the coordinates in one space to the next coordinate space we'll use several transformation matrices of which the most important are the model, view and projection matrix. Our vertex coordinates first start in local space as local coordinates and are then further processed to world coordinates, view coordinates, clip coordinates and eventually end up as screen coordinates. The following image displays the process and shows what each transformation does:
>
>![Transformation](https://learnopengl.com/img/getting-started/coordinate_systems.png)
>
> 1. Local coordinates are the coordinates of your object relative to its local origin; they're the coordinates your object begins in.
> 2. The next step is to transform the local coordinates to world-space coordinates which are coordinates in respect of a larger world. These coordinates are relative to a global origin of the world, together with many other objects also placed relative to the world's origin.
> 3. Next we transform the world coordinates to view-space coordinates in such a way that each coordinate is as seen from the camera or viewer's point of view.
> 4. After the coordinates are in view space we want to project them to clip coordinates. Clip coordinates are processed to the -1.0 and 1.0 range and determine which vertices will end up on the screen.
> 5. And lastly we transform the clip coordinates to screen coordinates in a process we call viewport transform that transforms the coordinates from -1.0 and 1.0 to the coordinate range defined by glViewport. The resulting coordinates are then sent to the rasterizer to turn them into fragments.
>
>You probably got a slight idea what each individual space is used for. The reason we're transforming our vertices into all these different spaces is that some operations make more sense or are easier to use in certain coordinate systems. For example, when modifying your object it makes most sense to do this in local space, while calculating certain operations on the object with respect to the position of other objects makes most sense in world coordinates and so on. If we want, we could define one transformation matrix that goes from local space to clip space all in one go, but that leaves us with less flexibility

# Pass

Finally, the execution section.

There's some type of pass as well as how they're written. We're working with a regular pass and classic vertex and fragment shader (unlit shader) which useful in 2D game.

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
	};

	sampler2D _MainTex;                //declaration of texture variable
	
	v2f vert (appdata v)               //vert function
	{
		v2f o;
		o.vertex = UnityObjectToClipPos(v.vertex); //transform model position to Normalized Device Coordinates
                                                           //we will look at this soon
		o.uv = v.uv;                //uv pass from vertex to fragment
		return o;                   //return calculated data
	}
	
	fixed4 frag (v2f i) : SV_Target     //frag function
	{
		fixed4 col = tex2D(_MainTex, i.uv);         //get color from texture at i.uv position
		return col;                 //return that color
	}
	ENDCG                               //end of cg program
}
```

One special syntax we don't usually see in C language is this
```glsl
float4 vertex : POSITION;
```
The POSITION here called semantics. The GPU has predefined slots for data so we much specify which slot you're going to use to each data pass. Even though we won't use for that purpose, for example : we use POSITION slot for uv data and vice versa. We can see all of the SEMANTIC [here](https://msdn.microsoft.com/en-us/library/windows/desktop/bb509647.aspx).


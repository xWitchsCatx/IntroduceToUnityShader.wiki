# Subshader

### Subshader format

Each shader in Unity consists of one or more subshader. When Unity has to display a mesh, it will find the shader to use, and pick the first subshader that runs on the user’s graphics card.

![Subshader](https://i.imgur.com/GWXetvm.png)

### Control selecting subshader

We can control how Unity choose subshader by setting LOD. Here's an example shader which later on we can set the maximum LOD by code.

Note:
- We can overwrite **RenderState** in subshader.
- We can also control selecting subshader by [Shader Compilation Target Levels](https://docs.unity3d.com/Manual/SL-ShaderCompileTargets.html)

Set Maximum LOD code

![CodeSetting](https://i.imgur.com/Yc2bP5b.png)

Shader

```glsl
Shader "Unlit/SolidZTestZWrite"
{
	Properties
	{
		_MainTex ("Texture", 2D) = "white" {}
	}
	
	CGINCLUDE
	#include "UnityCG.cginc"
	struct appdata
	{
		float4 vertex : POSITION;
		float2 uv : TEXCOORD0;
	};

	struct v2f
	{
		float2 uv : TEXCOORD0;
		float4 vertex : SV_POSITION;
	};

	v2f vert (appdata v)
	{
		v2f o;
		o.vertex = UnityObjectToClipPos(v.vertex);
		o.uv = v.uv;
		return o;
	}
	ENDCG

	SubShader
	{
		Tags { "RenderType"="Opaque" }
		
		Cull Off
		ZTest LEqual
		ZWrite On
		LOD 500

		Pass
		{		
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag			

			sampler2D _MainTex;	
			
			
			fixed4 frag (v2f i) : SV_Target
			{
				fixed4 col = tex2D(_MainTex, i.uv);
				return col;
			}
			ENDCG
		}
	}

	SubShader
	{
		Tags { "RenderType"="Opaque" }
		
		Cull Off
		ZTest LEqual
		ZWrite On
		LOD 200

		Pass
		{
			ZTest Always
			
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag

			sampler2D _MainTex;
			
			fixed4 frag (v2f i) : SV_Target
			{
				fixed4 col = tex2D(_MainTex, i.uv);
				col.r = 1 - col.r;
				col.b = 1 - col.b;
				col.g = 1 - col.g;
				return col;
			}
			ENDCG
		}
	}
}
```

More at : https://docs.unity3d.com/Manual/SL-SubShader.html
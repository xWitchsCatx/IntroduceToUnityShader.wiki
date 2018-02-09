# Scrolling UV

Scroll UV happens quite often. Note that you should change [texture wrap mode](https://docs.unity3d.com/ScriptReference/TextureWrapMode.html) to Repeat as below.

![Repeat](https://i.imgur.com/eyhOuLM.png)

**Maybe A platform game requires the map moving at different speed with main character.**

```glsl
Shader "Unlit/SolidZTestZWriteScroll"
{
	Properties
	{
		_MainTex ("Texture", 2D) = "white" {}
		_ScrollStrength("Scroll Strength", Float) = 1
	}
	SubShader
	{
		Tags { "RenderType"="Opaque" }
		Cull Off
		ZTest LEqual
		ZWrite On
		
		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			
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

			sampler2D _MainTex;
			
			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				return o;
			}
			
                        //we update camera position in source by 
                        //int shaderCamPosID = Shader.PropertyToID("CameraPosX");
                        //Shader.SetGlobalFloat(shaderCamPosID, gameCamera.transform.position.x);
			float CameraPosX;
			float _ScrollStrength;
			fixed4 frag (v2f i) : SV_Target
			{
				i.uv.x += CameraPosX * _ScrollStrength;
				fixed4 col = tex2D(_MainTex, i.uv);
				return col;
			}
			ENDCG
		}
	}
}

```

We can modify it a bit to take advantage of Unity texture tilling.

change this
```glsl
i.uv.x += CameraPosX * _ScrollStrength;
```

into
```glsl
i.uv = float2((i.uv.x + PlayerX / _TexWidth * _ScrollSpeed), i.uv.y);
```

We just use a simple image
![BasePlatform](https://i.imgur.com/7suZTcR.png)

result in
![Platform](https://i.imgur.com/LodTxyw.gif)

**Or a background requires scroll over time**

we change 
```glsl
i.uv.x += CameraPosX * _ScrollStrength;
```

into
```glsl
i.uv.x += _Time.y;
```

![BG](https://i.imgur.com/zQCjmbW.gif)
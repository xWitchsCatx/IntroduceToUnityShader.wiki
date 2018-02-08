# Step instead of If

We use step to highlight a part of texture. In this shader, we use NDC to specify highlight but we can use world space or uv depend on what we want.

```glsl
Shader "Unlit/StepHighlight"
{
	Properties
	{
		_MainTex ("Texture", 2D) = "white" {}
		_HighlightBegin ("Hightlight Begin", Float) = 0.5
		_HighlightLength ("Hightlight Length", Float) = 0.2		
		_ScaleStrength ("Scale Strength", Float) = 0.6
	}

	SubShader
	{
		Tags { "RenderType"="Transparent" "Queue"="Transparent" }
		Blend SrcAlpha OneMinusSrcAlpha
		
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
				//float2 highlight : TEXCOORD1;
				float2 y : TEXCOORD2;
			};

			sampler2D _MainTex;
			float _HighlightBegin;
			float _HighlightLength;
			float _ScaleStrength;

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				o.y.x = o.vertex.y;
				o.y.y = 1;
				return o;
			}
			
			fixed4 frag (v2f i) : SV_Target
			{
				fixed4 col = tex2D(_MainTex, i.uv);
				
				float highlight = 0;
				float posRescale = (i.y.x + 1) / 2;
				fixed flagUnder = step(_HighlightBegin, posRescale);
				fixed flagOver = step(posRescale, _HighlightBegin + _HighlightLength);
				highlight = flagUnder * flagOver * (1 - abs(posRescale - (_HighlightBegin + _HighlightLength / 2)) / (_HighlightLength / 2));
				col.rgb =  col.rgb * (1 + _ScaleStrength * highlight);

				return col;
			}
			ENDCG
		}
	}

	Fallback "Unlit/TransZTest"
}
```
![Stephighlight](https://i.imgur.com/YMs6PSA.gif)


Above shader we calculate in fragment shader, we can calculate it in vertex shader to provide a highlight base on vertex. This sometimes can be better than calculate in fragment shader. And it's cheaper, too.

```glsl
Shader "Unlit/TransZTestHightlight"
{
	Properties
	{
		_MainTex ("Texture", 2D) = "white" {}
		_HighlightBegin ("Hightlight Begin", Float) = 0.5
		_HighlightLength ("Hightlight Length", Float) = 0.2		
		_ScaleStrength ("Scale Strength", Float) = 0.6
	}

	SubShader
	{
		Tags { "RenderType"="Transparent" "Queue"="Transparent" }
		Blend SrcAlpha OneMinusSrcAlpha
		Cull Off
		ZTest LEqual
		ZWrite Off
		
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
				float2 highlight : TEXCOORD1;
			};

			sampler2D _MainTex;
			float _HighlightBegin;
			float _HighlightLength;
			float _ScaleStrength;

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;

				//highlight
				float posRescale = (o.vertex.y + 1) / 2;
				fixed flagUnder = step(_HighlightBegin, posRescale);
				fixed flagOver = step(posRescale, _HighlightBegin + _HighlightLength);

				o.highlight.x = flagUnder * flagOver * (1 - abs(posRescale - (_HighlightBegin + _HighlightLength / 2)) / (_HighlightLength / 2));
				o.highlight.y = 0;

				return o;
			}
			
			fixed4 frag (v2f i) : SV_Target
			{
				fixed4 col = tex2D(_MainTex, i.uv);
				col.rgb =  col.rgb * (1 + _ScaleStrength * i.highlight.x);
				return col;
			}
			ENDCG
		}
	}

	Fallback "Unlit/TransZTest"
}

```

![StepHighlight](https://i.imgur.com/I7S7DG0.gif)

This below circular progression looks like it has a lot of "if" in calculation at first glance but in the end we can do it. It quite heavy so don't do it in a large amount of fragment.

```glsl
Shader "Unlit/CircularProgression"
{
	Properties
	{
		_MainTex ("Texture", 2D) = "white" {}
		_Inner("InnerRadius", Float) = 0.75
		_Outer("OuterRadius", Float) = 0.9
		_Percent("Percent", Float) = 0.75
		_Head("Head", Vector) = (0, 0, 0, 0)
		_PercentFixTop("PercentFixTop", Float) = 0.02
		_PercentBlur("PercentBlur", Float) = 0.3
	}
	SubShader
	{
		Tags 
		{
			"RenderType"="Transparent" 
			"Queue" = "Transparent"
		}

		Cull Off
		Lighting Off
		ZWrite Off
		Blend SrcAlpha OneMinusSrcAlpha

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
			float4 _MainTex_ST;
			
			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = TRANSFORM_TEX(v.uv, _MainTex);
				return o;
			}
			
			float _Inner;
			float _Outer;
			float _Percent;
			float4 _Head;
			float _PercentFixTop;
			float _PercentBlur;

			fixed4 frag (v2f i) : SV_Target
			{				
				float2 root = float2(0, 1);
				float2 uv = float2((i.uv.x - 0.5) * 2, (i.uv.y - 0.5) * 2);
				float radius = length(uv);
				float side = abs(uv.x) / uv.x;//left -1; right 1
				float angle = acos((dot(uv, root) * side) / length(uv)) / 3.14159 / 2;
				float percent = (side * (-1) + 1) * 0.5 * 0.5 + angle;
				
				//color
				int a = percent / _Percent;
				float2 uvTex;

				float percentFixTop = percent + _PercentFixTop;
				uvTex.x = (percentFixTop - floor(percentFixTop)) / (_Percent + _PercentFixTop);
				uvTex.y = (radius - _Inner) / (_Outer - _Inner);

				fixed4 col = tex2D(_MainTex, uvTex);

				//mask check
				int innerCheck = step(_Inner, radius);// floor((radius - _Inner) + 1);
				int outerCheck = step(radius, _Outer);// floor((_Outer - radius) + 1);
				int angleCheck = step(percent, _Percent);// floor((_Percent - percent) + 1);

				//blur
				float distanceHalf = (_Outer - _Inner) / 2;
				float distanceBlur = distanceHalf * (1 - _PercentBlur);
				float distanceCore = abs(radius - (distanceHalf + _Inner));
				float distanceExtra = min(length(uv - _Head.xy), length(uv - _Head.zw));
				int isCore = innerCheck * outerCheck * angleCheck;
				float distance = max(distanceCore * isCore, distanceExtra * (1 - isCore));
				
				float alphaBlur = (distance - distanceBlur) / (distanceHalf - distanceBlur);
				alphaBlur = 1 - clamp(alphaBlur, 0, 1);

				int isCoreColor = floor(alphaBlur);

				return fixed4(col.xyz * isCoreColor + (fixed3(0, 0, 1) + col.xyz * pow(alphaBlur, 6)) * (1 - isCoreColor), alphaBlur);
			}
			ENDCG
		}
	}
}

```

![Circular](https://i.imgur.com/ImgPNFd.gif)
# About
This page will be dedicated to identifying what the input and output parameters are for various shaders are as well as, the various resources that should be included in shaders for various render techniques and preprocessor flags. At the moment I don't have a lot of that kind of information :/

# Game Script MapShaderConstant()
You can actually use the [MapShaderConstant()](http://jbird632.com/index.html?functionId(825)) built-in function to set the shader contants. I see a lot of scripts set stuff in the `GpuShaderConstantSet` buffer but, I think this also works on any constants defined by your Techset and GDT file too.

# Constant Buffers List
From `gbuffer_lit.hlsl` for `TOOLSGFX 0` and other unknown flags
```HLSL
cbuffer PerSceneConsts
{
  row_major float4x4 projectionMatrix; 
  row_major float4x4 viewMatrix; 
  row_major float4x4 viewProjectionMatrix; 
  row_major float4x4 inverseProjectionMatrix;
  row_major float4x4 inverseViewMatrix;
  row_major float4x4 inverseViewProjectionMatrix;
  float4 eyeOffset;
  float4 adsZScale;
  float4 hdrControl0;
  float4 hdrControl1;
  float4 fogColor; 
  float4 fogConsts;
  float4 fogConsts2; 
  float4 fogConsts3; 
  float4 fogConsts4; 
  float4 fogConsts5; 
  float4 fogConsts6; 
  float4 fogConsts7; 
  float4 fogConsts8; 
  float4 fogConsts9; 
  float3 sunFogDir;
  float4 sunFogColor;
  float2 sunFog; 
  float4 zNear;
  float3 clothPrimaryTint; 
  float3 clothSecondaryTint; 
  float4 renderTargetSize; 
  float4 upscaledTargetSize; 
  float4 materialColor;
  float4 cameraUp; 
  float4 cameraLook; 
  float4 cameraSide; 
  float4 cameraVelocity; 
  float4 skyMxR; 
  float4 skyMxG; 
  float4 skyMxB; 
  float4 sunMxR; 
  float4 sunMxG; 
  float4 sunMxB; 
  float4 skyRotationTransition;
  float4 debugColorOverride; 
  float4 debugAlphaOverride; 
  float4 debugNormalOverride;
  float4 debugSpecularOverride;
  float4 debugGlossOverride; 
  float4 debugOcclusionOverride; 
  float4 debugStreamerControl; 
  float4 emblemLUTSelector;
  float4 colorMatrixR; 
  float4 colorMatrixG; 
  float4 colorMatrixB; 
  float4 gameTime; 
  float4 gameTick; 
  float4 subpixelOffset; 
  float4 viewportDimensions; 
  float4 viewSpaceScaleBias; 
  float4 ui3dUVSetup0; 
  float4 ui3dUVSetup1; 
  float4 ui3dUVSetup2; 
  float4 ui3dUVSetup3; 
  float4 ui3dUVSetup4; 
  float4 ui3dUVSetup5; 
  float4 clipSpaceLookupScale; 
  float4 clipSpaceLookupOffset;
  uint4 computeSpriteControl;
  float4 invBcTexSizes;
  float4 invMaskTexSizes;
  float4 relHDRExposure; 
  uint4 triDensityFlags; 
  float4 triDensityParams; 
  float4 voldecalRevealTextureInfo;
  float4 extraClipPlane0;
  float4 extraClipPlane1;
  float4 shaderDebug;
  uint isDepthHack;
};
```

```HLSL
cbuffer LightingGlobals {
  uint numLights;
  uint numRefProbes;
  uint numRefProbeBlends;
  uint numDedicatedLights;
  float4 clearColor;
  float4 sssParams;

  struct CoreFogConstants {
    float4 fogColor;
    float4 sunFogColor;
    float K0;
    float skyK0;
    float expMul;
    float expAdd;
    float heightFalloff;
    float skyHeightFalloff;
    float K0b;
    float padding0;
    float skyK0b;
    float3 wldSunFogDir;
    float2 sunFogAngles;
    float atmospheresunstrength;
    float atmosphereMieSchlickK;
    float2 atmosphereskyfogdensityatcamera;
    float atmosphereExtinctionIntensity;
    float atmosphereInScatterIntensity;
    float3 atmosphereRayleighDensity;
    float atmospherehazebasedist;
    float3 atmosphereMieDensity;
    float atmospherehazefadedist;
    float3 atmosphereTotalDensity;
    float worldfogskysize;
    float3 atmosphereInScatterIntensityOverTotalDensity;
    float blendAmount;
    float2 atmosphereskyfogheightdensityscale;
    float2 atmospherefogdistanceoffset;
    float2 atmospherefogdistancedensityscale;
    float2 atmospherefogheightdensityscale;
    float2 atmospherefogdensityatcamera;
    float2 padding1;

  }fogConstants;

  struct CoreSunConstants {
    float3 wldDir;
    float splitDepthOffset;
    float3 color;
    float specScale;
    float globalProbeExposure;
    float3 avgGlobalProbeColor;
    float4 splitPinTransform[3];
    uint sunCookieIndex;
    float sunCookieIntensity;
    float sunVolumetricCookieIntensity;
    uint toolsGfxDisableSunShadow;
    float4 sunCookieTransform[2];
    float intensity;
    int splitArrayOffset;
    float2 pad0;

    struct SSTLightingConstants {
      struct SSTConstants {
        float2 dimensionInTiles;
        float inchesPerTexel;
        float spanInInches;

      }
      constants;

      row_major float4x4 offToPinTransform;
      float coordScale;
      uint rootOffset;
      uint2 pad0;

    }sstLightingConstants;

  }sunConstants;

  struct SSTMinMaxConstants {
    float2 sstToMinMaxScale;
    float2 pad0;
    float2 halfMinTexelSize;
    float rcpInchesDimLevel0;
    float shadowBiasInches;

  }minMaxConstants;

  struct CoreGlobalProbePack {
    uint4 data[3];

  }globalProbeConstants;

  struct CoreWeatherConsts {
    float rain;
    float windSpeed;
    float windDirSin;
    float windDirCos;
    float weatherTile;
    float3 weatherVector;
    float3 weatherVector2;
    float padding0;
    float3 weatherTint;
    float padding1;
    float3 weatherTint2;
    float padding2;

  }weather;

  struct SSTLightingConstants {
    struct SSTConstants {
      float2 dimensionInTiles;
      float inchesPerTexel;
      float spanInInches;

    }constants;

    row_major float4x4 offToPinTransform;
    float coordScale;
    uint rootOffset;
    uint2 pad0;

  }outdoorSSTConstants;

  float4 pinToWorldZ;

  struct CoreVolumetricConstants {
    uint firstSpotLight;
    uint lastSpotLight;
    uint firstOmniLight;
    uint lastOmniLight;
    uint firstProbe;
    uint lastProbe;
    uint padding0;
    uint padding1;

  }volumetric;

  uint viewID;
  uint enableCountDebug;
  uint centerGroupIDx;
  uint centerGroupIDy;
  uint viewmodelSunShadowRaw;
  uint debugDrawOverlayType;
  float drawNumLighstScale;
  float drawNumLightsAlpha;
  uint probeDebug;
  float probeDebugRadius;
  uint showSunVis;
  uint enableAO;
  uint showAO;
  uint numGpuCullTilesWidth;
  uint numGpuCullTilesHeight;
  int permuteHighlight;
  uint overdrawOverlayMaxValue;
  float overdrawOverlayAlpha;
  uint overdrawDecals;
  uint overdrawDecalsLayers;
  uint permuteStride;
  uint numDecals;
  uint numStaticDecals;
  uint numDynamicDecals;
  uint numOverrideProbes;
  uint enableDitheredShadow;
  uint oitMaxEntries;
  uint numAttenuationVolumes;
};
```
```HLSL
struct GpuShaderConstantSet
{
  float4 scriptVector0;
  float4 scriptVector1;
  float4 scriptVector2;
  float4 scriptVector3;
  float4 scriptVector4;
  float4 scriptVector5;
  float4 scriptVector6;
  float4 scriptVector7;
  float4 weaponParam0;
  float4 weaponParam1;
  float4 weaponParam2;
  float4 weaponParam3;
  float4 weaponParam4;
  float4 weaponParam5;
  float4 weaponParam6;
  float4 weaponParam7;
  float4 characterParam0;
  float4 characterParam1;
  float4 characterParam2;
  float4 characterParam3;
  float4 characterParam4;
  float4 characterParam5;
  float4 characterParam6;
  float4 characterParam7;
};
```
Instance data
```HLSL
struct ModelInstanceData
{
  uint boneArrayIndex;
  uint shaderConstantSet;
  uint flagsAndPrevFrameIndex;
  uint worldMatrix;
  uint siegeAnimStateOffset;
  uint prevFrameSiegeAnimStateOffset;
};

struct GpuBoneData
{
  float4 mat[3]
  float4 extra;
};
```
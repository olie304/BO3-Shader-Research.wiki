# Index
  * [General syntax](#general-syntax)
  * [Constants](#constants)
    * [Constant Types](#constant-types)
    * [Sub-Constant Types](#sub-constant-types)
      * [Tweak()](#tweak)
      * [Image()](#image)
  * [Techniques](#techniques-and-technique-templates)
  * [Shaders](#shaders)
    * [VertexShader()](#vertexshader)
    * [PixelShader()](#pixelshader)
    * [GeometryShader()](#geometryshader)
    * [ComputeShader()](#computeshader)
    * ['Code' Resources](#code-resources)
  * [States](#states)
    * [BlendState()](#blendstate)
    * [StencilState()](#stencilstate)
    * [State()](#state)
  * [Misc](#misc)
    * [Globals()](#globals)
    * [Usage()](#usage)
    * [RenderFlags()](#renderflags)
    * [PrimitiveType()](#primitivetype)

***
# General syntax
The syntax for techsets seems really weird and I'm not entirely sure how it works. It seems like names placed inside <> are evaluated to GDT values, stuff placed inside "" are evaluated to the proper type for the field in question, arrays or lists are made with `"item1", "item2", ....` and various other odd things. There even seems to be a select few mathematical expressions and functions that can be placed into "" along with other data to make various calculations. See rest of docs for more details.
# Constants
Constants define values and resources for the shader. The constants are stored in the GDT file.<br>
<br>**Note:** Primitive values stored in the GDT are accessed exactly like `<property_name>`. An example of this is:
```C++
tile = <tileColor>
```
which accesses the value `tileColor` from the GDT. Otherwise some unmodifiable constants can be hardcoded into the techset.<br>
<br>**Note:** It seems like the mod tools will evaluate some strings containing more complicated stuff such as:
```C++
// /include/flag_base.techsetdef
float2( "wind1Parms" )
{
    value = "float2( cos( radians( <gFoamScrollAngle0> ) ), sin( radians( <gFoamScrollAngle0> ) ) )"
}
// or
// /include/micro_tile_mix_base.techsetdef
Color( "colorTint1" )
{
    value = "srgb_to_linear( <colorTint1> )"
}
// or
// /include/water_shore_base.techsetdef
float4("controlVar0")
{
    x = "2.0 / (<cg14_x> * <cg14_x>) - 2.0"
    y = "2.0 / (<cg14_y> * <cg14_y>) - 2.0"
    z = "((1.000293 - <cg14_w>) / (1.000293 + <cg14_w>))*((1.000293 - <cg14_w>) / (1.000293 + <cg14_w>))"
    w = "1.0 - (((1.000293 - <cg14_w>) / (1.000293 + <cg14_w>))*((1.000293 - <cg14_w>) / (1.000293 + <cg14_w>)))"
}
```
I'm not really sure what the full syntax on that is or what is really allowed though.
### Syntax:
```C++
ConstantType("constant name")
{ 
    property0 = j
    property1 = k
}

ConstantType("constant name").property0 = j
ConstantType("constant name").property1 = k

ConstantType("propertyValue0", "propertyValue1", "propertyValue2", ...)      ??? Unsure about this one
```
## Constant Types:
### Base
Base type, all constant types inherit these features.
<br>**Available Properties:**
  * **tweak**
  <br>Defines a tweak to visually represent the property in the editor. ([Tweak()](#tweak))
  * **value**
  <br>Directly sets the value to something
### Sampler
Texture sampler
<br>**Available Properties:**
  * **tile**
  <br>Tiling mode (String)
  * **filter**
  <br>Filtering mode (String)
  * **nobias**
  <br>Unknown (Boolean)
### Texture
Texture resource
<br>**Available Properties:**
  * **ref**
  <br>Unknown (Boolean)
  * **image**
  <br>Image ([Image()](#image))
  * **semantic**
  <br>Unknown (String)
  * **usage**
  <br>Image asset type that is allowed (String)
### Color
Color value
<br>**Available Properties:**
  * **value**
  <br>Linear color values separated by spaces or srgb values with srgb_to_linear("1.0 0.5 0.1 1") (String)
### Bool
Boolean value
<br>**Available Properties:**
  * **value**
  <br>Value (Boolean)
### Int
Int value
<br>**Available Properties:**
  * **value**
  <br>Value (Integer)
### uint1
Single uint
<br>**Available Properties:**
  * **value**
  <br>Value (UInt)
### uint2
2 uints
<br>**Available Properties:**
  * **x**
  <br>Value (UInt)
  * **y**
  <br>Value (UInt)
### uint3
3 uints
<br>**Available Properties:**
  * **x**
  <br>Value (UInt)
  * **y**
  <br>Value (UInt)
  * **z**
  <br>Value (UInt)
### uint4
4 uints
<br>**Available Properties:**
  * **x**
  <br>Value (UInt)
  * **y**
  <br>Value (UInt)
  * **z**
  <br>Value (UInt)
  * **w**
  <br>Value (UInt)
### float1
Single float
<br>**Available Properties:**
  * **x**
  <br>Value (Float)
### float2
2 floats
<br>**Available Properties:**
  * **x**
  <br>Value (Float)
  * **y**
  <br>Value (Float)
### float3
3 floats
<br>**Available Properties:**
  * **x**
  <br>Value (Float)
  * **y**
  <br>Value (Float)
  * **z**
  <br>Value (Float)
### float4
4 floats
<br>**Available Properties:**
  * **x**
  <br>Value (Float)
  * **y**
  <br>Value (Float)
  * **z**
  <br>Value (Float)
  * **w**
  <br>Value (Float)
## Sub-Constant Types:
### Tweak()
Contains information for displaying the tweak. Tweaks are the sliders, fields and text boxes in APE which allow you to modify the constants from the mod tools.
### Syntax:
```C++
Tweak() {}
Tweak("Category", "Title", "Sort Index (int)") {}
```
<br>**Available Properties:**
  * **category**
  <br>Which category to place under (String)
  * **title**
  <br>Display name (String)
  * **sortindex**
  <br>Position in category to place tweak (Int)
  * **range**
  <br>Limits input min and max amount and increment amount. Multiple comma separated strings with the corresponding type e.x. (for float type) `range = "0.0, "1.0", "0.1"` for min of 0, max of 1 and 0.1 increments.
  * **color**
  <br>Not sure but probably adds a color wheel (Boolean)
  * **default**
  <br>Default values for the tweak (String array)
  <br>Example:
  ```C++
  // /sw4/sw4_2d_heatmap.techsetdef
  float4( "HeatmapColor" )
  {
      x     = <cg05_x>
      y     = <cg05_y>
      z     = <cg05_z>
      w     = <cg05_w>
      tweak = Tweak()
      {
          title     = "HeatmapColor"
          sortindex = "0"
          default   = "0.214286", "0.678571", "1.000000", "1.000000"
          range     = "-1e+009", "1e+009", "0.01"
          color     = false
      }
  }
  ```
### Image()
Contains image information for textures
<br><br>**Alternate Syntax:**
```C++
Image( "primaryImage", "fallbackImage" )
// e.x.
image = Image( <colorMap05, $white_diffuse> )
// for no fallback
image = Image( <colorMap05> )
// or
image = Image( "$default" )
```
<br>**Available Properties:**
  * **map**
  <br>Main image path (String)
# Techniques and Technique Templates
Techniques are what determine which shaders are used during different lighting states. Not too sure how this works, specifically which lighting states go to what and how multiple states in one technique works...
## Technique()
### Syntax:
```C++
Technique("state1 state2 state3....")
{
   property0 = j
   ...
}
Technique("state1", "state2", "state3", ....)  // This might actually try to use state 1 and then fall back to the next state? And example I found has both lit and unlit in 'fullscreen/cinematic_mp4_add.techsetdef'....
{
   property0 = j
   ...
}
Technique("state1 state2 state3....") : "state1 state2 state3...."    // This either makes it extend or fallback to the states in the second half, not sure which.
{
   property0 = j
   ...
}
```
<br>**Available Properties:**
  * source
  <br>The base name for a shader to be used e.g. no ps or vs or anything (String)
  * **vs**
  <br>The Vertex Shader (String) or ([VertexShader()](#vertexshader))
  * **ps**
  <br>The Pixel Shader (String) or ([PixelShader()](#pixelshader))
  * **gs**
  <br>The Geometry Shader (String) or ([GeometryShader()](#geometryshader))
  * **defines**
  <br>Defines preprocessor directors to compile the shader with (String array)
  <br>Example: `defines += "GENERATE_MOTION_VECTOR"` sets the directive `GENERATE_MOTION_VECTOR`
  <br>Example: `defines = "USE_COLOR_SPEC", "USE_COLOR_TINT", "CHARACTER_CUSTOMIZATION", "NO_VERT_COLOR"`
  <br>Example: `defines = "USE_VERTCOL 1"`
  <br>NOTE: Modifying the defines will change the shader that mod tools looks for when compiling. This is important for an example, if you change the defines on a base-game shader that you do not posses and there is not a compiled version of it for the defines in the shader cache, then the mod tools will say that it could not find the shader.
  * **state**
  <br>Unknown. Sets the next state maybe?
  <br>Example: `state = "replace + depth"`
  * **pragmas**
  <br>Unknown. Sets pragmas for the shader. No examples of it being used.
## Technique Template
Not sure what this is used for but it seems to have the same syntax and properties as Techniques. Just it is called `TechniqueTemplate`
# Shaders
## Base
All the shader types share the same syntax and some properties (excluding compute shaders)
### Syntax:
```C++
Shader() {}
Shader("decl name") {}  // e.x.  PixelShader("ps_sky") {}
Shader() : "decl name" {}  // e.x.  VertexShader() : "vs_sky" {}
```
An important thing to note is that I think some constant properties can be defined inside the shader rather than outside the technique. For an example:
```C++
// /include/extracam_base.techsetdef
ps = PixelShader()
{
#if TOOLSGFX != "1"
    extracamTexture1 = CodeTexture( "extracamTexture1" )
    extracamTexture2 = CodeTexture( "extracamTexture2" )
    extracamTexture3 = CodeTexture( "extracamTexture3" )
    extracamTexture4 = CodeTexture( "extracamTexture4" )
#endif

    extracamSampler = Sampler( "no tile", "nomip bilinear" )
}
```
In this example `extracamTexture1` through 4 and `extracamSampler` are available for use in the shader.<br>
<br>**Available Properties:**
  * **source**
  <br>The base name for a shader to be used e.g. no ps or vs or anything (String)
  * **defines**
  <br>I think it defines preprocessor directors to compile the shader with. Not sure how it works in the context of the shader type. (String array?)
  <br>Example: `defines += "GENERATE_MOTION_VECTOR"` sets the directive `GENERATE_MOTION_VECTOR`
  <br>Example: `defines = "USE_COLOR_SPEC", "USE_COLOR_TINT", "CHARACTER_CUSTOMIZATION", "NO_VERT_COLOR"`
  <br>Example: `defines = "USE_VERTCOL 1"`
  <br>NOTE: Modifying the defines will change the shader that mod tools looks for when compiling. This is important for an example, if you change the defines on a base-game shader that you do not posses and there is not a compiled version of it for the defines in the shader cache, then the mod tools will say that it could not find the shader.
## VertexShader()
  * **vertexDecl**
  <br>The decl name for the shader (String)
  <br>Example: `vertexDecl = "generic"`
  <br>Known decl types: generic, sky
## PixelShader()
## GeometryShader()
## LocalShader()
## HullShader()
## DomainShader()
## ComputeShader()
Compute shaders are in files similar to techsets called `.csdef` files. I think the only thing allowed is a `ComputeShader()` definition which behaves like and has similar properties to `VertexShader()` and `PixelShader()` but, it is not placed in a technique. Instead it inherits some properties from techniques like `defines`.
### Syntax:
```C++
ComputeShader("shader name??")
{
    source = "shader name.hlsl"
    defines = ....
}
```
## 'Code' Resources
I think code resources are references to abstract resources in the game i.e. ones that are created at runtime. These are specified in the Technique's shader definition like in the `extracam_base` example above.
### CodeTexture()
An example of this is the extra cam CodeTexture which is treated as a texture but is actually the output of a camera in memory and is constantly updated. If you are familiar with Unity, a CodeTexture here would be like a [Render Texture](https://docs.unity3d.com/Manual/class-RenderTexture.html).
### CodeBuffer()
Could not find any examples of this in use so I have no clue how it works.
# States
States seem to choose the overall rendering flags depending on the states selected
## BlendState()
Chooses the blending flags
<br>**Available Properties:**
  * **colorBlendFunc**
  <br>Blending function can be one of [disable, add, ] (Incomplete?, needs more values)
  * **colorBlendSrc**
  <br>Blending function source, can be one of [srcAlpha, One, Zero, DestAlpha] (Incomplete?, needs more values)
  * **colorBlendDst**
  <br>Blending function destination, can be one of [invSrcAlpha, One, Zero, SrcColor, invSrc1Alpha, ] (Incomplete?, needs more values)
  * **alphaBlendFunc**
  <br>Alpha blend function, can be one of [disable, add, ] (Incomplete?, needs more values)
  * **alphaBlendSrc**
  <br>Alpha blend function source, can be one of [srcAlpha, One, Zero, DestAlpha, ] (Incomplete?, needs more values)
  * **alphaBlendDst**
  <br>Alpha blend function destination, can be one of [invSrcAlpha, One, Zero, SrcColor, invSrc1Alpha, ] (Incomplete?, needs more values)
  * **writeChannels**
  <br>Channels to blend (String)
  <br>Example: `writeChannels = "rba"`

## StencilState()
States for stencils
### Syntax:
```C++
StencilState() {}
StencilState("flags list") {}
```
<br>**Available Properties:**
  * **enable**
  <br>Probably enables the stencil feature (Boolean)
  * **func**
  <br>Stencil function to use. One of [Equal, Always, NotEqual] (Incomplete, needs more values)
  * **opFail**
  <br>Result fail. One of [Keep, Replace, ] (Incomplete, needs more values)
  * **opPass**
  <br>Result pass. One of [Keep, Replace, ] (Incomplete, needs more values)
  * **opZFail**
  <br>Result Zfail. One of [Keep, Replace, ] (Incomplete, needs more values)
## State()
State contains some base properties. States also allow to have one of the other sub-state types such as BlendState() or StencilState() inside of them.
### Syntax Example:
```C++
// /specialty/hud_outline_model_zonly.techsetdef
State( "state" )
{
    blendState = BlendState()
    {
        // Replace
        colorBlendFunc = add
        colorBlendSrc  = One
        colorBlendDst  = Zero
        alphaBlendFunc = add
        alphaBlendSrc  = One
        alphaBlendDst  = Zero
        writeChannels  = ""
    }
    depthWrite  = true
    depthTest   = LessEqual
    cull        = "Back"
}
```
<br>**Available Properties:**
  * **rez**
  <br>Unknown (Boolean)
  * **cull**
  <br>Faces to cull (String) Sides: ["None", "back", "front"] or [None, back, front] (Incomplete, needs more values)
  <br>Example: `cull = "back"`
  * **polygonOffset**
  <br>Unknown (String)
  <br>Example: `polygonOffset  = "static decal"`
  * **depthTest**
  <br>Depth test value. One of: [less, Always, Disable, LessEqual, Equal] (Incomplete, needs more values)
  * **depthWrite**
  <br>Turn on depth write (Boolean)
  * **stencilFront**
  <br>Unknown (String)
  <br>Example: `stencilFront = "write stencil"`
  * **stencilBack**
  <br>Unknown (String)
  <br>Example: `stencilBack = "match ref"`
  * **stencilRef**
  <br>Probably the stencil id (int)
  * **wireframe**
  <br>Unknown (Boolean)
  * **blendState0**
  <br>Unknown (String), Example: `blendState0 = "gbuffer albedo blend"`
  * **blendState1**
  <br>Unknown (String), Example: `blendState1 = "gbuffer normal gloss blend"`
  * **blendState2**
  <br>Unknown (String), Example: `blendState2 = "gbuffer reflectance occlusion blend"`
  * **blendState3**
  <br>Unknown (String)
  * **blendState4**
  <br>Unknown (String)
  * **blendState5**
  <br>Unknown (String)
  * **blendState6**
  <br>Unknown (String)
  * **blendState7**
  <br>Unknown (String)
# Misc
## Globals()
Globals are needed at the top of your techset in order for them to appear in the mod tools. It also provides some access to some high level properties
<br>**Available Properties:**
  * **displayName**
  <br>Display name of material in mod tools
  * **category**
  <br>Category to place material under in mod tools
  * **renderFlags**
  <br>Unknown (Space separated string) or ([RenderFlags()](#renderflags)).
  <br>Example: `renderFlags = "lit transparent distortion"`
  * **availablePrefixes**
  <br>Unknown, something to do with material type (String)
  <br>Example: `availablePrefixes = "mc/ mcs/ wc/"`
  <br>Full list: mc/, mcs/, wc/, vd/, vdd/, ei/, el/, ec/ (the / is also interchangeable with _)
  * **gameOnly**
  <br>Only allows it to be rendered in-game (Boolean)
  * **radiantOnly**
  <br>Only allows it to be rendered in mod tools (Boolean)
  * **deprecated**
  <br>Unknown (Boolean)
  * **url**
  <br>Unknown (String)
## Usage()
Not sure what Usage does or how it works. It must be specifying what types of texture maps are needed to something.
<br>**Available Properties:**
  * **colorMap**
  <br>Unknown (Boolean)
  * **normalMap**
  <br>Unknown (Boolean)
  * **specularMap**
  <br>Unknown (Boolean)
  * **glossMap**
  <br>Unknown (Boolean)
  * **aoMap**
  <br>Unknown (Boolean)
  * **detailMap**
  <br>Unknown (Boolean)
  * **camoMaskMap**
  <br>Unknown (Boolean)
  * **doNotDrop**
  <br>Unknown (Boolean)
  * **normalOverrideMap**
  <br>Unknown (Boolean)
  * **glossOverrideMap**
  <br>Unknown (Boolean)
  * **overrideMap**
  <br>Unknown (Boolean)
  * **flowMap**
  <br>Unknown (Boolean)
  * **effectMap**
  <br>Unknown (Boolean)
  * **revealMap**
  <br>Unknown (Boolean)
## RenderFlags()
Render flags probably provide a higher level way of adjusting the rendering states
### Syntax:
```C++
RenderFlags()
{
    property0 = j
    ....
}
RenderFlags() : "spaced list of flags"
{
    property0 = j
    ....
}
// e.x. renderFlags = RenderFlags() : "lit deferred opaque" { isOccluder = false }
```
<br>**Known list of flags:**
  * none
  * lit
  * deferred
  * forward
  * semi
  * opaque
  * nocull
  * animating
  * transparent
  * emissive
  * sss
  * distortion
  * decal
  * noduplicate
  * fx

<br>**Available Properties:**
  * **is2D**
  <br>Unknown (Boolean)
  * **forFX**
  <br>Unknown (Boolean)
  * **isEmissive**
  <br>Unknown (Boolean)
  * **isTransparent**
  <br>Unknown (Boolean)
  * **isOpaque**
  <br>Unknown (Boolean)
  * **needCurrentResolve**
  <br>Unknown (Boolean)
  * **needCurrentDepthResolve**
  <br>Unknown (Boolean)
  * **needOpaqueResolve**
  <br>Unknown (Boolean)
  * **needOpaqueDepthResolve**
  <br>Unknown (Boolean)
  * **isOccluder**
  <br>Unknown (Boolean)
  * **requiresPrepass**
  <br>Unknown (Boolean)
  * **castsShadows**
  <br>Unknown (Boolean)
  * **noDuplicate**
  <br>Unknown (Boolean)
  * **postBlur**
  <br>Unknown (Boolean)
  * **isWater**
  <br>Unknown (Boolean)
  * **platformOrbis**
  <br>Unknown (Boolean)
  * **isGbuffer**
  <br>Unknown (Boolean)
  * **isAnimating**
  <br>Unknown (Boolean)
  * **isDoubleSided**
  <br>Unknown (Boolean)
  * **isDecal**
  <br>Unknown (Boolean)
  * **isSubSurfaceScattering**
  <br>Unknown (Boolean)
  * **noBspCollision**
  <br>Unknown (Boolean)
  * **shouldSortIndices**
  <br>Unknown (Boolean)

## PrimitiveType()
As far as I know this is only seen at the bottom of `state.techsetdef`. No clue what it does.
<br>**Available Properties:**
  * **value**
  <br>Unknown (String)
  * **indexCount**
  <br>Number of vertices (int)
From `state.techsetdef`
```C++
PrimitiveType ("trilist")
{
    value = "TriList"
    indexCount = 3
}

PrimitiveType ("patch")
{
    value = "Patch"
    indexCount = 1
}

PrimitiveType ("pointlist")
{
    value = "PointList"
    indexCount = 3
}

PrimitiveType ("rectlist")
{
    value = "RectList"
    indexCount = 3
}

#if PLAT_ORBIS == "1" 
PrimitiveType ("quadlist")
{
    value = "QuadList"
    indexCount = 4
}
#endif
```
# Constants
Constants define values and resources for the shader. The constants are stored in the GDT file.
<br>**Note:** Primitive values stored in the GDT are accessed exactly like `<property_name>`. An example of this is:
```C++
tile = <tileColor>
```
which accesses the value `tileColor` from the GDT. Otherwise some unmodifiable constants can be hardcoded into the techset.
<br>**Note:** It seems like the mod tools will evaluate some strings containing more complicated stuff such as:
```C++
float2( "wind1Parms" )
{
    value = "float2( cos( radians( <gFoamScrollAngle0> ) ), sin( radians( <gFoamScrollAngle0> ) ) )"
}
// or
Color( "colorTint1" )
{
    value = "srgb_to_linear( <colorTint1> )"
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
  * tweak
  <br>Defines a tweak to visually represent the property in the editor. ([Tweak](#tweak))
  * value
  <br>Directly sets the value to something
### Sampler
Texture sampler
<br>**Available Properties:**
  * tile
  <br>Tiling mode (String)
  * filter
  <br>Filtering mode (String)
  * nobias
  <br>Unknown (Boolean)
### Texture
Texture resource
<br>**Available Properties:**
  * ref
  <br>Unknown (Boolean)
  * image
  <br>Image ([Image](#image))
  * semantic
  <br>Unknown (String)
  * usage
  <br>Image asset type that is allowed (String)
### Color
Color value
<br>**Available Properties:**
  * value
  <br>Linear color values separated by spaces or srgb values with srgb_to_linear("1.0 0.5 0.1 1") (String)
### Bool
Boolean value
<br>**Available Properties:**
  * value
  <br>Value (Boolean)
### float1
Single float
<br>**Available Properties:**
  * x
  <br>Value (Float)
### float2
2 floats
<br>**Available Properties:**
  * x
  <br>Value (Float)
  * y
  <br>Value (Float)
### float3
3 floats
<br>**Available Properties:**
  * x
  <br>Value (Float)
  * y
  <br>Value (Float)
  * z
  <br>Value (Float)
### float4
4 floats
<br>**Available Properties:**
  * x
  <br>Value (Float)
  * y
  <br>Value (Float)
  * z
  <br>Value (Float)
  * w
  <br>Value (Float)
## Sub-Constant Types:
### Tweak()
Contains information for displaying the tweak
<br>**Syntax:**
```C++
Tweak() {}
Tweak("Category", "Title", "Sort Index (int)") {}
```
<br>**Available Properties:**
  * category
  <br>Which category to place under (String)
  * title
  <br>Display name (String)
  * sortindex
  <br>Position in category to place tweak (Int)
  * range
  <br>Limits input min and max amount and increment amount. Multiple comma separated strings with floats e.x. `range = "0.0, "1.0", "0.1"` for min of 0, max of 1 and 0.1 increments.
  * color
  <br>Not sure but probably adds a color wheel (Boolean)
  * default
  <br>Default values for the tweak (String array)
  <br>Example:
  ```C++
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
  * map
  <br>Main image path (String)
# Techniques and Technique Templates
Techniques are what determine which shaders are used during different lighting states. Not too sure how this works, specifically which lighting states go to what and how multiple states in one technique works...
## Technique
### Syntax:
```C++
Technique("state1 state2 state3....")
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
  * vs
  <br>The Vertex Shader (String) or (VertexShader())
  * ps
  <br>The Pixel Shader (String) or (PixelShader())
  * gs
  <br>The Geometry Shader (String) or (GeometryShader())
  * defines
  <br>I think it defines preprocessor directors to compile the shader with (String array?)
  <br>Example: `defines += "GENERATE_MOTION_VECTOR"` sets the directive `GENERATE_MOTION_VECTOR`
  <br>Example: `defines = "USE_COLOR_SPEC", "USE_COLOR_TINT", "CHARACTER_CUSTOMIZATION", "NO_VERT_COLOR"`
  <br>Example: `defines = "USE_VERTCOL 1"`
  * state
  <br>Unknown. Sets the next state maybe?
  <br>Example: `state = "replace + depth"`
## Technique Template
Not sure what this is used for but it seems to have the same syntax and properties as Techniques. Just it is called `TechniqueTemplate`
# Shaders
## Base
All the shader types share the same syntax and some properties (excluding compute shaders)
### Syntax:
```C++
Shader() {}
Shader("decl name") {}  // e.x.  VertexShader("vs_generic") {}
```
An important thing to note is that I think some constant properties can be defined inside the shader rather than outside the technique. For an example:
```C++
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
  * source
  <br>The base name for a shader to be used e.g. no ps or vs or anything (String)
  * defines
  <br>I think it defines preprocessor directors to compile the shader with. Not sure how it works in the context of the shader type. (String array?)
  <br>Example: `defines += "GENERATE_MOTION_VECTOR"` sets the directive `GENERATE_MOTION_VECTOR`
  <br>Example: `defines = "USE_COLOR_SPEC", "USE_COLOR_TINT", "CHARACTER_CUSTOMIZATION", "NO_VERT_COLOR"`
  <br>Example: `defines = "USE_VERTCOL 1"`
## VertexShader()
  * vertexDecl
  <br>The decl name for the shader (String)
  <br>Example: `vertexDecl = "generic"`
## PixelShader()
  * pixelDecl
  <br>The decl name for the shader (String)
  <br>Example: `pixelDecl = "generic"`
## GeometryShader()
## ComputeShader()
Compute shaders are in files similar to techsets called `.csdef` files. I think the only thing allowed is a `ComputeShader()` definition which behaves like and has similar properties to `VertexShader()` and `PixelShader()` but, it is not placed in a technique. Instead it inherits some properties from techniques like `defines`.
## Syntax:
```C++
ComputeShader("shader name??")
{
    source = "shader name.hlsl"
    defines = ....
}
```
# States
States seem to choose the overall rendering flags depending on the states selected
## BlendState
Chooses the blending flags
<br>**Available Properties:**
  * colorBlendFunc
  <br>Blending function can be one of [disable, add, ]
  * colorBlendSrc
  <br>Blending function source, can be one of [srcAlpha, One, ]
  * colorBlendDst
  <br>Blending function destination, can be one of [invSrcAlpha, Zero, ]
  * alphaBlendFunc
  <br>Alpha blend function, can be one of [disable, add, ]
  * alphaBlendSrc
  <br>Alpha blend function source, can be one of [srcAlpha, One, ]
  * alphaBlendDst
  <br>Alpha blend function destination, can be one of [invSrcAlpha, Zero, ]
  * writeChannels
  <br>Channels to blend (String)
  <br>Example: `writeChannels = "rba"`

## StencilState
## State
<br>**Available Properties:**
  * cull
  <br>Faces to cull (String) Sides: ["None", "back", "front"]
  <br>Example: `cull = "back"`
  * polygonOffset
  <br>Unknown
  <br>Example: `polygonOffset  = "static decal"`
# Misc
## Globals
<br>**Available Properties:**
  * renderFlags
  <brUnknown (Space separated string) or (RenderFlags())
  * category
  <br>Category to place material under in APE
  * availablePrefixes
  <br>Unknown (String)
## Usage
## RenderFlags
<br>**Available Properties:**
  * is2D
  <brUnknown (Boolean)
  * forFX
  <brUnknown (Boolean)
  * isEmissive
  <brUnknown (Boolean)
  * isTransparent
  <brUnknown (Boolean)
  * isOpaque
  <brUnknown (Boolean)
## PrimitiveType
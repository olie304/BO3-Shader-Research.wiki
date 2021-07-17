# Constants
Constants define values and resources for the shader. The constants are stored in the GDT file.
<br>**Note:** Primitive values stored in the GDT are accessed exactly like `<property_name>`. An example of this is:
```C++
tile = <tileColor>
```
which accesses the value `tileColor` from the GDT. Otherwise some unmodifiable constants can be hardcoded into the techset.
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
### Image()
Contains image information for textures
<br><br>**Alternate Syntax:**
```C++
Image( "primaryImage", "fallbackImage" )
// e.x.
image = Image( <colorMap05, $white_diffuse> )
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
  <br>Second Example: `defines = "USE_COLOR_SPEC", "USE_COLOR_TINT", "CHARACTER_CUSTOMIZATION", "NO_VERT_COLOR"`
  * state
  <br>Unknown. Sets the next state maybe?
  <br>Example: `state = "replace + depth"`
## Technique Template
Not sure what this is used for but it seems to have the same syntax and properties as Techniques. Just it is called `TechniqueTemplate`
# States
States seem to choose the overall rendering flags depending on the states selected
## BlendState
Chooses the blending flags
<br>**Available Properties:**
  * colorBlendFunc
  <br>Blending function can be one of [disable, add, ]
  * colorBlendFunc
  <br>Blending function can be one of [disable, add, ]

## StencilState
## State
# Misc
## Globals
## Usage
## RenderFlags
## PrimitiveType
# Compute Shaders
Compute shaders are in files similar to techsets called `.csdef` files. I think the only thing allowed is a `ComputeShader()` definition which behaves like and has similar properties to `VertexShader()` and `PixelShader()` but, it is not placed in a technique. Instead it inherits some properties from techniques like `defines`.
## Syntax:
```C++
ComputeShader("shader name??")
{
    source = "shader name.hlsl"
    defines = ....
}
```
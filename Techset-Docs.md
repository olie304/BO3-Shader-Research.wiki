# Constants
Constants define values and resources for the shader. The constants are stored in the GDT file.
### Usage:
```C++
<ConstantType>("<constant name>") { property = x }
<ConstantType>("<constant name>").property = x;
<ConstantType>("propertyValue0", "propertyValue1", "propertyValue2", ...)      ??? Unsure about this one
```
## Constant Types:
### Base
Base type, all constant types inherit these features.
<br>**Available Properties:**
  * tweak
  <br>Defines a tweak to visually represent the property in the editor. (Tweak())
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
  <br>Image obj (Image())
  * semantic
  <br>Unknown (String)
  * usage
  <br>Image asset type that is allowed (String)
### Color
Color value
<br>**Available Properties:**
  * value
  <br>Linear color values separated by spaces or srgb values with srgb_to_linear(<values>) (String)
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
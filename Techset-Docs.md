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
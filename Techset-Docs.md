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
Texture sampler for the shader
<br>**Available Properties:**
  * tile
  <br>Tiling mode (string)
  * filter
  <br>Filtering mode (string)
  * nobias
  <br>Unknown (Boolean)
### Texture
Texture resource for the shader
<br>**Available Properties:**
  * ref
  <br>Unknown (Boolean)
  * image
  <br>Image obj (Image())
  * semantic
  <br>Unknown (String)
  * usage
  <br>Image asset type that is allowed (String)
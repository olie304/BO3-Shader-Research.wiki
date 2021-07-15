Shaders come in different parts and files which are executed in different stages of the rendering process. Pixel (ps) and Vertex (vs) shaders are the most common and the ones we will mostly be dealing with. So, you will want a `(shader name)_vs.hlsl` and a `(shader name)_ps.hlsl`. We will get into how you can get the boilerplate and base stuff for BO3 in the decompilation tutorial so you have something to start with and modify. Just know that you will want to decompile either or both a ps and vs file to start with when the time comes.

Shaders have different inputs and outputs and resources/structs depending on the passes and other techset variables that are defined.

Techsets tell the game what resources to provide the shader, what passes to render the shader on as well as additional data. Each techset with 'Globals()' is its own Material Type which can be viewed in APE by creating a material asset and then going to the correct Material Category. GDT's directly interact with techsets; Techsets define what textures slots (e.g. normal map, specular map, etc.) and properties (tint, normal intensity, etc.) are available while the GDT defines which textures and properties to send to the shaders. Techsets are found in the `root/share/raw/techsetdefs_stable` and `root/share/raw/techsetdefs_stable_toolsgfx` directories. Similar to the shader directories techsets are supposed to have different versions for both the editor and the game. Unlike the shaders, I think you need to have a copy of the same techset with the same contents in both directories to ensure everything works properly.

Techsets have some preprocessor directives. For an example things placed inside the directive `#if TOOLSGFX != "1"` will not be used in the mod tools but will be used in-game

In techsets, Techniques are used to determine which shaders to use during certain render passes, although to me a lot of the technique names are vague and unclear and I do not know when they are used. In the `geometry/lit.techsetdef`, I think that the `gbuffer` technique is the last pass before the material/model is rendered:
```C++
Technique( "gbuffer" )
{
    defines = "BASE_TEXTURES", "USE_COLOR_TINT"
    state = "gbuffer opaque"
    source = "gbuffer_lit.hlsl"
    vs = "vs_generic"
    ps = "ps_generic"
}
```
I believe what this does is
  * Sets the preprocessor directives `"BASE_TEXTURES", "USE_COLOR_TINT"` on the actual shader before it compiles
  * Says to use `gbuffer_lit_vs.hlsl` and `gbuffer_lit_ps.hlsl` as the shaders
  * Uses generic/base inputs and outputs

Another way this could be done (which I use) is like:
```C++
Technique( "gbuffer" )
{
    defines = "BASE_TEXTURES", "USE_COLOR_TINT"
    state = "gbuffer opaque"
    // You can set the parameter to be the i/o type, generic is default e.g. VertexShader("vs_generic")
    vs = VertexShader()
    {
        source = "gbuffer_custom_lit_vs.hlsl"
    }
    ps = PixelShader()
    {
        // Say you didn't want to use a custom pixel shader, just do `source = "gbuffer_lit.hlsl"` in here
        source = "gbuffer_custom_lit_ps.hlsl"
    }
}
```

To get a test material set up I recommend copying the `geometry/lit.techsetdef` and decompiling and modifying `gbuffer_lit_vs.hlsl` and `gbuffer_lit_ps.hlsl` and then making the above changes to the techset. You do not need the full path of the shader, if it is in the correct directory it will be detected by the linker.

# Emission-Shaders
Unfortunately, the rendering framework Hekate uses doesn't support emission shaders, that glow and make other things brighter. Still, we love emission shaders and created a workaround.

When you are in the object modelling phase create light sources on all the surfaces that should shine. Afterwards merge all the objects together by selecting the main object and afterwards selecting the other objects. Then use the blender shortcut `ctrl + p`. This process can also be done for other reasons than emission. The important part is still that you have one object centred and not transformed.

Afterwards you can go normally into your map creation process.

Important: If this emission object moves in some way make sure it is a `DynamicObject` and it has the custom property emission in blender. Also in this context make sure all your lights in the model have `Light` in their name.
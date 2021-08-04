# The modelling phase

The modelling phase is the first phase of creating an object in a map. From as
far as we know you can do pretty much anything to build a model.

Note some important things:
- The object should not be contain multiple objects. If it does reparent it to one object.
- Location, Rotation and Scale should all be default. Otherwise it could create
  some weird collision glitches.

## Materials
As far as we know the only the Principal BSDF Material works. Also you cannot use the nodes for the material but there is a workaround.

Bake the material you created with the nodes as a texture and use this. In that way the material works.

## Preparing for the next phase
Save the file as `.blend` in the content folder. You can put it into sub directories too.

Run the command
```
blend2bam.exe ./Content ./Content
```

This converts all the `.blend` files into `.bam` files, which are the real model files. If the command doesn't work install it by
```
pip install panda3d-blend2bam
```

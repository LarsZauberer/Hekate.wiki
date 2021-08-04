# Map Creation Phase

If you just finished creating a model, open a new blender project. Then open the
Hekate blender addon by pressing the right little arrow in the corner of the
viewport and press the Hekate Tab.

![The Hekate Addon](https://github.com/LarsZauberer/Hekate/wiki/Examples/HekateAddon.png "Hekate Addon")

## 1. Import Objects
The first step is to import some models you created earlier. Select a `.blend`
file you want to import and press import. Here you can freely transform your
object as you want.

## 2. Adding an ID
The ID is one of the most important parts. In this way to tell the object which
GameObject class it will represent. So the IDs give the object the functionality.

The IDs come from the `objectRegistry.py` in the content folder. There are all
classes in a list and the index is the ID.

## 3. Exporting
The last step is to export your map. Unfortunately the map will always be named
map.json in the current state. Make sure there is no other map.json file in the
folder, otherwise it will be overwritten.

After selecting a path, just press Generate Map. If nothing happens it should
have worked and a map.json file is at your selected location.

From here on you can use the map.json with maploader.

If you want you can save the map as a `.blend` file too for later editing.

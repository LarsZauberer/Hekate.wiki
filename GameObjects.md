# GameObjects
Hekate has 2 important kinds of game objects. There are also some other types
worth mentioning

## GameObject
The GameObject is a simple, static object. It is used for design and other
things, which have no code

## DynamicObject
A DynamicObject is a object which contains code. It has it's own loop and can do
something on collision. To give it code make a child class out of it and spawn
it from code or from the `classRegistry.py`

## TriggerBox (DynamicObject)
A TriggerBox is a child element of the DynamicObject which is made for easy use
as triggerboxes.

## Light
The Light is a special GameObject because it isn't a child of the GameObject. It
is a simple point light with some other options you can simply change.

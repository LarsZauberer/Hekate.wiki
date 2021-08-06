# Collision Detection

Make a child class of an DynamicObject. The DynamicObject class has 4 Options to
handle collision detection: OnCollisionEnter, OnCollisionStay, OnCollisionExit,
touching.

## Functions
The functions OnCollisionEnter, OnCollisionStay, OnCollisionExit can just be
overwritten and are called when an objects begins to touch, still is touching or
doesn't touch the object anymore.

They take one parameter which is the physics body of the other object.

## Touching
A DynamicObject has a list of bulletNode Objects (The physics body) which are
currently touching the object. `self.touching`

You can use this variable in the update loop of the DynamicObject and do
collision detection there.

## Ignore Collision
You can specify a name of an object which should not be call an collision event.

! Important: It looks if the word pattern is in any other name of an GameObject.

The member for this list is called: `self.ignoreCollisionTriggerNames`

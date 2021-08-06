# Multipart-GameObject

A clean multipart GameObject is currently not supported by Hekate. There is a
workaround to still do this.

You can make a child class of a DynamicObject and initialize it with
`overlapping=True`. Then you can make the standard model disappear with
`self.node.hide()` and afterwards you instantiate the parts of the gameobject in
the `__init__`.

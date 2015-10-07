#Game rendering

##Game
Entry point, to be extended.

##`Room`
A space in the game, e.g. a level, that is instanciated with some default `Layer', `Camera`, `Renderer` & `Screen`.

##`Layer` (extends Sprite)
A render layer to simulate foreground, background... Each `Layer` is rendered depending on its distance from the `Camera` that is shooting it. 

##`Renderer` (extends `BitmapData`?)
Renders layers from a camera point of view. A simple rendered will only draw the layers to a `BitmapData`; Bitmap masking is done by extending the `Renderer` class.

##`Camera` (extends `Rectangle`?)
Simple object representing a camera position & a zoom level (+rotation?).

##`Screen` (extends `Bitmap`)
A `Bitmap` object showing the result of a `Renderer`.
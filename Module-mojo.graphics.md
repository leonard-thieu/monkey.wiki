The graphics module contains various functions that allow you to draw 2D graphics on all supported monkey target platforms.

## Classes

- <code>[Image](Class-mojo.graphics.Image)</code>

## Constants

- `AdditiveBlend : Int`
- `AlphaBlend : Int`

## Functions

- <code>[Cls](#Cls) : [Int](Type-Int) ( r:[Float](Type-Float), g:[Float](Type-Float), b:[Float](Type-Float) )</code>
- <code>[CreateImage](#CreateImage) : [Image](Class-mojo.graphics.Image) ( width:[Int](Type-Int), height:[Int](Type-Int), frameCount:[Int](Type-Int), flags:[Int](Type-Int) )</code>
- <code>[DeviceHeight](#DeviceHeight) : [Int](Type-Int) ()</code>
- <code>[DeviceWidth](#DeviceWidth) : [Int](Type-Int) ()</code>
- <code>[DrawCircle](#DrawCircle) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), r:[Float](Type-Float) )</code>
- <code>[DrawEllipse](#DrawEllipse) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), xr:[Float](Type-Float), yr:[Float](Type-Float) )</code>
- <code>[DrawImage](#DrawImage) : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), frame:[Int](Type-Int) )</code>
- <code>[DrawImage](#DrawImage(2)) : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), rotation:[Float](Type-Float), scaleX:[Float](Type-Float), scaleY:[Float](Type-Float), frame:[Int](Type-Int) )</code>
- <code>[DrawImageRect](#DrawImageRect) : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), srcX:[Int](Type-Int), srcY:[Int](Type-Int), srcWidth:[Int](Type-Int), srcHeight:[Int](Type-Int), frame:[Int](Type-Int) )</code>
- <code>[DrawImageRect](#DrawImageRect(2)) : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), srcX:[Int](Type-Int), srcY:[Int](Type-Int), srcWidth:[Int](Type-Int), srcHeight:[Int](Type-Int), rotation:[Float](Type-Float), scaleX:[Float](Type-Float), scaleY:[Float](Type-Float), frame:[Int](Type-Int) )</code>
- <code>[DrawLine](#DrawLine) : [Int](Type-Int) ( x1:[Float](Type-Float), y1:[Float](Type-Float), x2:[Float](Type-Float), y2:[Float](Type-Float) )</code>
- <code>[DrawOval](#DrawOval) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), w:[Float](Type-Float), h:[Float](Type-Float) )</code>
- <code>[DrawPoint](#DrawPoint) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[DrawPoly](#DrawPoly) : [Int](Type-Int) ( verts:[Float](Type-Float) )</code>
- <code>[DrawRect](#DrawRect) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), w:[Float](Type-Float), h:[Float](Type-Float) )</code>
- <code>[DrawText](#DrawText) : [Int](Type-Int) ( text:[String](Class-monkey.lang.String), x:[Float](Type-Float), y:[Float](Type-Float), xalign:[Float](Type-Float), yalign:[Float](Type-Float) )</code>
- <code>[FontHeight](#FontHeight) : [Float](Type-Float) ()</code>
- <code>[GetAlpha](#GetAlpha) : [Float](Type-Float) ()</code>
- <code>[GetBlend](#GetBlend) : [Int](Type-Int) ()</code>
- <code>[GetColor](#GetColor) : [Float](Type-Float)[] ()</code>
- <code>[GetColor](#GetColor(2)) : [Int](Type-Int) ( color:[Float](Type-Float) )</code>
- <code>[GetFont](#GetFont) : [Image](Class-mojo.graphics.Image) ()</code>
- <code>[GetMatrix](#GetMatrix) : [Float](Type-Float)[] ()</code>
- <code>[GetMatrix](#GetMatrix(2)) : [Int](Type-Int) ( matrix:[Float](Type-Float) )</code>
- <code>[GetScissor](#GetScissor) : [Float](Type-Float)[] ()</code>
- <code>[GetScissor](#GetScissor(2)) : [Int](Type-Int) ( scissor:[Float](Type-Float) )</code>
- <code>[LoadImage](#LoadImage) : [Image](Class-mojo.graphics.Image) ( path:[String](Class-monkey.lang.String), frameCount:[Int](Type-Int), flags:[Int](Type-Int) )</code>
- <code>[LoadImage](#LoadImage(2)) : [Image](Class-mojo.graphics.Image) ( path:[String](Class-monkey.lang.String), frameWidth:[Int](Type-Int), frameHeight:[Int](Type-Int), frameCount:[Int](Type-Int), flags:[Int](Type-Int) )</code>
- <code>[PopMatrix](#PopMatrix) : [Int](Type-Int) ()</code>
- <code>[PushMatrix](#PushMatrix) : [Int](Type-Int) ()</code>
- <code>[ReadPixels](#ReadPixels) : [Void](Return-type-Void) ( pixels:[Int](Type-Int), x:[Int](Type-Int), y:[Int](Type-Int), width:[Int](Type-Int), height:[Int](Type-Int), arrayOffset:[Int](Type-Int), arrayPitch:[Int](Type-Int) )</code>
- <code>[Rotate](#Rotate) : [Int](Type-Int) ( angle:[Float](Type-Float) )</code>
- <code>[Scale](#Scale) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[SetAlpha](#SetAlpha) : [Int](Type-Int) ( alpha:[Float](Type-Float) )</code>
- <code>[SetBlend](#SetBlend) : [Int](Type-Int) ( blend:[Int](Type-Int) )</code>
- <code>[SetColor](#SetColor) : [Int](Type-Int) ( r:[Float](Type-Float), g:[Float](Type-Float), b:[Float](Type-Float) )</code>
- <code>[SetFont](#SetFont) : [Int](Type-Int) ( font:[Image](Class-mojo.graphics.Image), firstChar:[Int](Type-Int) )</code>
- <code>[SetMatrix](#SetMatrix) : [Int](Type-Int) ( m:[Float](Type-Float) )</code>
- <code>[SetMatrix](#SetMatrix(2)) : [Int](Type-Int) ( ix:[Float](Type-Float), iy:[Float](Type-Float), jx:[Float](Type-Float), jy:[Float](Type-Float), tx:[Float](Type-Float), ty:[Float](Type-Float) )</code>
- <code>[SetScissor](#SetScissor) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), width:[Float](Type-Float), height:[Float](Type-Float) )</code>
- <code>[TextWidth](#TextWidth) : [Float](Type-Float) ( text:[String](Class-monkey.lang.String) )</code>
- <code>[Transform](#Transform) : [Int](Type-Int) ( m:[Float](Type-Float) )</code>
- <code>[Transform](#Transform(2)) : [Int](Type-Int) ( ix:[Float](Type-Float), iy:[Float](Type-Float), jx:[Float](Type-Float), jy:[Float](Type-Float), tx:[Float](Type-Float), ty:[Float](Type-Float) )</code>
- <code>[Translate](#Translate) : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>

## Detailed Discussion

The graphics module contains various functions that allow you to draw 2D graphics on all supported monkey target platforms.

The module supports rendering of file based images, and a small set of simple primitives.

Transparency effects can be achieved using SetAlpha to set the global alpha level, and fullscreen rotation and scaling effects can be achieved using the various matrix commands such as Translate, Rotate and Scale.

The graphics module is state based, and commands that 'set' various states will remain in effect until a subsequent 'set' modifies the state.

## Function Documentation

<h3 id="Cls">

<code>Function Cls : [Int](Type-Int) ( r:[Float](Type-Float), g:[Float](Type-Float), b:[Float](Type-Float) )</code>
</h3>

Clears the graphics device to the specified color.

The current color, alpha and blend mode are ignored by Cls. However, the scissor rect is still used so only the area inside the scissor rect is cleared.

<h3 id="CreateImage">

<code>Function CreateImage : [Image](Class-mojo.graphics.Image) ( width:[Int](Type-Int), height:[Int](Type-Int), frameCount:[Int](Type-Int), flags:[Int](Type-Int) )</code>
</h3>

Creates an empty image for use with [Image.WritePixels](#Image.WritePixels).

The contents of the image are initially undefined.

#### See also

- [LoadImage](#LoadImage)

<h3 id="DeviceHeight">

<code>Function DeviceHeight : [Int](Type-Int) ()</code>
</h3>

***** Moved to [mojo.app.DeviceHeight](#Modules/mojo.app#DeviceHeight) *****

<h3 id="DeviceWidth">

<code>Function DeviceWidth : [Int](Type-Int) ()</code>
</h3>

***** Moved to [mojo.app.DeviceWidth](#Modules/mojo.app#DeviceWidth) *****

<h3 id="DrawCircle">

<code>Function DrawCircle : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), r:[Float](Type-Float) )</code>
</h3>

Draws a circle of the given radius at coordinates x, y.

The circle is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

<h3 id="DrawEllipse">

<code>Function DrawEllipse : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), xr:[Float](Type-Float), yr:[Float](Type-Float) )</code>
</h3>

Draws an ellipse of radii xRadius, yRadius at coordinates x, y.

The ellipse is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

#### See also

- [DrawOval](#DrawOval)

<h3 id="DrawImage">

<code>Function DrawImage : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), frame:[Int](Type-Int) )</code>
</h3>

Draws an image at coordinates x, y, offset by the image's handle.

The image is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

#### See also

- [LoadImage](#LoadImage)
- [DrawImageRect](#DrawImageRect)

<h3 id="DrawImage(2)">

<code>Function DrawImage : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), rotation:[Float](Type-Float), scaleX:[Float](Type-Float), scaleY:[Float](Type-Float), frame:[Int](Type-Int) )</code>
</h3>

Draws an image at coordinates x, y, offset by the image's handle.

The image is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

The rotation and scaleX, scaleY parameters provide a convenient way for you to 'locally' rotate and scale the image.

#### See also

- [LoadImage](#LoadImage)
- [DrawImageRect](#DrawImageRect)

<h3 id="DrawImageRect">

<code>Function DrawImageRect : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), srcX:[Int](Type-Int), srcY:[Int](Type-Int), srcWidth:[Int](Type-Int), srcHeight:[Int](Type-Int), frame:[Int](Type-Int) )</code>
</h3>

Draws a sub-rectangle of an image at coordinates x, y, offset by the image's handle.

The image is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

#### See also

- [LoadImage](#LoadImage)
- [DrawImage](#DrawImage)

<h3 id="DrawImageRect(2)">

<code>Function DrawImageRect : [Int](Type-Int) ( image:[Image](Class-mojo.graphics.Image), x:[Float](Type-Float), y:[Float](Type-Float), srcX:[Int](Type-Int), srcY:[Int](Type-Int), srcWidth:[Int](Type-Int), srcHeight:[Int](Type-Int), rotation:[Float](Type-Float), scaleX:[Float](Type-Float), scaleY:[Float](Type-Float), frame:[Int](Type-Int) )</code>
</h3>

Draws a sub-rectangle of an image at coordinates x, y, offset by the image's handle.

The image is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

The rotation and scaleX, scaleY parameters provide a convenient way for you to 'locally' rotate and scale the image.

#### See also

- [LoadImage](#LoadImage)
- [DrawImage](#DrawImage)

<h3 id="DrawLine">

<code>Function DrawLine : [Int](Type-Int) ( x1:[Float](Type-Float), y1:[Float](Type-Float), x2:[Float](Type-Float), y2:[Float](Type-Float) )</code>
</h3>

Draws a line from x1, y1 to x2, y2.

The line is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

<h3 id="DrawOval">

<code>Function DrawOval : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), w:[Float](Type-Float), h:[Float](Type-Float) )</code>
</h3>

Draws an oval of size width, height at coordinates x, y.

The oval is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

#### See also

- [DrawEllipse](#DrawEllipse)

<h3 id="DrawPoint">

<code>Function DrawPoint : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Draws a point at the coordinates x, y.

The point is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

<h3 id="DrawPoly">

<code>Function DrawPoly : [Int](Type-Int) ( verts:[Float](Type-Float) )</code>
</h3>

Draw a convex polygon using the provided vertices.

The polygon is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

If the polygon described by vertices is not convex, the results are undefined.

The vertices array must contain at least 3 x,y pairs.

<h3 id="DrawRect">

<code>Function DrawRect : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), w:[Float](Type-Float), h:[Float](Type-Float) )</code>
</h3>

Draws a rectangle of size width, height at the coordinates x, y.

The rectangle is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

<h3 id="DrawText">

<code>Function DrawText : [Int](Type-Int) ( text:[String](Class-monkey.lang.String), x:[Float](Type-Float), y:[Float](Type-Float), xalign:[Float](Type-Float), yalign:[Float](Type-Float) )</code>
</h3>

Draws text at coordinates x, y in the current font.

The current font may be modified using SetFont. By default, an internal 7 x 13 white-on-black font is used.

xalign and yalign allow you to control the alignment of the text and should be in the range 0 for left/top alignment to 1 for right/bottom alignment. A value of .5 can be used for centering text horizontally or vertically.

The text is drawn using the current color, alpha, blend mode and matrix, and is clipped to the current scissor rectangle.

Note: The font functionality in mojo is very limited and intended mainly for debugging purposes.

<h3 id="FontHeight">

<code>Function FontHeight : [Float](Type-Float) ()</code>
</h3>

Returns the height of the current font.

<h3 id="GetAlpha">

<code>Function GetAlpha : [Float](Type-Float) ()</code>
</h3>

Returns the current alpha level in the range 0 to 1 inclusive.

#### See also

- [SetAlpha](#SetAlpha)

<h3 id="GetBlend">

<code>Function GetBlend : [Int](Type-Int) ()</code>
</h3>

Returns the current blend mode. See [SetBlend](#SetBlend) for possible return values.

#### See also

- [SetBlend](#SetBlend)

<h3 id="GetColor">

<code>Function GetColor : [Float](Type-Float)[] ()</code>
</h3>

Returns the current color as a 3 component float array containg the current color's red, green and blue components respectively.

#### See also

- [SetColor](#SetColor)

<h3 id="GetColor(2)">

<code>Function GetColor : [Int](Type-Int) ( color:[Float](Type-Float) )</code>
</h3>

Copies the current color to **color**.

The length of **color** must be at least 3.

#### See also

- [SetColor](#SetColor)

<h3 id="GetFont">

<code>Function GetFont : [Image](Class-mojo.graphics.Image) ()</code>
</h3>

Returns the current font.

#### See also

- [SetFont](#SetFont)

<h3 id="GetMatrix">

<code>Function GetMatrix : [Float](Type-Float)[] ()</code>
</h3>

Returns the current transformation matrix as an array of 6 floats.

#### See also

- [SetMatrix](#SetMatrix)

<h3 id="GetMatrix(2)">

<code>Function GetMatrix : [Int](Type-Int) ( matrix:[Float](Type-Float) )</code>
</h3>

Copies the current transformation matrix to **matrix**.

The length of **matrix** must be at least 6.

#### See also

- [SetMatrix](#SetMatrix)

<h3 id="GetScissor">

<code>Function GetScissor : [Float](Type-Float)[] ()</code>
</h3>

Returns the current scissor rectangle as a 4 component float array containg the scissor rectangle's x,y, width and height coordinates respectively.

#### See also

- [SetScissor](#SetScissor)

<h3 id="GetScissor(2)">

<code>Function GetScissor : [Int](Type-Int) ( scissor:[Float](Type-Float) )</code>
</h3>

Copies the current scissor rectangle to **scissor**.

The length of **scissor** must be at least 4.

#### See also

- [SetScissor](#SetScissor)

<h3 id="LoadImage">

<code>Function LoadImage : [Image](Class-mojo.graphics.Image) ( path:[String](Class-monkey.lang.String), frameCount:[Int](Type-Int), flags:[Int](Type-Int) )</code>
</h3>

Loads an image from path.

The frames of a multi-frame image must be laid out in a single horizontal strip, in which case the width of the image is the width of image file divided by the number of frames, and the height of the image is the height of the image file.

The image must be a PNG or JPEG image format, and must have the three-letter file extension .png or .jpg (not .jpeg). PNGs with alpha transparency channels are supported.

Like all game data, the image file must be saved in your project's .data folder or one of its sub-folders.

If your images contain edge padding, you will need to use one of the padding flags such as XYPadding.

See DefaultFlags for a list of valid image flags.

#### See also

- [Resource paths](#Resource paths)
- [File formats](#File formats)
- [CreateImage](#CreateImage)
- [Image.DefaultFlags](#Image.DefaultFlags)
- [Image.GrabImage](#Image.GrabImage)

<h3 id="LoadImage(2)">

<code>Function LoadImage : [Image](Class-mojo.graphics.Image) ( path:[String](Class-monkey.lang.String), frameWidth:[Int](Type-Int), frameHeight:[Int](Type-Int), frameCount:[Int](Type-Int), flags:[Int](Type-Int) )</code>
</h3>

Loads an image from path.

The frames of a multi-frame image may occupy more than 1 row. In this case, frames should be laid out left-to-right, top-to-bottom.

The image must be a PNG or JPEG image format, and must have the three-letter file extension .png or .jpg (not .jpeg). PNGs with alpha transparency channels are supported.

Like all game data, the image file must be saved in your project's .data folder or one of its sub-folders.

If your images contain edge padding, you will need to use one of the padding flags such as XYPadding.

See DefaultFlags for a list of valid image flags.

#### See also

- [Resource paths](#Resource paths)
- [File formats](#File formats)
- [CreateImage](#CreateImage)
- [Image.DefaultFlags](#Image.DefaultFlags)
- [Image.GrabImage](#Image.GrabImage)

<h3 id="PopMatrix">

<code>Function PopMatrix : [Int](Type-Int) ()</code>
</h3>

Pops a matrix from the internal matrix stack and makes it the current matrix.

#### See also

- [PushMatrix](#PushMatrix)

<h3 id="PushMatrix">

<code>Function PushMatrix : [Int](Type-Int) ()</code>
</h3>

Pushes the current matrix onto the internal matrix stack.

The matrix can be restored at a later time using PopMatrix.

#### See also

- [PopMatrix](#PopMatrix)

<h3 id="ReadPixels">

<code>Function ReadPixels : [Void](Return-type-Void) ( pixels:[Int](Type-Int), x:[Int](Type-Int), y:[Int](Type-Int), width:[Int](Type-Int), height:[Int](Type-Int), arrayOffset:[Int](Type-Int), arrayPitch:[Int](Type-Int) )</code>
</h3>

Copies a rectangular section of pixels from the current render buffer into an int array.

The pixel data is stored in int-per-pixel ARGB format, with the alpha component stored in bits 24-31, the red component in bits 16-23, the green component in bits 8-15 and the blue component in bits 0-7.

The optional **arrayOffset** parameter allows you to specify an index into the array at which to start writing pixel values.

The optional **arrayPitch** parameter allows you to specify a 'pitch'. This is the number of array elements between successive rows in the array. If this is 0, then **width** is used as pitch, meaning pixel data is assumed to be 'tightly packed'.

<h3 id="Rotate">

<code>Function Rotate : [Int](Type-Int) ( angle:[Float](Type-Float) )</code>
</h3>

Multiplies the current matrix by a matrix representing the specified rotation.

<h3 id="Scale">

<code>Function Scale : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Multiplies the current matrix by a matrix representing the specified scale.

<h3 id="SetAlpha">

<code>Function SetAlpha : [Int](Type-Int) ( alpha:[Float](Type-Float) )</code>
</h3>

Sets the current global alpha level.

Alpha controls the 'mixing' that occurs when rendering. An alpha value of 1 results in completely opaque rendering, while 0 results in completely transparent rendering.

In the case of images which contain alpha, the alpha used for rendering is the product of each image pixel's alpha and the current global alpha.

Global alpha affects all drawing operations except for Cls.

#### See also

- [GetAlpha](#GetAlpha)

<h3 id="SetBlend">

<code>Function SetBlend : [Int](Type-Int) ( blend:[Int](Type-Int) )</code>
</h3>

Sets the current blending mode.

The current blending mode affects all drawing commands except for Cls.

The **blend** parameter can be one of the following:

| Blend | Description
| AlphaBlend | Rendering operations are alpha blended with existing graphics
| AdditiveBlend | Rendering operations are additively blended with existing graphics

#### See also

- [GetBlend](#GetBlend)

<h3 id="SetColor">

<code>Function SetColor : [Int](Type-Int) ( r:[Float](Type-Float), g:[Float](Type-Float), b:[Float](Type-Float) )</code>
</h3>

Sets the current color.

The current color is used by all drawing operations except Cls.

Note: Drawing images in any color other than 255,255,255 on the HTML5 target will incur a major runtime overhead. For best results on the HTML5 target, either use colored images sparingly, or consider using 'pre-colored' images stored in multiple image files.

#### See also

- [GetColor](#GetColor)

<h3 id="SetFont">

<code>Function SetFont : [Int](Type-Int) ( font:[Image](Class-mojo.graphics.Image), firstChar:[Int](Type-Int) )</code>
</h3>

Sets the font for use with DrawText.

The font parameter may be Null, in which case an internal 7x11 white-on-black font is used and the firstChar parameter is ignored.

Note: The font functionality in mojo is very limited and intended mainly for debugging purposes

#### See also

- [GetFont](#GetFont)

<h3 id="SetMatrix">

<code>Function SetMatrix : [Int](Type-Int) ( m:[Float](Type-Float) )</code>
</h3>

Sets the current matrix.

#### See also

- [GetMatrix](#GetMatrix)

<h3 id="SetMatrix(2)">

<code>Function SetMatrix : [Int](Type-Int) ( ix:[Float](Type-Float), iy:[Float](Type-Float), jx:[Float](Type-Float), jy:[Float](Type-Float), tx:[Float](Type-Float), ty:[Float](Type-Float) )</code>
</h3>

Sets the current matrix.

#### See also

- [GetMatrix](#GetMatrix)

<h3 id="SetScissor">

<code>Function SetScissor : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float), width:[Float](Type-Float), height:[Float](Type-Float) )</code>
</h3>

Sets the current scissor rectangle to the rectangle specified by x, y, width and height.

All drawing commands are 'clipped' to the current scissor rectangle. To disable clipping, set the scissor rectangle to 0,0,DeviceWidth,DeviceHeight.

The rectangle coordinates used with SetScissor are device coordinates, and are not affected by the current matrix.

#### See also

- [GetScissor](#GetScissor)

<h3 id="TextWidth">

<code>Function TextWidth : [Float](Type-Float) ( text:[String](Class-monkey.lang.String) )</code>
</h3>

Returns the width of the given text.

<h3 id="Transform">

<code>Function Transform : [Int](Type-Int) ( m:[Float](Type-Float) )</code>
</h3>

Multiplies the current matrix by the specified matrix.

<h3 id="Transform(2)">

<code>Function Transform : [Int](Type-Int) ( ix:[Float](Type-Float), iy:[Float](Type-Float), jx:[Float](Type-Float), jy:[Float](Type-Float), tx:[Float](Type-Float), ty:[Float](Type-Float) )</code>
</h3>

Multiplies the current matrix by the specified matrix.

<h3 id="Translate">

<code>Function Translate : [Int](Type-Int) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Multiplies the current matrix by a matrix representing the specified translation.

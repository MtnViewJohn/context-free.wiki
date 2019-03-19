# Shape Adjustments: Geometry, Color, and Time

There are three categories of shape adjustments: geometric, color, and temporal. Anywhere that you see num there can either be a numeric constant or an expression. 

## Geometry Adjustments

The geometry of shapes is defined by a two dimensional affine transform which is represented internally as a matrix. z is represented by a separate one dimensional affine transform.

By default, adjustments are applied in the following order, regardless of the order they were written in: translate, rotate, scale, skew, flip. For adjustments ordered as written, see [Ordered Shape Adjustments.](#basic-shape-adjustments-vs.-ordered-shape-adjustments)

If an adjustment is specified more than once, only the last instance is used. 

The `transform` adjustment can be used to specify various combinations of the other adjustments in a single term. It is not yet documented whether or how this interacts with the just-described ordering and repetition principles.

|Adjustment&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Meaning|
|----------|-------|
|x _x1_	|translation along the x-axis by _x1_|
|x _x1 y1_|translation along the x-axis by _x1_ and y-axis by _y1_|
|x _x1 y1 z1_|translation along the x-axis by _x1_, y-axis by _y1_, and z-axis by _z1_ &dagger;|
|y _y1_|translation along the y-axis by _y1_|
|z _z1_|translation along the z-axis by _z1_ &dagger;|
|rotate _num_<br/>r _num_|rotate in the x/y plane _num_ degrees|
|size _num_<br/>s _num_|scale in x and y by _num_|
|size _x1 y1_<br/>s _x1 y1_|scale in x by _x1_ and in y by _y1_|
|size _x1 y1 z1_<br/>s _x1 y1 z1_|scale in x by _x1_, in y by _y1_, and in z by _z1_ &dagger;|
|skew _num1 num2_|shear transform in x/y plane _num1_ degrees from the y axis and _num2_ degrees from the x axis|
|flip _num_<br/>f _num_|reflect in x/y plane across a line through the origin at _num_ degrees|
|transform _x1_<br/>trans _x1_|translate along x-axis by _x1_|
|transform _x1 y1_<br/>trans _x1 y1_|translate along x-axis by _x1_ and y-axis by _y1_|
|transform _x1 y1 x2 y2_<br/>trans _x1 y1 x2 y2_|transform from unit square at origin to a square with one corner at _(x1,y1)_ and the adjacent corner at _(x2,y2)_|
|transform _x1 y1 x2 y2 x3 y3_<br/>trans _x1 y1 x2 y2 x3 y3_|transform from unit square at origin to a parallelogram with one corner at _(x1,y1)_, the adjacent corner at _(x2,y2)_, and the opposite corner at _(x3,y3)_|

The following diagram demonstrates 1 and 2 argument **transform** adjustments (translation, but no rotation, scaling, or skew), 4 argument **transform** adjustments (translation, rotation, and scaling, but no skew), and 6 argument **transform** adjustments (translation, rotation, scaling, and skew). 

![Transform Adjustments](https://raw.githubusercontent.com/wiki/MtnViewJohn/context-free/images/transform_Adjust.png)

&dagger; The z-axis position determines which shape is on top when they overlap. The z-axis position and scale are not stored in the affine transform matrix and do not affect the shape of objects.

## Color Adjustments

Context Free uses the HSBA color space ([HSB/HSV color](http://en.wikipedia.org/wiki/HSL_and_HSV) plus alpha, or opacity). The HSBA coordinates are [0,360) for hue, [0,1] for saturation, [0,1] for brightness, and [0,1] for alpha (opacity).

|Adjustment&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Meaning|
|----------|-------|
|hue _num_<br/>h _num_|add _num_ to the drawing hue value, modulo 360|
|saturation _num_<br/>sat _num_|range [-1,1]. If _num_<0 then change the drawing saturation _num%_ toward 0. If _num_>0 then change the drawing saturation _num%_ toward 1.|
|brightness _num_<br/>b _num_|range [-1,1]. If _num_<0 then change the drawing brightness _num%_ toward 0. If _num_>0 then change the drawing brightness _num%_ toward 1.|
|alpha _num_<br/>a _num_|range [-1,1]. If _num_<0 then change the drawing alpha _num%_ toward 0. If _num_>0 then change the drawing alpha _num%_ toward 1.|
|hue _num1 num2 num3_<br/>h _num1 num2 num3_|Equivalent to hue _num1_ saturation _num2_ brightness _num3_|
|hue _num1 num2 num3 num4_<br/>h _num1 num2 num3 num4_|Equivalent to hue _num1_ saturation _num2_ brightness _num3_ alpha _num4_|


### Targeting a Color

There are four more drawing color adjustments for changing the drawing color components with respect to the target color. This is useful if you have a recursive shape rule that adjusts a color component, and you don't want to overshoot a value. For example, the drawing hue is red and you want the drawing hue to trend toward yellow, but never go past yellow to green.

|Adjustment&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Meaning|
|---------------------------|-------|
|hue _num target_<br/>h _num target_|range [-1,1]. If _num_<0 then change the drawing hue _num%_ toward the target hue moving clockwise around the color wheel. If _num_>0 then change the drawing hue _num%_ toward the target hue counter-clockwise around the color wheel.|
|saturation _num target_<br/>sat _num target_|range [-1,1]. If _num_>0 then change the drawing saturation _num%_ toward the target saturation. If _num_<0 then change the drawing saturation _num%_ toward 0 or 1, whichever is closer.|
|brightness _num target_<br/>b _num target_|range [-1,1]. If _num_>0 then change the drawing brightness _num%_ toward target brightness. If _num_<0 then change the drawing brightness _num%_ toward 0 or 1, whichever is closer.|
|alpha _num target_<br/>a _num target_|range [-1,1]. If _num_>0 then change the drawing alpha _num%_ toward the target alpha. If _num_<0 then change the drawing alpha _num%_ toward 0 or 1, whichever is closer.|

### Example: Targeting yellow

For example, the following code applied consistently when drawing shapes, will change the initial hue 0 (red) quickly to yellow (hue 60) but not let it go past yellow towards green:

```cfdg
MyShape [ h 0.99 60 ] // yellow hues
```

More on targeting colors can be found in the tutorial [Targeting a color](Targeting-a-Color).

### Some common hues
Remember that the initial hue is always 0, i.e red. Some common hues follow:

|Hue number|Primary|Secondary|Tertiary|
|:--------:|:-----:|:-------:|:------:|
|0|Red|||
|30|||Orange<br/>("Red-Yellow")|
|60||Yellow||
|90|||Yellow-Green|
|120|Green|||
|150|||Aqua<br/>("Green-Cyan")|
|180||Cyan||
|210|||Turquoise<br/>("Cyan-Blue")|
|240|Blue|||
|270|||Violet<br/>("Blue-Magenta")|
|300||Magenta||
|330|||Reddish Purple<br/>("Magenta-Red")|||
|360 (=0)|Red|||

## Time Adjustment

When rendering an animation the timeline for the animation is divided into frames and each frame is rendered into the movie (or into discrete png files). Each shape has a birth time, where it starts to be drawn; and a death time, where it stops being drawn. This is defined as a pair of one dimensional affine transforms that share the same scale element. The birth time can be -&infin;, which means that the shape is drawn from the start of the animation until it dies. The death time can be &infin;, which means that the shape is drawn from birth until the end of the animation.

|Adjustment&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Meaning|
|----------|-------|
|time _num1 num2_|translate birth time by _num1_ and death time by _num2_, in current time scale|
|timescale _num_|multiply current time scale by _num_|

# Basic Shape Adjustments vs. Ordered Shape Adjustments
### or what is the difference between `[ … ]` and `[[ … ]]`

The simplified manner for handling geometric shape adjustments is to take each adjustment and apply it to create the final shape geometry in a fixed and easy to understand order. In this example:

```cfdg
shape foo {
    bar [ x 1 y 2 rot 30 s 2 0.5 skew 10 0 flip 45 ]
}
```

The bar shape is first translated (1, 2), then it is rotated 30 degrees, then it is scaled (2, 0.5), then it is skewed 10 degrees from the y-axis, and finally it is reflected across a 45 degree line. It doesn't matter if you shuffle the adjustments, they are still applied in this fixed order:

```cfdg
shape foo {
    bar [ flip 45 x 1 rot 30 y 2 skew 10 0 s 2 0.5 ]   // same as above
}
```

If you have multiple instances of an adjustment (multiple scales, multiple x-axis translates, etc.) then only the last one is used. The other are dropped with a warning message. This translate/rotate/scale/skew/flip (TRSSF) adjustment order simplifies CFDG design by allowing you to not worry about what order you place the adjustments.

But being able to control the order that the adjustments are applied to create the final shape geometry is also very useful and can lead to some powerful idioms. Context Free/CFDG also has a syntax for specifying a list of shape adjustments where the adjustment order is significant:

```cfdg
shape spike {
    SQUARE []
    spike [[ x 0.5 s 0.95 x 0.5 ]]
}
```

Each time the spike rule is drawn it draws a square then draws another spike shifted over by 0.5, shrunk by 0.95, and shifted over again by 0.5, but the second shift is done in the scaled geometry. The end result is a line of shrinking squares that are perfectly abutted edge-to-edge. You can change the scaling from 0.95 to some other value and they will still be perfectly abutted. If you tried to do this in the simple adjustment order:

```cfdg
shape spike {
    SQUARE []
    spike [ x 0.975 s 0.95 ]
}
```

you would have to carefully compute the translation whenever you change the scale. Another useful idiom is to put a rotation before a translation and/or scale to work in polar geometry:

```cfdg
startshape flower
 
shape flower {
    // petals
    CIRCLE [[ r  30 x 0.5 s 1 0.25 ]]
    CIRCLE [[ r  90 x 0.5 s 1 0.25 ]]
    CIRCLE [[ r 150 x 0.5 s 1 0.25 ]]
    CIRCLE [[ r 210 x 0.5 s 1 0.25 ]]
    CIRCLE [[ r 270 x 0.5 s 1 0.25 ]]
    CIRCLE [[ r 330 x 0.5 s 1 0.25 ]]
    //center
    CIRCLE [ s 0.25 b 1 ]
}
```

These are just two of many possible ways to use ordered shape adjustments.

There is no order dependence on color coordinate changes (hue, brightness, etc.) so color changes are treated the same in both basic and ordered shape adjustment lists.

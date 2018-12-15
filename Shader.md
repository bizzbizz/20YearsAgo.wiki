# Shader

## Mist effect:

The mist effect is 2D contour grid moving around the screen.

* This effect can be enabled or disabled using `static boolean VisualEffects.Mist`
* The speed of contour on the *xy plane* is equal to `float VisualEffects.AnimSpeed`
* The offset of the contour on the *xy plane* is equal to `VisualEffects.NoiseOffset.xz`

The contour grid has an infinitely repeating pattern of dilation and contraction points. Each pixel in the contour has a dilation value regarding its distance to its nearest dilation and contraction points. The highest amount of distortion is visible at dilation points while there is no distortion at the contracted points.

### pixels:

Multiple instances of the same pixel are being scattered around each pixel. In dilation points, the distance is at this max. In contraction points, the distance is zero.

`Vector3 VisualEffects.NoiseScale` holds the configuration of this effect:

* x: vertical distance of dilation points
* y: horizontal distance of dilation points
* z: max distance of dilated instances

### Dilation Example:

* You can set `VisualEffects.NoiseScale` to `1, 0.2, 5` for a simple effect
* You can set `VisualEffects.NoiseScale` to `1, 1, 3` for a subtle effect
* You can set `VisualEffects.NoiseScale` to `10, 1, 3` for a simple moving effect
* You can set `VisualEffects.NoiseScale` to `55, 0.05, 4` for a distorted effect
* You can change `VisualEffects.NoiseScale` overtime for advanced effects

### Dilation in shader:

mist effect is returned by `getColor` method which has this piece of code:

`return _Mist * ((v1 + v2 + v3 + v4 + v5) / 5) + (1 - _Mist) * v1;`

* The term `(v1 + v2 + v3 + v4 + v5) / 5` is the average of all the dilated instances
* v1 is the main pixel
* `_Mist` is an external parameter currently equals to either 0 or 1.


*You can make it so that `_Mist` can hold values between 0 and 1. For example, if `_Mist = 0.01`, the mist effect is almost invisible. While `_Mist = 0.3` the mist is a bit stronger.*
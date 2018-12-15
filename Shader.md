# Shader

## Mist effect:

The mist effect is 2D contour grid moving around the screen.

* This effect can be enabled or disabled using `static boolean VisualEffects.Mist`
* The speed of contour on the *xy plane* is equal to `float VisualEffects.AnimSpeed`
* The offset of the contour on the *xy plane* is equal to `VisualEffects.NoiseOffset.xz`

The contour grid has an infinitely repeating pattern of dilation and contraction points. Each pixel in the contour has a dilation value regarding its distance to its nearest dilation and contraction points. The highest amount of distortion is visible at dilation points while there is no distortion at the contracted points.

### Dilation point:

Multiple instances of the same pixel are being scattered around the dilation points.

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

method getColor has this piece of code:
`return _Mist * ((v1 + v2 + v3 + v4 + v5) / 5) + (1 - _Mist) * v1;`
where _Mist is either 0 or 1.

You can make is so that _Mist holds values between 0 and 1 to make it weighted.

For example while `_Mist = 0.1`, the mist effect is almost invisible. And while `_Mist = 0.3` the mist is a bit stronger.
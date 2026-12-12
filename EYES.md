# V7.1 Eye Refinement

The model uses Blender coordinates in meters. The front faces negative Y and positive Z points upward. The original purple textures and face shape are unchanged.

| Mesh | Adjustment |
| --- | --- |
| `Portrait_Iris.L` and `Portrait_Iris.R` | Scale the original X and Z dimensions to 92%, move each iris 0.6 mm toward the nose and 1.2 mm upward, then project it onto a sphere with a 42 mm radius |
| `Portrait_Sclera.L` and `Portrait_Sclera.R` | Lower the upper edge by up to 0.85 mm, fading the displacement toward the lower edge |
| `Portrait_Upper_Eyelid.L` and `Portrait_Upper_Eyelid.R` | Lower the eyelid edge by up to 0.85 mm, fading the displacement toward the outer skin edge |
| `Portrait_Upper_Lash.L` and `Portrait_Upper_Lash.R` | Follow the upper eyelid curve and lower by up to 0.85 mm |
| `Portrait_Eye_Orbital_Rim.L` and `Portrait_Eye_Orbital_Rim.R` | Move the upper inner rim with the eyelid by up to 0.85 mm, fading outward over about 14.8 mm |
| `Portrait_Eyelid_Cast_Shadow.L` and `Portrait_Eyelid_Cast_Shadow.R` | Hide the old shadow meshes to remove the horizontal seam across the irises |

The iris sphere center has a Y value of -0.0336399 m and a Z value of `(942 - 99.1) / 541` m. Its X values are +0.02425 m for the left eye and -0.02425 m for the right eye. Scaling is centered on the X and Z midpoint of each original iris bounding box.

Upper eyelid displacement follows `sin(πt)^0.8` across the eye, with `t` ranging from 0 at the inner corner to 1 at the outer corner. The fully closed `Blink.L` and `Blink.R` targets remain in place, and the `happy` target receives the same vertex displacement as the base mesh.

## Synchronizing with Blender

The following equations use original mesh positions. Set `s = 1` for the left eye and `s = -1` for the right eye. The values `cx` and `cz` are the center of the original iris bounding box.

```text
x_new = cx + 0.92 × (x - cx) - s × 0.0006
z_new = cz + 0.92 × (z - cz) + 0.0012
y_new = -0.0336399 - sqrt(0.042² - (x_new - s × 0.02425)² - (z_new - 842.9/541)²)
```

The remaining eye meshes use the original upper and lower contours to calculate displacement. The curves use piecewise cubic interpolation. Interior tangents use the harmonic mean when neighboring slopes have the same sign, and zero otherwise.

```text
upper = (345.2,97.95) (346.4,95.45) (348.4,93.45) (351.1,92.05) (354.0,91.7) (356.9,92.15) (359.5,93.0) (362.2,94.25) (364.6,96.1) (366.35,98.25)
lower = (345.2,97.95) (346.2,101.8) (348.0,104.85) (350.5,106.65) (353.65,107.20) (356.65,107.13) (359.5,106.10) (362.1,104.45) (364.4,101.70) (366.35,98.25)
p = 333.5 + 541x for the left eye, 333.16 - 541x for the right eye
t = clamp((p - 345.2) / 21.15, 0, 1)
adjustment = -0.12 + max(0, p - 359) × 0.029 for the right eye, 0 for the left eye
top = (942 - upper(p) - adjustment) / 541
bottom = (942 - lower(p) - adjustment) / 541
z_new = z - 0.00085 × sin(πt)^0.8 × weight
```

| Mesh | Weight |
| --- | --- |
| Sclera | `clamp((z - bottom) / max(top - bottom, 0.000001), 0, 1)` |
| Upper eyelid | `clamp(1 - max(0, z - top) / ((2.8 + 1.9sin(πt))/541), 0, 1)^1.5` |
| Upper lash | `1` |
| Upper orbital rim | `clamp(1 - max(0, z - top) / 0.0148, 0, 1)` above the eye midpoint and `0` below it |

The previews use three-vrm to load the published VRM. Inspection covered front and approximately 26° angled views, eye rotation of ±0.18 radians horizontally and ±0.12 radians vertically, half blinks, full blinks, and horizontal eye rotation during half blinks. No obvious sclera leakage or eyelid intersection was visible in those views.

![Front, angled, and blink comparison](preview/eye-v7.1-comparison.png)

[Eye rotation and blink views](preview/eye-v7.1-motion-check.png) · [Eye rotation during half blinks](preview/eye-v7.1-combined-check.png)

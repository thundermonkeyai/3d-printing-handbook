# Adaptive Layer Height

Adaptive Layer Height is an advanced slicing feature that automatically adjusts layer height throughout a print based on the geometry of the model. Unlike Variable Layer Height, where the user manually decides where thinner or thicker layers should be used, Adaptive Layer Height analyses the model and makes these decisions automatically.

The primary goal is to improve surface quality on curved or highly detailed areas while reducing print time on flat or simple geometry. When used appropriately, Adaptive Layer Height can produce prints that look nearly identical to those printed entirely at fine layer heights, but in significantly less time.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand how Adaptive Layer Height works.
- Distinguish it from Variable Layer Height.
- Recognise when it should be used.
- Understand its advantages and limitations.
- Use Adaptive Layer Height effectively in modern slicers.

---

# What is Adaptive Layer Height?

Adaptive Layer Height is an automated optimisation tool.

Rather than printing every layer at the same height, the slicer analyses the model and adjusts the layer height according to the complexity of the geometry.

Areas with:

- Curves
- Slopes
- Fine details

are printed using thinner layers.

Areas with:

- Flat surfaces
- Vertical walls
- Simple geometry

are printed using thicker layers.

This improves efficiency while maintaining visual quality.

---

# Why Does It Work?

The "stair-step" effect is most noticeable on sloped surfaces.

Consider two examples.

### Vertical Wall

```
│
│
│
│
│
```

The layer lines are almost invisible regardless of layer height.

---

### Curved Surface

```
      __
    _/
  _/
_/
```

Large layers create noticeable steps.

Smaller layers produce a smoother curve.

Adaptive Layer Height automatically applies finer layers only where these steps would otherwise be visible.

---

# Benefits

Adaptive Layer Height offers several advantages.

- Improved surface finish
- Reduced print time
- Automatic optimisation
- No manual editing required
- Better balance between quality and efficiency

For many decorative models, it is one of the simplest ways to improve print quality.

---

# Limitations

Adaptive Layer Height is not always beneficial.

Potential drawbacks include:

- Slightly longer slicing times
- Less user control
- More complex previews
- Minimal improvement on simple models

For functional parts with mostly flat surfaces, the benefit may be negligible.

---

# Adaptive vs Variable Layer Height

Although similar, these features serve different purposes.

| Variable Layer Height | Adaptive Layer Height |
|-----------------------|-----------------------|
| User controlled | Automatically generated |
| Manual adjustments | Slicer analyses geometry |
| Greater control | Faster workflow |
| Best for experienced users | Excellent for most users |

Both techniques produce similar results, but Adaptive Layer Height requires much less effort.

---

# Models That Benefit Most

Adaptive Layer Height is particularly effective for:

- Busts
- Miniatures
- Sculptures
- Organic models
- Helmets
- Figurines
- Curved decorative objects

These models contain changing surface angles that benefit from automatic optimisation.

---

# Models That Benefit Least

Little improvement is gained when printing:

- Calibration cubes
- Boxes
- Mechanical brackets
- Plates
- Jigs
- Fixtures

These models contain mostly flat or vertical surfaces where layer height has little visual impact.

---

# Print Time Savings

Consider a decorative bust.

Printing entirely at:

```
0.12 mm
```

might require:

```
14 hours
```

Using Adaptive Layer Height:

- Curved areas use fine layers.
- Flat regions use thicker layers.

The same print may complete in:

```
10–11 hours
```

while maintaining nearly identical visual quality.

The exact reduction depends on the geometry of the model.

---

# Surface Quality

Adaptive Layer Height is primarily intended to improve:

- Curved surfaces
- Rounded edges
- Organic shapes
- Facial features
- Sculptural detail

It does not significantly improve:

- Vertical walls
- Flat top surfaces
- Horizontal faces

Other slicer features, such as Ironing, are better suited for improving top surfaces.

---

# How the Slicer Decides

The slicer evaluates the angle of each surface.

Generally:

- Steeper slopes receive thinner layers.
- Flat areas receive thicker layers.
- Vertical walls remain largely unchanged.

The process is entirely automatic.

---

# Using Adaptive Layer Height in Bambu Studio

Bambu Studio can automatically generate adaptive layer heights for supported models.

A typical workflow is:

1. Load the model.
2. Select a suitable base layer height.
3. Enable Adaptive Layer Height.
4. Preview the generated layers.
5. Slice the model.
6. Compare print time and estimated quality.

Always inspect the preview before printing.

---

# Choosing a Base Layer Height

Adaptive Layer Height works best when starting with a sensible baseline.

Examples for a 0.4 mm nozzle:

| Base Layer Height | Typical Use |
|------------------:|-------------|
| 0.12 mm | High-detail models |
| 0.16 mm | General quality |
| 0.20 mm | Standard printing |
| 0.28 mm | Draft printing |

The adaptive algorithm adjusts around this baseline within the limits defined by the slicer.

---

# Common Mistakes

Avoid:

- Expecting dramatic improvements on simple geometry.
- Assuming thinner layers always produce stronger parts.
- Using Adaptive Layer Height on every print without evaluating the benefit.
- Ignoring the sliced preview.
- Confusing Adaptive Layer Height with Variable Layer Height.

---

# Best Practices

- Use Adaptive Layer Height for decorative models.
- Leave simple functional parts at a fixed layer height.
- Compare estimated print times before printing.
- Inspect curved surfaces in Preview mode.
- Combine Adaptive Layer Height with appropriate seam placement for the best visual results.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| No visible improvement | Model has simple geometry | Use a fixed layer height |
| Print time unchanged | Little variation in surface angles | Adaptive optimisation not required |
| Curves still show stepping | Minimum layer height too large | Reduce the minimum layer height if appropriate |
| Unexpected layer changes | Automatic optimisation | Review the layer preview before printing |

---

# Summary

Adaptive Layer Height automatically adjusts layer height according to the geometry of a model, producing finer layers on curved surfaces and thicker layers where additional detail is unnecessary. This improves surface quality while reducing print time, making it one of the most effective automated optimisation tools available in modern slicers.

For decorative models with complex curves, Adaptive Layer Height provides an excellent balance between quality and efficiency with very little additional effort from the user.

---

## Review Questions

1. What is Adaptive Layer Height?
2. How does it differ from Variable Layer Height?
3. What types of models benefit most from Adaptive Layer Height?
4. Why does Adaptive Layer Height reduce print time?
5. Why should the sliced preview always be inspected before printing?

---

## Next Chapter

➡ Seam Position
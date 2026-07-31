# Variable Layer Height

Layer height is one of the most important settings in FDM printing. It determines the thickness of each printed layer and directly influences print quality, print time, strength and the appearance of sloped surfaces.

Most prints use a single layer height throughout the entire model. Variable Layer Height takes a different approach by allowing different parts of the same model to be printed using different layer heights.

This technique provides an excellent balance between speed and quality, producing smoother surfaces where they matter most while reducing print time in less detailed areas.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand what variable layer height is.
- Recognise when it is beneficial.
- Understand how it differs from adaptive layer height.
- Use variable layer height effectively in modern slicers.
- Balance print quality against print time.

---

# What is Layer Height?

Layer height is the vertical thickness of each printed layer.

For example:

```
0.28 mm
```

means every printed layer is 0.28 mm thick.

A model printed at:

```
100 mm tall
```

requires approximately:

| Layer Height | Number of Layers |
|--------------|-----------------:|
| 0.08 mm | 1250 |
| 0.12 mm | 833 |
| 0.20 mm | 500 |
| 0.28 mm | 357 |

More layers generally produce smoother surfaces but require more printing time.

---

# What is Variable Layer Height?

Variable Layer Height allows different regions of a model to use different layer heights.

For example:

```
Top of model
0.08 mm

Middle
0.20 mm

Base
0.28 mm
```

The slicer transitions smoothly between these values during printing.

The result is:

- Fine detail where needed.
- Faster printing elsewhere.

---

# Why Use Variable Layer Height?

Many models do not require maximum quality everywhere.

For example:

A decorative figurine may contain:

- Smooth curved face
- Flat base
- Hidden internal surfaces

Printing the entire model at 0.08 mm wastes considerable time.

Instead:

- Curves use fine layers.
- Flat regions use thicker layers.

This produces nearly identical visual quality while reducing print time.

---

# Benefits

Variable layer height offers several advantages:

- Faster printing
- Better surface finish
- Improved efficiency
- Reduced unnecessary detail
- Better balance between quality and speed

It is particularly effective for decorative models with curved surfaces.

---

# Drawbacks

Variable layer height also introduces trade-offs.

These include:

- Slightly more complex slicing
- More difficult print time estimation
- Increased preview complexity

For most users, these disadvantages are minor.

---

# Variable vs Fixed Layer Height

## Fixed Layer Height

Every layer uses exactly the same thickness.

Example:

```
0.20
0.20
0.20
0.20
0.20
```

Advantages:

- Predictable
- Simple
- Consistent

---

## Variable Layer Height

Layer thickness changes throughout the print.

Example:

```
0.28
0.28
0.24
0.20
0.16
0.12
0.08
```

Advantages:

- Better optimisation
- Improved appearance
- Reduced print time

---

# Variable vs Adaptive Layer Height

These terms are often confused.

**Variable Layer Height**

- User controlled.
- You decide where finer layers are used.

**Adaptive Layer Height**

- Slicer controlled.
- The slicer analyses the geometry automatically.

Adaptive Layer Height is covered in the next chapter.

---

# Where Variable Layer Height Helps

Excellent candidates include:

- Busts
- Figurines
- Helmets
- Sculptures
- Curved vases
- Organic shapes

These models contain smooth curves that benefit from thinner layers.

---

# Where It Provides Little Benefit

Variable layer height offers little improvement for:

- Calibration cubes
- Mechanical brackets
- Boxes
- Flat plates
- Simple geometric parts

These models contain mostly flat surfaces.

---

# Surface Finish

Curved surfaces suffer from the "stair-step" effect.

Thinner layers reduce:

- Visible stepping
- Surface roughness
- Post-processing effort

This is one of the main reasons variable layer height is popular for display models.

---

# Print Time

One of the biggest advantages is improved efficiency.

Example:

Model printed entirely at:

```
0.12 mm
```

Time:

```
10 hours
```

Using variable layer height:

- Curves at 0.12 mm
- Flat sections at 0.28 mm

Time:

```
7.5 hours
```

The exact saving depends on the model geometry, but reductions of 15–40% are common.

---

# Choosing Layer Heights

The available layer heights depend on the nozzle size.

For a standard **0.4 mm nozzle**, common values include:

| Layer Height | Typical Use |
|--------------|-------------|
| 0.08 mm | High-detail display models |
| 0.12 mm | Fine detail |
| 0.16 mm | General high quality |
| 0.20 mm | Standard printing |
| 0.24 mm | Faster printing |
| 0.28 mm | Draft printing |

A useful guideline is to keep the layer height between **25% and 75% of the nozzle diameter**.

---

# Using Variable Layer Height in Bambu Studio

Bambu Studio includes a Variable Layer Height tool that allows you to adjust layer thickness along the height of the model.

The workflow is straightforward:

1. Slice the model using a standard profile.
2. Open the Variable Layer Height editor.
3. Review the layer height graph.
4. Increase detail where required.
5. Reduce detail in simple regions.
6. Preview the result before printing.

The slicer automatically creates smooth transitions between different layer heights.

---

# Evaluating the Results

After slicing, inspect:

- Estimated print time
- Layer height graph
- Surface preview
- Curved regions
- Small details

Ensure the additional detail is actually visible before committing to a significantly longer print.

---

# Common Mistakes

Avoid:

- Using the minimum layer height everywhere.
- Adding fine layers to flat surfaces.
- Assuming thinner layers always improve every print.
- Ignoring the increase in print time.
- Optimising areas that will never be seen.

---

# Best Practices

- Start with the standard printer profile.
- Increase detail only on visible curved surfaces.
- Leave hidden areas at larger layer heights.
- Compare print time before and after optimisation.
- Preview every sliced model.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Print time much longer | Too many fine layers | Reduce the detailed regions |
| No visible improvement | Flat geometry | Use a fixed layer height instead |
| Surface still stepped | Layers still too thick | Reduce layer height only where needed |
| Unnecessary complexity | Over-optimisation | Return to a simpler profile |

---

# Summary

Variable Layer Height allows different parts of the same model to be printed using different layer heights. By applying fine layers only where additional detail is beneficial, it is possible to achieve smoother surfaces while significantly reducing overall print time.

For decorative models with curved surfaces, Variable Layer Height is one of the most effective optimisation tools available. For simple functional parts, however, a fixed layer height is usually the simpler and more efficient choice.

---

## Review Questions

1. What is variable layer height?
2. How does it differ from a fixed layer height?
3. What types of models benefit most from variable layer height?
4. Why does variable layer height reduce print time?
5. How does variable layer height differ from adaptive layer height?

---

## Next Chapter

➡ Adaptive Layer Height
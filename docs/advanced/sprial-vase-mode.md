# Spiral Vase Mode

Spiral Vase Mode (also known as **Vase Mode**, **Spiralize Outer Contour** or **Continuous Spiral Printing**) is a specialised printing technique that creates hollow objects using a single continuous extrusion path. Instead of printing individual layers with distinct start and end points, the printer gradually raises the Z-axis while continuously extruding filament, producing a seamless outer wall.

The result is an extremely smooth surface with no visible layer seams, reduced print times and very low material usage.

This chapter explains how Spiral Vase Mode works, its advantages and limitations, and how to prepare suitable models.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand how Spiral Vase Mode works.
- Identify models suitable for Vase Mode.
- Recognise the limitations of continuous spiral printing.
- Configure Vase Mode correctly in modern slicers.
- Design models specifically for Vase Mode.

---

# What is Spiral Vase Mode?

In a normal print, each layer is printed individually.

The printer:

1. Completes a layer.
2. Stops extrusion.
3. Raises the Z-axis.
4. Begins the next layer.

This produces visible layer seams.

In Spiral Vase Mode:

- Extrusion never stops.
- The Z-axis rises continuously.
- The nozzle follows one uninterrupted spiral path.

The finished print has no layer start or stop points.

---

# Standard Printing vs Spiral Vase

### Standard Printing

```
Layer 5
────────

Layer 4
────────

Layer 3
────────

Layer 2
────────

Layer 1
────────
```

Each layer is separate.

---

### Spiral Vase Mode

```
Continuous Spiral

╱╱╱╱╱╱╱╱╱╱╱╱╱
```

The printer continuously climbs while extruding.

---

# Benefits

Spiral Vase Mode offers several advantages.

- No visible seam.
- Extremely smooth exterior.
- Faster printing.
- Lower filament usage.
- Continuous extrusion.
- Reduced risk of stringing caused by layer changes.

It is one of the easiest ways to produce visually impressive decorative prints.

---

# Limitations

Spiral Vase Mode is highly specialised.

It generally supports:

- One continuous wall.
- No solid top layers.
- No infill.
- No internal structures.

Because of these limitations, it cannot produce most functional parts.

---

# Suitable Models

Excellent candidates include:

- Decorative vases
- Planters
- Lampshades
- Pencil holders
- Decorative containers
- Sculptural objects

These models are naturally hollow and require only a single outer wall.

---

# Unsuitable Models

Avoid Spiral Vase Mode for:

- Mechanical parts
- Boxes with lids
- Structural brackets
- Threaded components
- Multi-wall parts
- Objects requiring internal features
- Models with overhangs requiring supports

These designs rely on features that Vase Mode cannot produce.

---

# How It Works

The slicer converts the outer wall into one continuous path.

During printing:

- The nozzle never retracts.
- The Z-axis continuously increases.
- Extrusion remains uninterrupted.

This eliminates:

- Layer seams.
- Restart blobs.
- Pressure fluctuations between layers.

---

# Wall Thickness

Since Vase Mode normally prints a single perimeter, wall thickness depends primarily on:

- Nozzle diameter
- Extrusion width

For a standard 0.4 mm nozzle:

Typical wall thickness is approximately:

```
0.42–0.48 mm
```

This produces lightweight but relatively fragile parts.

---

# Layer Height

Layer height remains important.

Common values include:

| Layer Height | Typical Use |
|--------------|-------------|
| 0.16 mm | High-quality decorative prints |
| 0.20 mm | General-purpose Vase Mode |
| 0.28 mm | Faster decorative prints |

Smaller layers improve curved surfaces but increase print time.

---

# Strength

A single wall is naturally less rigid than a conventional print.

Strength depends on:

- Material
- Wall thickness
- Object geometry

Tall cylindrical shapes are surprisingly strong despite using very little material.

However, Vase Mode should not be considered suitable for load-bearing components.

---

# Material Usage

One of the biggest advantages of Vase Mode is efficiency.

Compared with a conventional print:

- No infill.
- One perimeter.
- No top layers.

Material usage can often be reduced by more than half.

This makes Vase Mode ideal for large decorative objects.

---

# Print Time

Vase Mode also reduces print time.

Because there are:

- No infill passes.
- No multiple walls.
- No repeated travel between perimeters.

Printing is significantly faster.

Large decorative vases that might normally require several hours can often be completed much more quickly.

---

# Seam Elimination

One of the defining features of Spiral Vase Mode is the complete absence of a Z seam.

Because extrusion never stops:

- No seam line forms.
- No restart blob appears.
- Surface finish is exceptionally smooth.

This makes Vase Mode popular for display pieces.

---

# Designing for Vase Mode

Models intended for Vase Mode should:

- Be hollow.
- Have one continuous outer wall.
- Avoid internal partitions.
- Avoid unsupported horizontal ceilings.
- Maintain gradual changes in diameter.

Simple, flowing geometry produces the best results.

---

# Spiral Vase Mode in Bambu Studio

To enable Spiral Vase Mode:

1. Load a suitable model.
2. Enable **Spiral Vase** in the print settings.
3. Verify that:
    - One wall is used.
    - Top layers are disabled.
    - Infill is disabled.
4. Slice the model.
5. Preview the toolpath.

The preview should show one continuous spiral without interruptions.

---

# Combining Vase Mode with Other Features

Spiral Vase Mode generally replaces many other advanced features.

Features that are usually unnecessary include:

- Seam Position
- Infill optimisation
- Top surface ironing
- Multi-wall optimisation

Variable Layer Height may still be useful for decorative models with curved surfaces, depending on the slicer.

---

# Common Mistakes

Avoid:

- Using Vase Mode for functional parts.
- Expecting internal features to print.
- Printing models with multiple disconnected walls.
- Forgetting that the model will be open at the top.
- Applying Vase Mode to models that require supports.

---

# Best Practices

- Use Vase Mode only with suitable hollow models.
- Print a small test before committing to a large decorative piece.
- Use quality filament for the best surface finish.
- Preview the spiral toolpath before printing.
- Keep the printer well calibrated, as any extrusion inconsistency will remain visible throughout the continuous wall.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Multiple walls generated | Model unsuitable | Ensure the model is a single continuous shell |
| Visible seam | Vase Mode not enabled | Verify slicer settings |
| Weak walls | Single perimeter | Increase extrusion width or use a larger nozzle if appropriate |
| Gaps in the wall | Under-extrusion | Check nozzle condition and extrusion calibration |
| Poor surface finish | Inconsistent extrusion | Dry filament and verify printer calibration |

---

# Summary

Spiral Vase Mode is a specialised printing technique that produces hollow objects using one continuous spiral extrusion. By eliminating layer start and stop points, it creates exceptionally smooth surfaces with no visible seam while significantly reducing material usage and print time.

Although unsuitable for most functional components, it is one of the best techniques available for decorative vases, planters and artistic objects where appearance is the primary objective.

---

## Review Questions

1. How does Spiral Vase Mode differ from standard printing?
2. Why does Spiral Vase Mode eliminate the Z seam?
3. Which types of models are best suited to Vase Mode?
4. Why is Vase Mode generally unsuitable for mechanical parts?
5. What slicer settings are typically disabled when using Spiral Vase Mode?

---

## Next Chapter

➡ Colour Printing
# Wall Thickness

Wall thickness is one of the most important design considerations in FDM 3D printing. It affects strength, printability, material usage, dimensional accuracy and print time. A wall that is too thin may not print at all, while one that is unnecessarily thick wastes filament without providing a significant improvement in performance.

Understanding how walls are created by the printer allows you to design models that are both efficient and reliable.

This chapter explains how wall thickness influences FDM printing and provides practical guidelines for designing printable models.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand how wall thickness affects FDM printing.
- Design walls that print reliably.
- Choose appropriate wall thicknesses for different applications.
- Understand the relationship between nozzle size and wall design.
- Optimise wall thickness for strength and efficiency.

---

# What is a Wall?

A wall is any vertical surface that defines the shape of a model.

Examples include:

- The sides of an enclosure.
- The outer shell of a decorative model.
- The walls of a storage box.
- Internal partitions.
- Structural ribs.

During printing, walls are created by laying down one or more continuous extrusion lines known as **perimeters** (also called **walls** in many slicers).

---

# How Walls Are Printed

Unlike solid objects, walls are not printed as a single block of plastic.

Instead, the printer lays down adjacent extrusion lines.

Example:

```
One Wall

████

Two Walls

████ ████

Three Walls

████ ████ ████
```

The slicer determines how many perimeters are required based on the wall thickness and the selected nozzle.

---

# Nozzle Size Determines Minimum Wall Thickness

The nozzle diameter sets the practical minimum wall size.

Typical recommendations:

| Nozzle Diameter | Practical Minimum Wall |
|----------------:|-----------------------:|
| 0.2 mm | 0.4–0.6 mm |
| 0.4 mm | 0.8–1.2 mm |
| 0.6 mm | 1.2–1.8 mm |
| 0.8 mm | 1.6–2.4 mm |

Attempting to print walls significantly thinner than the nozzle width often results in:

- Missing geometry.
- Inconsistent extrusion.
- Weak features.
- Poor dimensional accuracy.

---

# Design for Whole Extrusion Widths

The slicer performs best when wall thicknesses are multiples of the extrusion width.

For a typical 0.4 mm nozzle using an extrusion width of approximately 0.45 mm:

| Wall Thickness | Result |
|---------------:|--------|
| 0.45 mm | One perimeter |
| 0.90 mm | Two perimeters |
| 1.35 mm | Three perimeters |
| 1.80 mm | Four perimeters |

Walls that align with whole extrusion widths are generally easier for the slicer to process efficiently.

---

# Thin Walls

Very thin walls can cause problems.

Example:

```
█
```

Possible issues include:

- The slicer ignores the wall.
- The wall prints inconsistently.
- Adjacent walls merge together.
- Poor mechanical strength.

Always inspect the sliced preview to confirm thin features are being generated correctly.

---

# Thick Walls

Increasing wall thickness improves:

- Rigidity.
- Impact resistance.
- Screw retention.
- Surface durability.

However, excessively thick walls:

- Increase print time.
- Use more material.
- Add unnecessary weight.

Choose a thickness appropriate for the intended application rather than simply making every wall thicker.

---

# Typical Wall Thicknesses

The following values provide a useful starting point for a 0.4 mm nozzle.

| Application | Recommended Wall Thickness |
|-------------|---------------------------:|
| Decorative models | 0.8–1.2 mm |
| General-purpose prints | 1.2–1.6 mm |
| Functional parts | 1.6–2.4 mm |
| Heavy-duty components | 2.4 mm and above |

These values should be adjusted if using a different nozzle size.

---

# Wall Thickness vs Infill

Many beginners increase infill when they need a stronger part.

In reality, increasing wall thickness is often more effective.

For example:

```
Thin walls
████
░░░░

Thicker walls
██████
░░░
```

Additional walls strengthen the regions that experience the greatest stresses while often using less material than increasing infill dramatically.

---

# Hollow Parts

Many functional parts do not require solid interiors.

A hollow box with appropriately sized walls is usually:

- Strong.
- Lightweight.
- Efficient.

The slicer automatically fills the interior using the chosen infill pattern.

---

# Internal Walls

Internal partitions can improve stiffness while adding relatively little material.

Examples include:

- Electronics enclosures.
- Storage organisers.
- Mechanical housings.

Internal walls should be thick enough to print reliably and connect cleanly to surrounding geometry.

---

# Structural Ribs

Instead of making every wall thicker, consider adding ribs.

Example:

```
████████

    █

    █
```

Ribs increase stiffness efficiently and are widely used in engineering designs.

---

# Curved Walls

Curved walls distribute loads more evenly than flat walls and often require less material to achieve similar stiffness.

Examples include:

- Cylinders.
- Arches.
- Rounded enclosures.

Where appropriate, curved geometry can improve both strength and appearance.

---

# Very Large Walls

Large flat walls may suffer from:

- Warping.
- Flexing.
- Resonance.
- Surface ripples.

Possible improvements include:

- Adding ribs.
- Increasing wall thickness slightly.
- Dividing the model into smaller sections.
- Using curved surfaces instead of large flat panels.

---

# Designing for Threads

Printed threads require sufficient surrounding material.

Ensure that threaded regions have enough wall thickness to resist splitting during assembly.

Where repeated use is expected, consider heat-set inserts instead of relying solely on printed plastic.

---

# Material Considerations

Different materials behave differently.

| Material | Wall Design Notes |
|----------|-------------------|
| PLA | Stiff, suitable for thinner walls in decorative parts |
| PETG | Tough, benefits from adequate wall thickness for rigidity |
| ABS | Strong but prone to warping on large walls |
| ASA | Similar to ABS with good outdoor durability |
| TPU | Flexible; thicker walls increase stiffness |

Always consider both material properties and intended use when choosing wall thickness.

---

# Wall Thickness in the Slicer

The slicer converts your model into printable toolpaths.

If a wall is too thin or falls between practical extrusion widths, the slicer may:

- Merge it.
- Ignore it.
- Replace it with a single extrusion line.
- Modify its dimensions slightly.

Always inspect the sliced preview to ensure important walls are printed as intended.

---

# Common Mistakes

Avoid:

- Designing walls thinner than the nozzle can reliably print.
- Increasing infill instead of wall thickness when additional strength is required.
- Ignoring the sliced preview.
- Using excessively thick walls without a functional reason.
- Forgetting that different nozzle sizes require different design considerations.

---

# Best Practices

- Design walls as multiples of the intended extrusion width where practical.
- Choose wall thickness based on the application's requirements.
- Increase walls before dramatically increasing infill.
- Use ribs to improve stiffness efficiently.
- Inspect the sliced preview for thin features.
- Prototype critical designs before full production.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Wall missing after slicing | Too thin | Increase wall thickness or use a smaller nozzle |
| Weak side walls | Too few perimeters | Increase wall thickness or wall count |
| Excessive material usage | Walls unnecessarily thick | Reduce wall thickness where strength is not required |
| Warped large wall | Large unsupported flat area | Add ribs, curves or divide the model |
| Threaded section cracked | Insufficient surrounding material | Increase wall thickness or use threaded inserts |

---

# Summary

Wall thickness is a fundamental aspect of FDM design. Properly sized walls improve print reliability, increase strength and reduce unnecessary material usage. By designing walls that suit the selected nozzle and intended application, you can create models that print efficiently while achieving the desired mechanical performance.

The next chapter builds upon these concepts by exploring dimensional tolerances and how to design parts that fit together accurately after printing.

---

## Review Questions

1. Why should wall thickness be considered during the design stage rather than left to the slicer?
2. How does nozzle diameter influence the minimum printable wall thickness?
3. Why are additional walls often more effective than higher infill?
4. What advantages do structural ribs offer?
5. Why should the sliced preview always be inspected when designing thin walls?

---

## Next Chapter

➡ Tolerances
# Printing Small Models

Printing very small models presents a different set of challenges from printing large ones. Instead of managing long print times and warping, the focus shifts to precision, cooling, extrusion consistency and maintaining fine detail.

Features that print perfectly on a larger object may become impossible to reproduce when scaled down. Small details can disappear, overheat or fuse together if the printer is unable to accurately deposit and cool the material.

This chapter explains the techniques used to improve the quality and reliability of small prints.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand the challenges of printing small models.
- Improve detail and dimensional accuracy.
- Reduce overheating on tiny features.
- Select appropriate slicer settings.
- Recognise when changing hardware is beneficial.

---

# What is a Small Model?

There is no fixed definition, but small models typically have one or more of the following characteristics:

- Fine surface detail.
- Thin walls.
- Small text.
- Tiny holes.
- Narrow features.
- Overall dimensions of only a few centimetres.

Examples include:

- Miniatures
- Tabletop gaming figures
- Jewellery prototypes
- Small gears
- Electronic enclosures
- Model-making components

---

# Why Small Models Are Difficult

As the size of a model decreases, the printer has less time for each layer to cool.

This can lead to:

- Soft layers
- Poor overhangs
- Melted details
- Rounded corners
- Stringing
- Blobs

The printer may complete a layer so quickly that the next layer is deposited before the previous one has solidified.

---

# Layer Height

Smaller layer heights generally improve detail.

Common values for a 0.4 mm nozzle include:

| Layer Height | Typical Use |
|--------------|-------------|
| 0.08 mm | Very fine detail |
| 0.12 mm | Miniatures |
| 0.16 mm | High-quality general printing |
| 0.20 mm | Standard prints |

Thinner layers improve curved surfaces and preserve small features, but increase print time.

---

# Nozzle Size

The nozzle diameter determines the smallest practical feature that can be printed.

Common sizes include:

| Nozzle | Typical Use |
|--------|-------------|
| 0.2 mm | Fine detail |
| 0.4 mm | General-purpose printing |
| 0.6 mm | Large functional parts |
| 0.8 mm | High-speed large prints |

A 0.2 mm nozzle can reproduce details that are impossible with a 0.4 mm nozzle.

However, smaller nozzles:

- Print more slowly.
- Clog more easily.
- Require cleaner filament.

---

# Cooling

Cooling is critical for small prints.

Each layer should solidify before the next is deposited.

Good cooling helps:

- Preserve sharp edges.
- Improve bridges.
- Reduce drooping.
- Maintain fine detail.

For PLA, the default cooling profile is often sufficient.

Engineering materials may require different cooling strategies.

---

# Minimum Layer Time

Most slicers include a **Minimum Layer Time** setting.

If a layer would print too quickly, the printer slows down to allow additional cooling.

For example:

Without minimum layer time:

```
Layer prints in 3 seconds
```

With a 10-second minimum:

```
Printer slows down

Layer prints in 10 seconds
```

This greatly improves quality on tiny parts.

---

# Printing Multiple Copies

Instead of printing one tiny model, consider printing several copies at once.

Example:

```
●      ●

   ●
```

The printer moves between objects while each layer cools.

This often produces better results than printing a single model.

---

# Print Speed

Reducing print speed improves:

- Accuracy.
- Surface quality.
- Detail.
- Corner sharpness.

Small features often benefit more from slower speeds than larger models.

---

# Retraction

Tiny models involve many short travel moves.

Poor retraction settings can produce:

- Stringing.
- Blobs.
- Surface defects.

Ensure the filament profile is correctly calibrated before attempting highly detailed prints.

---

# Orientation

Model orientation affects:

- Visible detail.
- Supports.
- Strength.
- Surface finish.

Consider rotating the model to:

- Minimise supports on important features.
- Preserve visible detail.
- Improve layer orientation for delicate parts.

---

# Thin Walls

Very thin walls may be narrower than the nozzle width.

The slicer may:

- Ignore them.
- Merge them.
- Print them with reduced accuracy.

Always inspect the sliced preview to ensure important features are present.

---

# Small Holes

Tiny holes often print undersized.

Possible solutions include:

- Designing slightly oversized holes.
- Drilling after printing.
- Using horizontal hole compensation where supported.

Critical dimensions should always be measured after printing.

---

# Supports

Supports can be difficult to remove from delicate models.

Before enabling supports:

- Consider reorienting the model.
- Use tree supports where appropriate.
- Reduce support density if removal is difficult.

Removing supports without damaging small details requires care.

---

# Material Selection

Some materials reproduce fine detail better than others.

| Material | Characteristics |
|----------|-----------------|
| PLA | Excellent detail and easy printing |
| PETG | Strong but can string more |
| ABS | Durable but more difficult for tiny details |
| TPU | Flexible but challenging for small features |

PLA is generally the best choice for highly detailed decorative prints.

---

# Using a 0.2 mm Nozzle

For extremely detailed models, a smaller nozzle may be worthwhile.

Advantages include:

- Finer walls.
- Sharper corners.
- Smaller text.
- Improved miniature quality.

Disadvantages include:

- Longer print times.
- Greater clogging risk.
- More demanding calibration.

Only switch to a smaller nozzle when the additional detail is genuinely required.

---

# Small Models in Bambu Studio

When preparing a small print:

1. Select an appropriate layer height.
2. Reduce print speed if necessary.
3. Review minimum layer time.
4. Inspect thin features in Preview mode.
5. Verify support placement.
6. Slice and examine the toolpath before printing.

The preview often reveals features that are too small to print successfully.

---

# Common Mistakes

Avoid:

- Printing tiny models at very high speeds.
- Ignoring cooling requirements.
- Expecting a 0.4 mm nozzle to reproduce microscopic detail.
- Using excessive supports.
- Forgetting to inspect the sliced preview.

---

# Best Practices

- Use smaller layer heights for fine detail.
- Slow the print when necessary.
- Allow adequate cooling between layers.
- Print multiple copies to improve cooling.
- Consider a 0.2 mm nozzle for miniature work.
- Check the sliced preview carefully before printing.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Fine details melted | Insufficient cooling | Increase cooling or minimum layer time |
| Small features missing | Too large a nozzle | Consider a smaller nozzle or redesign the model |
| Stringing | Poor retraction | Tune retraction or dry the filament |
| Tiny holes undersized | Material expansion | Design larger holes or drill after printing |
| Surface blobs | Layers not cooling | Print multiple copies or reduce print speed |

---

# Summary

Small models demand precision rather than speed. By improving cooling, selecting appropriate layer heights, reducing print speed and carefully inspecting the sliced preview, it is possible to produce highly detailed prints that accurately reproduce even delicate features.

For exceptionally detailed work, a smaller nozzle can significantly improve print quality, although it introduces additional complexity and longer print times.

---

## Review Questions

1. Why are small models more susceptible to overheating?
2. How does minimum layer time improve print quality?
3. When should a 0.2 mm nozzle be considered?
4. Why can printing multiple copies improve small prints?
5. Why should the sliced preview always be inspected for tiny models?

---

## Next Chapter

➡ High-Strength Parts
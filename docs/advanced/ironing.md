# Ironing

Ironing is a post-processing technique performed by the printer itself. After completing the top surface of a model, the nozzle makes one additional pass over the printed area while extruding a very small amount of filament. This smooths minor imperfections, fills tiny gaps and produces a flatter, more uniform finish.

When used appropriately, ironing can dramatically improve the appearance of top surfaces, making them look almost injection moulded. However, it also increases print time and is not suitable for every model.

This chapter explains how ironing works, when it should be used and how to achieve the best results.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand what ironing is.
- Explain how ironing improves surface finish.
- Recognise when ironing is beneficial.
- Understand the trade-offs involved.
- Configure ironing effectively in modern slicers.

---

# What is Ironing?

Normally, once the printer completes the final top layer, the print is finished.

With ironing enabled, the printer performs one additional pass across the top surface.

During this pass:

- The nozzle remains very close to the surface.
- Extrusion is greatly reduced.
- The hot nozzle gently remelts high spots.
- Small gaps are filled with a tiny amount of fresh filament.

The result is a smoother and more uniform top surface.

---

# How Ironing Works

Without ironing:

```
^^^^^^^^^^^^
Top surface
```

Small ridges remain between extrusion lines.

With ironing:

```
────────────
Smoothed surface
```

The nozzle effectively "irons" the top layer by flattening those ridges.

The name comes from the similarity to ironing wrinkles from fabric.

---

# Why Use Ironing?

Ironing is primarily used to improve the appearance of visible flat surfaces.

Typical examples include:

- Display bases
- Name plates
- Decorative boxes
- Signs
- Lids
- Awards
- Cosmetic components

These parts often benefit from the smoother finish.

---

# Benefits

Ironing provides several advantages:

- Smoother top surfaces
- Reduced visible layer lines
- Better appearance
- More consistent reflection of light
- Reduced need for sanding

For presentation pieces, the improvement can be significant.

---

# Limitations

Ironing also has disadvantages.

It:

- Increases print time.
- Consumes a small amount of additional filament.
- Only affects top surfaces.
- Does not improve side walls.
- Cannot correct poor extrusion.

It should be viewed as a finishing technique rather than a substitute for proper printer calibration.

---

# When Ironing Works Best

Ironing performs best on:

- Large flat surfaces
- Horizontal faces
- Decorative models
- Signs with recessed text
- Boxes and lids

These provide enough continuous area for the nozzle to smooth effectively.

---

# When It Provides Little Benefit

Ironing offers little improvement for:

- Rounded surfaces
- Vertical walls
- Miniatures
- Mechanical parts with hidden top faces
- Rough functional components

There must be a relatively flat top surface for ironing to have a noticeable effect.

---

# Surface Finish

Without ironing, the top surface often shows:

- Slight ridges
- Tiny gaps
- Visible extrusion lines

With ironing enabled:

- Ridges become flatter.
- Small gaps are filled.
- The surface reflects light more evenly.

The result is usually a cleaner, more professional appearance.

---

# Print Time

Ironing adds an additional pass across every selected top surface.

For small models, the increase may be only a few minutes.

For large flat objects, ironing can add a substantial amount of time.

Example:

| Print | Without Ironing | With Ironing |
|-------|----------------:|-------------:|
| Small badge | 1 h 20 min | 1 h 25 min |
| Large lid | 5 h | 5 h 40 min |
| Storage box | 9 h | 10 h |

The larger the top surface, the greater the impact on print time.

---

# Ironing Settings

Although terminology varies slightly between slicers, ironing generally allows control over:

- Ironing speed
- Ironing flow
- Line spacing
- Ironing pattern
- Iron only topmost surfaces

The default values supplied by modern slicers are usually well optimised.

Avoid making large adjustments unless you have a specific reason.

---

# Ironing Patterns

Some slicers allow different ironing patterns.

Common examples include:

- Parallel lines
- Zig-zag
- Concentric

Each distributes the small amount of molten filament differently.

For most users, the default pattern produces excellent results.

---

# Ironing in Bambu Studio

Bambu Studio provides an easy-to-use ironing feature.

Typical workflow:

1. Slice the model.
2. Enable Ironing.
3. Choose whether to iron all top surfaces or only the highest surface.
4. Preview the toolpath.
5. Print the model.

For most prints, the default ironing settings provide an excellent starting point.

---

# Combining Ironing with Other Features

Ironing complements several advanced techniques.

It works particularly well with:

- Adaptive Layer Height
- Seam Position
- Variable Layer Height

These features improve different aspects of print quality and can be used together for high-quality display models.

---

# Common Mistakes

Avoid:

- Using ironing to compensate for poor extrusion.
- Enabling ironing on every print.
- Expecting ironing to improve side walls.
- Making large changes to the default ironing settings.
- Forgetting to account for the additional print time.

---

# Best Practices

- Use ironing only where appearance matters.
- Leave default ironing settings unchanged until you understand their effect.
- Apply ironing to decorative models rather than hidden functional parts.
- Preview the sliced model before printing.
- Compare the finish with and without ironing to determine whether the additional print time is worthwhile.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Surface still rough | Poor top layers | Increase top solid layers before using ironing |
| Smearing | Temperature too high | Reduce nozzle temperature slightly if appropriate |
| Gaps remain | Insufficient ironing flow | Review ironing settings or extrusion calibration |
| Print time much longer | Large top surface | Consider disabling ironing if appearance is not critical |
| No visible improvement | Surface too small or uneven | Ironing is most effective on large flat areas |

---

# Summary

Ironing is a finishing technique that smooths the top surface of a print by making one additional low-flow pass across completed layers. It reduces visible extrusion lines, fills tiny gaps and produces a flatter, more polished appearance.

Although ironing increases print time, it is one of the simplest ways to improve the appearance of decorative models with large horizontal surfaces. For functional parts where appearance is less important, the additional time is often unnecessary.

---

## Review Questions

1. What is the purpose of ironing?
2. Which surfaces benefit most from ironing?
3. Why does ironing increase print time?
4. Can ironing improve vertical walls?
5. Why should ironing not be used to compensate for poor extrusion?

---

## Next Chapter

➡ Fuzzy Skin
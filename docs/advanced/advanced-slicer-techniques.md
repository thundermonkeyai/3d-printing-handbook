# Advanced Slicer Techniques

Modern slicers are far more than tools that convert a 3D model into G-code. They contain sophisticated algorithms capable of optimising print quality, reducing print time and improving reliability through hundreds of configurable settings.

While most users achieve excellent results using default profiles, understanding advanced slicer techniques allows you to solve unusual problems, optimise specific models and gain greater control over the printing process.

This chapter introduces advanced slicing strategies and explains when they should be used.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand the role of advanced slicer settings.
- Optimise models for different objectives.
- Use advanced slicing tools effectively.
- Recognise when default settings remain the best choice.
- Develop a systematic workflow for print optimisation.

---

# Start with the Default Profile

Modern slicers include highly refined profiles developed through extensive testing.

These profiles already optimise:

- Print quality.
- Speed.
- Cooling.
- Acceleration.
- Pressure management.
- Material behaviour.

For most prints, they provide excellent results.

Advanced adjustments should be made only when there is a clear objective.

---

# Optimise for One Goal

Before changing settings, decide what you want to improve.

Typical objectives include:

- Faster printing.
- Better surface finish.
- Greater strength.
- Lower material usage.
- Improved dimensional accuracy.

Trying to optimise every characteristic simultaneously usually produces poor results.

---

# Preview Everything

The sliced preview is one of the most valuable diagnostic tools available.

Review:

- Layer order.
- Supports.
- Walls.
- Infill.
- Seams.
- Colour changes.
- Print time.
- Filament usage.

Many problems can be identified before printing begins.

---

# Variable Settings

Modern slicers allow many settings to vary automatically throughout a print.

Examples include:

- Layer height.
- Print speed.
- Cooling.
- Wall order.
- Infill density.

Applying different settings to different regions often produces better results than using one setting everywhere.

---

# Modifiers

Modifier objects allow different slicer settings to be applied to specific regions of a model.

Examples include:

- Increased infill around screw holes.
- Extra walls near mounting points.
- Reduced speed for delicate features.
- Additional supports in selected areas.

This provides precise control without affecting the entire model.

---

# Per-Object Settings

When printing multiple objects together, many slicers allow each object to use different settings.

For example:

Object A

- PLA
- 0.20 mm
- 15% infill

Object B

- PETG
- 0.16 mm
- 35% infill

This is useful when different parts have different functional requirements.

---

# Adaptive Supports

Instead of manually placing supports everywhere, modern slicers can generate supports only where required.

Advantages include:

- Less material.
- Faster printing.
- Easier removal.
- Improved surface quality.

Always review automatically generated supports before printing.

---

# Support Blockers

Sometimes the slicer generates unnecessary supports.

Support blockers prevent supports from being created in selected regions.

Typical uses include:

- Decorative recesses.
- Easily bridged openings.
- Accessible overhangs.

Removing unnecessary supports reduces print time and simplifies post-processing.

---

# Support Enforcers

Conversely, support enforcers force supports into areas where the slicer would not normally generate them.

This is useful when:

- A delicate feature requires additional support.
- The automatic algorithm misses a critical region.
- Surface quality is more important than material usage.

---

# Paint-On Supports

Many modern slicers allow supports to be painted directly onto the model.

Advantages include:

- Precise placement.
- Minimal waste.
- Better surface quality.
- Improved control.

This is often faster than repeatedly adjusting support settings.

---

# Painting Colour Regions

For compatible multi-material systems, slicers allow colours to be painted directly onto the model.

Applications include:

- Eyes.
- Logos.
- Decorative accents.
- Labels.
- Text.

Always review the colour preview before slicing.

---

# Custom Seam Placement

Some slicers allow manual seam painting.

This makes it possible to:

- Hide seams.
- Move seams away from important surfaces.
- Produce cleaner cosmetic finishes.

It is especially useful for decorative models with prominent front faces.

---

# Modifier Meshes

A modifier mesh is a separate model used to apply different settings to part of another object.

Examples include:

- Higher infill around bolt holes.
- Stronger walls at hinges.
- Slower speeds for intricate details.

Modifier meshes provide much greater flexibility than applying one setting to the entire model.

---

# Print Order Optimisation

Modern slicers automatically optimise travel paths to reduce:

- Stringing.
- Print time.
- Unnecessary movements.

Advanced users should still review travel paths for:

- Excessive crossing of external surfaces.
- Long unsupported travels.
- Inefficient sequencing.

---

# Manual Support Design

Occasionally, the best support is one designed by the user.

Examples include:

- Custom support towers.
- Sacrificial structures.
- Integrated support geometry.

This is particularly useful for complex engineering models.

---

# Balancing Speed and Quality

Most advanced slicer settings involve compromise.

For example:

Increasing speed may:

- Reduce print time.
- Increase ringing.
- Reduce surface quality.

Increasing wall count may:

- Improve strength.
- Increase print time.
- Increase filament usage.

Always evaluate whether the trade-off is worthwhile.

---

# Record Successful Profiles

Whenever you achieve excellent results:

Record:

- Material.
- Nozzle.
- Layer height.
- Temperatures.
- Infill.
- Special settings.

Building a personal library of proven profiles saves considerable time on future projects.

---

# Advanced Techniques in Bambu Studio

Bambu Studio includes many advanced tools, including:

- Adaptive Layer Height.
- Modifier Objects.
- Paint-On Supports.
- Colour Painting.
- Manual Seam Placement.
- Variable Settings.
- Sequential Printing.

These features are powerful, but they are most effective when applied to solve a specific problem rather than used indiscriminately.

---

# Common Mistakes

Avoid:

- Changing many settings simultaneously.
- Ignoring the sliced preview.
- Assuming advanced settings always improve prints.
- Forgetting to save successful profiles.
- Optimising settings without first identifying the problem.

---

# Best Practices

- Begin with the default profile.
- Define a clear objective.
- Change one variable at a time.
- Inspect the sliced preview carefully.
- Test on small models before committing to long prints.
- Keep records of successful configurations.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Unexpected print behaviour | Too many settings changed | Return to the default profile and reintroduce changes individually |
| Excessive supports | Automatic support generation | Use support blockers or paint-on supports |
| Weak critical area | Uniform settings | Apply a modifier mesh with additional walls or infill |
| Visible seam | Poor automatic placement | Use manual seam positioning |
| Difficult optimisation | No clear objective | Decide what characteristic you are trying to improve before adjusting settings |

---

# Summary

Advanced slicer techniques provide powerful tools for optimising print quality, strength, speed and reliability. Rather than replacing well-tested default profiles, these techniques allow specific problems to be solved with targeted adjustments.

By working methodically, inspecting the sliced preview and changing one variable at a time, you can take full advantage of modern slicers while maintaining predictable, repeatable results.

---

## Review Questions

1. Why should default slicer profiles usually be the starting point?
2. What is the purpose of a modifier object?
3. When are support blockers useful?
4. Why should only one slicer setting be changed at a time?
5. Why is the sliced preview one of the most valuable tools in the printing workflow?

---

## Next Chapter

➡ Advanced Printing Workflow
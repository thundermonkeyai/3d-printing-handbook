# Reducing Supports

Support structures make many complex models printable, but they come at a cost. They increase print time, consume additional filament, leave surface marks and require post-processing to remove. While modern slicers generate supports automatically, experienced designers aim to minimise or eliminate them through thoughtful design.

Reducing support requirements not only improves print quality but also produces cleaner parts, reduces waste and shortens production time.

This chapter explores practical techniques for designing models that require little or no support material.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand why support material is used.
- Identify features that commonly require supports.
- Design models that minimise support generation.
- Choose between redesigning a model and using supports.
- Improve print quality while reducing material usage.

---

# Why Supports Exist

Support material provides temporary foundations for features that cannot be printed in mid-air.

Typical examples include:

- Large overhangs.
- Horizontal bridges that exceed the printer's capabilities.
- Internal cavities.
- Downward-facing surfaces.
- Complex organic shapes.

Once the print is complete, the supports are removed.

---

# The Cost of Supports

Although supports make difficult models printable, they introduce several disadvantages.

Supports increase:

- Print time.
- Filament consumption.
- Post-processing time.
- Surface imperfections.
- Risk of print failure.

Whenever possible, reducing support requirements should be considered before printing.

---

# Design Before You Slice

The slicer should not be the first solution.

Instead, ask:

- Can the part be rotated?
- Can the geometry be simplified?
- Can the model be divided into multiple components?
- Can overhangs be redesigned?
- Can self-supporting features be introduced?

Thoughtful design often removes the need for supports altogether.

---

# Optimise Print Orientation

Changing orientation is frequently the easiest way to reduce supports.

Example:

Poor orientation:

```
┌──────
│
│
```

Better orientation:

```
───────
│
│
```

A simple rotation may eliminate large unsupported areas without changing the model itself.

---

# Use Chamfers Instead of Flat Undersides

Instead of:

```
██████
     ██
```

Use:

```
██████
 █████
  ████
```

Chamfers transform unsupported horizontal surfaces into printable slopes.

---

# Replace Flat Ceilings with Arches

Flat ceilings often require support.

Example:

```
████████
        █
```

Instead:

```
   ███
 ██   ██
█       █
```

Arches naturally support themselves and often require no additional material.

---

# Design Split Components

Large or complex models often print more successfully as separate parts.

Advantages include:

- Better orientation.
- Less support.
- Improved surface finish.
- Easier maintenance.
- Faster reprints.

The components can later be joined using:

- Screws.
- Pins.
- Heat-set inserts.
- Magnets.
- Adhesive.
- Snap-fits.

---

# Avoid Deep Internal Cavities

Supports inside enclosed spaces may be impossible to remove.

Instead:

- Split the model.
- Add removable panels.
- Redesign the cavity.

Design for accessibility whenever internal supports may be generated.

---

# Use Self-Supporting Angles

Instead of vertical drops:

```
██████
     ██
```

Create angled transitions:

```
██████
 █████
  ████
```

Gradual transitions are significantly easier to print.

---

# Add Sacrificial Features

Occasionally it is beneficial to design temporary printable features.

Examples:

- Breakaway tabs.
- Small support ribs.
- Alignment towers.

Unlike automatically generated supports, these can often be removed cleanly with minimal surface damage.

---

# Consider Assembly

Sometimes printing a model in multiple parts produces a better final result than forcing a single-piece print.

Questions to ask:

- Will splitting improve print quality?
- Can hidden joints be used?
- Is maintenance important?
- Will assembly be straightforward?

Good assembly design often removes the need for extensive supports.

---

# Minimise Downward-Facing Surfaces

The underside of a supported surface rarely matches the quality of a top surface.

Whenever possible:

- Place cosmetic surfaces facing upwards.
- Hide unavoidable support marks on internal or hidden faces.

Designing around visible surfaces improves the final appearance.

---

# Think About the User

Reducing supports benefits not only the designer but also anyone printing the model.

Benefits include:

- Faster printing.
- Easier cleanup.
- Less waste.
- Better appearance.
- Greater reliability.

A support-friendly design is often considered a hallmark of a well-designed printable model.

---

# Use the Slicer Preview

The sliced preview reveals:

- Support locations.
- Contact points.
- Unsupported regions.
- Bridge lengths.

Inspect every model before printing.

If extensive supports appear unexpectedly, reconsider the design before starting the print.

---

# When Supports Are Appropriate

Supports should not be avoided at all costs.

They remain the best solution for:

- Organic sculptures.
- Miniatures.
- Highly complex geometry.
- Internal features that cannot be redesigned.
- Extremely steep overhangs.

The objective is to use supports only where they genuinely add value.

---

# Common Mistakes

Avoid:

- Accepting automatic supports without reviewing the design.
- Creating inaccessible internal supports.
- Splitting models unnecessarily.
- Ignoring print orientation.
- Placing cosmetic surfaces directly on supports.

---

# Best Practices

- Rotate the model before redesigning it.
- Replace flat overhangs with angled geometry.
- Split large models when appropriate.
- Design accessible assemblies.
- Use self-supporting features wherever practical.
- Inspect every sliced preview before printing.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Large amount of support generated | Poor orientation | Rotate the model or redesign overhangs |
| Rough underside | Support contact | Reorient the model or redesign the feature |
| Supports impossible to remove | Enclosed cavity | Split the model or redesign the enclosure |
| Long print time | Excessive supports | Reduce unsupported geometry and simplify the design |
| Visible support scars | Cosmetic surface supported | Reorient the part or move the support contact to a hidden face |

---

# Summary

Reducing support material is one of the most effective ways to improve print quality, shorten print times and minimise post-processing. By considering orientation, self-supporting geometry, model segmentation and thoughtful assembly, many designs can be printed with little or no support while producing cleaner and stronger results.

The next chapter focuses on designing parts for maximum mechanical strength, combining geometry, orientation and material selection to create durable functional components.

---

## Review Questions

1. Why should support reduction begin during the design stage rather than in the slicer?
2. How can changing print orientation reduce support requirements?
3. Why are split assemblies often preferable to heavily supported single-piece prints?
4. What are the disadvantages of excessive support material?
5. When are support structures still the best solution?

---

## Next Chapter

➡ Designing for Strength
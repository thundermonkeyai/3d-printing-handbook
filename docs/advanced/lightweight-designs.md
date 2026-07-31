# Lightweight Designs

One of the unique advantages of additive manufacturing is the ability to create parts that use material only where it is needed. Unlike traditional manufacturing methods, which often remove material from a solid block, FDM printing allows internal structures to be carefully optimised for strength, weight and print time.

A well-designed lightweight part can be significantly lighter than a solid equivalent while maintaining excellent structural performance. This reduces material consumption, shortens print times and lowers overall cost.

This chapter explains the principles of lightweight design and how to apply them effectively when preparing models for 3D printing.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand the principles of lightweight design.
- Reduce material usage without sacrificing functionality.
- Choose appropriate infill settings.
- Identify where material contributes most to strength.
- Optimise designs for efficient printing.

---

# Why Reduce Weight?

Reducing weight offers several advantages.

Benefits include:

- Lower filament usage.
- Shorter print times.
- Reduced cost.
- Lower moving mass.
- Easier handling.
- Reduced environmental impact.

For many functional parts, reducing unnecessary material has little effect on performance.

---

# Material Does Not Contribute Equally

A common misconception is that every gram of material contributes equally to strength.

In reality:

Material near the outside of a part contributes far more to bending resistance than material near the centre.

For this reason:

Increasing wall thickness is often more effective than increasing infill.

---

# Hollow Structures

A hollow tube is often nearly as stiff as a solid rod while using much less material.

Example:

```
Solid

██████

Hollow

█    █
█    █
██████
```

The material has been moved to the outer surface where it contributes most to structural rigidity.

This same principle applies to many printed parts.

---

# Wall Thickness

Wall thickness is usually the first setting to optimise.

Typical values:

| Walls | Typical Use |
|-------:|-------------|
| 2 | Decorative models |
| 3 | General-purpose prints |
| 4 | Functional lightweight parts |
| 5–6 | High-strength lightweight parts |

Increasing walls while maintaining moderate infill often provides the best strength-to-weight ratio.

---

# Infill Percentage

Higher infill does not always improve performance.

Typical guidelines:

| Infill | Typical Use |
|--------:|-------------|
| 5–10% | Display models |
| 10–20% | Lightweight decorative objects |
| 20–30% | General functional parts |
| 30–40% | Heavy-duty applications |
| 100% | Rarely required |

Many parts perform exceptionally well with only 15–25% infill.

---

# Infill Patterns

Different infill patterns distribute loads differently.

Common choices include:

- Gyroid
- Cubic
- Grid
- Triangles
- Honeycomb

For lightweight functional parts:

**Gyroid** is widely regarded as one of the best options because it provides:

- Excellent strength.
- Uniform support.
- Smooth load distribution.
- Efficient material usage.

---

# Structural Geometry

The shape of a part often contributes more to strength than additional material.

Examples of efficient geometry include:

- Ribs.
- Gussets.
- Curved surfaces.
- Box sections.
- Tubes.
- Arches.

These increase rigidity without significantly increasing weight.

---

# Ribs

Instead of making an entire wall thicker:

```
██████
```

Add reinforcing ribs:

```
██████
  ██
  ██
```

Ribs increase stiffness while using very little additional material.

---

# Gussets

A gusset reinforces a corner.

Without gusset:

```
│
│
└──
```

With gusset:

```
│\
│ \
└──\
```

The load is distributed more effectively.

Gussets are common in brackets and structural components.

---

# Fillets

Sharp corners concentrate stress.

Rounded corners:

- Reduce stress concentrations.
- Improve durability.
- Increase fatigue resistance.

Adding generous fillets often improves strength without increasing material usage significantly.

---

# Internal Cavities

Many parts contain solid regions that contribute little to performance.

Replacing these with controlled internal cavities reduces:

- Weight.
- Print time.
- Material cost.

Modern slicers achieve this automatically through infill.

---

# Top and Bottom Layers

Reducing infill too aggressively without sufficient top layers may produce poor surface quality.

Always ensure enough top layers exist to bridge the internal structure successfully.

Typical values:

- 4–6 top layers.
- 4–6 bottom layers.

---

# Material Selection

Some materials provide higher strength at lower weight.

Examples include:

| Material | Characteristics |
|----------|-----------------|
| PLA | Stiff but relatively brittle |
| PETG | Tough and durable |
| Nylon | Excellent strength-to-weight ratio |
| Carbon Fibre Composites | High stiffness with reduced weight |
| Polycarbonate | Strong engineering material |

Material selection should reflect the application's requirements.

---

# Print Orientation

Proper orientation reduces the amount of material required.

For example:

A bracket printed in its strongest orientation may require:

- Less infill.
- Fewer walls.
- Fewer supports.

Optimising orientation before adjusting slicer settings is usually worthwhile.

---

# Supports

Support material adds weight, time and waste.

Reduce supports by:

- Reorienting the model.
- Splitting complex models.
- Adding chamfers where appropriate.

Lightweight design includes minimising temporary material as well as permanent material.

---

# Lightweight Designs in Bambu Studio

When preparing a lightweight part:

1. Choose an appropriate wall count.
2. Select a structural infill pattern.
3. Reduce infill where practical.
4. Check top layer coverage.
5. Review supports.
6. Inspect the sliced preview.
7. Print and test the part.

Avoid making large reductions without evaluating the effect on performance.

---

# Common Mistakes

Avoid:

- Assuming 100% infill is always better.
- Ignoring wall thickness.
- Using decorative infill patterns for structural parts.
- Removing too much material without testing.
- Forgetting that geometry often matters more than material quantity.

---

# Best Practices

- Increase walls before increasing infill.
- Use Gyroid or another structural infill pattern.
- Add ribs and gussets during the design stage.
- Use generous fillets.
- Remove unnecessary material while preserving load paths.
- Test lightweight designs before production.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Part bends too easily | Walls too thin | Increase wall count |
| Top surface sags | Infill too sparse | Increase infill slightly or add more top layers |
| Corners cracked | Stress concentration | Add fillets or gussets |
| Print heavier than expected | Excessive infill | Reduce infill percentage and review geometry |
| Part failed under load | Material removed from critical area | Reinforce load-bearing regions with ribs or thicker walls |

---

# Summary

Lightweight design is about placing material where it contributes most to strength while eliminating unnecessary mass. Proper wall thickness, efficient infill, structural reinforcement and thoughtful geometry often produce stronger and lighter parts than simply increasing infill.

By understanding how printed parts carry loads, it is possible to create efficient designs that print faster, use less material and still perform exceptionally well.

---

## Review Questions

1. Why does material near the outside of a part contribute more to strength?
2. Why are ribs and gussets more efficient than simply making a part solid?
3. Why is Gyroid infill commonly recommended for lightweight functional parts?
4. Why should wall count often be increased before infill?
5. What is the primary objective of lightweight design?

---

## Next Chapter

➡ Advanced Slicer Techniques
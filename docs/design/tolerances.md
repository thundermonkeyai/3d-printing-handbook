# Tolerances

No 3D printer is perfectly accurate. Even a well-calibrated printer produces small dimensional variations caused by material shrinkage, extrusion width, cooling behaviour and mechanical tolerances. Designing parts with appropriate clearances is therefore essential if components are expected to fit together after printing.

Understanding tolerances allows you to create assemblies that fit reliably without excessive sanding, filing or repeated reprinting.

This chapter explains the principles of dimensional tolerancing for FDM printing and provides practical design guidelines.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand the difference between dimensions and tolerances.
- Design parts with appropriate clearances.
- Create assemblies that fit together reliably.
- Understand how material affects dimensional accuracy.
- Test and refine tolerances for your own printer.

---

# What is a Tolerance?

A **dimension** specifies the intended size of a feature.

Example:

```
Hole diameter = 10.00 mm
```

A **tolerance** specifies how much variation is acceptable.

Example:

```
10.00 ± 0.10 mm
```

In practice, FDM printers rarely produce perfectly exact dimensions, so designs should always allow for manufacturing variation.

---

# Why Tolerances Matter

Imagine designing:

- A lid that fits onto a box.
- A peg that inserts into a hole.
- A drawer that slides in a frame.
- Two printed parts that bolt together.

If both components are designed to exactly the same size, they are unlikely to fit without force.

Providing appropriate clearance allows the parts to assemble easily despite normal printing variation.

---

# Sources of Dimensional Error

Several factors affect printed dimensions:

- Extrusion width.
- Material shrinkage.
- Cooling behaviour.
- Layer squish.
- Belt tension.
- Mechanical backlash.
- Printer calibration.
- Environmental conditions.

These effects are usually small but become significant when designing mating components.

---

# Internal vs External Dimensions

External dimensions often print slightly larger than expected due to the width of the extruded filament.

Internal features such as holes often print slightly smaller.

Example:

```
Designed Hole

10.00 mm

Printed Hole

≈9.8–9.9 mm
```

This is a normal characteristic of FDM printing and should be considered during design.

---

# General Clearance Guidelines

The following values provide useful starting points for a well-calibrated printer using a 0.4 mm nozzle.

| Application | Recommended Clearance |
|-------------|----------------------:|
| Tight friction fit | 0.10–0.20 mm |
| General sliding fit | 0.20–0.30 mm |
| Loose sliding fit | 0.30–0.50 mm |
| Snap-fit components | Application dependent |
| Decorative assemblies | 0.20–0.30 mm |

These values should always be validated with test prints.

---

# Press Fits

Press-fit components rely on slight interference.

Examples include:

- Bearings.
- Bushings.
- Magnets.
- Dowels.

Design carefully.

Too little interference:

- Component becomes loose.

Too much interference:

- Part may crack during assembly.

Always prototype press-fit features before committing to a final design.

---

# Sliding Fits

Sliding mechanisms require additional clearance.

Examples include:

- Drawers.
- Rails.
- Covers.
- Adjustable mechanisms.

Insufficient clearance often causes:

- Binding.
- Excessive friction.
- Surface damage.

---

# Rotating Parts

Pins, hinges and rotating joints require additional clearance around moving surfaces.

Too little clearance may cause the parts to fuse together during printing.

Too much clearance may produce unwanted movement or wobble.

The optimal value depends on:

- Layer height.
- Material.
- Print orientation.
- Required precision.

---

# Holes

Circular holes often print slightly undersized.

Possible solutions include:

- Increasing the designed diameter slightly.
- Reaming after printing.
- Drilling to final size.
- Using printed test pieces to determine the required compensation.

Critical holes should always be verified before production.

---

# Shafts

Printed shafts frequently print slightly oversized.

Test fits are recommended when precise mating is required.

Minor dimensional adjustments in CAD are generally preferable to excessive post-processing.

---

# Threads

Printed threads require larger clearances than machined threads.

Fine threads often perform poorly.

For repeated assembly:

- Use coarse threads where practical.
- Consider heat-set inserts.
- Use standard fasteners.

Thread design is covered in detail in a later chapter.

---

# Material Differences

Different materials shrink differently as they cool.

General observations:

| Material | Typical Behaviour |
|----------|-------------------|
| PLA | Excellent dimensional stability |
| PETG | Slightly more flexible, generally accurate |
| ABS | Greater shrinkage |
| ASA | Similar to ABS |
| Nylon | Significant shrinkage and moisture effects |
| TPU | Flexible, dimensions affected by compression |

Material selection may require tolerance adjustments.

---

# Printer Calibration

Accurate calibration improves consistency but does not eliminate the need for tolerances.

Important calibration procedures include:

- Flow calibration.
- Extrusion multiplier.
- Belt tension.
- X/Y dimensional accuracy.
- Temperature optimisation.

Even perfectly calibrated printers require appropriate design clearances.

---

# Test Pieces

Rather than repeatedly printing an entire assembly, print a small tolerance test.

Example:

```
0.10 mm

0.20 mm

0.30 mm

0.40 mm
```

Determine which clearance produces the desired fit.

Use this value for future designs on the same printer.

---

# Designing Assemblies

When designing assemblies:

Consider:

- Assembly order.
- Fastener access.
- Tool access.
- Replacement of damaged components.
- Future maintenance.

Good tolerancing improves both assembly and long-term usability.

---

# Design for Post-Processing

Some features are intentionally left slightly undersized.

Examples include:

- Drill holes.
- Bearing seats.
- Precision shafts.

Final machining after printing often produces the highest accuracy.

---

# Avoid Excessive Precision

Not every design requires engineering tolerances.

Decorative models rarely benefit from extremely tight dimensional control.

Design tolerances according to the application's requirements rather than pursuing unnecessary precision.

---

# Common Mistakes

Avoid:

- Designing mating parts with zero clearance.
- Assuming holes print at their designed size.
- Ignoring material shrinkage.
- Using very tight tolerances without testing.
- Forgetting that different materials behave differently.

---

# Best Practices

- Design with realistic clearances.
- Print tolerance test pieces.
- Prototype important assemblies.
- Account for internal and external dimensional differences.
- Ream or drill critical holes where necessary.
- Keep records of successful tolerances for your printer and materials.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Parts will not fit together | Clearance too small | Increase design clearance and reprint the mating feature |
| Assembly is loose | Excessive clearance | Reduce the designed gap slightly |
| Hole too small | Normal FDM behaviour | Increase hole size in CAD or finish with a drill or reamer |
| Sliding mechanism binds | Insufficient tolerance | Increase clearance and check for elephant's foot or warping |
| Press-fit cracked the part | Too much interference | Reduce interference or redesign the joint |

---

# Summary

Tolerances are an essential aspect of designing functional FDM prints. Because no printer produces perfectly exact dimensions, appropriate clearances must be designed into every assembly. Understanding how materials, printer calibration and manufacturing behaviour influence dimensions allows you to create components that fit together reliably while minimising post-processing.

Developing and recording tolerance values for your own printer is one of the most valuable investments you can make as a designer.

---

## Review Questions

1. What is the difference between a dimension and a tolerance?
2. Why do holes often print smaller than their designed size?
3. Why should mating parts never be designed with zero clearance?
4. How can tolerance test pieces improve future designs?
5. Why do different materials require different tolerance considerations?

---

## Next Chapter

➡ Holes and Fasteners
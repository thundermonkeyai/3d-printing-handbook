# Splitting Large Models

Not every model can—or should—be printed as a single piece. Even if a model fits within the printer's build volume, dividing it into multiple components often results in higher print quality, improved strength, reduced support material and easier post-processing.

Professional designers routinely split large assemblies into smaller, purpose-built components that are assembled after printing. This approach provides greater control over print orientation, simplifies maintenance and allows damaged sections to be replaced individually.

This chapter explains when and how to split models for FDM printing while maintaining strength, accuracy and ease of assembly.

---

# Learning Objectives

After completing this chapter you should be able to:

- Identify when a model should be split.
- Choose suitable locations for parting lines.
- Design alignment features.
- Select appropriate joining methods.
- Improve print quality by printing components separately.
- Produce assemblies that are easy to assemble and maintain.

---

# Why Split a Model?

Splitting a model can solve several problems simultaneously.

Benefits include:

- Printing models larger than the build volume.
- Reducing support material.
- Improving surface quality.
- Optimising print orientation.
- Simplifying post-processing.
- Making damaged sections replaceable.
- Reducing print failure risk.

Rather than viewing model splitting as a compromise, consider it another design tool.

---

# Build Volume Limitations

Every printer has a maximum printable volume.

Example:

```
┌──────────────┐
│              │
│   Printer    │
│ Build Area   │
│              │
└──────────────┘
```

If a model exceeds these dimensions, it must be divided into printable sections.

---

# Print Quality Improvements

Even when a model fits the printer, splitting it may improve:

- Surface finish.
- Dimensional accuracy.
- Strength.
- Reliability.

Each section can then be oriented independently for the best possible result.

---

# Optimise Print Orientation

Different parts of an assembly may have different optimal orientations.

For example:

- A base prints best flat.
- A bracket prints best vertically.
- A decorative panel prints face-up.

Printing each component separately allows every part to be optimised.

---

# Reduce Supports

A single-piece model may require significant support material.

By separating it into logical components, each part may print entirely support-free.

Example:

Instead of:

```
┌─────────┐
│         │
└────┐    │
     │    │
```

Split into:

```
┌─────┐

┌─────┐
```

Each component becomes easier to print.

---

# Choosing the Split Location

Select parting lines that:

- Are structurally sensible.
- Are easy to assemble.
- Hide the seam where possible.
- Avoid cosmetic surfaces.
- Allow good print orientation.

Poor split locations often weaken the finished assembly.

---

# Hide the Seam

Whenever practical, place seams:

- On the rear.
- Underneath the model.
- Along natural panel lines.
- Inside recessed areas.

Hidden joints improve the overall appearance.

---

# Flat Joining Surfaces

Flat mating surfaces are the simplest to design.

Example:

```
██████

██████
```

Advantages:

- Easy to print.
- Easy to align.
- Large bonding area.

These are ideal for adhesive joints.

---

# Alignment Pins

Pins help position components accurately during assembly.

Example:

```
Part A

●

Part B

○
```

Benefits include:

- Improved alignment.
- Easier assembly.
- Stronger joints.
- Reduced movement during gluing.

Printed pins are suitable for many applications, while metal dowels provide greater precision and durability.

---

# Keyed Joints

A keyed joint prevents incorrect orientation during assembly.

Example:

```
□
```

Only the correct matching part will fit.

Keyed joints are especially useful for:

- Symmetrical parts.
- Complex assemblies.
- Modular systems.

---

# Tongue and Groove

Tongue-and-groove joints improve both alignment and strength.

Example:

```
┌─┐
│ │

└─┘
```

Advantages:

- Self-aligning.
- Increased bonding area.
- Improved shear resistance.

These joints are commonly used in larger structural assemblies.

---

# Puzzle Joints

Puzzle-style joints interlock mechanically.

Advantages:

- Large contact area.
- Excellent alignment.
- High resistance to shear forces.

They are particularly useful for decorative models and display pieces.

---

# Fastener-Based Assembly

Instead of relying solely on adhesives, components may be joined using:

- Screws.
- Heat-set inserts.
- Captive nuts.
- Bolts.
- Magnets.

Mechanical fasteners simplify maintenance and allow the assembly to be disassembled if required.

---

# Adhesive Assembly

Many printed components are permanently bonded.

Common adhesives include:

- Cyanoacrylate (CA).
- Epoxy.
- Polyurethane adhesive.

Provide sufficient flat bonding surfaces to maximise joint strength.

---

# Reinforcing the Joint

Large assemblies benefit from reinforcement.

Possible methods include:

- Internal ribs.
- Alignment pins.
- Dovetails.
- Tongue-and-groove features.
- Screws.

Avoid relying on a simple butt joint for heavily loaded components.

---

# Allow Assembly Clearance

Mating components should include appropriate tolerances.

Insufficient clearance makes assembly difficult.

Excessive clearance results in:

- Misalignment.
- Weak joints.
- Visible gaps.

Prototype important joints before committing to a large print.

---

# Think About Maintenance

Ask yourself:

- Can a damaged section be replaced?
- Can electronics be accessed?
- Can wear components be removed?

Designing assemblies with maintenance in mind increases their long-term usefulness.

---

# Large Decorative Models

Display pieces are excellent candidates for splitting.

Benefits include:

- Easier painting.
- Reduced print failures.
- Smaller individual prints.
- Simplified transport.

Seams can often be hidden along natural sculptural features.

---

# Functional Assemblies

Mechanical assemblies should prioritise:

- Strength.
- Alignment.
- Ease of maintenance.
- Reliable fastening.

Appearance is often secondary to performance.

---

# Prototype the Joint

Before printing an entire model, print only the joining mechanism.

Verify:

- Fit.
- Alignment.
- Assembly force.
- Strength.
- Appearance.

Testing a small joint can prevent wasting many hours of printing.

---

# Common Mistakes

Avoid:

- Splitting the model unnecessarily.
- Placing seams on highly visible surfaces.
- Forgetting alignment features.
- Using weak butt joints for structural parts.
- Ignoring assembly tolerances.

---

# Best Practices

- Split models where it improves printability.
- Optimise each component's print orientation.
- Include alignment features.
- Reinforce structural joints.
- Hide seams whenever possible.
- Prototype complex joining mechanisms.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Parts do not align | No alignment features | Add pins, keys or tongue-and-groove joints |
| Visible seam | Poor split location | Move the seam to a less visible area |
| Joint broke | Insufficient bonding area | Increase the contact surface or reinforce the joint |
| Difficult assembly | Clearance too small | Increase tolerances slightly |
| Assembly weak under load | Butt joint only | Add mechanical reinforcement or fasteners |

---

# Summary

Splitting large models is a powerful design technique that extends far beyond overcoming build volume limitations. By dividing assemblies into logical components, you can improve print quality, reduce support material, optimise orientation and create products that are easier to assemble, maintain and repair. Well-designed joints, alignment features and fastening methods ensure that multi-part assemblies are both strong and visually seamless.

The next chapter explores **Living Hinges**, a specialised design technique that uses the flexibility of printed plastic to create integral hinges without separate hardware.

---

## Review Questions

1. Why might a model be split even if it fits within the printer's build volume?
2. What are the advantages of printing different components in different orientations?
3. Why are alignment features important in multi-part assemblies?
4. What are the advantages of tongue-and-groove joints over simple butt joints?
5. Why should joining mechanisms be prototyped before printing an entire assembly?

---

## Next Chapter

➡ Living Hinges
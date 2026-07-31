# Threads

Threads are one of the most common methods of joining mechanical components. They allow parts to be assembled, disassembled and adjusted while providing strong, reliable fastening.

FDM printers can produce functional threads directly in plastic, but printed threads behave very differently from machined metal threads. They are generally weaker, less dimensionally accurate and more susceptible to wear. Understanding when to use printed threads—and when to use alternative fastening methods—is essential for designing reliable printed assemblies.

This chapter explains how to design, print and use threaded features in FDM printed parts.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand how printed threads differ from machined threads.
- Design printable threads.
- Select suitable thread sizes.
- Understand the limitations of printed threads.
- Choose alternative fastening methods where appropriate.
- Improve the durability of threaded assemblies.

---

# What is a Thread?

A thread is a continuous helical ridge that converts rotational movement into linear movement.

Examples include:

- Machine screws.
- Bottle caps.
- Jar lids.
- Pipe fittings.
- Lead screws.
- Adjustable mechanisms.

Threads provide:

- Secure fastening.
- Precise positioning.
- Repeatable assembly.
- Easy disassembly.

---

# Can FDM Printers Print Threads?

Yes.

Modern FDM printers can produce surprisingly functional threads, especially with well-calibrated printers and appropriate design.

However, printed threads are generally:

- Less accurate.
- More fragile.
- More prone to wear.
- Less tolerant of repeated use.

Printed threads are excellent for many hobby and prototype applications but should not always replace metal hardware.

---

# Internal and External Threads

There are two basic thread types.

External thread:

```
========
\\\\\\\\
========
```

Internal thread:

```
////////
========
////////
```

Most printed assemblies use an external thread on one component and an internal thread on another.

---

# Coarse vs Fine Threads

Coarse threads have:

- Larger pitch.
- Deeper thread profile.
- Greater strength.
- Better printability.

Fine threads have:

- Smaller pitch.
- Higher precision.
- More difficult printing.
- Greater risk of failure.

For FDM printing, coarse threads are almost always preferred.

---

# Thread Orientation

Thread orientation significantly affects print quality.

Vertical threads generally produce:

- Better layer definition.
- More consistent geometry.
- Improved strength.

Horizontal threads may suffer from:

- Sagging.
- Layer distortion.
- Reduced accuracy.

Whenever possible, orient threaded features vertically.

---

# Thread Size

Very small threads are difficult to print accurately.

As a general guideline:

| Thread Size | Suitability |
|-------------|-------------|
| M2 | Difficult |
| M3 | Possible with careful calibration |
| M4 | Good |
| M5–M6 | Very good |
| M8 and larger | Excellent |

Larger threads are more forgiving and generally perform better in printed plastic.

---

# Thread Clearance

Printed threads require slightly greater clearance than machined threads.

Insufficient clearance may result in:

- Binding.
- Difficult assembly.
- Thread damage.

Excessive clearance produces:

- Loose engagement.
- Reduced strength.
- Increased wobble.

Prototype important threaded components before production.

---

# Thread Engagement

The amount of thread engagement influences joint strength.

Very short engagement:

```
██
██
```

Longer engagement:

```
██████
██████
```

Longer engagement distributes the load over more threads and generally produces a stronger connection.

---

# Layer Adhesion

Threads experience significant forces during tightening.

Poor layer adhesion may cause:

- Delamination.
- Thread stripping.
- Cracking.

Use suitable print temperatures and appropriate materials to maximise layer strength.

---

# Material Selection

Different materials perform differently.

| Material | Suitability |
|----------|-------------|
| PLA | Good for light-duty threads |
| PETG | Excellent general-purpose choice |
| ABS | Very good |
| ASA | Very good |
| Nylon | Outstanding wear resistance |
| TPU | Generally unsuitable for threaded fastening |

PETG and Nylon provide excellent durability for printed threads.

---

# Printed Bottle Threads

Bottle caps and containers are ideal applications for printed threads.

Advantages include:

- Large thread pitch.
- Low mechanical loads.
- Easy printing.

Always verify compatibility with the intended bottle standard.

---

# Large Functional Threads

Large printed threads work particularly well for:

- Camera mounts.
- Storage containers.
- Dust collection fittings.
- Pipe adapters.
- Adjustable fixtures.

Their larger geometry makes them both stronger and easier to print.

---

# Heat-Set Inserts

For repeated assembly, printed threads are often inferior to threaded inserts.

Advantages:

- Metal threads.
- Excellent durability.
- High pull-out strength.
- Repeatable assembly.

Heat-set inserts are usually the preferred solution for functional engineering parts.

---

# Captive Nuts

Captive nuts provide another excellent alternative.

Benefits include:

- Standard hardware.
- High strength.
- Easy replacement.
- Low cost.

Many professional printed designs use captive nuts instead of printed internal threads.

---

# Threaded Inserts vs Printed Threads

| Printed Threads | Heat-Set Inserts |
|-----------------|------------------|
| Easy to design | Requires additional hardware |
| Fully printable | Stronger |
| Lower cost | More durable |
| Limited wear resistance | Suitable for repeated assembly |

Choose the method that best matches the application's requirements.

---

# Avoid Overtightening

Plastic threads can strip easily.

Tighten only until:

- Components are secure.
- The joint no longer moves.

Additional force rarely improves strength and often damages the threads.

---

# Test Before Production

Print a small sample before committing to a complete assembly.

Check:

- Ease of engagement.
- Smooth rotation.
- Fit.
- Strength.
- Wear after repeated use.

Testing saves considerable time and filament.

---

# Common Mistakes

Avoid:

- Printing extremely fine threads.
- Using printed threads for highly stressed joints.
- Overtightening plastic threads.
- Printing threads horizontally where avoidable.
- Assuming printed threads behave like metal threads.

---

# Best Practices

- Use coarse thread profiles.
- Print threaded features vertically where possible.
- Choose PETG or Nylon for durable threaded parts.
- Use heat-set inserts for repeated assembly.
- Prototype important threaded features.
- Avoid unnecessary tightening.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Threads difficult to engage | Insufficient clearance | Increase thread clearance slightly or clean the threads |
| Thread stripped | Overtightening | Increase engagement length or use a heat-set insert |
| Rough thread surface | Poor print orientation | Print the thread vertically where possible |
| Thread cracked | Weak layer adhesion | Increase print temperature or change orientation |
| Joint wore out quickly | Printed plastic unsuitable | Replace with a threaded insert or captive nut |

---

# Summary

Printed threads are a valuable feature of FDM printing and work exceptionally well for many low- and medium-load applications. However, they should be designed with realistic expectations regarding strength and wear. Coarse thread profiles, appropriate materials and correct print orientation significantly improve reliability, while heat-set inserts and captive nuts remain the preferred choice for heavily used or serviceable assemblies.

The next chapter explores designing for overhangs, including techniques for reducing support material and improving printability through better geometry.

---

## Review Questions

1. Why are coarse threads generally preferred for FDM printing?
2. Why should threaded features be printed vertically whenever possible?
3. What are the advantages of heat-set inserts over printed threads?
4. Why do printed threads require greater clearance than machined threads?
5. When are printed threads an appropriate design choice?

---

## Next Chapter

➡ Overhang-Aware Design
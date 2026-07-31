# High-Strength Parts

One of the greatest advantages of 3D printing is the ability to produce functional components for real-world use. However, printing a strong part requires far more than simply increasing the infill percentage.

The strength of an FDM print is influenced by many factors, including print orientation, wall thickness, material selection, layer adhesion and part geometry. Understanding how these factors interact allows you to produce parts that are significantly stronger without unnecessarily increasing print time or material usage.

This chapter explains the principles of designing and printing strong FDM parts.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand what determines the strength of an FDM print.
- Identify the most important slicer settings for strength.
- Choose suitable materials for functional parts.
- Optimise print orientation for mechanical loads.
- Design stronger printed components.

---

# Understanding FDM Strength

Unlike injection moulded parts, FDM prints are built layer by layer.

This means strength is **anisotropic**, meaning it varies depending on the direction of the applied force.

A printed part is generally:

- Strongest within a layer.
- Weakest between layers.

Understanding this behaviour is essential when designing functional components.

---

# Layer Adhesion

Each layer bonds to the layer beneath it while still warm.

Poor bonding leads to:

- Cracking
- Delamination
- Reduced impact resistance

Good layer adhesion depends on:

- Correct nozzle temperature
- Dry filament
- Appropriate cooling
- Correct print speed

Strong layer bonding is often more important than increasing infill.

---

# Print Orientation

Print orientation is usually the single most important factor affecting strength.

Consider a simple bracket.

### Poor Orientation

```
Force

↓

══════
══════
══════
```

The load attempts to separate the layers.

---

### Better Orientation

```
══════▶ Force
══════
══════
```

The load acts within the layers, where the material is strongest.

Whenever possible, orient the model so that the primary forces act parallel to the printed layers rather than across them.

---

# Wall Count

Increasing the number of walls (perimeters) is one of the most effective ways to strengthen a part.

For many functional prints:

Increasing walls provides more benefit than increasing infill.

Typical values:

| Walls | Typical Use |
|-------:|-------------|
| 2 | Decorative models |
| 3 | General-purpose prints |
| 4–6 | Functional parts |
| 6+ | Heavy-duty components |

Thick outer walls resist bending and impact more effectively than additional internal infill.

---

# Top and Bottom Layers

Increasing top and bottom layers improves:

- Rigidity
- Surface strength
- Resistance to crushing

This is particularly useful for:

- Covers
- Lids
- Mounting plates

---

# Infill Percentage

A common misconception is that maximum infill produces the strongest part.

In reality:

| Infill | Typical Use |
|--------:|-------------|
| 10–20% | Decorative models |
| 20–35% | General functional parts |
| 35–50% | Heavy-duty components |
| 100% | Rarely required |

Beyond approximately 50%, additional material often produces diminishing returns while significantly increasing print time.

---

# Infill Pattern

The infill pattern also affects strength.

Common patterns include:

- Gyroid
- Cubic
- Grid
- Triangles

For most functional prints:

**Gyroid** offers an excellent balance of strength, isotropic support and efficient material use.

---

# Material Selection

Material choice has a major influence on part performance.

| Material | Characteristics |
|----------|-----------------|
| PLA | Rigid, easy to print, brittle under impact |
| PETG | Tough, durable and slightly flexible |
| ABS | Strong, impact resistant and heat resistant |
| ASA | Similar to ABS with improved UV resistance |
| Nylon | Extremely strong and wear resistant, but difficult to print |
| Polycarbonate | Very strong and heat resistant, requires advanced printing conditions |

Select the material based on the intended application rather than simply choosing the strongest available filament.

---

# Layer Height

Moderate layer heights often provide the best balance between strength and print quality.

Very thin layers improve appearance but do not necessarily produce stronger parts.

Typical functional values include:

- 0.20 mm
- 0.24 mm
- 0.28 mm

Always remain within the nozzle manufacturer's recommended range.

---

# Nozzle Temperature

Printing at the correct temperature promotes better bonding between layers.

Temperatures that are too low may produce:

- Weak layers
- Poor adhesion
- Brittle parts

Temperatures that are too high may cause:

- Excessive stringing
- Poor dimensional accuracy
- Surface defects

Use the filament manufacturer's recommended temperature range as your starting point.

---

# Cooling

For many engineering materials:

Less cooling often improves layer adhesion.

Excessive cooling can reduce interlayer bonding.

PLA generally benefits from higher cooling, while materials such as ABS, ASA and Nylon often require reduced cooling to maximise strength.

---

# Avoid Sharp Corners

Sharp internal corners concentrate stress.

Example:

```
┌┐
││
└┘
```

A rounded corner distributes stress more evenly.

Whenever possible, use generous fillets instead of sharp internal corners.

---

# Increase Contact Area

Stronger joints are created by increasing the contact area between components.

Instead of:

```
│
│
```

Use:

```
██
██
```

Larger bonded areas reduce stress concentration.

---

# Fasteners

When screws are required:

Consider:

- Heat-set inserts
- Threaded inserts
- Captive nuts

These produce stronger and more durable threaded connections than printed threads alone.

---

# Reinforcing Designs

Strength can often be increased through geometry rather than additional material.

Examples include:

- Ribs
- Gussets
- Fillets
- Curved transitions
- Box sections

These design features improve stiffness while adding relatively little material.

---

# Testing Functional Parts

Before relying on a printed component:

- Inspect for defects.
- Test under realistic loads.
- Gradually increase applied force.
- Replace damaged parts immediately.

Printed components should never be assumed to match the strength of machined or injection-moulded equivalents without appropriate testing.

---

# High-Strength Printing in Bambu Studio

When preparing a functional part:

1. Choose a suitable engineering material.
2. Orient the model for the expected load.
3. Increase wall count.
4. Select an appropriate infill pattern.
5. Choose a moderate infill percentage.
6. Review the sliced preview.
7. Print a test before full-scale production.

---

# Common Mistakes

Avoid:

- Assuming 100% infill produces the strongest part.
- Ignoring print orientation.
- Using decorative settings for functional parts.
- Printing with wet engineering filament.
- Expecting brittle materials to perform like tough engineering plastics.

---

# Best Practices

- Optimise orientation before changing slicer settings.
- Increase walls before increasing infill.
- Use Gyroid or another suitable structural infill.
- Select the material based on the application.
- Add fillets and ribs during the design stage.
- Test functional parts before relying on them.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Layers split apart | Poor layer adhesion | Increase nozzle temperature within the recommended range or reduce cooling where appropriate |
| Part snapped under load | Poor orientation | Reorient the model so forces act within the layers |
| Walls cracked | Too few perimeters | Increase wall count |
| Part too flexible | Low infill or unsuitable material | Increase wall thickness or choose a stiffer material |
| Threads failed | Printed threads too weak | Use heat-set inserts or captive nuts |

---

# Summary

Strong FDM parts result from thoughtful design rather than excessive material usage. Print orientation, wall count, layer adhesion and material selection have a far greater influence on mechanical performance than simply increasing infill.

By designing for the strengths and limitations of layer-based manufacturing, it is possible to produce durable functional components while keeping print times and material usage efficient.

---

## Review Questions

1. Why are FDM prints considered anisotropic?
2. Why is print orientation usually the most important factor affecting strength?
3. Why are additional walls often more effective than higher infill?
4. What design features help reduce stress concentrations?
5. Why should functional printed parts always be tested before use?

---

## Next Chapter

➡ Lightweight Designs
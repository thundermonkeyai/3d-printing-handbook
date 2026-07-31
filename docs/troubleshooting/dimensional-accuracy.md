# Dimensional Accuracy

Dimensional accuracy describes how closely a printed object matches the dimensions of the original CAD model. For decorative prints, small inaccuracies may go unnoticed, but for functional parts—even a difference of 0.2 mm can prevent components from fitting together correctly.

Good dimensional accuracy depends on far more than simply calibrating the printer. Material shrinkage, slicer settings, first-layer calibration and even print orientation all influence the final size of a printed object.

This chapter explains how to diagnose dimensional inaccuracies and improve the precision of your prints.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand what dimensional accuracy means.
- Measure printed parts correctly.
- Recognise common dimensional errors.
- Identify the causes of inaccurate prints.
- Improve accuracy using systematic calibration.

---

# What is Dimensional Accuracy?

Dimensional accuracy is the difference between:

- The intended dimensions in the CAD model.
- The actual dimensions of the printed object.

For example:

CAD Model:

```
20.00 mm cube
```

Printed Result:

```
20.08 mm
```

The dimensional error is:

```
+0.08 mm
```

Small deviations are normal in FDM printing.

---

# Accuracy vs Precision

These terms are often confused.

## Accuracy

How close the printed part is to the intended size.

Example:

Target:

20.00 mm

Printed:

20.01 mm

This is highly accurate.

---

## Precision

How consistently the printer produces the same result.

Example:

Five cubes measure:

- 20.08
- 20.08
- 20.09
- 20.08
- 20.08

These are very consistent (precise), even if slightly oversized.

A printer should ideally be both accurate and precise.

---

# Typical Symptoms

Poor dimensional accuracy may result in:

- Tight-fitting parts
- Loose assemblies
- Holes printing too small
- Pegs printing too large
- Poor thread engagement
- Gaps between mating components

Functional prints reveal dimensional errors much more readily than decorative models.

---

# Why Dimensional Errors Occur

Common causes include:

- Over-extrusion
- Under-extrusion
- Elephant's Foot
- Material shrinkage
- Belt tension issues
- Loose mechanical components
- Incorrect slicer settings
- Poor calibration

Most inaccuracies are the result of several small factors rather than a single major fault.

---

# Cause 1: Over-Extrusion

Too much plastic produces:

- Thick walls
- Oversized external dimensions
- Smaller internal holes

This is one of the most common causes of poor fit.

## Solution

Verify:

- Flow ratio
- Filament profile
- Extrusion calibration

---

# Cause 2: Under-Extrusion

Insufficient material produces:

- Thin walls
- Weak features
- Smaller external dimensions
- Poor layer bonding

Inspect the nozzle and filament path before adjusting slicer settings.

---

# Cause 3: Elephant's Foot

Bulging lower layers increase the dimensions of the base.

This commonly causes:

- Tight-fitting lids
- Poor assembly
- Rocking parts

Resolve first-layer calibration before modifying CAD models.

---

# Cause 4: Belt Tension

Loose belts reduce positioning accuracy.

Symptoms include:

- Slightly incorrect dimensions
- Rounded corners
- Inconsistent measurements

Inspect both X and Y belts regularly.

---

# Cause 5: Mechanical Play

Loose pulleys or bearings allow unwanted movement.

Inspect:

- Belt tensioners
- Pulley grub screws
- Linear bearings
- Build plate

Mechanical looseness reduces repeatability.

---

# Cause 6: Material Shrinkage

Every material shrinks as it cools.

Approximate behaviour:

| Material | Shrinkage |
|-----------|-----------|
| PLA | Very Low |
| PETG | Low |
| TPU | Very Low |
| ABS | Moderate |
| ASA | Moderate |
| Nylon | High |

Engineering materials often require dimensional compensation.

---

# Measuring Printed Parts

Use digital calipers for accurate measurement.

Measure:

- Width
- Length
- Height
- Hole diameter
- Wall thickness

Take multiple measurements and calculate the average.

Avoid measuring across obvious defects such as seams.

---

# Calibration Cubes

The standard 20 mm calibration cube remains one of the most useful diagnostic tools.

A cube allows measurement of:

- X-axis accuracy
- Y-axis accuracy
- Z-axis accuracy

Example:

| Axis | Expected | Measured |
|------|----------|----------|
| X | 20.00 | 20.02 |
| Y | 20.00 | 19.98 |
| Z | 20.00 | 20.01 |

Small variations are normal.

---

# Holes Print Smaller

Internal holes almost always print slightly undersized.

Reasons include:

- Extrusion width
- Rounded extrusion paths
- Material expansion
- Layer geometry

Designers typically include clearance for holes rather than expecting perfect dimensions.

---

# Designing for Clearance

Functional components require intentional clearance.

Typical examples:

| Fit Type | Typical Clearance |
|----------|------------------:|
| Tight press fit | 0.05–0.10 mm |
| Sliding fit | 0.15–0.30 mm |
| Loose fit | 0.30–0.50 mm |

The exact value depends on:

- Printer calibration
- Material
- Layer height
- Nozzle diameter

Always verify clearances using test prints before committing to large projects.

---

# Slicer Compensation

Modern slicers provide tools such as:

- Horizontal Expansion
- Hole Compensation
- Elephant's Foot Compensation

These features make small dimensional corrections after the printer has been mechanically calibrated.

Avoid using compensation to hide underlying mechanical problems.

---

# Diagnosing Dimensional Errors

Follow this sequence.

## Step 1

Measure the printed part.

Determine:

- Which dimensions are incorrect?
- External only?
- Internal only?
- Base only?

---

## Step 2

Inspect the first layer.

Look for:

- Elephant's Foot
- Excessive squashing
- Uneven extrusion

---

## Step 3

Inspect extrusion quality.

Check for:

- Over-extrusion
- Under-extrusion
- Nozzle issues

---

## Step 4

Inspect mechanics.

Verify:

- Belt tension
- Pulley security
- Frame rigidity

---

## Step 5

Print another calibration cube.

Confirm improvements before adjusting CAD models.

---

# Prevention

Maintain dimensional accuracy by:

- Keeping the printer mechanically maintained.
- Using calibrated printer profiles.
- Measuring regularly.
- Replacing worn nozzles.
- Using quality filament.
- Performing routine maintenance.

Consistency is often more valuable than absolute perfection.

---

# Common Mistakes

Avoid:

- Scaling entire models to fix one dimension.
- Adjusting CAD models before calibrating the printer.
- Ignoring Elephant's Foot.
- Changing multiple slicer settings simultaneously.
- Expecting perfect hole dimensions without clearance.

---

# Best Practices

- Print calibration cubes periodically.
- Use digital calipers.
- Record calibration results.
- Verify printer maintenance before making slicer adjustments.
- Design functional parts with realistic tolerances.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Part too large | Over-extrusion | Check flow ratio |
| Part too small | Under-extrusion | Inspect nozzle |
| Base oversized | Elephant's Foot | Recalibrate first layer |
| Holes undersized | Normal FDM behaviour | Add design clearance |
| Inconsistent measurements | Mechanical play | Inspect belts and pulleys |

---

# Summary

Dimensional accuracy is essential for functional 3D printing. Achieving accurate parts requires a combination of good mechanical maintenance, correct extrusion, sensible slicer settings and realistic design tolerances.

Before adjusting CAD models, always verify that the printer is correctly calibrated and mechanically sound. A systematic approach ensures that printed parts fit together reliably while maintaining consistent print quality.

---

## Review Questions

1. What is dimensional accuracy?
2. How does accuracy differ from precision?
3. Why do holes usually print smaller than their designed size?
4. Why should printer calibration be verified before modifying CAD models?
5. What tools are commonly used to measure printed parts accurately?

---

## Next Chapter

➡ Troubleshooting Decision Trees
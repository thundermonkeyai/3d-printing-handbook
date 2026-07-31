# Elephant's Foot

**Elephant's Foot** is a print defect where the bottom few layers of a model become wider than the rest of the print. The base appears to bulge outwards, resembling the broad foot of an elephant—hence the name.

Although usually considered a cosmetic issue, Elephant's Foot can also affect dimensional accuracy. Parts that are designed to fit together may become too tight, holes may become undersized and flat surfaces may no longer sit correctly.

Fortunately, Elephant's Foot is one of the easiest print defects to diagnose and correct.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise Elephant's Foot.
- Understand why it occurs.
- Diagnose the most common causes.
- Correct first-layer compression problems.
- Improve dimensional accuracy of printed parts.

---

# What is Elephant's Foot?

Elephant's Foot occurs when the first few layers are compressed or remain soft for too long.

Instead of maintaining their intended dimensions, these layers spread sideways under the weight of the model above them.

The effect is usually confined to the first 1–5 layers.

---

# Typical Symptoms

Common signs include:

- Base wider than the rest of the model
- Slight outward bulge around the bottom edge
- Tight-fitting components
- Difficulty assembling printed parts
- Small holes near the base printing undersized

The remainder of the print often appears perfectly normal.

---

# Why Elephant's Foot Happens

The first layers are printed directly onto a heated build plate.

If these layers remain soft while supporting the growing model, the plastic deforms sideways under pressure.

Several factors contribute to this:

- Nozzle too close to the build plate
- Bed temperature too high
- First layer excessively squashed
- Insufficient cooling
- Poor slicer settings

---

# Cause 1: Nozzle Too Low

This is the most common cause.

If the nozzle is positioned too close to the build plate:

- Filament is excessively compressed.
- Material spreads sideways.
- Bottom layers become wider.

## Symptoms

- Very smooth first layer
- Rough nozzle drag marks
- Raised ridges between extrusion lines
- Bulging lower layers

## Solution

Re-run first-layer calibration or adjust the Z-offset slightly higher.

---

# Cause 2: Bed Temperature Too High

A heated bed improves adhesion, but excessive temperatures keep the lower layers soft for too long.

Soft plastic cannot fully support the weight of the model.

## Solution

Reduce the bed temperature gradually while remaining within the recommended range for the material.

---

# Cause 3: Excessive First-Layer Flow

Some slicer profiles intentionally increase first-layer flow to improve adhesion.

If the value is too high:

- Extra material is deposited.
- The first layers become oversized.
- The base expands outward.

For most users, the default printer profile should be left unchanged.

---

# Cause 4: Poor Cooling

If cooling begins too late or is insufficient:

- Lower layers remain soft.
- Deformation becomes more likely.

PLA typically benefits from active cooling after the first few layers.

Engineering materials may intentionally use reduced cooling to minimise warping.

---

# Cause 5: Heavy Models

Very large or solid models apply greater force to the lower layers while they are still warm.

This makes Elephant's Foot more noticeable.

Large functional parts often require careful first-layer tuning.

---

# Diagnosing Elephant's Foot

Follow this sequence.

## Step 1

Inspect the first layer.

Does it appear excessively flattened?

If yes:

Recalibrate the first-layer height.

---

## Step 2

Measure the model.

Compare:

- Base width
- Upper wall width

If only the base is oversized, Elephant's Foot is likely.

---

## Step 3

Verify bed temperature.

Check the filament manufacturer's recommended settings.

---

## Step 4

Review slicer settings.

Inspect:

- First-layer flow
- First-layer height
- Cooling schedule

---

# Measuring the Problem

Use digital calipers to compare:

- Bottom width
- Mid-height width
- Top width

Consistent differences indicate deformation rather than inaccurate extrusion.

---

# Slicer Compensation

Many modern slicers include **Elephant's Foot Compensation**.

This feature slightly reduces the size of the first few layers to offset the expected expansion.

Advantages:

- Improved dimensional accuracy
- Better fitting parts
- Reduced post-processing

Use compensation sparingly after mechanical causes have been addressed.

---

# CAD Considerations

For precision engineering parts, designers sometimes include:

- Small bottom chamfers
- Relief edges
- Clearance allowances

These features reduce the visible effects of Elephant's Foot and improve assembly.

However, slicer compensation should generally be preferred over modifying every CAD model.

---

# Prevention

Reduce the likelihood of Elephant's Foot by:

- Calibrating the first layer correctly.
- Using appropriate bed temperatures.
- Avoiding excessive first-layer squish.
- Using default printer profiles.
- Enabling Elephant's Foot Compensation if necessary.

---

# Common Mistakes

Avoid:

- Lowering the nozzle further to improve adhesion.
- Increasing bed temperature unnecessarily.
- Increasing first-layer flow.
- Modifying CAD models before diagnosing the printer.
- Ignoring calibration after changing build plates.

---

# Best Practices

- Inspect the first layer of every important print.
- Use recommended temperatures.
- Measure printed dimensions with calipers.
- Re-run calibration after maintenance.
- Use slicer compensation only after mechanical issues are resolved.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Bulging bottom edge | Nozzle too low | Recalibrate first layer |
| Base wider than model | Excessive first-layer squish | Check Z-offset |
| Tight-fitting parts | Elephant's Foot | Measure dimensions |
| Bottom layers soft | Bed temperature too high | Reduce bed temperature |
| Minor dimensional error | Normal expansion | Enable compensation if required |

---

# Summary

Elephant's Foot occurs when the first layers remain soft and spread sideways under the weight of the print. The most common causes are excessive first-layer compression and bed temperatures that are too high.

Accurate first-layer calibration, sensible temperature settings and the use of slicer compensation when appropriate will eliminate the vast majority of Elephant's Foot defects while maintaining excellent build plate adhesion.

---

## Review Questions

1. What is Elephant's Foot?
2. What is the most common cause of this defect?
3. How can bed temperature contribute to Elephant's Foot?
4. What is Elephant's Foot Compensation?
5. Why should mechanical causes be addressed before enabling slicer compensation?

---

## Next Chapter

➡ Z Banding
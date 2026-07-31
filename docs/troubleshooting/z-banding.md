# Z Banding

Z Banding, sometimes called **Z wobble**, is a print defect where repeating horizontal lines or bands appear on the vertical surfaces of a model. Unlike normal layer lines, these bands are unevenly pronounced and often repeat at regular intervals.

Z Banding is almost always related to the printer's mechanical movement along the Z-axis. Since the Z-axis controls the height of every layer, even small inaccuracies can become visible throughout an entire print.

This chapter explains how to distinguish normal layer lines from Z Banding, identify the underlying mechanical causes and restore smooth vertical surfaces.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise Z Banding.
- Distinguish Z Banding from normal layer lines.
- Diagnose common Z-axis mechanical problems.
- Inspect lead screws and linear guides.
- Reduce recurring vertical surface defects.

---

# What is Z Banding?

During printing, the Z-axis raises the nozzle by one layer height after each completed layer.

If this movement is inconsistent, the height of successive layers varies slightly.

These variations appear as repeating horizontal bands around the outside of the model.

Unlike ringing, which occurs beside corners, Z Banding affects the entire circumference of the print.

---

# Typical Symptoms

Common signs include:

- Repeating horizontal ridges
- Regular bands around cylindrical objects
- Inconsistent layer thickness
- Wavy vertical surfaces
- Visible repeating patterns

The spacing between the bands is often consistent.

---

# Normal Layer Lines vs Z Banding

Every FDM print has visible layer lines.

Normal layer lines are:

- Evenly spaced
- Consistent
- Uniform across the print

Z Banding produces:

- Darker or lighter horizontal bands
- Irregular layer thickness
- Repeating surface patterns
- Uneven wall appearance

The difference is consistency.

---

# Why Z Banding Happens

The Z-axis should move upward by exactly one layer height after every layer.

Problems occur when:

- Movement is inconsistent.
- The lead screw binds.
- The gantry tilts.
- Mechanical components wobble.

Even tiny mechanical errors become visible after hundreds of layers.

---

# Cause 1: Dirty Lead Screw

Dust, grease and plastic debris can accumulate on the lead screw.

This increases friction and causes inconsistent movement.

## Symptoms

- Rough vertical motion
- Periodic banding
- Audible squeaking

## Solution

Clean the lead screw using a lint-free cloth.

Apply fresh lubricant if recommended by the manufacturer.

---

# Cause 2: Dry Lead Screw

Insufficient lubrication increases resistance.

The motor may need to work harder to raise the gantry smoothly.

## Solution

Lubricate only using the lubricant recommended by the printer manufacturer.

Do not over-lubricate.

Excess lubricant attracts dust.

---

# Cause 3: Bent Lead Screw

A bent lead screw introduces cyclic movement.

As the screw rotates:

- The gantry shifts slightly.
- The nozzle height changes.
- Bands repeat at regular intervals.

## Symptoms

- Regular repeating pattern
- Visible wobble while rotating

## Solution

Replace the damaged lead screw.

---

# Cause 4: Loose Coupler

Many printers use a flexible coupler between the stepper motor and the lead screw.

If the coupler loosens:

- Motion becomes inconsistent.
- The screw may slip.
- Layer height varies.

Inspect all mounting screws.

---

# Cause 5: Binding Linear Guides

The Z-axis should move freely.

Binding may result from:

- Dirt
- Damaged bearings
- Misalignment
- Lack of lubrication

Move the Z-axis slowly by hand (following the manufacturer's guidance) and check for smooth movement.

---

# Cause 6: Loose Frame

A printer frame that flexes during operation allows small changes in nozzle position.

Inspect:

- Frame screws
- Gantry fasteners
- Z-axis mounting hardware

Even slight movement can become visible over tall prints.

---

# Cause 7: Mechanical Resonance

Some printers exhibit repeating artefacts caused by mechanical resonance within the Z-axis.

These defects often repeat at predictable heights.

Although less common on modern printers, they may appear after modifications or improper assembly.

---

# Diagnosing Z Banding

Follow this sequence.

## Step 1

Confirm the defect.

Does the band repeat around the entire model?

If yes:

Z Banding is likely.

---

## Step 2

Inspect the lead screw.

Look for:

- Dirt
- Dry lubricant
- Damage
- Bending

---

## Step 3

Inspect Z-axis movement.

Verify:

- Smooth travel
- No sticking
- No unusual noises

---

## Step 4

Inspect the frame.

Check for:

- Loose fasteners
- Gantry movement
- Structural play

---

## Step 5

Print a calibration cylinder.

Simple cylindrical models make repeating bands much easier to identify.

---

# Test Prints

Useful models include:

- Calibration cylinder
- Tall tower
- Vase mode cylinder
- Smooth wall test

These minimise distractions and highlight vertical surface defects.

---

# Prevention

Reduce the likelihood of Z Banding by:

- Cleaning lead screws regularly.
- Lubricating recommended components.
- Tightening loose fasteners.
- Keeping rails free of debris.
- Performing scheduled maintenance.

Preventative maintenance is significantly easier than diagnosing recurring print defects.

---

# Common Mistakes

Avoid:

- Applying excessive lubricant.
- Ignoring unusual Z-axis noises.
- Overtightening lead screw mounts.
- Assuming every horizontal line is Z Banding.
- Replacing parts before performing a mechanical inspection.

---

# Best Practices

- Inspect the Z-axis monthly.
- Clean lead screws during routine maintenance.
- Lubricate according to manufacturer recommendations.
- Use calibration prints after maintenance.
- Investigate repeating patterns rather than isolated defects.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Regular horizontal bands | Lead screw issue | Inspect and clean lead screw |
| Bands repeat at fixed intervals | Bent lead screw | Check for wobble |
| Rough Z movement | Dry or dirty guides | Clean and lubricate |
| Uneven layer height | Binding Z-axis | Inspect rails and bearings |
| Tall prints worsen | Mechanical play | Tighten frame fasteners |

---

# Summary

Z Banding is caused by inconsistent movement of the printer's Z-axis. Unlike ordinary layer lines, the bands repeat in a regular pattern and usually indicate a mechanical issue rather than a slicer problem.

Routine inspection of lead screws, linear guides and frame fasteners prevents most cases of Z Banding. When a defect does appear, a systematic mechanical inspection is far more effective than changing slicer settings.

---

## Review Questions

1. What is Z Banding?
2. How does it differ from normal layer lines?
3. Why can a bent lead screw produce repeating bands?
4. What maintenance task helps prevent Z Banding?
5. Why is a calibration cylinder useful for diagnosing this defect?

---

## Next Chapter

➡ Nozzle Clogs
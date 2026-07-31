# docs/troubleshooting/failed-supports.md

# Failed Supports

Supports are temporary structures printed beneath overhangs, bridges and suspended features. Their purpose is to provide a stable foundation for areas of the model that cannot be printed in mid-air.

When supports fail, they often cause the model itself to fail. Overhangs may sag, upper layers may collapse and the nozzle may collide with loose support material, resulting in layer shifts or complete print failures.

Fortunately, support failures are usually predictable and can often be prevented through better orientation, slicer settings and support design.

This chapter explains why supports fail, how to diagnose the cause and how to improve support reliability.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise support failures.
- Understand why supports collapse.
- Diagnose slicer and mechanical causes.
- Improve support stability.
- Reduce the need for supports through better model orientation.

---

# What are Supports?

Supports are sacrificial structures that are removed after printing.

They allow the printer to successfully create:

- Overhangs
- Bridges
- Complex geometries
- Internal cavities
- Large suspended features

Supports are intended to be:

- Strong enough during printing
- Easy to remove afterwards

Finding the correct balance is important.

---

# Typical Symptoms

Support failures may appear as:

- Collapsed support towers
- Leaning supports
- Detached supports
- Sagging overhangs
- Poor underside surface finish
- Nozzle collisions
- Complete print failure

Sometimes only the supported feature fails while the remainder of the model prints successfully.

---

# Why Supports Fail

Support structures are often:

- Tall
- Thin
- Printed quickly

This makes them less stable than the model itself.

Common causes include:

- Poor adhesion
- Excessive speed
- Inadequate support density
- Poor model orientation
- Cooling problems
- Mechanical vibration

---

# Cause 1: Poor Build Plate Adhesion

Supports usually have a relatively small footprint.

If they detach from the build plate:

- The supported feature loses its foundation.
- The nozzle may drag the loose support through the print.
- Layer shifts may occur.

## Solution

Ensure:

- Build plate is clean.
- First layer is properly calibrated.
- Brims are used where appropriate.

---

# Cause 2: Supports Too Thin

Very narrow support columns can flex during printing.

Repeated movement may eventually cause collapse.

## Solution

Increase:

- Support width
- Support density
- Support wall count

Stronger supports generally improve reliability.

---

# Cause 3: Excessive Print Speed

Printing supports too quickly may reduce layer bonding.

Tall supports can begin to oscillate during rapid movements.

## Solution

Reduce:

- Support print speed
- Travel acceleration (if necessary)

Many slicers already use slower support speeds.

---

# Cause 4: Poor Model Orientation

Sometimes the best support is no support at all.

Rotating the model can dramatically reduce:

- Overhangs
- Support height
- Print time
- Failure risk

Always consider orientation before adjusting support settings.

---

# Cause 5: Incorrect Support Density

Support density determines how much material forms the support structure.

If density is too low:

- Supports become weak.
- Overhangs sag.
- Large surfaces lack adequate support.

If density is too high:

- Supports become difficult to remove.
- Surface damage increases.
- Print time increases.

Most slicer defaults provide a good balance.

---

# Cause 6: Poor Cooling

Some materials require effective cooling to maintain the shape of support structures.

Without sufficient cooling:

- Supports soften.
- Layers deform.
- Columns become unstable.

PLA generally benefits from active cooling.

ABS and ASA require a more careful balance between cooling and warping.

---

# Cause 7: Nozzle Collisions

If the nozzle strikes:

- Warped supports
- Curled overhangs
- Detached support material

The support may collapse completely.

Always investigate why the collision occurred.

---

# Support Interface Layers

Most slicers include a **support interface** (sometimes called a support roof).

This is a dense layer printed between the support and the model.

Advantages include:

- Better underside surface finish.
- Improved support accuracy.
- Easier removal.

The interface is often worth enabling for high-quality prints.

---

# Tree Supports

Many modern slicers offer **Tree Supports**.

Unlike traditional vertical supports, tree supports branch upwards like a tree.

Advantages include:

- Less material
- Faster printing
- Easier removal
- Better access around complex geometry

Tree supports work particularly well for:

- Miniatures
- Organic models
- Sculptures
- Figurines

Traditional supports remain preferable for large flat overhangs.

---

# Diagnosing Failed Supports

Follow this sequence.

## Step 1

Did the support detach?

If yes:

Investigate first-layer adhesion.

---

## Step 2

Did the support bend or collapse?

Inspect:

- Support density
- Support width
- Print speed

---

## Step 3

Did the nozzle strike the support?

Look for:

- Scrape marks
- Layer shifts
- Warping

---

## Step 4

Could the model be rotated?

Reducing support requirements is often the best solution.

---

## Step 5

Review slicer settings.

Check:

- Support angle
- Density
- Interface layers
- Pattern
- Speed

---

# Preventing Support Failures

Good practice includes:

- Orienting models carefully.
- Using appropriate support density.
- Printing supports more slowly than walls.
- Keeping the build plate clean.
- Using brims for tall support structures.
- Enabling support interfaces where appropriate.

---

# Common Mistakes

Avoid:

- Adding supports without considering orientation.
- Printing tall supports too quickly.
- Using extremely low support density.
- Ignoring first-layer quality.
- Increasing support density excessively.

---

# Best Practices

- Minimise supports whenever possible.
- Use tree supports for complex organic models.
- Use traditional supports for large flat surfaces.
- Print calibration models to evaluate support quality.
- Observe tall supports during the early stages of printing.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Support detached | Poor adhesion | Clean build plate |
| Support collapsed | Too thin | Increase density or width |
| Poor underside finish | Weak interface | Enable support interface |
| Support struck by nozzle | Warping or movement | Inspect support stability |
| Difficult support removal | Density too high | Reduce interface density |

---

# Summary

Support failures usually occur because the support structure is unable to provide a stable foundation for the model. Poor adhesion, insufficient strength, excessive speed and poor orientation are the most common causes.

The best support is often no support at all. By carefully orienting models, using sensible slicer settings and ensuring reliable first-layer adhesion, most support failures can be eliminated before printing begins.

---

## Review Questions

1. What is the purpose of support structures?
2. Why are tall supports more likely to fail?
3. How can changing model orientation reduce support failures?
4. What is a support interface layer?
5. When are tree supports generally preferable to traditional supports?

---

## Next Chapter

➡ Dimensional Accuracy
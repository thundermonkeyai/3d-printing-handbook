# First Layer Problems

The first layer is the foundation of every FDM print. If it fails, the rest of the print is unlikely to succeed, regardless of the quality of the model or slicer settings.

For this reason, experienced users pay close attention to the first layer before walking away from the printer. A few minutes spent observing the first layer can save hours of wasted printing time.

This chapter explains how to recognise first-layer problems, identify their causes and apply systematic solutions.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise a good first layer.
- Identify common first-layer defects.
- Diagnose the underlying cause.
- Apply corrective actions systematically.
- Understand how printer calibration affects first-layer quality.

---

# What Makes a Good First Layer?

A successful first layer should have the following characteristics:

- Smooth, even appearance
- Consistent line width
- Good adhesion across the entire build plate
- No gaps between adjacent extrusion lines
- No excessive squashing
- No lifting at the edges

A properly printed first layer forms a solid foundation for every subsequent layer.

---

# Why the First Layer Matters

Nearly every printing problem becomes worse if the first layer is poor.

A failed first layer can result in:

- Complete print detachment
- Warping
- Layer shifts
- Spaghetti failures
- Poor dimensional accuracy
- Surface defects

Many hours of printing can be lost because of problems that occur during the first minute.

---

# Common First Layer Problems

The most common issues include:

- Poor adhesion
- Nozzle too high
- Nozzle too low
- Uneven extrusion
- Gaps between lines
- Excessive squashing
- Lifted corners
- Inconsistent first layer across the bed

Each symptom provides clues about the underlying cause.

---

# Problem: Nozzle Too High

## Symptoms

- Filament does not stick.
- Extrusion appears round instead of flattened.
- Individual lines separate easily.
- Gaps appear between adjacent lines.
- Print detaches shortly after starting.

### Appearance

```
○   ○   ○
```

The filament is deposited onto the plate rather than gently compressed against it.

## Possible Causes

- Incorrect Z-offset
- Dirty build plate
- Build plate not seated correctly
- Incorrect calibration

## Solutions

- Re-run first-layer calibration.
- Verify the build plate is installed correctly.
- Clean the build surface thoroughly.
- Confirm the correct build plate profile is selected.

---

# Problem: Nozzle Too Low

## Symptoms

- Filament appears excessively flattened.
- Surface looks rough.
- Nozzle drags through deposited material.
- Extruder may click.
- Elephant's foot becomes more likely.

### Appearance

```
██████████
```

The filament is compressed too heavily.

## Possible Causes

- Incorrect Z-offset
- Excessive first-layer squish
- Build plate calibration error

## Solutions

- Recalibrate first-layer height.
- Verify automatic calibration completed successfully.
- Repeat the first-layer test.

---

# Problem: Poor Bed Adhesion

## Symptoms

- Corners lift.
- Entire print detaches.
- Filament curls around the nozzle.
- First layer moves with the nozzle.

## Possible Causes

- Dirty build plate
- Fingerprints
- Incorrect plate temperature
- Incorrect filament profile
- Drafts
- Moisture in filament

## Solutions

- Clean the build plate with IPA.
- Wash with warm water and dish soap if necessary.
- Verify bed temperature.
- Dry the filament.
- Shield the printer from drafts.

---

# Problem: Uneven First Layer

## Symptoms

One side of the print adheres well while another does not.

Possible observations include:

- Thin extrusion on one side.
- Thick extrusion elsewhere.
- Poor adhesion only in certain regions.

## Possible Causes

- Build plate not seated correctly
- Debris beneath removable plate
- Calibration failure
- Damaged build surface

## Solutions

- Remove and reinstall the plate.
- Clean beneath the plate.
- Run automatic calibration.
- Inspect for damage.

---

# Problem: Gaps Between Extrusion Lines

## Symptoms

Visible spaces remain between adjacent first-layer lines.

Possible causes include:

- Nozzle too high
- Incorrect extrusion width
- Under-extrusion
- Partial nozzle clog

## Solutions

- Verify Z-offset.
- Inspect the nozzle.
- Perform a test extrusion.
- Check filament diameter profile.

---

# Problem: Rough First Layer

## Symptoms

- Uneven texture
- Drag marks
- Plastic ridges
- Visible tearing

## Possible Causes

- Nozzle too low
- Over-extrusion
- Dirty nozzle
- Excessive flow rate

## Solutions

- Raise first-layer height slightly.
- Inspect nozzle for plastic build-up.
- Verify flow settings.
- Repeat calibration.

---

# Diagnostic Checklist

When the first layer fails, inspect the following in order:

## Printer

- Build plate installed correctly?
- Nozzle clean?
- Calibration completed?
- Bed heating correctly?

## Filament

- Correct material?
- Dry?
- Good quality?
- Correct profile selected?

## Slicer

- First-layer height
- Bed temperature
- Nozzle temperature
- First-layer speed
- Flow ratio

Only change one setting before testing again.

---

# First Layer Test Print

A dedicated first-layer calibration print is one of the most useful diagnostic tools.

These models:

- Print quickly
- Cover much of the bed
- Reveal uneven adhesion
- Show extrusion consistency
- Verify Z-offset

Running a first-layer test after maintenance or firmware updates is good practice.

---

# Prevention

Most first-layer failures can be prevented by:

- Cleaning the build plate regularly.
- Avoiding fingerprints.
- Using dry filament.
- Keeping the nozzle clean.
- Running calibration after major maintenance.
- Observing the first few layers of important prints.

---

# Common Mistakes

Avoid:

- Walking away before the first layer finishes.
- Touching the cleaned build plate.
- Changing multiple slicer settings simultaneously.
- Increasing temperatures without identifying the real cause.
- Assuming every adhesion problem requires glue.

---

# Best Practices

- Watch every first layer.
- Keep the build plate clean.
- Maintain the nozzle.
- Use appropriate temperatures.
- Perform regular calibration.
- Record recurring problems in your maintenance log.

---

# Summary

The first layer is the most important part of any FDM print.

Most failed prints can be traced back to problems that were already visible during the first minute of printing. Learning to recognise the appearance of a correct first layer—and understanding how different defects present themselves—is one of the most valuable skills a 3D printer owner can develop.

---

## Review Questions

1. What characteristics define a good first layer?
2. What symptoms indicate the nozzle is too high?
3. Why should only one setting be changed during troubleshooting?
4. What are the most common causes of poor bed adhesion?
5. Why are dedicated first-layer test prints useful?

---

## Next Chapter

➡ Adhesion Failures
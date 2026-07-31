# Over-Extrusion

Over-extrusion occurs when the printer deposits **more filament than intended**. Instead of producing clean, accurate layers, excess plastic builds up on the model, resulting in rough surfaces, poor dimensional accuracy and visible defects.

Unlike under-extrusion, which produces weak and incomplete parts, over-extrusion generally produces parts that are overly thick and untidy. Although prints may still complete successfully, excessive extrusion reduces both appearance and precision.

This chapter explains how to recognise over-extrusion, determine its underlying cause and correct it without introducing new problems.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise the symptoms of over-extrusion.
- Understand why excessive extrusion occurs.
- Diagnose mechanical and slicer-related causes.
- Correct flow-related problems.
- Prevent over-extrusion through proper calibration.

---

# What is Over-Extrusion?

Every movement planned by the slicer assumes a precise amount of molten plastic will leave the nozzle.

If the printer extrudes more than expected:

- Walls become thicker.
- Plastic accumulates between features.
- Corners become rounded.
- Fine details disappear.
- Dimensional accuracy decreases.

The printer is effectively trying to fit too much plastic into the available space.

---

# Typical Symptoms

Common signs include:

- Bulging walls
- Rough surfaces
- Raised layer lines
- Blobs on corners
- Poor dimensional accuracy
- Filled-in small holes
- Excess material around seams
- Visible ridges on top layers

The print often feels rough when touched.

---

# Why Over-Extrusion Happens

Over-extrusion is usually caused by one of the following:

- Flow ratio too high
- Incorrect filament diameter settings
- Excessive nozzle temperature
- Incorrect pressure compensation
- Poor slicer profile
- Mechanical calibration errors

Unlike under-extrusion, over-extrusion is less commonly caused by hardware faults.

---

# Cause 1: Flow Ratio Too High

Flow (Extrusion Multiplier) controls how much filament the printer deposits.

If the flow value is too high:

- Walls become thicker.
- Features lose definition.
- Plastic accumulates at corners.

## Solution

Reduce flow in small increments.

Typical adjustments are:

- 100%
- 99%
- 98%
- 97%

Test after each change.

Avoid making large adjustments without calibration.

---

# Cause 2: Incorrect Filament Profile

Using the wrong filament profile may result in:

- Incorrect flow settings
- Incorrect temperatures
- Incorrect pressure advance values

Always confirm the selected profile matches the filament loaded into the printer.

---

# Cause 3: Temperature Too High

At high temperatures, filament becomes significantly more fluid.

This can result in:

- Excessive oozing
- Blobs
- Rounded corners
- Surface roughness

## Solution

Reduce nozzle temperature by 5°C and repeat the test print.

Remain within the manufacturer's recommended temperature range.

---

# Cause 4: Incorrect Filament Diameter

Some slicers require the filament diameter to be entered manually.

If the diameter is entered incorrectly, the slicer calculates the wrong extrusion volume.

For example:

- Entering a smaller diameter than the actual filament causes the printer to extrude too much material.

Most modern consumer printers, including Bambu printers, manage this automatically through printer profiles.

---

# Cause 5: Pressure Advance Calibration

Modern printers compensate for pressure that builds inside the nozzle during acceleration and deceleration.

If this compensation is incorrect:

- Corners develop blobs.
- Seams become larger.
- Direction changes appear swollen.

Bambu printers generally perform automatic pressure calibration, reducing the need for manual adjustment.

---

# Cause 6: Printing Too Slowly

Printing extremely slowly allows more heat to accumulate in the part.

This can produce:

- Soft corners
- Excessive surface build-up
- Minor blobs

Increasing print speed slightly can sometimes improve surface quality.

---

# Diagnosing Over-Extrusion

Follow this sequence.

## Step 1

Inspect the model.

Are defects present:

- Everywhere?
- Only on corners?
- Only on seams?
- Only on top surfaces?

The location often identifies the cause.

---

## Step 2

Verify the filament profile.

Check:

- Material type
- Printer profile
- Nozzle size

---

## Step 3

Review flow settings.

Unless calibration has been performed, use the default value supplied with the printer profile.

---

## Step 4

Check nozzle temperature.

Higher temperatures increase material flow.

---

## Step 5

Print a calibration model.

Suitable models include:

- Single-wall cube
- Flow calibration cube
- Dimensional accuracy cube

---

# Surface Appearance

Typical surface defects include:

### Slight Over-Extrusion

- Visible layer ridges
- Slightly rough finish
- Small corner blobs

### Severe Over-Extrusion

- Thick walls
- Filled gaps
- Distorted dimensions
- Plastic pushed upwards by the nozzle

---

# Dimensional Accuracy

Over-extrusion often produces parts that measure larger than intended.

Common effects include:

- Tight-fitting lids
- Oversized pegs
- Holes printing too small
- Components requiring sanding

Before adjusting CAD models, verify that extrusion is correctly calibrated.

---

# Prevention

Prevent over-extrusion by:

- Using manufacturer profiles.
- Keeping firmware updated.
- Using quality filament.
- Avoiding unnecessary flow adjustments.
- Calibrating only when required.

Many users introduce over-extrusion while attempting to solve unrelated problems.

---

# Common Mistakes

Avoid:

- Increasing flow to improve adhesion.
- Changing flow before inspecting the printer.
- Raising nozzle temperature unnecessarily.
- Ignoring dimensional inaccuracies.
- Adjusting multiple settings simultaneously.

---

# Best Practices

- Begin with default printer profiles.
- Calibrate only when needed.
- Test using simple calibration models.
- Record successful settings.
- Change one parameter at a time.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Thick walls | Flow too high | Check flow ratio |
| Corner blobs | Pressure compensation | Verify printer calibration |
| Rough surfaces | Temperature too high | Lower nozzle temperature |
| Small holes closing | Over-extrusion | Print flow calibration cube |
| Parts too large | Excess extrusion | Verify profile and flow |

---

# Summary

Over-extrusion occurs when the printer deposits more material than the slicer expects. The result is rough surfaces, oversized parts and reduced print quality.

Most cases are caused by incorrect flow settings, excessive temperatures or unsuitable filament profiles. By beginning with the manufacturer's defaults and making only small adjustments, over-extrusion can usually be eliminated quickly while maintaining dimensional accuracy.

---

## Review Questions

1. What is over-extrusion?
2. How does excessive flow affect dimensional accuracy?
3. Why should flow adjustments be made in small increments?
4. What effect can excessively high nozzle temperatures have?
5. Why is it important to use the correct filament profile?

---

## Next Chapter

➡ Layer Shifts
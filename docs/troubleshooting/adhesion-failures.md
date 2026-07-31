# Adhesion Failures

A successful print depends on the model remaining firmly attached to the build plate until printing is complete. If the model loses adhesion at any point, the printer will continue depositing filament, often resulting in a tangled mass of plastic commonly referred to as **"spaghetti."**

Adhesion failures are among the most common problems encountered by both beginners and experienced users. Fortunately, they are also among the easiest to diagnose using a systematic approach.

This chapter focuses on identifying why a print detached from the build plate and how to prevent it from happening again.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise different types of adhesion failures.
- Understand why prints detach.
- Diagnose mechanical, material and environmental causes.
- Improve build plate adhesion without unnecessary workarounds.
- Prevent future adhesion failures.

---

# What is an Adhesion Failure?

An adhesion failure occurs when the printed object no longer remains securely attached to the build plate during printing.

This may happen:

- Immediately after the first layer
- Several layers into the print
- Near the end of a long print

The timing often provides clues about the underlying cause.

---

# Symptoms

Common signs include:

- Corners lifting
- Entire model sliding across the build plate
- Model detaching completely
- Plastic collecting around the nozzle
- "Spaghetti" prints
- Layers shifting after the model moves

---

# Types of Adhesion Failure

## Immediate Failure

The print fails during the first layer or shortly afterwards.

Usually caused by:

- Dirty build plate
- Incorrect Z-offset
- Incorrect temperatures
- Poor calibration

---

## Partial Failure

Only part of the model detaches.

Examples include:

- One corner lifting
- Thin sections curling upwards
- Small features breaking free

Usually caused by:

- Warping
- Small contact area
- Insufficient adhesion
- Cooling effects

---

## Complete Failure

The entire model detaches.

Once detached, the nozzle drags the model around while continuing to extrude filament.

---

# Common Causes

## Dirty Build Plate

The most common cause.

Fingerprints, dust and grease prevent molten plastic from bonding to the build surface.

### Solution

- Clean with IPA.
- Periodically wash with warm water and dish soap.
- Avoid touching the print surface.

---

## Incorrect First Layer Height

If the nozzle is:

Too high:

- Poor contact
- Weak adhesion

Too low:

- Rough extrusion
- Excessive squashing
- Poor dimensional accuracy

### Solution

Re-run first-layer calibration.

---

## Incorrect Bed Temperature

If the bed is too cool:

- Plastic solidifies too quickly.
- Adhesion decreases.

If the bed is excessively hot:

- Some materials become soft and unstable.
- Elephant's foot may develop.

### Solution

Use the temperature recommended for the material.

---

## Wet Filament

Moist filament produces inconsistent extrusion.

Symptoms include:

- Popping
- Steam
- Bubbles
- Weak extrusion
- Poor first-layer consistency

### Solution

Dry the filament before printing.

---

## Incorrect Filament Profile

Using the wrong material profile may result in:

- Incorrect nozzle temperature
- Incorrect bed temperature
- Incorrect cooling settings

Always verify the selected filament profile before printing.

---

## Small Contact Area

Tall, narrow models naturally have less contact with the build plate.

Examples include:

- Miniatures
- Towers
- Thin brackets

### Solution

Consider:

- Brims
- Larger base features
- Different orientation

---

## Excessive Print Speed

Printing the first layer too quickly reduces the time available for molten plastic to bond with the build surface.

### Solution

Use slower first-layer speeds.

Most slicers automatically reduce first-layer speed.

---

## Environmental Factors

Cold air moving across the printer may cool the first layers unevenly.

Possible sources include:

- Open windows
- Air conditioning
- Fans
- Exterior doors

### Solution

Avoid strong draughts around the printer.

---

# Diagnostic Process

When a print detaches, inspect the following in order:

## Step 1

Did the first layer look correct?

If not:

Start with first-layer calibration.

---

## Step 2

Was the build plate clean?

If uncertain:

Clean it before printing again.

---

## Step 3

Was the correct filament selected?

Verify:

- Material
- Temperatures
- Build plate type

---

## Step 4

Did the print warp before detaching?

If yes:

Investigate cooling and warping rather than adhesion alone.

---

## Step 5

Did only a small feature detach?

Consider:

- Brims
- Supports
- Model orientation

---

# Improving Adhesion

Good adhesion usually results from several small improvements rather than one large change.

Useful techniques include:

- Clean build plate
- Correct first-layer calibration
- Dry filament
- Appropriate temperatures
- Slower first layer
- Correct build surface
- Stable room temperature

---

# Using Adhesion Aids

Some materials benefit from additional adhesion products.

Examples include:

- Glue stick
- Liquid build plate adhesive
- Specialist adhesion sprays

For many PEI plates printing PLA, these are unnecessary.

In some cases they act primarily as a release layer to protect the build surface.

---

# Brims

A brim consists of extra printed lines attached to the outside of the model.

Advantages:

- Increases contact area.
- Reduces corner lifting.
- Easy to remove after printing.

Brims are particularly useful for:

- Tall models
- Small footprints
- Engineering materials

---

# Rafts

A raft creates an additional printed base beneath the model.

Advantages:

- Excellent adhesion.
- Useful on difficult materials.

Disadvantages:

- Increased material use.
- Longer print times.
- Poorer bottom surface finish.

Modern PEI plates rarely require rafts for PLA.

---

# Common Mistakes

Avoid:

- Increasing temperatures excessively.
- Using glue before cleaning the build plate.
- Changing multiple slicer settings simultaneously.
- Ignoring first-layer quality.
- Assuming every adhesion problem is caused by the filament.

---

# Best Practices

- Keep the build plate clean.
- Observe the first layer.
- Use dry filament.
- Select the correct build surface.
- Print a first-layer test after maintenance.
- Add brims only when necessary.

---

# Summary

Adhesion failures are usually straightforward to diagnose once the problem is approached systematically.

A clean build plate, correct first-layer calibration and properly stored filament solve the majority of adhesion problems. Before changing slicer settings, always verify the mechanical and environmental fundamentals.

---

## Review Questions

1. What is the most common cause of adhesion failures?
2. Why are tall, narrow models more likely to detach?
3. When is a brim useful?
4. Why should the build plate be cleaned before changing slicer settings?
5. How can environmental conditions affect adhesion?

---

## Next Chapter

➡ Warping
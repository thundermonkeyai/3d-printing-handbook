# Warping

Warping is one of the most common challenges in FDM 3D printing. It occurs when parts of a print shrink unevenly as they cool, causing the edges or corners to lift away from the build plate.

Warping is most noticeable on large, flat models and materials with high thermal contraction, such as ABS and ASA. However, it can also occur with PLA and PETG under unfavourable conditions.

Although warping begins at the first layer, the underlying cause is almost always **uneven cooling** rather than poor adhesion alone.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand why warping occurs.
- Recognise the early signs of warping.
- Identify environmental and material causes.
- Apply practical solutions.
- Design models that are less susceptible to warping.

---

# What is Warping?

As molten plastic cools, it contracts.

Ideally, every part of the print cools at the same rate.

If one area cools faster than another, internal stresses develop within the part. Eventually these stresses become greater than the adhesive force holding the print to the build plate.

When this happens, the print begins to lift.

---

# Typical Symptoms

Warping usually begins with:

- Corners lifting
- Edges curling upwards
- Small gaps appearing beneath the print
- Audible clicking as the nozzle passes over raised sections

If printing continues:

- Layers may shift.
- The nozzle may strike the print.
- The model may detach completely.

---

# Why Warping Happens

Warping is caused by one or more of the following:

- Uneven cooling
- Excessive thermal contraction
- Poor first-layer adhesion
- Incorrect bed temperature
- Cold ambient air
- Large flat surfaces
- Insufficient contact area

---

# Materials Most Affected

Different materials shrink by different amounts.

| Material | Warping Tendency |
|-----------|------------------|
| PLA | Low |
| PETG | Low to Moderate |
| TPU | Very Low |
| ABS | High |
| ASA | High |
| Nylon | High |
| Polycarbonate | Very High |

Engineering materials require much tighter environmental control than PLA.

---

# Large Flat Prints

Large rectangular parts are particularly susceptible because:

- They cool unevenly.
- Corners lose heat faster than the centre.
- Thermal contraction accumulates over a larger area.

Examples include:

- Storage boxes
- Electronics enclosures
- Tool organisers
- Large lids
- Base plates

---

# Environmental Causes

Even a well-calibrated printer may warp if placed in a poor environment.

Common causes include:

- Open windows
- Air conditioning
- Ceiling fans
- Cold garages
- Rapid room temperature changes

A cool draught striking one side of a print can create uneven contraction.

---

# Bed Temperature

The heated bed slows cooling of the first layers.

If the bed temperature is too low:

- The first layer contracts quickly.
- Adhesion decreases.
- Corners lift more easily.

If the bed temperature is too high:

- Some materials become overly soft.
- Dimensional accuracy may suffer.
- Elephant's foot becomes more likely.

Always begin with the manufacturer's recommended temperatures.

---

# Cooling Fans

Cooling is essential for overhangs and bridges, but excessive cooling early in the print can increase warping.

For materials such as ABS and ASA, part cooling is often reduced significantly or disabled.

PLA generally benefits from active cooling after the first few layers.

---

# First Layer Quality

Poor first-layer adhesion makes warping much more likely.

Before attempting other solutions, verify:

- Build plate cleanliness
- First-layer calibration
- Correct temperatures
- Proper extrusion

A weak first layer cannot resist contraction forces.

---

# Build Plate Selection

Different build surfaces provide different levels of adhesion.

Examples include:

- Smooth PEI
- Textured PEI
- Engineering plates
- Glass

Select the build surface recommended for the material being printed.

---

# Using Brims

A brim increases the surface area attached to the build plate.

Advantages:

- Better corner retention
- Improved stability
- Easy removal

Brims are often the simplest solution for mild warping.

---

# Using Rafts

Rafts create a sacrificial base beneath the print.

Advantages:

- Excellent adhesion
- Useful for difficult engineering materials

Disadvantages:

- Increased print time
- Additional material use
- Rougher bottom surface

For PLA on PEI, rafts are rarely necessary.

---

# Enclosures

Printing inside an enclosure helps maintain a stable ambient temperature.

Benefits include:

- Reduced temperature gradients
- Less exposure to draughts
- Improved results with engineering materials

Enclosures are particularly beneficial for:

- ABS
- ASA
- Nylon
- Polycarbonate

Most PLA prints do not require an enclosure.

---

# Model Design Considerations

Design choices can reduce warping.

Examples include:

- Rounded corners instead of sharp corners
- Thicker base sections
- Chamfered edges
- Internal ribs
- Smaller contact areas divided into multiple components

Large flat surfaces are inherently more difficult to print successfully.

---

# Diagnosing Warping

When warping occurs, investigate in this order:

## Step 1

Did the first layer adhere correctly?

If not:

Resolve adhesion problems first.

---

## Step 2

Was the printer exposed to cold air?

Check:

- Windows
- Doors
- Air conditioning
- Fans

---

## Step 3

Is the material prone to warping?

ABS behaves very differently from PLA.

---

## Step 4

Is the model unusually large?

Large flat models naturally experience more shrinkage.

---

## Step 5

Would a brim solve the problem?

If the model has a small footprint, adding a brim is often the simplest solution.

---

# Common Mistakes

Avoid:

- Increasing nozzle temperature excessively.
- Using glue without cleaning the build plate.
- Ignoring room temperature.
- Printing ABS in a cold room.
- Assuming every corner lift is caused by poor adhesion.

Remember that adhesion and warping are closely related but are not the same problem.

---

# Best Practices

- Maintain a clean build plate.
- Use recommended temperatures.
- Avoid draughts.
- Add a brim for difficult prints.
- Print engineering materials inside an enclosure.
- Observe the first several layers of large prints.

---

# Summary

Warping occurs because plastic contracts as it cools. When cooling is uneven, internal stresses build until the model begins to lift from the build plate.

Preventing warping is a combination of good first-layer adhesion, controlled cooling, suitable environmental conditions and selecting the appropriate build surface. Understanding why different materials shrink allows you to choose the most effective solution rather than relying on trial and error.

---

## Review Questions

1. What causes warping?
2. Why are large flat models more susceptible to warping?
3. Which materials are most prone to warping?
4. How does an enclosure help reduce warping?
5. Why should first-layer quality always be checked before investigating other causes?

---

## Next Chapter

➡ Stringing
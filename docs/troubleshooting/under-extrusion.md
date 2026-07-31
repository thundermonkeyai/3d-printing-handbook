# Under-Extrusion

Under-extrusion occurs when the printer deposits **less filament than expected**. Instead of producing solid, continuous layers, the printer creates gaps, weak walls and inconsistent surfaces because insufficient plastic is being extruded.

Under-extrusion is one of the most common print quality problems and can have many causes, ranging from a partially clogged nozzle to incorrect slicer settings or filament feeding issues.

Fortunately, most cases can be diagnosed quickly using a systematic approach.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise the symptoms of under-extrusion.
- Understand the most common causes.
- Diagnose extrusion problems methodically.
- Restore consistent filament flow.
- Prevent future extrusion issues.

---

# What is Under-Extrusion?

Every movement of the print head assumes that a precise volume of filament is being deposited.

When less material is extruded than expected:

- Layers become thinner.
- Walls contain gaps.
- Internal structures weaken.
- Surface quality deteriorates.

Even small amounts of under-extrusion can noticeably reduce print strength.

---

# Typical Symptoms

Common signs include:

- Gaps between extrusion lines
- Missing sections of walls
- Thin or transparent layers
- Weak infill
- Poor layer bonding
- Holes in top surfaces
- Inconsistent extrusion width

In severe cases, the printer may appear to stop extruding entirely.

---

# Why Under-Extrusion Happens

The printer can only extrude filament that successfully travels through the entire extrusion system.

Problems may occur anywhere between:

- The filament spool
- The extruder
- The hotend
- The nozzle

Finding the restriction is the key to solving the problem.

---

# Cause 1: Partial Nozzle Clog

This is the most common cause.

A small amount of burnt plastic or debris reduces the opening inside the nozzle.

Symptoms include:

- Inconsistent flow
- Missing layers
- Clicking extruder
- Thin walls

## Solution

- Perform a cold pull.
- Clean the nozzle.
- Replace the nozzle if necessary.

---

# Cause 2: Wet Filament

Moist filament produces steam inside the hotend.

This disrupts the flow of molten plastic and causes inconsistent extrusion.

Additional symptoms include:

- Popping sounds
- Rough surfaces
- Stringing
- Bubbles

## Solution

Dry the filament before printing.

---

# Cause 3: Extruder Slipping

If the drive gears cannot grip the filament properly, insufficient material reaches the hotend.

Symptoms include:

- Clicking noises
- Ground filament
- Intermittent extrusion

Possible causes:

- Dirty drive gears
- Incorrect tension
- Worn gears

## Solution

- Clean the gears.
- Inspect for wear.
- Verify correct tension.

---

# Cause 4: Printing Too Fast

Every hotend has a maximum flow rate.

If the printer attempts to extrude filament faster than it can be melted:

- Extrusion decreases.
- Layers become thinner.
- Surface quality deteriorates.

## Solution

Reduce:

- Print speed
- Maximum volumetric flow
- Layer height if necessary

---

# Cause 5: Temperature Too Low

Filament that is not fully melted cannot flow smoothly through the nozzle.

Symptoms include:

- Under-extrusion
- Poor layer adhesion
- Clicking extruder

## Solution

Increase nozzle temperature in small increments (typically 5°C).

Stay within the manufacturer's recommended range.

---

# Cause 6: Filament Tangles

If the spool cannot rotate freely:

- Extrusion becomes intermittent.
- The extruder struggles to pull filament.
- Layers become inconsistent.

Always verify that the spool turns smoothly.

---

# Cause 7: Incorrect Flow Rate

Flow (sometimes called **Extrusion Multiplier**) controls how much plastic the slicer expects to extrude.

If set too low:

- Walls become thin.
- Top layers develop holes.
- Infill becomes sparse.

Unless calibration is required, leave flow at the default value provided by the printer profile.

---

# Cause 8: Worn Nozzle

A heavily worn nozzle may not produce predictable extrusion.

Although enlarged nozzles are often associated with over-extrusion, wear can also produce inconsistent flow.

Replace worn nozzles periodically.

---

# Diagnosing Under-Extrusion

Follow this sequence.

## Step 1

Check the filament.

- Dry?
- Correct material?
- Free to unwind?

---

## Step 2

Inspect the nozzle.

Look for:

- Partial clog
- Burnt plastic
- Damage

---

## Step 3

Inspect the extruder.

Check for:

- Plastic dust
- Slipping
- Worn gears

---

## Step 4

Verify temperatures.

Compare:

- Nozzle temperature
- Material recommendations
- Printer profile

---

## Step 5

Review slicer settings.

Inspect:

- Flow ratio
- Print speed
- Layer height
- Volumetric flow limits

---

# Test Prints

Useful calibration models include:

- Single-wall cube
- Flow calibration cube
- Extrusion test line
- Temperature tower

These help isolate whether the problem is mechanical or slicer-related.

---

# Prevention

Reduce the likelihood of under-extrusion by:

- Keeping filament dry.
- Cleaning the nozzle regularly.
- Replacing worn nozzles.
- Cleaning extruder gears.
- Using quality filament.
- Staying within recommended print speeds.

Routine maintenance prevents most extrusion problems.

---

# Common Mistakes

Avoid:

- Increasing flow without diagnosing the cause.
- Ignoring clicking noises.
- Continuing to print with a partially clogged nozzle.
- Printing wet filament.
- Changing multiple slicer settings simultaneously.

---

# Best Practices

- Begin with the simplest checks.
- Inspect the entire filament path.
- Test one change at a time.
- Keep spare nozzles available.
- Use manufacturer profiles as your starting point.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Thin walls | Partial clog | Inspect nozzle |
| Random missing layers | Extruder slipping | Clean drive gears |
| Clicking extruder | Nozzle restriction | Cold pull or replace nozzle |
| Weak infill | Flow too low | Check slicer profile |
| Rough inconsistent extrusion | Wet filament | Dry filament |

---

# Summary

Under-extrusion occurs whenever the printer deposits less filament than expected. Although it can have many causes, most cases are traced to partial nozzle clogs, wet filament, extruder slipping or incorrect printing temperatures.

By inspecting the filament path from spool to nozzle and changing only one variable at a time, under-extrusion can usually be resolved quickly without unnecessary adjustments to slicer settings.

---

## Review Questions

1. What is under-extrusion?
2. What is the most common cause of under-extrusion?
3. Why can wet filament reduce extrusion consistency?
4. Why should print speed be considered during diagnosis?
5. Why is it important to inspect the entire filament path rather than only the nozzle?

---

## Next Chapter

➡ Over-Extrusion
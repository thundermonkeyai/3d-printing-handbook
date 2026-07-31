# Troubleshooting Decision Trees

When a print fails, it is tempting to change several settings at once in the hope that one of them fixes the problem. Unfortunately, this often makes diagnosis more difficult because it becomes impossible to determine which change actually solved the issue.

Experienced users troubleshoot methodically by identifying the symptom, narrowing the possible causes and testing one change at a time.

This chapter provides a set of simple decision trees that can be followed whenever a print defect occurs.

---

# Learning Objectives

After completing this chapter you should be able to:

- Diagnose print failures systematically.
- Identify the most likely causes of common defects.
- Avoid unnecessary adjustments.
- Minimise wasted filament and print time.
- Build confidence in solving new problems independently.

---

# The Troubleshooting Process

Always follow the same sequence:

1. Identify the symptom.
2. Confirm when it occurs.
3. Eliminate the simplest causes first.
4. Change only one variable.
5. Repeat the test.

Skipping steps often makes diagnosis harder.

---

# General Troubleshooting Flow

```
Print Defect
      │
      ▼
Identify the Symptom
      │
      ▼
Mechanical?
Extrusion?
Adhesion?
Material?
Slicer?
      │
      ▼
Inspect the Printer
      │
      ▼
Change ONE Variable
      │
      ▼
Run Test Print
      │
      ▼
Problem Solved?
      │
 ┌────┴─────┐
 │          │
Yes        No
 │          │
Done   Continue Diagnosis
```

---

# First Layer Problems

```
Poor First Layer
        │
        ▼
Does the print stick?
        │
 ┌──────┴──────┐
 │             │
No            Yes
 │             │
Clean plate    Is first layer even?
 │             │
Recalibrate    │
               ▼
        Uneven extrusion?
               │
        ┌──────┴──────┐
        │             │
      Yes            No
        │             │
Inspect nozzle     Check Z-offset
```

Likely causes:

- Dirty build plate
- Incorrect first-layer height
- Incorrect bed temperature
- Wet filament
- Nozzle clog

---

# Warping

```
Corners Lifting
        │
        ▼
Material?
        │
 ┌──────┴───────────┐
 │                  │
PLA         PETG / ABS / ASA
 │                  │
Cooling?        Enclosure?
 │                  │
 ▼                  ▼
Bed adhesion?   Bed temperature?
 │                  │
 ▼                  ▼
Use brim?      Reduce drafts
```

Likely causes:

- Cooling too quickly
- Poor adhesion
- Low bed temperature
- Drafts
- Incorrect material profile

---

# Stringing

```
Strings Between Parts
          │
          ▼
Dry filament?
          │
 ┌────────┴────────┐
 │                 │
No                Yes
 │                 │
Dry filament   Temperature too high?
                    │
                    ▼
Retraction OK?
                    │
                    ▼
Travel moves?
```

Likely causes:

- Wet filament
- High nozzle temperature
- Retraction settings
- Travel path

---

# Under-Extrusion

```
Thin Walls
     │
     ▼
Extruder Clicking?
     │
┌────┴─────┐
│          │
Yes       No
│          │
Nozzle?   Flow?
│          │
▼          ▼
Cold pull  Slicer settings
```

Likely causes:

- Partial clog
- Extruder slipping
- Wet filament
- Flow too low
- Printing too fast

---

# Over-Extrusion

```
Walls Too Thick
       │
       ▼
Flow Modified?
       │
 ┌─────┴──────┐
 │            │
Yes          No
 │            │
Reset flow   Temperature?
              │
              ▼
Profile correct?
```

Likely causes:

- Flow too high
- Incorrect profile
- High temperature

---

# Layer Shifts

```
Layer Shift
     │
     ▼
X or Y?
     │
     ▼
Inspect belts
     │
     ▼
Loose pulley?
     │
     ▼
Collision?
     │
     ▼
Speed too high?
```

Likely causes:

- Loose belts
- Loose pulleys
- Nozzle collision
- Mechanical obstruction

---

# Ringing

```
Ripples After Corners
          │
          ▼
Printer Vibrating?
          │
          ▼
Belts Tight?
          │
          ▼
Acceleration Too High?
          │
          ▼
Stable Surface?
```

Likely causes:

- High acceleration
- Loose belts
- Frame vibration
- Unstable table

---

# Elephant's Foot

```
Bottom Bulges
      │
      ▼
First Layer Too Squashed?
      │
      ▼
Bed Temperature Too High?
      │
      ▼
Enable Compensation?
```

Likely causes:

- Z-offset
- High bed temperature
- Excessive first-layer flow

---

# Z Banding

```
Horizontal Bands
        │
        ▼
Regular Pattern?
        │
        ▼
Lead Screw Clean?
        │
        ▼
Lubricated?
        │
        ▼
Bent?
```

Likely causes:

- Dirty lead screw
- Bent lead screw
- Binding Z-axis
- Loose coupler

---

# Nozzle Clogs

```
Extrusion Stops
       │
       ▼
Partial or Complete?
       │
       ▼
Cold Pull
       │
       ▼
Still Blocked?
       │
       ▼
Replace Nozzle
```

Likely causes:

- Burnt filament
- Debris
- Abrasive filament wear
- Material contamination

---

# Heat Creep

```
Stops After Long Print?
          │
          ▼
Cooling Fan Running?
          │
 ┌────────┴─────────┐
 │                  │
No                Yes
 │                  │
Replace fan     Temperature?
                    │
                    ▼
Heatsink Clean?
```

Likely causes:

- Cooling fan failure
- Blocked airflow
- Excessive temperature

---

# Failed Supports

```
Support Failed
      │
      ▼
Detached?
      │
 ┌────┴────┐
 │         │
Yes       No
 │         │
Bed        Too thin?
Adhesion   │
           ▼
Orientation?
```

Likely causes:

- Poor adhesion
- Low support density
- Poor orientation
- High speed

---

# Dimensional Accuracy

```
Part Doesn't Fit
       │
       ▼
Too Large?
       │
 ┌─────┴─────┐
 │           │
Yes         No
 │           │
Flow?      Under-extrusion?
 │           │
 ▼           ▼
Elephant's Foot?
 │
 ▼
Calibration Cube
```

Likely causes:

- Flow calibration
- Elephant's Foot
- Mechanical play
- Material shrinkage

---

# Before Changing Slicer Settings

Always inspect:

- Build plate cleanliness
- Filament condition
- Nozzle condition
- Printer mechanics
- Belt tension
- Cooling fans

Many print defects are mechanical rather than slicer-related.

---

# The One Variable Rule

When troubleshooting:

✔ Change one setting.

✘ Do not change:

- Temperature
- Speed
- Flow
- Cooling
- Retraction

all at the same time.

Otherwise you will not know which adjustment solved the problem.

---

# Keeping Notes

Maintain a simple troubleshooting log.

Example:

| Print | Problem | Change Made | Result |
|--------|----------|-------------|--------|
| Cube | Stringing | Dried filament | Fixed |
| Gear | Warping | Added brim | Improved |
| Box | Under-extrusion | Replaced nozzle | Fixed |

A troubleshooting log quickly builds experience and prevents repeating the same mistakes.

---

# Troubleshooting Philosophy

The goal is not to memorise every possible defect.

Instead:

- Observe carefully.
- Diagnose logically.
- Test methodically.
- Learn from each print.

With experience, many problems can be identified within minutes simply by recognising familiar symptoms.

---

# Summary

Successful troubleshooting is a structured process rather than trial and error. By identifying the symptom, inspecting the printer, eliminating simple causes first and changing only one variable at a time, most print defects can be resolved quickly and consistently.

These decision trees provide a practical starting point for diagnosing common FDM printing problems and reinforce the importance of a systematic approach to problem solving.

---

## Review Questions

1. Why should only one setting be changed at a time during troubleshooting?
2. What should be inspected before changing slicer settings?
3. Why is identifying the symptom the first step in troubleshooting?
4. How can a troubleshooting log improve future prints?
5. Why are many print defects mechanical rather than slicer-related?

---

## End of Troubleshooting Section

You have now completed the Troubleshooting section. The chapters in this section provide a structured approach to diagnosing and resolving the most common FDM printing issues, from first-layer failures to dimensional accuracy problems. By following a systematic process rather than relying on guesswork, you can solve problems more efficiently, reduce wasted filament and achieve consistently high-quality prints.
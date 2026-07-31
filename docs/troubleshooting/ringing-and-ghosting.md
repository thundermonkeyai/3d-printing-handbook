# Ringing and Ghosting

Ringing, sometimes called **ghosting**, is a surface defect where faint ripples appear beside sharp corners and edges of a printed model. These ripples resemble echoes of the original feature and are caused by vibrations in the printer's motion system.

Unlike extrusion-related problems, ringing does not usually affect the structural integrity of a part. Instead, it primarily impacts appearance and dimensional precision.

Modern CoreXY and bedslinger printers are designed to minimise ringing through improved motion control and vibration compensation, but it can still occur if the printer is pushed beyond its mechanical limits.

---

# Learning Objectives

After completing this chapter you should be able to:

- Recognise ringing and ghosting defects.
- Understand why printer vibrations occur.
- Diagnose mechanical and slicer-related causes.
- Reduce ringing through appropriate printer settings.
- Prevent ringing with good maintenance practices.

---

# What is Ringing?

When the print head changes direction rapidly, inertia causes the printer's moving components to vibrate.

Although the printer immediately begins printing the next section, these vibrations continue briefly, causing slight positional errors.

The result is a series of diminishing ripples that appear after sharp features.

---

# Typical Symptoms

Ringing usually appears as:

- Repeating ripples beside corners
- Echoes of embossed text
- Waves extending from sharp edges
- Surface patterns that gradually fade away
- Repeated outlines around holes or features

The defect is usually most noticeable on smooth vertical walls.

---

# Ringing vs Ghosting

The terms are often used interchangeably.

Generally:

- **Ringing** refers to vibration marks caused by sudden movement.
- **Ghosting** describes the visible repeated image left behind.

Both describe the same underlying mechanical behaviour.

---

# Why Ringing Happens

The printer is constantly accelerating and decelerating.

Rapid direction changes cause:

- Print head vibration
- Bed vibration (on bedslinger printers)
- Frame vibration
- Belt oscillation

These movements continue briefly after the motion has changed.

---

# Cause 1: Print Speed Too High

Higher print speeds require greater acceleration.

Higher acceleration produces larger forces, increasing vibration.

## Symptoms

- Strong ripples
- Reduced print quality
- More visible defects on corners

## Solution

Reduce print speed.

Alternatively, reduce acceleration while maintaining reasonable print speeds.

---

# Cause 2: Excessive Acceleration

Acceleration determines how quickly the printer reaches its target speed.

Very aggressive acceleration settings may:

- Increase ringing
- Increase mechanical stress
- Reduce surface quality

Many modern printer profiles use carefully balanced acceleration values.

Avoid increasing them unnecessarily.

---

# Cause 3: Loose Belts

Loose belts allow slight movement before transmitting force to the carriage.

This increases oscillation.

Inspect belts for:

- Proper tension
- Wear
- Fraying
- Correct tracking

---

# Cause 4: Loose Components

Mechanical play amplifies vibration.

Inspect:

- Belt tensioners
- Toolhead mounting screws
- Build plate
- Frame fasteners
- Linear rail mounting screws

Even minor looseness can affect print quality.

---

# Cause 5: Flexible Surface

A printer placed on an unstable table may vibrate significantly during rapid movements.

Examples include:

- Folding tables
- Lightweight desks
- Uneven benches

A rigid, stable surface improves print quality.

---

# Cause 6: Heavy Print Head

The greater the moving mass, the greater the inertia.

Modern printers attempt to minimise moving weight through:

- Direct-drive optimisation
- Lightweight toolheads
- Improved frame design

Large aftermarket accessories may increase vibration.

---

# Input Shaping

Many modern printers use **Input Shaping** to reduce ringing.

Input Shaping works by predicting and compensating for vibrations before they occur.

Benefits include:

- Higher print speeds
- Cleaner corners
- Reduced ringing
- Improved surface finish

The Bambu Lab A1 performs automatic vibration compensation during calibration.

For most users, no manual adjustment is required.

---

# Diagnosing Ringing

Follow this sequence.

## Step 1

Inspect the defect.

Do ripples appear after sharp corners?

If yes:

Ringing is likely.

---

## Step 2

Inspect belts.

Check for:

- Proper tension
- Damage
- Loose tensioners

---

## Step 3

Inspect the printer.

Verify:

- Frame rigidity
- Toolhead mounting
- Build plate security

---

## Step 4

Review speed settings.

Consider:

- Print speed
- Outer wall speed
- Acceleration

---

## Step 5

Run a ringing test print.

Dedicated calibration models make changes easy to evaluate.

---

# Ringing Test Models

A ringing calibration model typically includes:

- Sharp corners
- Raised text
- Vertical walls

The resulting ripples make vibration easy to compare after each adjustment.

---

# Preventing Ringing

Reduce ringing by:

- Maintaining proper belt tension.
- Tightening loose fasteners.
- Using a rigid work surface.
- Keeping acceleration within sensible limits.
- Running vibration calibration after maintenance.

Modern printer profiles are usually well tuned and should be used as the starting point.

---

# Common Mistakes

Avoid:

- Tightening belts excessively.
- Increasing print speed unnecessarily.
- Ignoring loose fasteners.
- Assuming every ripple is caused by extrusion problems.
- Changing multiple motion settings simultaneously.

---

# Best Practices

- Perform regular mechanical inspections.
- Keep belts properly tensioned.
- Use the printer's recommended profiles.
- Run automatic calibration after major maintenance.
- Test changes one at a time.

---

# Troubleshooting Checklist

| Symptom | Most Likely Cause | First Action |
|---------|-------------------|--------------|
| Ripples after corners | Mechanical vibration | Inspect belts |
| Echoes beside embossed text | High acceleration | Reduce acceleration |
| Ringing increases with speed | Motion settings | Lower print speed |
| Vibration throughout printer | Unstable surface | Improve printer support |
| Persistent ringing | Loose components | Check fasteners |

---

# Summary

Ringing and ghosting are caused by vibrations in the printer's motion system during rapid changes in direction. Although they rarely cause print failure, they reduce surface quality and dimensional precision.

Maintaining a rigid, well-adjusted printer and avoiding unnecessarily aggressive motion settings will eliminate most ringing. Modern printers with automatic vibration compensation, such as the Bambu Lab A1, significantly reduce this issue while allowing faster print speeds.

---

## Review Questions

1. What causes ringing?
2. How does acceleration affect ringing?
3. Why can loose belts increase vibration?
4. What is Input Shaping?
5. Why is a rigid work surface important for print quality?

---

## Next Chapter

➡ Elephant's Foot
# docs/troubleshooting/stringing.md

# Stringing

Stringing is a print defect where fine strands of plastic appear between separate parts of a model. These thin strands resemble spider webs or hairs and are caused by molten filament leaking from the nozzle while it travels between printing locations.

Although stringing rarely causes a print to fail completely, it negatively affects appearance and often requires additional post-processing. Fortunately, it is usually straightforward to diagnose and correct.

Stringing is most commonly caused by a combination of **filament moisture**, **printing temperature** and **retraction settings**.

---

# Learning Objectives

After completing this chapter you should be able to:

- Identify stringing defects.
- Understand why stringing occurs.
- Diagnose the most common causes.
- Optimise retraction settings.
- Reduce or eliminate stringing through systematic testing.

---

# What is Stringing?

During printing, the nozzle frequently moves between separate sections of a model without extruding material.

Ideally:

- Extrusion stops.
- The nozzle travels.
- Extrusion resumes.

If molten plastic continues to leak during this travel movement, thin strands are left behind.

These strands are known as **strings**.

---

# Typical Symptoms

Stringing usually appears as:

- Fine hairs between parts
- Thin plastic webs
- Small blobs connected by strands
- Wispy filament around openings
- Plastic "cobwebs"

Stringing is often easiest to see on models with multiple towers or separated features.

---

# Why Stringing Happens

Stringing occurs when molten plastic escapes the nozzle during travel moves.

Several factors influence this behaviour:

- Filament moisture
- Nozzle temperature
- Retraction distance
- Retraction speed
- Travel speed
- Nozzle cleanliness
- Filament type

Usually, more than one factor contributes.

---

# Cause 1: Wet Filament

Moist filament is the most common cause of stringing.

As absorbed moisture turns to steam inside the hotend, it creates pressure that forces molten plastic from the nozzle.

Signs of wet filament include:

- Popping sounds
- Steam
- Bubbles
- Rough surfaces
- Increased stringing

## Solution

Dry the filament before printing.

This is particularly important for:

- PETG
- TPU
- Nylon
- ABS
- ASA

---

# Cause 2: Nozzle Temperature Too High

Higher temperatures reduce the viscosity of molten plastic.

The filament becomes more fluid and flows more easily.

While this improves layer bonding, it also makes unwanted leakage more likely.

## Symptoms

- Long strings
- Large blobs
- Oozing during travel

## Solution

Reduce nozzle temperature in small increments.

For example:

- Lower by 5°C.
- Test again.
- Repeat if necessary.

Do not reduce temperature below the material's recommended range.

---

# Cause 3: Insufficient Retraction

Retraction pulls molten filament slightly back into the nozzle before travel.

If retraction is insufficient:

- Pressure remains inside the hotend.
- Plastic continues to ooze.

## Solution

Increase retraction gradually.

Only make small adjustments before testing again.

---

# Cause 4: Slow Travel Speed

The longer the nozzle spends travelling, the more opportunity there is for plastic to leak.

## Solution

Increase travel speed where appropriate.

Fast travel reduces the time available for oozing.

---

# Cause 5: Dirty Nozzle

Burnt plastic attached to the outside of the nozzle can catch fine strands and drag them across the print.

Inspect for:

- Plastic build-up
- Burnt residue
- Carbon deposits

Clean the nozzle before further troubleshooting.

---

# Material Differences

Some materials naturally string more than others.

| Material | Stringing Tendency |
|-----------|-------------------|
| PLA | Low |
| PETG | Moderate to High |
| TPU | High |
| ABS | Moderate |
| ASA | Moderate |
| Nylon | High |

PETG is well known for producing fine strings if not properly dried and tuned.

---

# Retraction Settings

Retraction settings vary between printers.

The main settings include:

- Retraction distance
- Retraction speed
- Minimum travel distance
- Wipe movement
- Coasting (where supported)

Direct-drive printers generally require much less retraction than Bowden systems.

The Bambu Lab A1's default profiles are already well optimised and rarely require large adjustments.

---

# Travel Optimisation

Many slicers include options to reduce unnecessary travel.

Examples include:

- Avoid crossing perimeters
- Combing
- Wipe while retracting
- Travel optimisation

Reducing unnecessary travel also reduces opportunities for stringing.

---

# Performing a Stringing Test

A stringing test model consists of several small towers separated by gaps.

This allows you to evaluate:

- Retraction
- Temperature
- Travel behaviour

Change **only one setting** between tests.

Typical order:

1. Dry filament.
2. Reduce nozzle temperature.
3. Adjust retraction.
4. Increase travel speed.

---

# Diagnosing Stringing

Follow this sequence:

## Step 1

Is the filament dry?

If unsure:

Dry it before changing slicer settings.

---

## Step 2

Is the nozzle temperature appropriate?

Compare it with the filament manufacturer's recommendation.

---

## Step 3

Is the nozzle clean?

Remove any burnt plastic.

---

## Step 4

Are retraction settings appropriate?

Start with the slicer's default profile.

---

## Step 5

Run a stringing test print.

Compare the results after each adjustment.

---

# Removing Existing Strings

Minor stringing can usually be removed after printing.

Methods include:

- Fingernail
- Soft brush
- Hobby knife
- Heat gun (carefully)
- Small blowtorch (with experience)

Take care not to damage delicate features.

---

# Common Mistakes

Avoid:

- Increasing retraction excessively.
- Printing with wet filament.
- Changing multiple settings simultaneously.
- Ignoring nozzle cleanliness.
- Printing hotter than necessary.

---

# Best Practices

- Store filament correctly.
- Dry hygroscopic materials before printing.
- Use the recommended temperature range.
- Keep the nozzle clean.
- Test one variable at a time.
- Use dedicated stringing test models.

---

# Summary

Stringing occurs when molten filament leaks from the nozzle during travel movements. While retraction settings are often blamed, the most common cause is actually moisture in the filament, followed by excessive nozzle temperature.

A systematic approach—starting with dry filament, appropriate temperatures and a clean nozzle—will resolve the vast majority of stringing problems without extensive slicer tuning.

---

## Review Questions

1. What causes stringing?
2. Why does wet filament increase stringing?
3. How does retraction reduce stringing?
4. Why should temperature adjustments be made in small increments?
5. Why should only one setting be changed between test prints?

---

## Next Chapter

➡ Under-Extrusion
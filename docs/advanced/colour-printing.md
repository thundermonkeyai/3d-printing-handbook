# Colour Printing

Colour printing allows a single model to be produced using two or more colours of filament. Modern desktop printers can achieve this in several ways, ranging from simple manual filament changes to fully automated multi-material systems.

Colour can improve both the appearance and functionality of a printed object. Decorative models become more realistic, labels become easier to read and functional parts can use contrasting colours to identify moving components or assembly locations.

This chapter explains the different methods of colour printing, their advantages and limitations, and how to prepare models for successful multi-colour printing.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand the different methods of colour printing.
- Recognise the advantages and limitations of each approach.
- Prepare models for colour changes.
- Minimise filament waste during colour prints.
- Select the most appropriate colour printing technique for a project.

---

# Why Print in Multiple Colours?

Colour printing can serve both aesthetic and practical purposes.

Examples include:

- Decorative figurines
- Logos
- Signs
- Board game pieces
- Educational models
- Labels
- Organisers
- Product prototypes

Colour can also eliminate the need for painting after printing.

---

# Methods of Colour Printing

There are several common approaches.

## Manual Filament Changes

The simplest method is to pause the print and manually replace the filament.

Advantages:

- No additional hardware.
- Minimal cost.
- Excellent for simple colour changes.

Disadvantages:

- Requires supervision.
- Limited to colour changes at specific layer heights.

---

## Automatic Filament Systems

Some printers support automatic filament switching using dedicated hardware.

Examples include:

- Bambu Lab AMS
- Bambu Lab AMS Lite
- Other manufacturer multi-material systems

Advantages:

- Fully automatic.
- Multiple colours in a single print.
- Minimal user intervention.

Disadvantages:

- Additional hardware cost.
- Increased filament waste.
- Longer print times.

---

## Multi-Nozzle Printers

Some printers use multiple hotends.

Each nozzle contains a different filament.

Advantages:

- No colour purging between nozzles.
- Faster colour changes.
- Reduced material waste.

Disadvantages:

- More complex hardware.
- Additional calibration.
- Increased maintenance.

---

# Layer-Based Colour Changes

The simplest colour prints change colour at a specific layer.

Example:

```
White

────────

────────

Change filament

────────

────────

Black
```

Typical uses include:

- Signs
- Nameplates
- Logos
- Simple decorative objects

---

# Colour Changes Within a Layer

More advanced systems can change colour several times during the same layer.

This enables:

- Eyes on figurines
- Text
- Decorative patterns
- Logos
- Artwork

These prints require automatic filament changing hardware or multiple nozzles.

---

# Purging

Whenever a printer changes filament, some of the previous colour remains inside the nozzle.

To prevent colour contamination, the printer must extrude material until the new colour is clean.

This process is called **purging**.

Example:

```
Black → White

Black
Dark Grey
Grey
Light Grey
White
```

Only after the remaining black filament has been removed does the printer resume the model.

---

# Purge Towers

Many slicers create a separate object called a **purge tower**.

The printer deposits unwanted mixed-colour filament into this tower before returning to the model.

Example:

```
Model        Purge Tower

██████       ██
██████       ██
██████       ██
```

The purge tower is discarded after printing.

---

# Purge Waste

Colour printing can produce significantly more waste than single-colour printing.

The amount depends on:

- Number of colour changes
- Difference between colours
- Purge settings
- Printer hardware

Frequent colour changes on every layer can use considerably more filament than the model itself.

---

# Choosing Colours

Colour order affects waste.

For example:

```
Black → White
```

requires more purging than:

```
Grey → Black
```

because darker colours are more difficult to remove completely from the nozzle.

Planning colour order can reduce waste.

---

# Model Orientation

Colour printing is often influenced by model orientation.

A logo placed on the top surface may require only one colour change.

The same logo placed vertically on the side may require colour changes on many layers.

Thoughtful orientation can dramatically reduce print time and waste.

---

# Designing for Colour

When designing models specifically for colour printing:

- Separate colours cleanly.
- Avoid tiny isolated colour regions.
- Minimise unnecessary colour changes.
- Use contrasting colours for readability.
- Consider how the model will be printed.

Simple designs generally produce cleaner results.

---

# Colour Printing in Bambu Studio

Bambu Studio supports several colour workflows.

Typical process:

1. Import the model.
2. Assign colours to objects or painted regions.
3. Select the appropriate filament for each colour.
4. Slice the model.
5. Review the colour preview.
6. Check estimated purge waste.
7. Print the model.

The preview should always be reviewed before starting a long multi-colour print.

---

# Manual Colour Changes

Even without an automatic filament system, attractive colour prints are possible.

Examples include:

- Text on signs
- Layered artwork
- Nameplates
- Flat logos

The slicer can insert a pause at a chosen layer, allowing the filament to be changed manually before printing resumes.

This is an excellent technique for printers with a single extruder.

---

# Colour Printing and Functional Parts

Colour is not only decorative.

Examples include:

- Safety markings
- Assembly guides
- Cable identification
- Alignment indicators
- Tool organisation

Contrasting colours can make complex assemblies easier to understand and maintain.

---

# Common Mistakes

Avoid:

- Choosing colours with little contrast.
- Ignoring purge waste.
- Using unnecessary colour changes.
- Forgetting to preview painted regions.
- Expecting manual colour changes to work within a single layer.

---

# Best Practices

- Use the fewest colour changes necessary.
- Choose colours with good contrast.
- Review purge estimates before printing.
- Orient the model to reduce colour changes where possible.
- Use manual colour changes for simple two-colour prints if an automatic system is unavailable.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Colours mixed together | Insufficient purging | Increase purge volume if required |
| Wrong colour printed | Incorrect filament assignment | Review colour mapping before slicing |
| Excessive waste | Too many colour changes | Simplify the design or reduce colour transitions |
| Colour bleeding | Residual filament in nozzle | Allow complete purging before printing resumes |
| Very long print time | Frequent filament changes | Reduce the number of colour swaps where practical |

---

# Summary

Colour printing expands the capabilities of FDM printers by allowing multiple colours to be combined in a single model. Whether using manual filament changes, an automatic filament system or multiple nozzles, successful colour printing requires careful planning to balance appearance, print time and material waste.

For simple designs, manual colour changes are often sufficient. For more complex models with frequent colour transitions, automated multi-material systems provide greater flexibility at the cost of increased hardware complexity and purge waste.

---

## Review Questions

1. What are the three common methods of colour printing?
2. Why is purging necessary during colour changes?
3. What is the purpose of a purge tower?
4. Why does model orientation affect colour printing?
5. When is a manual filament change an effective solution?

---

## Next Chapter

➡ Multi-Material Printing
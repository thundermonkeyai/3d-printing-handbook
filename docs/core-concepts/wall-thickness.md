# Wall Thickness

## Learning Objectives

After completing this chapter you should be able to:

- Understand what walls (perimeters) are.
- Explain why walls contribute more to strength than infill.
- Select suitable wall counts.
- Design parts with printable wall thicknesses.

---

# Introduction

When beginners think about making a part stronger, they often increase the infill percentage.

In reality, the walls of a print usually contribute far more to its overall strength than the internal infill.

Understanding wall thickness is therefore one of the most valuable concepts in FDM printing.

---

# What Are Walls?

Walls—also called perimeters or shells—are the outer surfaces of a printed object.

Each wall is printed as a continuous extrusion around the outside of the model.

The slicer determines how many walls are printed.

---

# Wall Count

Typical wall counts are:

| Walls | Typical Use |
|--------|-------------|
| 2 | Decorative models |
| 3 | General printing |
| 4–5 | Functional parts |
| 6+ | Heavy-duty components |

Increasing walls often improves strength more efficiently than increasing infill.

---

# Wall Thickness

Wall thickness depends on:

- Nozzle diameter
- Extrusion width
- Number of walls

Example:

0.4 mm nozzle

3 walls

≈1.2 mm wall thickness

---

# Why Walls Matter

Most loads applied to printed parts are carried by the outer shell.

Increasing wall count improves:

- Strength
- Stiffness
- Impact resistance

while only modestly increasing print time.

---

# Designing Printable Walls

Very thin walls may disappear entirely if they are narrower than the nozzle can print.

Whenever possible, design wall thicknesses that are multiples of the extrusion width.

---

# Summary

- Walls provide much of a part's strength.
- Three walls are suitable for most prints.
- Functional parts often benefit from four or more walls.
- Proper wall design improves printability.

---

## Next Chapter

➡ Infill
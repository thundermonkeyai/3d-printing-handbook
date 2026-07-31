# Seam Position

Every time an FDM printer finishes one layer and begins the next, it must stop extruding, move to the start of the next layer and begin extruding again. This start and stop point creates a small mark on the surface of the print known as the **Z seam** or **layer seam**.

Although usually small, the seam can become one of the most visible imperfections on an otherwise excellent print. Modern slicers provide several methods for controlling where seams appear, allowing you to hide them, align them or distribute them depending on the model and your desired finish.

This chapter explains what seams are, why they occur and how to use seam positioning to improve the appearance of your prints.

---

# Learning Objectives

After completing this chapter you should be able to:

- Understand what the Z seam is.
- Recognise why seams occur.
- Compare the different seam positioning modes.
- Choose the most appropriate seam strategy for different models.
- Minimise visible seam artefacts.

---

# What is a Seam?

A seam is the point where one printed layer ends and the next begins.

Because extrusion starts and stops at this location, a tiny amount of extra material or a slight gap may be visible.

Viewed from the side, a seam appears as a vertical line running up the model.

```
     ______
    /      \
   |   •    |
   |   •    |
   |   •    |
   |   •    |
   |   •    |
    \______/

• = Seam
```

Every FDM print has a seam.

The goal is to make it as unobtrusive as possible.

---

# Why Seams Exist

Unlike injection moulding, FDM printing creates each layer individually.

Each layer requires the printer to:

1. Finish the perimeter.
2. Stop extrusion.
3. Move to the next layer.
4. Restart extrusion.

This unavoidable transition creates the seam.

Even with excellent calibration, completely eliminating the seam is not possible.

---

# Factors That Affect Seam Visibility

Several factors influence how noticeable a seam becomes:

- Layer height
- Pressure inside the nozzle
- Print speed
- Retraction settings
- Material
- Cooling
- Seam positioning strategy

Good printer calibration reduces seam visibility, while seam positioning determines **where** it appears.

---

# Seam Positioning Modes

Most modern slicers provide several seam placement strategies.

Although names vary slightly between slicers, the underlying concepts are similar.

---

# Rear (Aligned) Seam

The slicer places the seam in approximately the same location on every layer.

```
Front View

      ▲
      │
   ______
  /      \
 |        |
 |        |
 |        |
 |        |
 |   ●    |
  \______/

Back

● = Seam
```

Advantages:

- Creates a single clean seam.
- Easy to hide on the rear of a model.
- Produces predictable results.

Disadvantages:

- A visible vertical line may appear if the rear of the model is exposed.

Best suited for:

- Display models with a defined back.
- Boxes.
- Mechanical parts.

---

# Nearest

The printer begins each layer from the nearest possible point.

Advantages:

- Reduces travel moves.
- Slightly reduces print time.
- Can reduce stringing.

Disadvantages:

- Seams may wander across the surface.
- Cosmetic quality may be reduced.

Best suited for:

- Functional prints.
- Internal components.
- Parts where appearance is less important.

---

# Random

The seam location changes on every layer.

Advantages:

- Prevents a single visible seam.
- Avoids creating one obvious vertical line.

Disadvantages:

- Small surface marks appear over the entire model.
- Decorative prints may look rougher.

Best suited for:

- Organic textures.
- Fuzzy Skin.
- Models where random imperfections are less noticeable.

---

# Aligned

Some slicers distinguish **Aligned** from **Rear**.

The seam remains in roughly the same position but follows changes in the model geometry when necessary.

Advantages:

- Cleaner appearance.
- Consistent seam placement.

Disadvantages:

- Still produces a visible seam line.

---

# Smart or Automatic

Modern slicers such as Bambu Studio include intelligent seam placement.

The slicer analyses the geometry and attempts to hide seams on:

- Sharp corners
- Internal edges
- Hidden surfaces
- Natural changes in geometry

For many models, this provides the best balance between appearance and simplicity.

---

# Hiding Seams

A seam is far less noticeable when positioned on:

- Rear faces
- Sharp corners
- Internal cavities
- Vertical edges
- Hidden surfaces

A seam placed on the middle of a smooth curved face is usually very obvious.

---

# Corners Hide Seams

Sharp corners naturally conceal small imperfections.

```
┌─────┐
│     │
│     │
└─────┘

▲ Ideal seam location
```

Because the geometry already changes direction, the eye is less likely to notice the seam.

---

# Curved Surfaces

Smooth cylinders and rounded models provide nowhere to hide the seam.

For these models:

- Random seams may reduce the appearance of a single line.
- Smart seam placement often gives the best result.
- Painting or light sanding can further reduce visibility.

---

# Seams on Functional Parts

For mechanical components, appearance is often secondary.

In these cases:

- Nearest
- Rear
- Aligned

are generally acceptable.

Reducing print time may be more important than hiding the seam completely.

---

# Seam Position and Strength

The seam has only a small effect on part strength.

However, repeatedly placing the seam along one thin wall may slightly weaken that area.

For highly loaded parts, orient the model so that the seam does not coincide with the primary load path whenever practical.

---

# Combining Seam Position with Other Features

Seam positioning works particularly well alongside:

- Adaptive Layer Height
- Variable Layer Height
- Ironing
- Fuzzy Skin

These features improve different aspects of print quality and often complement one another.

---

# Viewing the Seam

Most slicers allow the seam to be previewed before printing.

Always inspect the preview for:

- Prominent vertical lines
- Visible facial features
- Logos
- Decorative surfaces

If necessary, adjust the seam strategy before starting the print.

---

# Common Mistakes

Avoid:

- Leaving the seam on the front of decorative models.
- Assuming random seams always improve appearance.
- Ignoring the preview.
- Changing seam settings without considering model orientation.
- Expecting seam placement alone to solve extrusion problems.

---

# Best Practices

- Place seams on hidden surfaces whenever possible.
- Use aligned or rear seams for display models with a defined back.
- Use smart seam placement for complex models.
- Use random seams only when a visible vertical line would be more distracting.
- Review the seam in Preview mode before printing.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Visible vertical line | Seam aligned on exposed surface | Move seam to rear or hidden edge |
| Surface covered in small blobs | Random seam | Try aligned or smart placement |
| Seam appears on face of model | Automatic placement unsuitable | Manually adjust seam position |
| Large blobs at seam | Pressure or extrusion issue | Check pressure advance, flow and temperature |
| Seam difficult to hide | Smooth cylindrical model | Consider random or smart seam placement |

---

# Summary

The Z seam is an unavoidable result of layer-based manufacturing, but its visibility can be greatly reduced through careful seam positioning. By understanding how different seam placement strategies work and choosing the most appropriate option for each model, you can significantly improve the appearance of printed parts without increasing print time.

For most decorative prints, placing the seam on a hidden edge or allowing the slicer to intelligently position it produces the best results.

---

## Review Questions

1. What is the Z seam?
2. Why does every FDM print have a seam?
3. What are the advantages of an aligned seam?
4. When might a random seam be preferable?
5. Why should the seam preview be checked before printing?

---

## Next Chapter

➡ Ironing
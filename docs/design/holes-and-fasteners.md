# Holes and Fasteners

Most functional 3D printed parts eventually need to be attached to something else. Whether assembling multiple printed components, mounting electronics or securing mechanical parts, correctly designing holes and fastener features is essential for producing reliable, durable assemblies.

Unlike machined components, FDM printed parts have unique characteristics that influence how holes print and how fasteners interact with the material. Understanding these characteristics allows you to design assemblies that are easier to print, assemble and maintain.

This chapter explains how to design holes, bosses and fastener features specifically for FDM printing.

---

# Learning Objectives

After completing this chapter you should be able to:

- Design printable holes.
- Understand the limitations of printed holes.
- Select appropriate fastening methods.
- Design strong screw bosses.
- Use inserts and captive nuts effectively.
- Create assemblies that are durable and easy to maintain.

---

# Why Fastener Design Matters

Fasteners allow printed parts to:

- Be assembled.
- Be disassembled.
- Be repaired.
- Be upgraded.
- Be reused.

Good fastener design improves both the strength and longevity of a printed object.

---

# Types of Fasteners

Common fastening methods include:

- Machine screws
- Wood screws
- Self-tapping screws
- Heat-set inserts
- Captive nuts
- Magnets
- Printed threads
- Pins
- Press-fit components

Each has advantages depending on the application.

---

# Designing Printable Holes

Printed holes rarely match their exact CAD dimensions.

This is because:

- Extrusion has width.
- Layers slightly overlap.
- Plastic expands before cooling.

As a result:

- Internal holes tend to print slightly undersized.
- External cylinders tend to print slightly oversized.

Always verify critical hole dimensions with test prints.

---

# Vertical Holes

Vertical holes generally produce the highest accuracy.

Example:

```
│
│
│
│
```

Advantages:

- Circular shape maintained.
- Better surface finish.
- Higher dimensional accuracy.

Whenever possible, orient critical holes vertically.

---

# Horizontal Holes

Horizontal holes present a greater challenge.

```
██████
██  ██
██████
```

The upper portion of the hole forms an overhang.

Possible issues:

- Slight sagging.
- Oval shape.
- Rough upper surface.

Large horizontal holes may require support or redesign.

---

# Hole Diameter Recommendations

As a general guideline:

Small holes often benefit from being designed slightly oversized.

Typical examples:

| Intended Size | Considerations |
|--------------:|----------------|
| <3 mm | Often drill after printing |
| 3–8 mm | Test print recommended |
| >8 mm | Usually prints well if properly oriented |

For precision applications, finish holes with a drill or reamer after printing.

---

# Countersunk Holes

Countersinks allow flat-head screws to sit flush.

Example:

```
 \    /
  \__/
   ||
```

Design considerations:

- Match the screw's head angle.
- Ensure sufficient surrounding material.
- Avoid extremely thin edges.

---

# Counterbored Holes

Counterbores create a flat-bottom recess for socket-head screws.

Example:

```
██████
██__██
██  ██
```

Advantages:

- Strong seating surface.
- Easy assembly.
- Suitable for cap screws.

Counterbores are commonly used in functional printed parts.

---

# Screw Bosses

A screw boss is a reinforced cylindrical feature designed to support a screw.

Example:

```
██████
██  ██
██  ██
██████
```

Good screw bosses:

- Have generous wall thickness.
- Blend smoothly into surrounding geometry.
- Include fillets where possible.

Avoid unsupported, thin bosses that may split during tightening.

---

# Self-Tapping Screws

Self-tapping screws cut their own threads into plastic.

Advantages:

- Simple.
- Low cost.
- No additional hardware.

Disadvantages:

- Plastic wears over repeated use.
- Overtightening may strip the hole.
- Limited service life.

Suitable for infrequently assembled parts.

---

# Machine Screws

Machine screws require a threaded insert or nut.

Advantages:

- Strong.
- Repeatable.
- Suitable for frequent disassembly.

Recommended for:

- Electronics enclosures.
- Mechanical assemblies.
- Serviceable products.

---

# Heat-Set Inserts

Heat-set inserts are brass threaded inserts installed using heat.

Example:

```
██████
██▓▓██
██▓▓██
██████
```

Advantages:

- Durable threads.
- Excellent pull-out resistance.
- Repeated assembly without wear.

For most functional designs, heat-set inserts provide the best long-term solution.

---

# Captive Nuts

Captive nuts are standard hex nuts held inside a printed recess.

Example:

```
██████
██⬢██
██████
```

Advantages:

- Extremely strong.
- Easily replaceable.
- Low cost.
- No heating required.

Design the recess carefully to prevent the nut from rotating during tightening.

---

# Magnets

Magnets provide a convenient fastening method for removable panels and covers.

Common applications:

- Tool holders.
- Storage boxes.
- Electronics covers.
- Modular accessories.

Design recesses with sufficient depth to hold the magnet securely using adhesive or a press fit.

---

# Pins and Dowels

Pins improve alignment during assembly.

Advantages:

- Accurate positioning.
- Increased strength.
- Easier assembly.

Printed pins are suitable for light-duty applications, while metal dowels offer greater precision and durability.

---

# Avoid Thin Material Around Holes

A hole positioned too close to an edge weakens the surrounding material.

Instead of:

```
█○
```

Prefer:

```
██○██
```

Provide enough surrounding material to resist cracking and deformation.

---

# Reinforce Load Paths

Fasteners transfer force into the surrounding plastic.

Improve strength by:

- Adding ribs.
- Increasing wall thickness locally.
- Using generous fillets.
- Avoiding abrupt changes in thickness.

The objective is to distribute the load rather than concentrating it.

---

# Fastener Access

Consider how the fastener will be installed.

Ensure there is enough room for:

- Screwdrivers.
- Hex keys.
- Socket drivers.
- Fingers during assembly.

Good accessibility makes maintenance much easier.

---

# Common Mistakes

Avoid:

- Designing holes at their exact nominal diameter without testing.
- Placing holes too close to edges.
- Overtightening self-tapping screws.
- Using printed threads where repeated assembly is expected.
- Forgetting tool access during assembly.

---

# Best Practices

- Prototype critical hole sizes.
- Orient important holes vertically where possible.
- Use counterbores or countersinks when appropriate.
- Prefer heat-set inserts or captive nuts for serviceable assemblies.
- Reinforce screw bosses with ribs and fillets.
- Design for easy assembly and maintenance.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Screw will not fit | Hole printed undersized | Increase hole diameter slightly or drill to final size |
| Hole cracked | Too little surrounding material | Increase wall thickness or reinforce the boss |
| Screw stripped the plastic | Self-tapping screw overtightened | Use a heat-set insert or captive nut |
| Nut rotates during tightening | Captive recess too loose | Reduce clearance or redesign the pocket |
| Screw difficult to reach | Poor access | Modify the design to provide adequate tool clearance |

---

# Summary

Well-designed holes and fastener features are essential for functional 3D printed assemblies. By understanding how holes print, selecting the appropriate fastening method and reinforcing load-bearing regions, you can create parts that assemble easily, withstand repeated use and remain serviceable throughout their lifetime.

The next chapter explores another common assembly method: snap-fit joints, which allow parts to be assembled without traditional fasteners.

---

## Review Questions

1. Why do printed holes often require dimensional compensation?
2. What are the advantages of vertical holes over horizontal holes?
3. When should heat-set inserts be preferred over self-tapping screws?
4. Why should holes not be placed too close to edges?
5. What design features improve the strength of screw bosses?

---

## Next Chapter

➡ Snap-Fits
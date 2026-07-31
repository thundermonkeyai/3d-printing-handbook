# Layers

## Learning Objectives

After completing this chapter you should be able to:

- Explain why FDM printing builds objects in layers.
- Understand how layer height affects print quality.
- Recognise the trade-offs between speed and resolution.
- Understand how layers influence strength.
- Choose appropriate layer heights for different applications.

---

# Introduction

Every object produced by an FDM printer is built from hundreds—or even thousands—of individual layers.

These layers are the defining characteristic of additive manufacturing. Unlike traditional manufacturing processes that remove or reshape material, FDM creates an object by stacking thin slices of molten plastic until the complete geometry is formed.

Once you understand layers, many slicer settings begin to make sense.

---

# What is a Layer?

Imagine slicing a loaf of bread.

Each slice represents one horizontal cross-section.

Now imagine rebuilding the loaf by stacking those slices again.

That is essentially how an FDM printer works.

The slicer divides a digital model into hundreds of horizontal slices.

The printer then deposits each slice individually.

---

# Layer Height

Layer height is the vertical thickness of each printed layer.

Typical values are:

| Layer Height | Typical Use |
|--------------|-------------|
| 0.08 mm | Miniatures, display models |
| 0.12 mm | High-quality prints |
| 0.16 mm | General purpose |
| 0.20 mm | Standard printing |
| 0.28 mm | Fast prototypes |

Smaller layer heights increase detail but require more layers.

More layers increase print time.

---

# Layer Height vs Print Time

Consider a model that is 100 mm tall.

| Layer Height | Layers Required |
|--------------|----------------|
| 0.10 mm | 1000 |
| 0.20 mm | 500 |
| 0.28 mm | 357 |

Doubling the layer height almost halves the number of layers.

This is one reason why larger layer heights print much faster.

---

# Surface Quality

Layer lines are most visible on curved or sloping surfaces.

Smaller layer heights reduce the "stair-step" effect.

However, extremely small layers are not always worthwhile.

The improvement in appearance often becomes less noticeable while print time increases significantly.

---

# Layer Bonding

Each new layer must bond with the previous one.

Good bonding depends upon:

- Correct temperature
- Clean extrusion
- Proper cooling
- Suitable print speed

Poor bonding results in weak parts regardless of how attractive the print appears.

---

# Adaptive Layer Heights

Modern slicers can automatically vary the layer height.

Large flat surfaces may use thicker layers.

Curved regions use thinner layers.

This improves quality while keeping print times reasonable.

---

# Choosing a Layer Height

As a general guide:

| Goal | Recommended Height |
|------|--------------------|
| Display model | 0.08–0.12 mm |
| Everyday printing | 0.20 mm |
| Functional prototype | 0.20–0.28 mm |
| Fast draft | 0.28 mm |

Remember that the "best" layer height depends on the purpose of the part.

---

# Common Misconceptions

## Smaller is Always Better

Not necessarily.

A beautifully detailed prototype that takes 20 hours to print may be unnecessary if the goal is simply to verify fit.

Always optimise for the purpose of the print.

---

# Summary

- Every print consists of stacked layers.
- Layer height affects quality, speed and strength.
- Smaller layers improve detail but increase print time.
- Good layer bonding is essential for strong parts.
- The best layer height depends on the application.

---

## Next Chapter

➡ Extrusion
# Extrusion

## Learning Objectives

After completing this chapter you should be able to:

- Explain what extrusion is.
- Understand how molten filament behaves.
- Recognise factors affecting extrusion quality.
- Identify common extrusion-related failures.

---

# Introduction

Extrusion is the heart of FDM printing.

Every visible feature of a printed object is created by depositing controlled lines of molten plastic.

The printer's job is not simply to melt plastic—it must melt it consistently, control its flow precisely, and deposit it exactly where required.

Even small variations in extrusion can affect the strength, appearance and dimensional accuracy of a part.

---

# The Extrusion Process

The process consists of four stages:

1. Filament is pushed into the hotend.
2. The filament softens as it is heated.
3. Pressure builds behind the nozzle.
4. Molten plastic exits the nozzle.

This process repeats continuously throughout the print.

---

# Extrusion Width

The nozzle diameter is not the same as the extrusion width.

For example:

| Nozzle | Typical Extrusion Width |
|---------|------------------------|
| 0.4 mm | 0.42–0.48 mm |
| 0.6 mm | 0.62–0.72 mm |

Slightly wider extrusion improves bonding between adjacent lines.

---

# Flow Rate

The slicer calculates exactly how much material should be deposited.

Too much material causes:

- Bulging walls
- Poor dimensions
- Surface defects

Too little material causes:

- Gaps
- Weak parts
- Poor layer adhesion

Modern printers perform automatic flow calibration to minimise these issues.

---

# Pressure Inside the Hotend

Extrusion is not instantaneous.

Pressure builds within the molten plastic before it exits the nozzle.

When the printer accelerates or slows down, this pressure changes.

Modern firmware compensates using techniques such as Pressure Advance.

Without compensation, corners may become rounded or overfilled.

---

# Extrusion Temperature

Each filament has an optimal temperature range.

If the temperature is too low:

- Poor layer bonding
- Under-extrusion
- Weak parts

If too high:

- Stringing
- Oozing
- Surface blemishes
- Material degradation

Temperature is one of the most important printing parameters.

---

# Common Extrusion Problems

| Symptom | Possible Cause |
|----------|----------------|
| Under-extrusion | Partial clog, low temperature |
| Over-extrusion | Incorrect flow rate |
| Stringing | High temperature, poor retraction |
| Blobs | Excess pressure |
| Gaps | Inconsistent extrusion |

Understanding these symptoms makes troubleshooting much easier.

---

# Summary

- Extrusion controls how material is deposited.
- Consistent flow is essential for quality.
- Temperature, pressure and flow all influence the final result.
- Most print defects originate from poor extrusion.

---

## Next Chapter

➡ Nozzles
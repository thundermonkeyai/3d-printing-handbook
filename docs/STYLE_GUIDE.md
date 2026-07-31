# Style Guide

This document defines the writing standards for the **3D Printing Handbook**.

Its purpose is to ensure the handbook remains consistent regardless of how many chapters or contributors it has.

If a rule in this document conflicts with an existing chapter, this guide takes precedence.

---

# Core Philosophy

The handbook should teach readers to **understand** desktop FDM 3D printing, not simply follow instructions.

Every chapter should answer:

- What is it?
- Why does it exist?
- How does it work?
- When should I use it?
- What can go wrong?
- How do I fix it?

The goal is to build transferable knowledge rather than memorisation.

---

# Audience

The handbook is written for:

- Beginners purchasing their first printer
- Hobbyists improving their skills
- Engineers using desktop FDM printers
- Software developers interested in manufacturing
- Makers building a workshop

Assume no previous knowledge unless explicitly stated.

---

# Tone of Voice

The handbook should be:

- Professional
- Friendly
- Technical
- Practical
- Evidence based

Avoid:

- Marketing language
- Hyperbole
- Clickbait
- Humour that dates quickly
- Personal opinions presented as facts

Good:

> PLA is generally the easiest filament to print because it has low thermal contraction and adheres well to most build plates.

Poor:

> PLA is amazing and everyone should use it.

---

# Writing Principles

## Explain Before Instructing

Whenever introducing a concept:

1. Explain what it is.
2. Explain why it matters.
3. Explain how it works.
4. Explain how to use it.

Do not assume the reader already understands the concept.

---

## Build Knowledge Progressively

Each chapter should introduce only the concepts necessary for that stage of learning.

Avoid referring to advanced topics before they have been explained.

---

## Prefer Clarity Over Brevity

The handbook is intended to be a reference.

Longer explanations are acceptable if they improve understanding.

Avoid unnecessary repetition.

---

## Be Vendor Neutral

Use the Bambu Lab A1 as the primary example.

Whenever possible explain concepts that apply across desktop FDM printers.

When advice is Bambu-specific, clearly identify it.

---

# Grammar

Use British English throughout the handbook.

Examples:

- Colour
- Centre
- Organisation
- Optimisation
- Aluminium

Use the Oxford comma consistently.

---

# Capitalisation

Use sentence case for headings.

Correct:

```markdown
## Filament storage
```

Incorrect:

```markdown
## Filament Storage
```

---

# File Naming

All filenames should:

- Use lowercase
- Use hyphens
- Avoid spaces

Good:

```text
filament-storage.md
```

Poor:

```text
Filament Storage.md
```

---

# Directory Naming

Directories should begin with a numeric prefix to preserve reading order.

Example:

```text
01-introduction
02-workshop
03-printer
```

---

# Markdown

Use ATX headings.

```markdown
# Heading 1

## Heading 2

### Heading 3
```

Do not skip heading levels.

---

# Lists

Use unordered lists unless sequence matters.

Good:

```markdown
- PLA
- PETG
- TPU
```

Numbered lists should only be used for:

- Procedures
- Ordered workflows
- Installation steps

---

# Tables

Use tables whenever comparing multiple options.

Example:

| Material | Ease of printing | Moisture sensitivity |
|----------|------------------|----------------------|
| PLA | Excellent | Low |
| PETG | Good | Moderate |

---

# Images

Every image should have:

- A descriptive filename
- Alt text
- A caption (where appropriate)

Store images under:

```text
docs/assets/images/
```

Avoid screenshots unless documenting software.

---

# Diagrams

Prefer diagrams created specifically for the handbook.

Recommended formats:

- Mermaid
- Draw.io
- SVG

Diagrams should explain concepts rather than decorate the page.

---

# Callouts

Use callouts consistently.

> **Note**
>
> Additional information.

---

> **Tip**
>
> Helpful practical advice.

---

> **Warning**
>
> Important safety or reliability information.

---

> **Example**
>
> A practical demonstration.

---

# Units

Use SI units throughout.

Examples:

- mm
- cm
- m
- °C
- g
- kg

Do not mix imperial and metric unless discussing manufacturer specifications.

---

# Terminology

Use consistent terminology.

Preferred terms:

| Preferred | Avoid |
|------------|-------|
| Build plate | Bed |
| Hotend | Print head |
| Filament | Plastic |
| Extruder | Feeder |
| Layer height | Resolution |
| Print profile | Preset |

The glossary is the authoritative source.

---

# Procedures

Procedures should follow this format.

## Objective

What the procedure accomplishes.

## Prerequisites

What is required.

## Steps

Numbered list.

## Verification

How to confirm success.

## Troubleshooting

Common issues.

---

# Chapter Template

Every chapter should begin with:

```markdown
# Chapter title

## Objectives

## Background

## Concepts

## Practical guidance

## Best practices

## Common mistakes

## Summary

## Next chapter
```

Not every section is mandatory, but this should be the default structure.

---

# Citations

Whenever possible:

- Link to manufacturer documentation.
- Cite official specifications.
- Avoid unsupported claims.

Clearly distinguish between:

- Manufacturer recommendations
- Community best practices
- Personal observations

---

# Repository Standards

One commit should represent one logical change.

Examples:

```
Add PETG drying guide

Expand first layer troubleshooting

Document Bambu Studio filament profiles
```

Avoid unrelated changes in the same commit.

---

# Versioning

Documentation follows Semantic Versioning.

Examples:

```
1.0.0
1.1.0
1.2.1
2.0.0
```

Major releases represent significant new capabilities.

Minor releases add new content.

Patch releases improve existing documentation.

---

# Guiding Principle

The handbook should remain useful five years from now.

Prefer explaining enduring engineering principles over documenting temporary software behaviour wherever practical.
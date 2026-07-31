# Contributing Guide

Thank you for your interest in contributing to the **3D Printing Handbook**.

This project aims to become a high-quality, engineering-focused reference for FDM 3D printing. Every contribution should improve the handbook's clarity, accuracy, and long-term maintainability.

---

# Project Philosophy

This handbook follows a few simple principles.

## Explain Why

Recommendations should explain the reasoning behind them.

Avoid statements like:

> Increase the nozzle temperature.

Instead explain:

- Why increasing the temperature helps.
- When it is appropriate.
- Potential side effects.
- Alternative solutions.

Readers should leave with understanding, not just instructions.

---

## Accuracy Over Speed

Correct information is more valuable than publishing quickly.

If uncertain:

- Mark content as requiring verification.
- Link to authoritative sources.
- Prefer caution over speculation.

---

## Practical First

Recommendations should reflect practical experience.

Whenever possible include:

- Advantages
- Disadvantages
- Typical use cases
- Limitations

---

## Vendor Neutral

Although this handbook uses the **Bambu Lab A1** as its reference printer, explanations should remain applicable to desktop FDM printers in general.

Avoid recommendations that only apply to one manufacturer unless clearly stated.

---

# Repository Structure

```text
docs/
    00-preface/
    01-introduction/
    02-workshop/
    03-printer/
    04-filament/
    05-bambu-studio/
    06-first-prints/
    07-projects/
    08-maintenance/
    09-troubleshooting/
    10-appendix/
```

---

# Writing Style

The handbook should read like professional engineering documentation.

Use:

- Clear language
- Short paragraphs
- Consistent terminology
- Active voice
- Markdown headings

Avoid:

- Marketing language
- Clickbait
- Unnecessary humour
- Personal opinions presented as fact

---

# Chapter Structure

Most chapters should follow this layout.

```markdown
# Chapter Title

## Objectives

## Background

## How It Works

## Practical Guidance

## Best Practices

## Common Mistakes

## Troubleshooting

## Summary

## Further Reading
```

Not every chapter needs every section, but this should be the default structure.

---

# Terminology

Use consistent terminology throughout the handbook.

Examples:

| Preferred | Avoid |
|------------|-------|
| Build plate | Bed (unless discussing heated bed specifically) |
| Hotend | Print head |
| Filament | Plastic |
| Extruder | Feeder |
| Layer height | Resolution |

A glossary is maintained separately.

---

# Markdown Standards

## Headings

Use sentence case.

Correct:

```markdown
## Filament storage
```

Incorrect:

```markdown
## Filament Storage
```

---

## Lists

Prefer unordered lists unless order matters.

Example:

```markdown
- PLA
- PETG
- TPU
```

---

## Tables

Use tables whenever comparing options.

Example:

| Material | Strength | Ease of printing |
|-----------|-----------|------------------|
| PLA | High | Excellent |
| PETG | Very high | Good |

---

## Images

Images should:

- Support the text.
- Be high resolution.
- Be clearly labelled.
- Include captions where appropriate.

Store images under:

```text
docs/assets/
```

---

# Diagrams

Prefer diagrams created specifically for this handbook.

Recommended formats:

- Mermaid
- SVG
- Draw.io
- Vector graphics

Avoid screenshots unless demonstrating software.

---

# Technical Accuracy

Whenever practical:

- Explain assumptions.
- Mention trade-offs.
- Distinguish between fact and opinion.
- Cite manufacturer specifications where appropriate.

---

# Versioning

This project follows Semantic Versioning.

Examples:

```
1.0.0
1.1.0
1.2.3
2.0.0
```

---

# Commit Messages

Prefer descriptive commit messages.

Good examples:

```
Add PLA storage chapter

Expand troubleshooting guide

Document hotend maintenance
```

Avoid:

```
Updates

Stuff

Fixes
```

---

# Pull Requests

Each pull request should ideally focus on a single topic.

Examples:

- Add PETG chapter
- Improve troubleshooting diagrams
- Correct nozzle temperature table

Large unrelated changes should be split into multiple pull requests.

---

# Reporting Issues

If you discover an error:

1. Describe the issue.
2. Explain why it is incorrect.
3. Suggest a correction if possible.
4. Reference reliable sources where appropriate.

---

# Future Improvements

Areas planned for expansion include:

- Additional materials
- CAD tutorials
- Resin printing
- Advanced printer tuning
- Multi-material workflows
- Workshop automation

---

Thank you for helping improve the handbook.
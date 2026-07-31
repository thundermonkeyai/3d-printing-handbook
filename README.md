# 3D Printing Handbook

> A comprehensive, open-source handbook for learning FDM 3D printing, with an initial focus on the **Bambu Lab A1** and the broader desktop 3D printing ecosystem.

---

## Project Vision

The goal of this project is to build a high-quality technical reference for hobbyists, makers, engineers, and software developers who want to understand **how FDM 3D printing works**, not just how to operate a printer.

Many online tutorials focus on following steps to achieve a successful print. This handbook takes a different approach by explaining the engineering principles behind those steps, helping readers develop transferable knowledge that applies across printers, slicers, and materials.

The handbook is written as a living document. It evolves over time as new technologies emerge, new materials become available, and practical experience is gained.

---

## Objectives

This handbook aims to:

- Explain the fundamentals of FDM 3D printing.
- Provide an in-depth guide to the Bambu Lab A1.
- Teach best practices rather than shortcuts.
- Document real-world projects and lessons learned.
- Serve as a long-term reference rather than a one-time tutorial.
- Remain vendor-neutral wherever possible while using the Bambu ecosystem as the primary example.

---

## Scope

Version 1.0 focuses on establishing a strong foundation.

Topics include:

- FDM printing fundamentals
- Workshop setup
- Bambu Lab A1 hardware
- Filament types and storage
- Bambu Studio
- First prints
- Maintenance
- Troubleshooting
- Project walkthroughs

Future releases will expand into:

- CAD and design for additive manufacturing
- Advanced materials
- Multi-colour printing
- Print optimisation
- Functional part design
- Electronics integration
- Workshop automation

---

## Guiding Principles

### Explain the "Why"

Recommendations should always explain the reasoning behind them.

Readers should understand:

- Why a setting exists.
- Why a particular material is recommended.
- Why a failure occurs.
- Why a solution works.

Understanding should take priority over memorisation.

---

### Practical First

Every recommendation should be based on practical experience whenever possible.

When multiple approaches exist, the handbook should explain:

- Advantages
- Disadvantages
- Cost
- Complexity
- Suitable use cases

---

### Progressive Learning

The handbook assumes no previous experience.

Concepts are introduced gradually, with each chapter building on previous knowledge.

The goal is to take a complete beginner from their first printer to designing and manufacturing their own functional parts.

---

### Living Documentation

This repository follows a documentation-as-code philosophy.

Documentation is version controlled, peer reviewable, and continuously improved through small incremental changes.

---

## Repository Structure

```text
docs/
├── 01-introduction/
├── 02-workshop/
├── 03-printer/
├── 04-filament/
├── 05-bambu-studio/
├── 06-first-prints/
├── 07-projects/
├── 08-maintenance/
├── 09-troubleshooting/
└── 10-appendix/
```

Additional project files:

```text
README.md
SUMMARY.md
CHANGELOG.md
CONTRIBUTING.md
LICENSE
mkdocs.yml
```

---

## Documentation Standards

Each chapter should aim to include:

- Objectives
- Background
- Practical guidance
- Best practices
- Common mistakes
- Troubleshooting tips
- Summary
- Further reading

Where appropriate, chapters will also include:

- Diagrams
- Tables
- Photographs
- Screenshots
- Decision trees
- Checklists

---

## Roadmap

### Version 1.0

- Repository structure
- Core handbook
- Workshop documentation
- Printer documentation
- PLA guide
- Bambu Studio guide
- First projects
- Basic maintenance

### Version 2.0

- CAD
- Fusion 360
- Design for manufacturing
- Functional printing

### Version 3.0

- PETG
- TPU
- ABS
- ASA
- Nylon
- Composite materials

### Version 4.0

- Multi-material printing
- AMS Lite
- Advanced tuning
- Workshop automation
- Electronics integration

---

## Intended Audience

This handbook is written for:

- Beginners purchasing their first printer.
- Hobbyists looking to improve print quality.
- Engineers using desktop FDM printers.
- Software developers exploring digital manufacturing.
- Makers building a workshop.

No previous experience with 3D printing is assumed.

---

## Status

The handbook is currently under active development.

Version 1.0 establishes the core knowledge required to become confident with desktop FDM printing.

Subsequent releases will expand both breadth and depth while maintaining backwards compatibility with earlier content where practical.

---

## License

This project is released under the MIT License.

See the `LICENSE` file for details.
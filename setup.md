# Setup Guide

This guide explains how to set up the **3D Printing Handbook** using **Python 3**, **Zensical**, **GitHub**, **GitHub Actions**, and **GitHub Pages**.

---

# Overview

The handbook is built as a static documentation website.

Technology stack:

* Python 3
* Zensical
* Git
* GitHub
* GitHub Actions
* GitHub Pages

The workflow is:

```text
Write Markdown
        ↓
Preview locally
        ↓
Commit
        ↓
Push to GitHub
        ↓
GitHub Actions
        ↓
GitHub Pages
```

---

# Prerequisites

Install the following:

* Python 3.10 or newer
* Git
* GitHub account

Verify the installation:

```bash
python3 --version
git --version
pip3 --version
```

Expected output:

```text
Python 3.x.x
git version x.x.x
pip x.x.x
```

---

# Clone the Repository

```bash
git clone https://github.com/<your-username>/3d-printing-handbook.git

cd 3d-printing-handbook
```

---

# Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it.

macOS / Linux

```bash
source .venv/bin/activate
```

Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

You should now see:

```text
(.venv)
```

---

# Install Zensical

Install Zensical into the virtual environment.

```bash
pip install zensical
```

Verify the installation:

```bash
zensical --version
```

Zensical is distributed as a Python package and is intended to be installed into a project virtual environment.

---

# Save Dependencies

Generate a requirements file.

```bash
pip freeze > requirements.txt
```

Future contributors can install everything with:

```bash
pip install -r requirements.txt
```

---

# Create the Project

If creating a brand-new documentation project:

```bash
zensical new .
```

This generates:

```text
.
├── .github/
│   └── workflows/
│       └── docs.yml
├── docs/
│   ├── index.md
│   └── markdown.md
└── zensical.toml
```

If you're converting an existing handbook, **do not run this command**. Instead, copy the generated files into the repository and keep your existing `docs/` directory.

---

# Repository Structure

Recommended layout:

```text
3d-printing-handbook/
│
├── docs/
│   ├── index.md
│   ├── introduction/
│   ├── hardware/
│   ├── filament/
│   ├── slicer/
│   ├── maintenance/
│   ├── troubleshooting/
│   ├── advanced/
│   ├── design/
│   ├── appendices/
│   └── assets/
│       ├── images/
│       └── diagrams/
│
├── zensical.toml
├── README.md
├── CHANGELOG.md
├── VERSION
├── LICENSE
├── requirements.txt
└── .github/
```

---

# Configure the Site

Project configuration lives in:

```text
zensical.toml
```

A minimal configuration is:

```toml
[project]
site_name = "3D Printing Handbook"
site_url = "https://yourusername.github.io/3d-printing-handbook/"
```

Unlike MkDocs, Zensical uses **TOML** instead of YAML for configuration.

---

# Preview While Writing

Start the local development server.

```bash
zensical serve
```

Open:

```text
http://127.0.0.1:8000
```

The documentation rebuilds automatically whenever a Markdown file changes.

---

# Build the Site

Generate the production site.

```bash
zensical build
```

The output is written to:

```text
site/
```

This directory contains the complete static website ready for deployment.

---

# Git Workflow

Typical development workflow:

```bash
git pull

git checkout -b feature/new-chapter
```

After editing:

```bash
git add .

git commit -m "Add new handbook chapter"

git push
```

---

# GitHub Actions

Projects created with `zensical new` include a GitHub Actions workflow for building and publishing documentation. Review and customise it if required for your repository.

---

# Enable GitHub Pages

On GitHub:

1. Open **Settings**.
2. Select **Pages**.
3. Set the deployment source to **GitHub Actions**.

Future pushes to the default branch will automatically rebuild and publish the handbook.

---

# Recommended .gitignore

```gitignore
.venv/
site/
__pycache__/
*.pyc
.DS_Store
.vscode/
.idea/
```

---

# Updating Zensical

Upgrade to the latest version.

```bash
pip install --upgrade zensical
```

Update the dependency file afterwards.

```bash
pip freeze > requirements.txt
```

---

# Verify the Installation

Run:

```bash
python3 --version

zensical --version

pip freeze

zensical serve
```

If the local preview opens successfully in your browser, the environment is correctly configured.

---

# Development Workflow

```text
Edit Markdown
        ↓
Save File
        ↓
Zensical rebuilds automatically
        ↓
Preview locally
        ↓
Commit
        ↓
Push
        ↓
GitHub Actions
        ↓
GitHub Pages
```

---

# Next Steps

* Move all handbook content into the `docs/` directory.
* Configure `zensical.toml`.
* Verify local previews with `zensical serve`.
* Enable GitHub Actions.
* Enable GitHub Pages.
* Publish Version 1.0.

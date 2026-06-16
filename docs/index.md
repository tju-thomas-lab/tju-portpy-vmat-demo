---
title: TJU PortPy VMAT Demo
---

# TJU PortPy VMAT Demo

Research demo that wraps the PortPy VMAT global optimal example in a FastAPI backend and a modern web UI for optimization runs, DVHs, dose slices, and solver health checks.

[View the repository on GitHub](https://github.com/tju-thomas-lab/tju-portpy-vmat-demo)

## What It Does

- Downloads PortPy benchmark patients on demand when configured locally.
- Runs the VMAT global optimal example programmatically.
- Displays DVHs, dose metrics, axial dose/contour slices, and solver logs.
- Supports run comparison and local artifact review.

## Current Outputs

- FastAPI services for patient download, optimization, run storage, and solver health.
- Next.js UI for dose review, DVH display, and optimization controls.
- Local artifact storage for generated runs.

## Methods

The project is a wrapper around PortPy examples and solver integrations. It focuses on usability, review workflow, and reproducible local experimentation rather than modifying PortPy optimization internals.

## Limitations

- Research prototype only; not a clinical system or medical device.
- Patient data, downloaded datasets, MOSEK licenses, virtual environments, and generated outputs are excluded from Git.
- PortPy licensing and solver licensing must be respected by users.

## Next Steps

- Add current UI screenshots to `docs/assets/`.
- Clean local-only keys and license files before public push.
- Add a lightweight public demo mode with sample metadata only.


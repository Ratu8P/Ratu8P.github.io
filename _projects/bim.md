---
layout: page
title: BIM Intelligent Toolbox
description: Rhino 8 plugin in C# that automates fabrication documentation.
permalink: /projects/bim/
nav: false
---

[← All projects]({{ '/projects/' | relative_url }})

*Jun 2025 - Dec 2025 · two-person project · C#, RhinoCommon, Rhino 8*

## Overview

A plugin for Rhino 8 that automates the repetitive documentation work around 3D-modeled building panels: filling in object attributes, producing material lists, and extracting fabrication drawings. I developed it together with one other engineer.

## The problem

Preparing fabrication documents from a 3D model is mostly manual: attributes have to be entered object by object, material quantities are measured by hand, and drawings are assembled one at a time. It is slow and easy to get wrong.

## What I built

- **Attribute autofill.** Ported an existing Python script to C# so it runs natively inside Rhino and fills object attributes automatically.
- **Material list generation.** Computes edge lengths and interior angles for each panel in panel-local coordinates, including handling for filleted shapes, and outputs a material list.
- **Fabrication drawing extraction.** Pulls the drawing data needed for fabrication out of the model.
- **Sidebar panel.** A dockable panel that exposes the tools and shows progress during long operations.

My collaborator built the three-view and elevation drawing layout, title block management, the AI chat assistant, and dimension checks.

## Stack

C#, RhinoCommon, Rhino 8.

The source code is private.

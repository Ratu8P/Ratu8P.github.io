---
layout: page
title: YVR-Voyage-Watch
description: Hackathon prototype for real-time airport monitoring with YOLOv8.
permalink: /projects/yvr-voyage-watch/
nav: false
---

[← All projects]({{ '/projects/' | relative_url }})

*Hackathon · Apr 2024 · Python, YOLOv8, OpenCV, Firebase*

## Overview

A prototype that watches camera feeds of an airport scene and flags events that staff would want to know about.

## What it detects

- **People counting** on live video
- **Fall detection**
- **Lost items**
- **Broken floor tiles**, using a model I trained for this project

Detection alerts are pushed to Firebase.

## Training the broken-tile model

The detector is a YOLOv8 model fine-tuned on a custom dataset with a single class. Training settings: Ultralytics YOLOv8, 100 epochs, 640 px images, batch size 38, on GPU. On the validation set it reached **0.84 mAP50-95**.

## Stack

Python, YOLOv8 (Ultralytics), OpenCV, Firebase.

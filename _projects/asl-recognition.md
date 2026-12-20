---
layout: page
title: ASL Recognition
description: Real-time American Sign Language letter recognition from hand keypoints.
permalink: /projects/asl-recognition/
nav: false
---

[← All projects]({{ '/projects/' | relative_url }})

*Computer vision · Python, PyTorch, MediaPipe*

## Overview

A hand-gesture recognizer for the American Sign Language alphabet. Instead of classifying camera images directly, it first extracts hand landmarks with MediaPipe and classifies those.

## Approach

- **Keypoints instead of pixels.** MediaPipe returns 21 hand landmarks with 3D coordinates, so each sample is a 63-value vector instead of an image. That shrinks the input a lot while keeping the hand's shape.
- **Lightweight model.** A small 1D CNN (two convolution layers and fully connected layers) classifies the 26 letters, which is cheap enough for real-time use on a webcam.
- **Pipeline.** Scripts for preprocessing and train/validation/test splitting, training, and a live inference entry point.
- **Data.** Trained on the public Kaggle ASL alphabet dataset.

## Known limits

The model was trained on left-hand samples only, so it works on left hands.

## Stack

Python, PyTorch, MediaPipe. [Code on GitHub](https://github.com/Ratu8P/ASL_Recognition)

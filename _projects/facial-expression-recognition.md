---
layout: page
title: Facial Expression Recognition
description: Transfer-learning comparison for emotion recognition, with Grad-CAM.
permalink: /projects/facial-expression-recognition/
nav: false
---

[← All projects]({{ '/projects/' | relative_url }})

*Deep learning · Python, TensorFlow/Keras*

## Overview

An emotion classifier trained on the KDEF face dataset, plus visualizations that show what the model looks at.

## Approach

- **Transfer learning.** Compared three ImageNet-pretrained backbones (ResNet50, InceptionV3, MobileNetV2), each with a pooling layer, a 512-unit dense layer with dropout, and a softmax output over the expression classes.
- **Data pipeline.** A preparation script that splits the data into train, validation and test sets, with image generators for training.
- **Grad-CAM.** Heatmaps over the face show which regions drive each prediction, which helps check what the model relies on.

## Stack

Python, TensorFlow/Keras. [Code on GitHub](https://github.com/Ratu8P/Emotion_Recognition)

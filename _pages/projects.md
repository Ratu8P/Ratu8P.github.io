---
layout: page
title: projects
permalink: /projects/
description: Selected projects, with what each one does and what I built.
nav: true
nav_order: 3
---

A few projects I'm happy to talk through in detail. Each one lists the problem, what I built, and the stack.

## BIM Intelligent Toolbox

*Rhino 8 plugin, C#. Jun 2025 - Dec 2025, two-person project.*

Fabrication drawings for 3D-modeled building panels are tedious to produce by hand. This plugin automates the repetitive documentation work inside Rhino.

- Attribute autofill for modeled objects, ported from a Python script to C#
- Material list generation, including edge length and interior angle calculation in panel-local coordinates and handling for filleted shapes
- Fabrication drawing extraction, plus a dockable sidebar panel with progress tracking

**Stack:** C#, RhinoCommon, Rhino 8. The source is private.

## YVR-Voyage-Watch

*Hackathon project, Apr 2024.*

A real-time monitoring prototype for airport scenes, built around YOLOv8 and OpenCV.

- People counting, fall detection and lost-item detection on live video
- Broken tile detection with a custom-trained model: YOLOv8 fine-tuned on a self-built dataset for 100 epochs on GPU, reaching 0.84 mAP50-95 on validation
- Detection alerts pushed to Firebase

**Stack:** Python, YOLOv8 (Ultralytics), OpenCV, Firebase.

## ASL Recognition

*Computer vision.*

Recognizes American Sign Language signs from camera input. Instead of classifying raw images, it extracts 3D hand keypoints with MediaPipe and feeds them to a lightweight CNN, which keeps the input small and the model fast.

**Stack:** Python, MediaPipe, CNN. [Code on GitHub](https://github.com/Ratu8P/ASL_Recognition)

## Scalable Distributed Ski Data System

*Java, AWS. May 2024 - Aug 2024.*

A backend that ingests and serves ski lift event data, designed to keep response times flat as the data grows from 1 million to 5 million records.

- Stateless HTTP API, which removed lock contention in the multi-threaded server
- JVM memory tuning to remove memory bottlenecks
- AWS load balancer and auto scaling for traffic surges, with per-request response times under 100ms
- Redis cache with LRU and expiry, cutting query latency from 200ms to 50ms
- Load tested with JMeter at 4,000 requests per second, tuning thread pools and message queue settings to fix blocking under peak load

**Stack:** Java, AWS EC2, Redis, RabbitMQ, JMeter. [Code on GitHub](https://github.com/Ratu8P/Ski_Resort_API-3.0)

## Facial Expression Recognition

*Deep learning, 2025.*

Classifies facial expressions on the KDEF face dataset using a fine-tuned InceptionV3 model, with Grad-CAM visualizations to check which regions of the face the model relies on.

**Stack:** Python, TensorFlow/Keras. [Code on GitHub](https://github.com/Ratu8P/Emotion_Recognition)

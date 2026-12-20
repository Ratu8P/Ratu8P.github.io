---
layout: page
title: Scalable Distributed Ski Data System
description: Java and AWS backend scaled from 1M to 5M lift records.
permalink: /projects/ski-data-system/
nav: false
---

[← All projects]({{ '/projects/' | relative_url }})

*May 2024 - Aug 2024 · Java, AWS EC2, RabbitMQ, Redis, JMeter*

## Overview

A backend that receives ski lift ride events from many clients and serves queries on them. The goal was to keep response times flat as the data grew from 1 million to 5 million records.

## Architecture

- **Client.** A multi-threaded load generator with configurable thread and request counts.
- **Server.** A stateless Java servlet HTTP API on AWS EC2. Being stateless removed lock contention between threads. It publishes each event to RabbitMQ.
- **Consumer.** Reads events from the queue and writes them to Redis.
- **Caching.** Redis with an LRU policy and expiry, which cut query latency from 200ms to 50ms and raised the cache hit rate.
- **Scaling.** An AWS load balancer with auto scaling absorbs traffic surges, with per-request response times kept under 100ms.

## Performance work

- Tuned JVM memory settings to remove memory bottlenecks.
- Load tested with JMeter at 4,000 requests per second, then tuned thread pools and message queue settings to fix deadlocks and blocking at peak load.

## Stack

Java, Servlets, AWS EC2, RabbitMQ, Redis, JMeter. [Code on GitHub](https://github.com/Ratu8P/Ski_Resort_API-3.0)

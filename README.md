# Memory Timing & Cache Behavior Analysis

## Overview
This project explores how memory access latency changes as data size increases, focusing on cache hierarchy and system performance.

The goal is to measure how different access patterns and data sizes impact execution time, and to observe when performance shifts from cache-efficient behavior to main memory access.

## Methodology
- Tested data sizes ranging from 1KB to 1GB
- Ran multiple trials (5 per test) to reduce noise and improve reliability
- Measured execution time for:
  - Sequential access (cache-friendly)
  - Random access (cache-unfriendly)

## Key Concepts
- Cache Hierarchy (L1, L2, L3, RAM)
- Spatial Locality
- Cache Misses
- Memory Access Patterns

## Results
- Performance remained fast at smaller data sizes due to cache efficiency
- A noticeable latency increase occurred around ~10MB, indicating reduced cache effectiveness
- Sequential access performed better than random access due to improved locality and fewer cache misses

## Interpretation
The results demonstrate how memory hierarchy impacts performance. As data exceeds cache capacity, increased cache misses force reliance on slower main memory, leading to higher latency.

## What I Learned
- How memory access patterns affect performance
- The importance of cache-aware programming
- How to design experiments that reduce noise and produce reliable results
- How low-level system behavior influences high-level application performance

## Tech Stack
- C
- Linux

## How to Run
gcc memory_test.c -o memory_test
./memory_test

---
type: overview
title: "halo repository map"
description: "Source navigation, workflow boundaries and checks for halo."
tags: [architecture, operations]
---

# halo repository map

## From training configuration to a recoverable run

Start with the example configuration and trace the launcher into the trainer. Pair the parallelism layout with the hardware assumptions and kernel selection before interpreting throughput or memory use.

### How to verify the change

Compare a resumed run with an uninterrupted one at the same step. Check the configuration, data position and checkpoint ownership. CPU conventions alone cannot validate GPU kernels.

[Implementation and test locations](source-index.md)

Trace an example configuration through the training launcher to trainers, parallelism, kernels and callbacks. Review checkpoint tools and distinguish CPU checks from distributed benchmarks.

## Source guide

[README](../../README.md) · [Engineering instructions](../../AGENTS.md)

- [What is Halo](../../README.md#what-is-halo)
- [Halo Competition](../../README.md#halo-competition)
- [Why Halo](../../README.md#why-halo)
- [Latest updates](../../README.md#latest-updates)
- [Quick start](../../README.md#quick-start)
- [Documentation](../../README.md#documentation)
- [Repository layout](../../README.md#repository-layout)
- [Benchmarks](../../README.md#benchmarks)
- [Parallelism](../../README.md#parallelism)
- [Optimizations](../../README.md#optimizations)
- [Built with AI](../../README.md#built-with-ai)
- [Acknowledgments](../../README.md#acknowledgments)
- [License](../../README.md#license)

## Evidence

Mapped on 2026-12-29 from README blob `8cbdbededbaa2bd2e903b33984bcd1dd29717b51`. This guide describes repository documentation. Verify implementation and deployment separately.

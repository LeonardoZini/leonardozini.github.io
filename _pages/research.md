---
layout: page
title: research
permalink: /research/
description: Research projects in vector graphics and diffusion language models.
nav: true
nav_order: 0
---

## Vector graphics

### A Scalable Vector Graphics Latent Space

**ECCV 2026.** A continuous representation that encodes SVG paths as compact vectors and reconstructs their geometry. The latent space supports downstream tasks such as SVG generation and compression.

[Paper](https://arxiv.org/abs/2608.21893) · [Model](https://huggingface.co/lzini/SLS)

### vHector and HeisenVec

**NeurIPS 2025, Datasets and Benchmarks.** vHector generates editable SVGs from text. HeisenVec provides standardized SVGs paired with captions for training and evaluation.

[Paper](https://openreview.net/forum?id=diYaFg8pqm) · [Code](https://github.com/LeonardoZini/vHector) · [8B model](https://huggingface.co/lzini/vHector-8B) · [3B model](https://huggingface.co/lzini/vHector-3B) · [Dataset](https://huggingface.co/datasets/aimagelab/HeisenVec)

### SVGauge and SVG-Score

These projects study how to evaluate generated SVGs against human judgments. SVGauge measures visual fidelity and alignment with the prompt. SVG-Score extends this research with a dedicated human-aligned evaluation framework.

[SVGauge paper](https://arxiv.org/abs/2509.07127) · [SVG-Score preprint](https://arxiv.org/abs/2609.03806)

## Diffusion language models

### Diffusion Language Models: An Experimental Analysis

An empirical study of diffusion language models and their generation behavior.

[Paper](https://arxiv.org/abs/2606.19475)

---
title: "Sample post: softmax temperature"
date: 2026-12-06
draft: true
tags: [ml, llm]
summary: "A sample post showing math, code and a table. Delete or edit it."
---

This is a **draft** sample post (it is not published until you remove `draft: true`).
It exists to show what a deep-dive post can contain.

## Math

Softmax with temperature $T$:

$$
p_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}
$$

As $T \to 0$ the distribution approaches argmax; as $T \to \infty$ it approaches uniform.

## Code

```python
import numpy as np

def softmax(z, T=1.0):
    z = np.asarray(z) / T
    z -= z.max()  # numerical stability
    e = np.exp(z)
    return e / e.sum()
```

## Table

| T   | Behaviour            |
|-----|----------------------|
| 0.2 | Almost deterministic |
| 1.0 | Original logits      |
| 3.0 | Close to uniform     |

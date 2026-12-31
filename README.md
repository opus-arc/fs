# fs

A general-purpose C++ library for numerical optimization and equation solving.

| Interface | Mathematical formulation |
| --- | --- |
| `fs::minimize` | $\displaystyle \arg\min_{\mathbf{x}\in\Omega} f(\mathbf{x})$ |
| `fs::maximize` | $\displaystyle \arg\max_{\mathbf{x}\in\Omega} f(\mathbf{x})$ |
| `fs::root` | $\displaystyle F(\mathbf{x})=\mathbf{0}$ |
| `fs::least_squares` | $\displaystyle \arg\min_{\mathbf{x}\in\Omega} \lVert F(\mathbf{x})\rVert_2^2$ |

where

$$
\Omega\subseteq\mathbb{R}^n,\qquad
f:\Omega\rightarrow\mathbb{R},\qquad
F:\Omega\rightarrow\mathbb{R}^m.
$$

Designed for both differentiable and non-differentiable functions, with or without analytical derivatives.

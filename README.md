# Hilbert Evolution Algebras: Question 46 (`arXiv:2610.22248`, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](HilbertEvolutionAlgebras.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science PR #4991](https://img.shields.io/badge/unsolved--science-PR%20%234991-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4991)

This repository contains a standalone, from-first-principles Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and independent Python verification resolving **Question 46** (*Hilbert evolution algebras*, `\label{q:hilbert}`) from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026; catalog ID `FORM-20857`).

## Summary of Results

Question 46 asks:
1. **Part 1 (Uniqueness of the natural orthonormal basis):** *If the square of a Hilbert evolution algebra is dense, is its natural orthonormal basis unique up to permutation and unimodular scalars?*
2. **Part 2 (Derivations and automorphisms):** *Describe bounded derivations and automorphisms, and the spectral theory of the evolution operator.*

We prove:

- **Negative Resolution of Question 46 (Part 1):** The answer is **NO**. On the real Hilbert space $\ell^2(\mathbb{N}, \mathbb{R})$ (constructed from scratch in Lean 4 from $\mathbb{Q}$ and Cauchy reals $\mathbb{R}$, with Cauchy–Schwarz and Cauchy completeness proved from first principles), the Hilbert evolution algebra with standard orthonormal basis $`\{e_n\}_{n \in \mathbb{N}}`$ and multiplication

  $$e_0^2 = \frac{1}{2} e_0, \qquad e_1^2 = \frac{1}{2} e_0, \qquad e_n^2 = \frac{1}{2^n} e_{n-1} \quad (n \ge 2)$$

  is **contractive** ($`\|x \cdot y\|_2 \le \|x\|_2 \|y\|_2`$), **Hilbert–Schmidt** ($`\sum_{n=0}^{\infty} \|e_n^2\|_2^2 = 7/12 < 1`$), **non-degenerate** ($`e_n^2 \ne 0`$ for all $n$ and $\mathrm{Ann}(H) = \{0\}$), and has **dense square** (in fact, every finitely supported vector $`z \in c_{00}(\mathbb{N})`$ is a single product $z = x \cdot y$). Yet it possesses an uncountable $O(2)$ family of natural orthonormal bases

  $$f_0 = a e_0 + b e_1, \qquad f_1 = -b e_0 + a e_1, \qquad f_n = e_n \quad (n \ge 2) \qquad (a^2 + b^2 = 1),$$

  including the explicit rational Pythagorean basis $(a, b) = (3/5, 4/5)$, which is not equivalent to $`\{e_n\}`$ under permutation and unimodular ($\pm 1$) scaling.

- **Sharp Positive Uniqueness Theorem:** The functional-analytic obstruction in infinite dimensions is the decoupling of dense range ($\overline{H^2} = H$) from injectivity of the multiplication-envelope operator $T : \ell^1(\mathbb{N}) \to \ell^2(\mathbb{N})$, $`T(a) = \sum_{n=0}^{\infty} a_n e_n^2`$. Whenever $`\{e_n^2\}`$ is $\ell^1$-linearly independent ($\ker T = \{0\}$), every natural orthonormal basis of $H$ is unique up to permutation and unimodular scalars.

- **Structure of Bounded Automorphisms and Bounded Derivations (Question 46, Part 2):** For any $\ell^1$-independent Hilbert evolution algebra on $\ell^2(\mathbb{N}, \mathbb{R})$:
  1. Every bounded algebra automorphism is **monomial** ($`\varphi(e_n) = c_n e_{\sigma(n)}`$ for a bijection $\sigma : \mathbb{N} \to \mathbb{N}$ and nonzero scalars $`c_n`$).
  2. Every bounded derivation $D$ is **diagonal** ($`D(e_n) = d_n e_n`$) and satisfies the graph scaling law $`d_k = 2 d_n`$ whenever $`\langle e_n^2, e_k \rangle \ne 0`$.
  3. **Infinite-path vanishing theorem:** Any bounded derivation vanishes identically at every vertex $n$ initiating an infinite directed path $n = p(0) \to p(1) \to p(2) \to \dots$ in the associated digraph, because boundedness forbids exponential growth $`|d_{p(m)}| = 2^m |d_n|`$.

*(Scope note: The spectral theory of the evolution operator in Question 46 Part 2 remains open.)*

## Files

- `HilbertEvolutionAlgebras.lean` — 4,140-line standalone pure Lean 4 (`v4.36.0`, `Init`-only) formalization.
- `lean-toolchain` — `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification and hygiene script.
- `REPORT.md` — Full technical report with theorem statements, axiom audit, and verification details.
- `LICENSE` — MIT License.

## Verification

```bash
lean HilbertEvolutionAlgebras.lean
python3 verify_all.py
```

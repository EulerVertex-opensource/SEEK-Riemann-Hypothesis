---
type: definition
title: "Orthogonal sum with the opposite of the first Hermitian space"
status: draft
depends_on: [grh_space_2, grh_flip_space, grh_weil_data, grh_to_adele_2, grh_std_form_2, grh_norm_neg_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipSum"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "83-83"
  statement_hash: "55cc77152549"
  proof_hash: "891fc95961e1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ and let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in the Weil data. Let $`\iota`$ and $`\iota''`$ be finite index sets with sign functions $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon''\colon\iota''\to\mathbb Z^\times`$.

For a finite index set $`I`$ and a sign function $`s\colon I\to\mathbb Z^\times=\{1,-1\}`$, a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,I,s)`$ consists of a matrix $`J\in\mathrm{Mat}_{I\times I}(E)`$, a point $`x\in\mathrm{GL}_{I}(\mathbb A_E)`$, and the Gram identity
```math
x^*J_{\mathbb A}x=J_{s,\mathbb A}.
```
Here $`x^*`$ is the conjugate transpose of the underlying matrix, $`J_{\mathbb A}`$ is obtained by applying the [diagonal embedding](grh_to_adele_2.md) $`E\to\mathbb A_E`$ entrywise, using the embeddings $`\Phi_w`$ and the diagonal map into the finite adeles, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is the diagonal matrix with diagonal $`s`$ at every infinite place and the identity matrix at the finite places.

Given such spaces $`V`$ for $`(E,\iota,\varepsilon)`$ and $`V''`$ for $`(E,\iota'',\varepsilon'')`$, let $`c`$ be the fixed [unit of norm](grh_norm_neg_one.md) $`-1`$ of the integral finite adeles, viewed as a finite idele, with $`\bar c c=-1`$. Bars on finite ideles denote the involution induced by CM conjugation. Set
```math
\lambda=(\mathbf 1,\bar c\,\bar\alpha\,\alpha^{-1})\in\mathbb A_E^\times,
```
where $`\mathbf 1`$ has component $`1`$ at each infinite place. We write $`U=V^-\oplus V''`$ for the orthogonal sum of the [opposite space](grh_flip_space.md) $`V^-`$ and $`V''`$: the space on $`\iota\sqcup\iota''`$ with sign function $`s`$ equal to $`-\varepsilon`$ on the first summand and $`\varepsilon''`$ on the second. Its matrix and point are
```math
J_U=\begin{pmatrix}-J_V&0\\0&J_{V''}\end{pmatrix},\qquad
x_U=\begin{pmatrix}\lambda x_V&0\\0&x_{V''}\end{pmatrix},
```
where $`\lambda`$ multiplies $`x_V`$ as a scalar matrix. Its Gram identity is
```math
x_U^*(J_U)_{\mathbb A}x_U=J_{s,\mathbb A}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L83-L83)

```lean
/-- For hermitian spaces V and V'', the orthogonal sum V⁻ ⊕ V'' of V with its form negated and
V''. -/
noncomputable abbrev flipSum (V : Space E ι ε) (V'' : Space E _ ε'') := (flipSpace V).sum V''
```

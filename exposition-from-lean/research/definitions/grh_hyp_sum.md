---
type: definition
title: "Orthogonal Sum with a Framed Hyperbolic Space"
status: draft
depends_on: [grh_hyp_space, grh_weil_data, grh_space_2, grh_norm_neg_one, grh_trace_one, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hypSum"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "70-70"
  statement_hash: "9f63979e4d7f"
  proof_hash: "be27cdf42222"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n_0`$ and $`p`$ be finite index sets, let $`s_0\colon n_0\to\mathbb Z^\times=\{+1,-1\}`$, and let $`V_0`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) over $`E`$ on $`n_0`$ with signs $`s_0`$, Gram matrix $`J_0`$, and invertible adelic frame $`x_0`$.

We write $`\mathbb H_p\oplus V_0`$ for the following Hermitian space with a chosen adelic point on the disjoint union $`S=(p\sqcup p)\sqcup n_0`$. Its sign function $`s`$ is $`+1`$ on the first copy of $`p`$, $`-1`$ on the second, and $`s_0`$ on $`n_0`$. Write $`I_p`$ for the identity matrix indexed by $`p`$. The Gram matrix over $`E`$ and the frame in $`\mathrm{GL}_S(\mathbb A_E)`$ are

```math
J=\mathrm{diag}\!\left(\begin{pmatrix}0&I_p\\ I_p&0\end{pmatrix},J_0\right),
\qquad x=\mathrm{diag}(x_H,x_0).
```

Here $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. The first block, with Gram matrix $`\begin{pmatrix}0&I_p\\ I_p&0\end{pmatrix}`$ and frame $`x_H`$, is the [hyperbolic Hermitian space](grh_hyp_space.md) $`\mathbb H_p`$. Let $`c`$ be the finite adele underlying the [chosen integral finite adele unit of norm](grh_norm_neg_one.md) $`-1`$, the chosen unit of the everywhere-integral finite adeles with $`\bar c c=-1`$. Let $`\epsilon`$ be the image in $`\mathbb A_{E,f}`$ of the designated algebraic integer $`\tau_{\mathcal W}`$, the [trace-one element](grh_trace_one.md) of the Weil datum, whose sum with its CM conjugate is $`1`$. The hyperbolic frame $`x_H`$ has the same matrix $`x_{H,w}`$ at every infinite place $`w`$ and the single finite-adelic matrix $`x_{H,f}`$ given by

```math
x_{H,w}=\frac1{\sqrt2}\begin{pmatrix}I_p&-I_p\\ I_p&I_p\end{pmatrix},
\qquad x_{H,f}=\begin{pmatrix}I_p&-cI_p\\ \epsilon I_p&c\bar\epsilon I_p\end{pmatrix}.
```

Their inverses are $`2^{-1/2}\begin{pmatrix}I_p&I_p\\-I_p&I_p\end{pmatrix}`$ and $`\begin{pmatrix}\bar\epsilon I_p&I_p\\\bar c\epsilon I_p&-\bar c I_p\end{pmatrix}`$, respectively. Bars on finite adeles denote the involution induced by CM conjugation.

The frame satisfies the required identity

```math
x^\dagger J_{\mathbb A}x=J_{s,\mathbb A}.
```

Here $`\dagger`$ is conjugate transpose and $`J_{\mathbb A}`$ is obtained by mapping $`J`$ entrywise into the adeles via the chosen embeddings at the infinite places and the canonical map at the finite factor. The right-hand side, the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$, has diagonal matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite factor. The allowed index sets include the empty set.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L70-L70)

```lean
/-- The orthogonal sum of hyperbolic space of rank 2p and V₀. -/
def hypSum := (hypSpace E p).sum V₀
```

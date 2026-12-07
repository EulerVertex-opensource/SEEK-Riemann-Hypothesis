---
type: lemma
title: "Strict positivity of the squared K-type norm"
status: draft
source:
  kind: note
depends_on: [grh_integrable_of_compact_space]
uses_definitions: [grh_hc_param_2, grh_k_type_norm_sq, grh_haar_k, grh_weight_minors]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "kTypeNormSq_pos"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "62-64"
  statement_hash: "2ed0d4d9f660"
  proof_hash: "f6866aa481b3"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`l:n\to\mathbb Z`$ be any [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$. Write $`K_\varepsilon`$ for the maximal compact subgroup and $`dk_\varepsilon`$ for its [Haar measure](../definitions/grh_haar_k.md), normalized so that $`K_\varepsilon`$ has measure $`1`$. Then the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm satisfies
```math
\|m_l\|^2_{L^2(K_\varepsilon)}=\int_{K_\varepsilon} |m_l(k)|^2\,dk_\varepsilon>0.
```
Here, viewing $`k`$ as a complex matrix, the [weight-minor function](../definitions/grh_weight_minors.md) is
```math
m_l(k)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\det k[S_t,S_t]}{\begin{cases}\det k,&t\leq0,\\1,&t>0,\end{cases}}
\qquad S_t=\{i\in n:t\leq l(i)\}.
```
The product is the finitely supported product of factors different from $`1`$; the determinant of the empty principal submatrix is $`1`$. No positivity, dominance, or injectivity condition is imposed on $`l`$.

## Proof

The function $`k\mapsto|m_l(k)|^2`$ is continuous on $`K_\varepsilon`$, since $`m_l`$ is a finite product of principal minors divided by powers of $`\det k\ne0`$; it is nonnegative and equals $`1`$ at $`k=1`$. As $`K_\varepsilon`$ is compact and its Haar measure is finite and positive on nonempty open sets, the integral is positive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean#L62-L64)

```lean
@[simp] lemma kTypeNormSq_pos (w : HCParam ε) : 0 < w.kTypeNormSq :=
  integral_pos_of_integrable_nonneg_nonzero (x := 1)
  (by fun_prop (disch := simp)) integrable_of_compactSpace (by simp_intro _) (by simp)
```

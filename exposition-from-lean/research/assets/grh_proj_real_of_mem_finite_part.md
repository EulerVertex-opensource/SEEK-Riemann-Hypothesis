---
type: lemma
title: "The real vacuum projection fixes the finite part"
status: draft
source:
  kind: note
depends_on: [grh_proj_real_vac_elem, grh_integrated_fin_heis_op]
uses_definitions: [grh_space_finite_part, grh_proj_real, grh_weil_data, grh_space_2, grh_fin_heis_op, grh_vac_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projReal_of_mem_finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "31-32"
  statement_hash: "86275615b842"
  proof_hash: "16e86429a293"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,I,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$, both indexed by $`I\times I`$, such that $`X^*J_{\mathbb A}X`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the image of $`J`$ under the diagonal adelic embedding.

Let $`\mathcal S(V)`$ be the adelic vacuum model, $`\varphi^\circ_V`$ its vacuum vector, and $`\varrho_f(y)`$ the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) for $`y\in\mathbb A_{E,f}^I`$. Set

```math
\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\{\varrho_f(y) \varphi^\circ_V:y\in\mathbb A_{E,f}^I\},
```

and write $`P^\infty_V`$ for the [real vacuum projection](../definitions/grh_proj_real.md). For every $`f\in\mathcal S(V)`$, if $`f\in\mathcal W_f(V)`$, then $`P^\infty_Vf=f`$.

## Proof

By definition of the [real vacuum projection](../definitions/grh_proj_real.md), $`P^\infty_V = I_V(\varphi^\circ_\varepsilon)`$ is a bounded $`\mathbb C`$-linear operator on $`\mathcal S(V)`$, where $`\varphi^\circ_\varepsilon`$ is the [Gaussian vacuum vector](../definitions/grh_vac_vector.md) in the archimedean vacuum model on $`\mathbb C^{V_E^\infty\times I}`$ with signs $`(w,i)\mapsto s(i)`$, Gaussian vacuum $`u\mapsto \exp(-\frac12\sum_{p\in V_E^\infty\times I}|u_p|^2)`$, and measure $`\pi^{-|V_E^\infty\times I|}`$ times Lebesgue measure. Together with the ambient data $`(E,\mathcal W_E,I,s,V)`$ and $`\varphi^\circ_V\in\mathcal S(V)`$, these satisfy the hypotheses of [the integrated archimedean action commutes with finite Heisenberg operators](grh_integrated_fin_heis_op.md), giving $`P^\infty_V(\varrho_f(y)\varphi^\circ_V) = \varrho_f(y)(P^\infty_V\varphi^\circ_V)`$ for every $`y\in\mathbb A_{E,f}^I`$. Under the same ambient data $`(E,\mathcal W_E,I,s,V)`$, [the real vacuum projection fixes the adelic vacuum](grh_proj_real_vac_elem.md) yields $`P^\infty_V\varphi^\circ_V = \varphi^\circ_V`$. Hence $`P^\infty_V`$ fixes every generator $`\varrho_f(y)\varphi^\circ_V`$ of $`\mathcal W_f(V)`$. Since $`P^\infty_V`$ is $`\mathbb C`$-linear, its fixed-point set $`\{f\in\mathcal S(V): P^\infty_V f = f\}`$ contains $`0`$ and is closed under addition and complex scalar multiplication, so by induction on the complex span $`\mathcal W_f(V)`$ we have $`P^\infty_V f = f`$ for every $`f\in\mathcal W_f(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L31-L32)

```lean
@[simp] lemma projReal_of_mem_finitePart : f ∈ V.finitePart → V.projReal f =
  f := by apply span_induction <;> aesop
```

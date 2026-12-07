---
type: lemma
title: "Global Weyl gauge bound from coordinate integrality above $p$"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_le_one_iff, grh_exists_mul_mem_integral_above, grh_weyl_gauge_emb_fin]
uses_definitions: [grh_weyl_gauge, grh_weyl_index, grh_alg_form, grh_std_space_2, grh_emb_fin, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGauge_le_one_of_integralAbove"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "68-71"
  statement_hash: "0d05e8d198e0"
  proof_hash: "b237668d3e80"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau\in V_E^\infty`$, and let $`n`$ be a finite matrix index set. Fix weight data $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$, a prime $`p\in\mathbb N`$, and a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`G_f`$ be the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, with $`*`$ induced by CM conjugation and transpose. Write $`K_p`$ for the level subgroup integral above $`p`$, whose component at every finite place $`w`$ above $`p`$ belongs to $`\mathrm{GL}_n(\mathcal O_{E_w})`$.

Let $`I=I_{n,\kappa}`$ be the [set of families of chosen standard tableaux](../definitions/grh_weyl_index.md), one at each $`\tau`$, with row set $`n`$, rank parameter $`|n|`$, and column data $`\kappa(\tau)`$. Let $`\phi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ be an [algebraic form](../definitions/grh_alg_form.md). Its underlying function $`G_f\to\mathbb C^I`$ has open right stabilizer and is equivariant under left translation by the finite adelic image of the rational unitary group of the standard Hermitian space, acting on $`\mathbb C^I`$ through its weight representation. Write $`\lVert\xi\rVert_{\iota_p,g}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md) on $`G_f\times\mathbb C^I`$. This is the $`p`$-adic sup norm of the vector obtained by applying $`\iota_p`$ coordinatewise to $`\xi`$ and then acting by the determinant-twisted Weyl matrix of the family of images of $`g^{-1}`$. At $`\tau`$, the matrix image is taken entrywise through the finite adelic extension of $`x\mapsto\iota_p(\Phi_\tau(\bar x))`$. The norm of the empty coordinate vector is zero.

Suppose that for every $`k\in K_p`$ and every $`i\in I`$, one has $`\lVert\iota_p(\phi(k)_i)\rVert_p\le 1`$. Then for every $`g\in G_f`$,
```math
\lVert\phi(g)\rVert_{\iota_p,g}\le 1.
```

## Proof

Fix $`g\in G_f`$. Let $`I_n`$ be the [standard space](../definitions/grh_std_space_2.md), let $`\gamma\mapsto\gamma_f`$ be its [finite adelic embedding](../definitions/grh_emb_fin.md), and let $`\rho=\rho^{I_n}_{\kappa,e}`$ be its [representation of weight](../definitions/grh_weight_rep.md) $`(\kappa,e)`$. Apply [weak approximation for simultaneous integrality above a prime](grh_exists_mul_mem_integral_above.md) with $`d=1`$ and the standard space $`I_n`$. It gives an element $`\gamma`$ of the rational unitary group of $`I_n`$ such that $`k=\gamma_fg`$ lies in $`K_p`$.

The equivariance of $`\phi`$ gives $`\phi(k)=\rho(\gamma)\phi(g)`$. By the [invariance of the gauge under the diagonal action of the rational unitary group](grh_weyl_gauge_emb_fin.md), applied to $`g`$, $`\gamma`$, and the vector $`\phi(g)`$, it follows that
```math
\lVert\phi(g)\rVert_{\iota_p,g}=\lVert\rho(\gamma)\phi(g)\rVert_{\iota_p,k}=\lVert\phi(k)\rVert_{\iota_p,k}.
```
Since $`k\in K_p`$, the [description of the gauge unit ball at elements integral above](grh_weyl_gauge_le_one_iff.md) $`p`$, applied to $`\phi(k)`$, says that $`\lVert\phi(k)\rVert_{\iota_p,k}\le 1`$ is equivalent to $`\lVert\iota_p(\phi(k)_i)\rVert_p\le 1`$ for every $`i\in I`$. The hypothesis gives exactly these inequalities at $`k`$. The equality of gauges therefore gives the desired bound at $`g`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L68-L71)

```lean
lemma weylGauge_le_one_of_integralAbove (h : ∀ g ∈ integralAbove n p, ∀ i, ‖ιₚ (φ.1 g i)‖ ≤ 1) g :
  weylGauge κ e g (φ.1 g) ≤ 1 :=
  by cases exists_mul_mem_integralAbove p g 1; rw [← weylGauge_embFin, ← φ.2.2,
  weylGauge_le_one_iff] <;> tauto
```

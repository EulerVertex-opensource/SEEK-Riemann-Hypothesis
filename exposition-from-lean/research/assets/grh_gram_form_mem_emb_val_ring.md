---
type: lemma
title: "Integrality of the Weyl Gram pairing under conjugate gauge bounds"
status: draft
source:
  kind: note
depends_on: [grh_exists_mul_mem_integral_above, grh_weyl_gauge_emb_fin, grh_weyl_gauge_le_one_iff, grh_gram_form_map_weight_rep]
uses_definitions: [grh_weyl_gauge, grh_gram_form, grh_weyl_index, grh_weyl_gram, grh_std_space_2, grh_emb_fin, grh_weight_rep, grh_weyl_gram_over]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramForm_mem_embValRing"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "177-182"
  statement_hash: "74903ce6bd36"
  proof_hash: "f74a391ecf6a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$, and let $`n`$ be a finite index set. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Fix arbitrary maps $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$. Let $`\ell\in\mathbb N`$ be prime and let $`j`$ be an $`\ell`$-adic place of $`\mathbb C`$, given by a ring homomorphism $`\iota_\ell\colon\mathbb C\to\mathbb C_\ell`$. Write $`c(z)=\overline z`$ for complex conjugation and let $`\mathcal O_{\iota_\ell}=\{z\in\mathbb C:|\iota_\ell(z)|_\ell\le 1\}`$ be the valuation subring defined by $`\iota_\ell`$.

Let $`g\in G_f(E,n)`$, the group of invertible matrices indexed by $`n`$ over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`*`$ is conjugate transpose for the CM involution. Let $`I=I_{n,\kappa}`$ be the [Weyl index set](../definitions/grh_weyl_index.md), whose elements choose at each $`\tau`$ a tableau from the specified standard set with rows indexed by $`n`$, heights below $`|n|`$, and column multiplicities $`\kappa(\tau)`$. For a ring homomorphism $`a\colon\mathbb C\to\mathbb C_\ell`$, write $`\lVert w\rVert_{a,g}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md) of weight $`(\kappa,e)`$: the supremum norm of the vector obtained by applying the Weyl representation of weight $`(\kappa,e)`$ to the coordinatewise image $`a\circ w`$. The matrix input at each $`\tau`$ is obtained by mapping the entries of $`g^{-1}`$ through the finite-adele extension of $`x\mapsto a(\Phi_\tau(\overline x))`$, where $`\overline x`$ is the CM conjugate of $`x`$.

For $`u,v\colon I\to\mathbb C`$, suppose

```math
\lVert u\rVert_{\iota_\ell\circ c,g}\le 1,
\qquad
\lVert v\rVert_{\iota_\ell,g}\le 1.
```

Then the [Gram form](../definitions/grh_gram_form.md) $`\langle u,v\rangle_{G_{n,\kappa}}=u^*G_{n,\kappa}v`$ belongs to $`\mathcal O_{\iota_\ell}`$, where $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) for $`(n,\kappa)`$, with entries viewed in $`\mathbb C`$.

## Proof

Apply [weak approximation for simultaneous integrality above a prime](grh_exists_mul_mem_integral_above.md) with $`p=\ell`$, $`d=1`$, and the [standard Hermitian space](../definitions/grh_std_space_2.md) $`V=I_n`$. It gives $`\gamma`$ in the rational unitary group of $`I_n`$ such that $`k=(x_V^{-1}\gamma x_V)_f\,g`$ lies in the level subgroup integral above $`\ell`$ $`K_\ell`$, where $`\gamma\mapsto(x_V^{-1}\gamma x_V)_f`$ is the [finite adelic component](../definitions/grh_emb_fin.md) of the rational embedding. Thus the component of $`k`$ at every finite place above $`\ell`$ is an invertible matrix over the local integers. Let $`\rho=\rho^{I_n}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) and put $`u'=\rho(\gamma)u`$ and $`v'=\rho(\gamma)v`$.

The [invariance of the Weyl gauge under the diagonal action of the rational unitary group](grh_weyl_gauge_emb_fin.md) identifies the gauge of $`u'`$ at $`k`$ with the gauge of $`u`$ at $`g`$ for the place given by $`\iota_\ell\circ c`$. It also identifies the gauge of $`v'`$ at $`k`$ with the gauge of $`v`$ at $`g`$ for the place given by $`\iota_\ell`$. Since $`k`$ lies in $`K_\ell`$, the [description of the Weyl gauge unit ball at an element integral above](grh_weyl_gauge_le_one_iff.md) $`\ell`$ converts the two bounds at $`k`$ into coordinate bounds. For every $`i\in I`$,

```math
|\iota_\ell(\overline{u'_i})|_\ell\le 1,
\qquad |\iota_\ell(v'_i)|_\ell\le 1.
```

Consequently $`\overline{u'_i}`$ and $`v'_i`$ belong to $`\mathcal O_{\iota_\ell}`$ for every $`i\in I`$.

Taking the identity ring homomorphism of $`\mathbb C`$ in the [invariance of the Gram form under the weight representation](grh_gram_form_map_weight_rep.md) gives $`\langle u,v\rangle_{G_{n,\kappa}}=\langle u',v'\rangle_{G_{n,\kappa}}`$. Expanding the sesquilinear form yields

```math
\langle u',v'\rangle_{G_{n,\kappa}}
=\sum_{i\in I}\overline{u'_i}\left(\sum_{r\in I}G_{ir}v'_r\right),
```

where $`G_{ir}`$ are the entries of $`G_{n,\kappa}`$. By definition of the [Weyl Gram matrix over a ring](../definitions/grh_weyl_gram_over.md), each complex entry $`G_{ir}`$ is the image of an integer, so it belongs to the subring $`\mathcal O_{\iota_\ell}`$. Closure under multiplication and finite sums puts every inner sum in $`\mathcal O_{\iota_\ell}`$. The same closure properties, together with $`\overline{u'_i}\in\mathcal O_{\iota_\ell}`$, put the outer sum in $`\mathcal O_{\iota_\ell}`$. This proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L177-L182)

```lean
/-- If u has gauge at most 1 for Weyl's lattice at g under j∘conj, and v has gauge at most 1
under j, then the Gram pairing u*Gv is integral with respect to j: ℂ → ℂ_l. -/
lemma _root_.gramForm_mem_embValRing {g u v} (hu :
  weylGauge (ι := ⟨j.ιₚ.comp conj⟩) κ e g u ≤ 1) (hv : weylGauge (ι := j) κ e g v ≤ 1) :
  gramForm (n := n) u v ∈ embValRing (ι := j) := let ⟨γ, h, _⟩ := exists_mul_mem_integralAbove l g 1
  by erw [← @weylGauge_embFin (γ := γ), @weylGauge_le_one_iff (hk := h),
       ← gramForm_map_weightRep 1] at *
     exact sum_mem fun _ _ ↦ mul_mem (hu _) (sum_mem fun _ _ ↦ mul_mem (by simp) (hv _))
```

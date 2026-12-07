---
type: lemma
title: "Weyl gauge bound for delta forms with a finite-order character"
status: draft
source:
  kind: note
depends_on: [grh_kf_le_local_level, grh_weyl_gauge_emb_fin, grh_weyl_gauge_mul, grh_weyl_gauge_smul, grh_weyl_gauge_sum_le]
uses_definitions: [grh_weyl_gauge, grh_delta_form, grh_weight_rep, grh_weyl_index, grh_weyl_rep, grh_is_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGauge_deltaForm_le"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "107-114"
  statement_hash: "14cb9feb41e3"
  proof_hash: "bb3b14fa8294"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$, and let $`n`$ be a finite set. Write $`G_f`$ for the group of invertible matrices indexed by $`n`$ over the finite adeles of $`E`$ satisfying $`g^*g=1`$, with $`*`$ the conjugate transpose. Let $`\Gamma`$ be the corresponding unitary group over $`E`$, let $`\gamma\mapsto\gamma_f`$ be the finite adelic embedding $`\Gamma\to G_f`$, and put $`\Gamma_f=\{\gamma_f:\gamma\in\Gamma\}`$.

Let $`K\le G_f`$ be open and compact, with $`\Gamma_f\backslash G_f/K`$ finite and $`\Gamma_f\cap aKa^{-1}`$ finite for every $`a\in G_f`$. Assume that $`K`$ is contained in the stabilizer $`K_f`$ of the standard finite adelic lattice. For each infinite place $`\tau`$, let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ and $`e_\tau\in\mathbb Z`$. Let $`\chi\colon K\to\mathbb C`$ be a multiplicative monoid homomorphism that is identically $`1`$ on a neighborhood of the identity in $`K`$. Assume that for every $`k\in K`$ there is a positive integer $`m`$ with $`\chi(k)^m=1`$.

For every prime $`p\in\mathbb N`$ and every choice of ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, the following holds. Write $`I_{n,\kappa}`$ for the [set of families of chosen standard fillings](../definitions/grh_weyl_index.md), one per infinite place $`\tau`$, with row set $`n`$ and $`\kappa_\tau(h)`$ columns of each height $`h<|n|`$. Put $`W=\mathbb C^{I_{n,\kappa}}`$, and let $`\rho=\rho^{I_n}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) of $`\Gamma`$ on $`W`$ attached to the standard space $`I_n`$. For $`a\in G_f`$ and $`w\in W`$, write $`\lVert w\rVert_{\iota_p,a}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md). It is the supremum norm of $`\rho_{\kappa,e}((A_\tau(a))_\tau)(\iota_p\circ w)`$, where $`\rho_{\kappa,e}`$ is the [Weyl representation](../definitions/grh_weyl_rep.md) and $`A_\tau(a)`$ is obtained by applying the finite adelic extension of $`z\mapsto\iota_p(\Phi_\tau(\overline z))`$ entrywise to $`a^{-1}`$. The supremum norm is zero if $`I_{n,\kappa}`$ is empty.

For every $`x\in G_f`$, $`v\in W`$, and $`g\in G_f`$, the [delta form](../definitions/grh_delta_form.md) $`\delta_x`$ attached to $`(K,\chi)`$ satisfies

```math
\bigl\lVert\delta_x(v)(g)\bigr\rVert_{\iota_p,g}\le\lVert v\rVert_{\iota_p,x},
```

where its value at $`g`$ is the finite sum

```math
\delta_x(v)(g)=\sum_{\substack{\gamma\in\Gamma\\x^{-1}\gamma_fg\in K}}\chi\bigl(x^{-1}\gamma_fg\bigr)\,\rho(\gamma^{-1})v.
```

## Proof

For each $`\gamma`$ in the finite sum put $`k=x^{-1}\gamma_fg\in K\le K_f`$, so that $`g=(\gamma^{-1})_fxk`$. Right invariance of the gauge under $`k`$, which is integral above $`p`$, and its invariance under the diagonal action of $`\gamma^{-1}`$ give $`\lVert\rho(\gamma^{-1})v\rVert_{\iota_p,g}=\lVert v\rVert_{\iota_p,x}`$, and $`|\iota_p(\chi(k))|_p=1`$ because $`\chi(k)`$ is a root of unity. So every summand has gauge $`\lVert v\rVert_{\iota_p,x}`$ at $`g`$, and the gauge of the sum is bounded by the ultrametric inequality (an empty sum has gauge $`0`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L107-L114)

```lean
/-- For K inside the stabiliser of the standard lattice and χ with values of finite order, the
delta form attached to χ, x, v has, at every point g, gauge at ι at most the gauge of v at
x. -/
lemma weylGauge_deltaForm_le [hK : IsLevel K] (hχ : ∀ k,
  IsOfFinOrder (χ k)) {p} [Fact p.Prime] [PadicPlace p] {x v g} : weylGauge κ e g
  ((deltaForm stdEmbFin (Space.weightRep κ e _) χ x v).1.1 g) ≤ weylGauge κ e x v := by
  simp [deltaForm]; apply weylGauge_sum_le <;> intros; swap; split
  simp [weylGauge_smul, ← weylGauge_embFin x ‹_›⁻¹,
    ← weylGauge_mul (_ * x) (Kf_le_localLevel (hK.1 ‹_›)), mul_assoc]
  erw [(ιₚ.isOfFinOrder (hχ _)).norm_eq_one]
  repeat simp [weylGauge]
```

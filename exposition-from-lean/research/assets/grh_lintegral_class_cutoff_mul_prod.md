---
type: lemma
title: "Factorization of the class-cutoff integral for left-unipotent-invariant weights"
status: draft
source:
  kind: note
depends_on: [grh_lintegral_class_cutoff_eq_unip_covolume, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon, grh_is_unimodular_haar_of_free_entries, grh_mem_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_injective_free_entries_bessel_u, grh_measure_preserving_free_entries_bessel_haar, grh_adelic_cutoff_finite_volume_level, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u, lib_tonelli_nonnegative]
uses_definitions: [grh_class_cutoff, grh_unip_covolume, grh_bessel_quot_measure, grh_filling_is_admissible, grh_fi_level, grh_haar_u, grh_bessel_haar, grh_filling_classes]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.lintegral_classCutoff_mul_prod"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "54-58"
  statement_hash: "fb5b1c6aa77b"
  proof_hash: "8343e37920ae"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape and $`S`$ a filling datum for $`E`$ and $`\mathfrak s`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity and that $`S`$ satisfies the [admissibility conditions](../definitions/grh_filling_is_admissible.md).

Write $`I=V_E^\infty`$ for the finite set of infinite places of $`E`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes, the identity form on the summand indexed by $`\kappa`$, and Gram entry $`-1`$ on the line spanned by $`z`$. Let $`U`$ be its Bessel unipotent subgroup, consisting of the block upper unitriangular elements for the [levels](../definitions/grh_fi_level.md) of the indices. Write $`m=\mu_J`$ for the prescribed [Cayley-chart Haar measure](../definitions/grh_haar_u.md) on $`G_1`$ and $`\nu`$ for the [measure](../definitions/grh_bessel_haar.md) $`du_{\mathfrak s}`$ on $`U`$. Let $`\mu`$ be the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md) $`d\dot g_{\mathfrak s}`$ on $`G_1`$. It is $`m`$ weighted by the chosen measurable cutoff $`\eta`$, which satisfies $`\int_U\eta(ux)\,d\nu(u)=1`$ for every $`x\in G_1`$.

Let $`(w_v)_{v\in I}`$ be a family of functions $`w_v\colon G_1\to[0,\infty]`$. Assume that each $`w_v`$ is measurable and that $`w_v(ux)=w_v(x)`$ for every $`v\in I`$, $`u\in U`$, and $`x\in G_1`$. Then for every double coset $`c\in\mathcal C_S`$, with $`\beta_c`$ the [archimedean class cutoff](../definitions/grh_class_cutoff.md) and $`d_{\mathrm{unip}}(S)\in\mathbb R`$ the [unipotent covolume](../definitions/grh_unip_covolume.md), one has

```math
\int_{G_1^I}\beta_c(y)\prod_{v\in I}w_v(y_v)\,d m^{\otimes I}(y)
=\max(d_{\mathrm{unip}}(S),0)\prod_{v\in I}\int_{G_1}w_v(x)\,d\mu(x).
```

Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) of the finite adelic unitary group of the standard form on $`\kappa`$, with the rational subgroup on the left and the column level of $`S`$ on the right. The factor $`\max(d_{\mathrm{unip}}(S),0)`$ is taken in $`[0,\infty]`$. The integrals and products are in $`[0,\infty]`$, with $`0\cdot\infty=0`$.

## Proof

Fix $`c\in\mathcal C_S`$ and put $`W(y)=\prod_{v\in I}w_v(y_v)`$. Each coordinate projection is measurable, so each factor in this finite product is measurable. The class cutoff $`\beta_c`$ is the product of the [measurable counting cutoff](grh_exists_cutoff_class_unip.md) for the frame-fixing subgroup of the class unipotent group and the [chosen box-partition weight](grh_is_box_partition_epsilon.md), which is measurable under the stated root-of-unity and admissibility hypotheses. Thus $`y\mapsto\beta_c(y)W(y)`$ is a measurable nonnegative extended-real function.

Apply the [free-entry Haar criterion](grh_is_unimodular_haar_of_free_entries.md) to $`U`$ itself. By the [entrywise membership criterion](grh_mem_bessel_u.md), the prescribed positions are those with $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$. In row $`e_a`$ the criterion thus selects the complex entries with $`a<\mathrm{lev}(j)<2\varrho-a`$, together with the real coordinate $`\mathrm{Im}u_{e_a,e_a^*}`$. The Bessel subgroup [normalizes](grh_bessel_s_le_normalizer_bessel_u.md) $`U`$, and these coordinates are [injective](grh_injective_free_entries_bessel_u.md) on $`U`$ and [carry](grh_measure_preserving_free_entries_bessel_haar.md) $`\nu`$ to product Lebesgue measure. The criterion gives a $`\sigma`$-finite Haar measure $`\nu`$ invariant under right translation and inversion. It also gives a cutoff for the action on $`G_1`$. Indeed, the entry conditions make $`U`$ closed, so its continuous left action on the $`\sigma`$-compact Hausdorff group $`G_1`$ is proper, and $`\nu`$ is nonzero and finite on compact sets, as required by the [proper-action cutoff theorem, part 1](grh_adelic_cutoff_finite_volume_level.md). The selected density $`\eta`$ is therefore measurable and satisfies the stated orbit normalization.

The Gram matrix exchanges the vectors in each hyperbolic pair and acts by signs on the middle block, so it is a Hermitian involution. Hence $`m`$ is the designated $`\sigma`$-finite volume by [the Cayley-chart measure facts, parts 1 and 6](grh_compact_dual_haar_measure.md), and it is [left Haar](grh_is_haar_measure_haar_u.md). For a nonnegative measurable $`f`$ on $`G_1`$, expand $`d\mu(y)=\eta(y)\,dm(y)`$. The action is continuous, so [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) applies with $`m`$ and $`\nu`$. Substituting $`x=uy`$ in $`m`$ gives
```math
\int_{G_1}\!\int_U f(uy)\,d\nu(u)\,d\mu(y)
=\int_{G_1} f(x)\left(\int_U\eta(u^{-1}x)\,d\nu(u)\right)dm(x)
=\int_{G_1}f(x)\,dm(x).
```
The inner integral is one by inversion invariance of $`\nu`$ and cutoff normalization. With $`f=\mathbf 1_{\{\eta=\infty\}}`$, the inner integral on the left vanishes for every $`y`$, since $`\int_U\eta(uy)\,d\nu(u)=1`$. Thus $`\eta`$ is finite $`m`$-almost everywhere. Intersecting a countable cover by sets of finite $`m`$-measure with $`\{\eta\le n\}`$ gives a cover by sets of finite $`\mu`$-measure after adjoining the $`m`$-null exceptional set, which is also $`\mu`$-null.

The displayed identity now says that $`(y,u)\mapsto uy`$ sends $`\mu\otimes\nu`$ to $`m`$. Taking its product over the finite set $`I`$ and regrouping coordinates shows that $`(y,u)\mapsto(u_vy_v)_{v\in I}`$ sends $`\mu^{\otimes I}\otimes\nu^{\otimes I}`$ to $`m^{\otimes I}`$. Both product factors are $`\sigma`$-finite. Integrating the class cutoff times $`W`$ along this map and applying Tonelli's theorem gives

```math
\int_{G_1^I}\beta_c(y)W(y)\,d m^{\otimes I}(y)
=\int_{G_1^I}\left(\int_{U^I}\beta_c(u\cdot y)W(u\cdot y)\,d\nu^{\otimes I}(u)\right)d\mu^{\otimes I}(y).
```

For each $`y\in G_1^I`$ and $`u\in U^I`$, the invariance hypothesis in each coordinate gives $`W(u\cdot y)=W(y)`$. Pulling this constant out of the inner integral and applying [the identity between the integral of the class cutoff and the unipotent covolume](grh_lintegral_class_cutoff_eq_unip_covolume.md) at $`y`$ yields

```math
\int_{U^I}\beta_c(u\cdot y)W(u\cdot y)\,d\nu^{\otimes I}(u)
=\left(\int_{U^I}\beta_c(u\cdot y)\,d\nu^{\otimes I}(u)\right)W(y)
=\max(d_{\mathrm{unip}}(S),0)\,W(y).
```

The constant-factor rule for nonnegative integrals now takes $`\max(d_{\mathrm{unip}}(S),0)`$ outside the outer integral. Finally, Tonelli's formula for a finite product of coordinate functions applies to the measurable functions $`w_v`$ on the nonempty spaces $`G_1`$ with the $`\sigma`$-finite measure $`\mu`$, giving

```math
\int_{G_1^I}W(y)\,d\mu^{\otimes I}(y)=\prod_{v\in I}\int_{G_1}w_v(x)\,d\mu(x).
```

Substitution proves the stated identity, including when some of the integrals are infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L54-L58)

```lean
lemma lintegral_classCutoff_mul_prod {w : _ → _} (hm : ∀ v, Measurable (w v)) (hU : ∀ v,
  besselU.FixesLeft (w v)) c : ∫⁻ y, S.classCutoff c y * ∏ v, w v (y v) =
  .ofReal S.unipCovolume * ∏ v, ∫⁻ y, w v y ∂besselQuotMeasure := by simp (disch := measurability)
  [← (measurePreserving_pi_orbitMeasure 𝔰.besselHaar).lintegral_comp, lintegral_prod, Pi.mul_def,
  hU, lintegral_mul_const, lintegral_classCutoff_eq_unipCovolume, lintegral_pi_prod]
```

---
type: lemma
title: "Cut energy bound for terms of a fixed level"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_enorm_amplitude_sum_le_class_size, grh_link_bessel_u_mul, grh_summable_amplitude, grh_pair_invariant_mul_le, grh_one_le_x_rows_index_and_saturation_index, grh_exists_link_split_le_class_gauge, grh_g_idele_mem, grh_g_idele_val, grh_gen_index_nat_cast, grh_sum_pair_weight_le, grh_pow_le_tail_scale, grh_is_adelic_ohat, grh_submodule_index_col_lattice_int_vectors]
uses_definitions: [grh_filling_has_level, grh_tail_scale, grh_main_energy, grh_link_energy, grh_unip_covolume, grh_energy, grh_amplitude_sum, grh_pair_weight, grh_link_2, grh_filling_is_stable, grh_term_weight, grh_inv_pow_weight, grh_pair_invariant, grh_common_link, grh_class_size, grh_count_weight, grh_codim_factor, grh_filling_is_admissible, grh_bessel_energy, grh_g_res, grh_filling_classes, grh_terms_over, grh_is_normal_form, grh_fixes_norm_at_least, grh_filling_g, grh_agrees, grh_is_near_rep, grh_class_gauge, grh_lattice_disc, grh_term_position, grh_stably_unram, grh_gen_index_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_le_of_level_pairs"
  module: "New.Filling.CrudeEnergy"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeEnergy.lean"
  lines: "108-160"
  statement_hash: "0eb358b2347d"
  proof_hash: "42ad91f9ab56"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\mathfrak s`$ be a shape with hyperbolic rank $`\varrho`$ and finite middle index set $`\kappa`$, and let $`S`$ be a filling datum of shape $`\mathfrak s`$ over $`E`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity and that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md). Write $`k=|\kappa|`$, $`b`$ for the real scale of $`S`$, $`\tau=\tau_S`$ for its [tail scale](../definitions/grh_tail_scale.md), $`d_1`$ for its [Bessel energy](../definitions/grh_bessel_energy.md), $`d=d_{\mathrm{main}}`$ for its [main energy](../definitions/grh_main_energy.md), and $`\nu=d_{\mathrm{unip}}(S)`$ for its [unipotent covolume](../definitions/grh_unip_covolume.md). Put $`I=\kappa\sqcup\{z\}`$. Write $`G=G_S(E)`$ for the rational unitary group of the filling datum and $`\mathsf G_S`$ for its [finite residue group](../definitions/grh_g_res.md).

Let $`C,w\in\mathbb R`$ with $`C\ge0`$. Let $`\Omega\subseteq \mathsf G_S`$, $`T\subseteq G`$, and $`X\in\mathbb N`$. Assume that $`T`$ is stable under $`\gamma\mapsto u^{-1}\gamma u'`$ for all $`u,u'`$ in the rational Bessel unipotent subgroup. Assume that if there exist $`\gamma\in T`$, classes $`c,c'\in \mathcal C_S`$ (the [class set](../definitions/grh_filling_classes.md)), and $`s\in\Omega`$ with $`\gamma\in \mathcal T(c,s,c')`$ (the [set of terms](../definitions/grh_terms_over.md)) and $`\gamma`$ [in normal form from index](../definitions/grh_is_normal_form.md) $`0`$, then $`\tau^{20}d_1\le C`$. Assume $`X\ne0`$ and that every $`s\in\Omega`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`X`$. This last condition means that there is a finite set of triples $`(i,v,\epsilon)`$, with $`i\in\{0,1\}`$, $`v`$ a chosen place above the level prime $`g_i`$, and $`\epsilon\in\{0,1\}`$, such that the product of $`g_i`$ over the triples is at least $`X`$. At each triple the component $`s_{i,v}`$, taken as its inverse adjoint if $`\epsilon=1`$, fixes a nonzero vector in the residue-field span of the frame. Assume also $`w\ge0`$ and $`d_1\le C`$.

Let $`j\in\{0,\ldots,\varrho+1\}`$ and let $`R`$ be any set of $`E`$-linear subspaces of $`E^{I\sqcup I}`$. Suppose every $`\gamma\in T`$ [has level](../definitions/grh_filling_has_level.md) $`j`$: it is in normal form from index $`j`$, the leading principal minor of order $`j`$ of its frame-product matrix is nonzero, and its term discriminant is nonzero exactly when $`\varrho< j`$. The minor of order zero is $`1`$. Suppose that if $`\varrho< j`$ and some $`E`$-linear subspace of $`E^{I\sqcup I}`$ lies outside $`R`$, then

```math
\frac{\tau^{12}}{X^k}\,d\le C.
```

Use the cut Bessel functions throughout. Write $`A_U(c,s,c')=A_{S,\mathrm{cut},U}(c,s,c')`$ for the cut [amplitude sum](../definitions/grh_amplitude_sum.md) over $`U\cap \mathcal T(c,s,c')`$. Write $`\iota`$ for the map $`x\mapsto\max(x,0)`$ from $`\mathbb R`$ into $`[0,\infty]`$. Let $`\mathrm{link}(\gamma)`$ be the [link](../definitions/grh_link_2.md) of $`\gamma`$ for the middle Gram matrix of $`S`$. Suppose the cut [link energy](../definitions/grh_link_energy.md) satisfies

```math
\mathcal E^{\mathrm{link}}_{S,\mathrm{cut}}(T,\Omega,R)
=\sum_{c,c'}\sum_{s\in\Omega}\sum_{\Lambda\in R}
\bigl\|A_{T\cap\mathrm{link}^{-1}(\{\Lambda\})}(c,s,c')\bigr\|^2
\le\iota(w\nu^2),
```

where the link sum is the extended nonnegative sum. Then the real [energy](../definitions/grh_energy.md) satisfies

```math
\mathcal E_S(A_T,\Omega)
=\frac{1}{\nu^2}\sum_{c,c'}\sum_{s\in\Omega}\|A_T(c,s,c')\|^2
\le w+\frac{C}{b^{30}4^{\varrho+1-j}}.
```

The powers of $`X`$ in the real inequalities use the real image of the natural number $`X`$.

## Proof

Write $`f`$ for the number of infinite places of $`E`$, $`g=g_0g_1`$ for the [product of the level primes](../definitions/grh_filling_g.md), $`\delta`$ for the [codimension factor](../definitions/grh_codim_factor.md) $`(b/g)^{kf}\,2\tau^2`$, and $`M_0`$ for the [counting weight](../definitions/grh_count_weight.md) at $`0`$. [The size bounds of the filling datum](grh_of_size_bounds.md) give $`g\ge2`$, $`\tau\ge2`$, $`b\ge1000`$, $`d_1,d\ge0`$, $`N>0`$ for the prime $`N`$ of $`S`$, and $`\nu>0`$. They also give positivity of the order of the reduced Bessel subgroup. The class set is nonempty, so the defining formula for the count weight gives $`M_0>0`$. Put $`q=2\tau^2`$. The definition of $`\delta`$ and admissibility give

```math
0\le\delta=(b/g)^{kf}q\le1,
\qquad \tau^{18}\delta d\le d_1.
```

Fix $`c,s,c'`$ with $`s\in\Omega`$. For a link $`\Lambda`$, put $`T_\Lambda=T\cap\mathrm{link}^{-1}(\{\Lambda\})`$ and $`B_\Lambda=\|A_{T_\Lambda}(c,s,c')\|`$, viewed in $`[0,\infty]`$. By [the summability of Bessel amplitudes](grh_summable_amplitude.md), the amplitude family on $`T\cap \mathcal T(c,s,c')`$ is summable. Regroup it along the fibers of the link map. The triangle inequality for sums then gives

```math
\|A_T(c,s,c')\|^2\le\sum_{\Lambda,\Lambda'}B_\Lambda B_{\Lambda'}.
```

The equality between the square of the sum of the $`B_\Lambda`$ and the double sum is the product formula for extended nonnegative sums. Split the double sum into the diagonal pairs $`(\Lambda,\Lambda)`$ with $`\Lambda\in R`$ and their complement. The sum on that diagonal is $`\sum_{\Lambda\in R}B_\Lambda^2`$. Summing it over $`c,c',s\in\Omega`$ gives exactly the link energy in the hypothesis.

For each $`\Lambda`$, the [invariance of the link under Bessel unipotent multiplication](grh_link_bessel_u_mul.md) and stability of $`T`$ give stability of $`T_\Lambda`$. Its elements inherit level $`j`$. Thus [the double-coset bound for the cut amplitude sum](grh_enorm_amplitude_sum_le_class_size.md) bounds $`B_\Lambda`$ by the sum of $`\iota(\nu\mathrm{size}_j(a_\gamma))`$ over those $`\gamma\in T_\Lambda\cap \mathcal T(c,s,c')`$ for which $`s`$ [agrees](../definitions/grh_agrees.md) with $`\chi_S`$ and $`\gamma`$ is a [near representative](../definitions/grh_is_near_rep.md) for $`(c,c')`$. Here $`\mathrm{size}_j`$ is the [class size function](../definitions/grh_class_size.md) and $`a_\gamma=\mathfrak d^{*}_j(c,c',\gamma)`$ is the [class gauge](../definitions/grh_class_gauge.md). In particular, when $`s`$ does not agree with $`\chi_S`$ the bound is the empty sum. Apply this bound to both factors for every link pair in the complement and expand the products as sums over ordered pairs $`(\gamma,\gamma')`$ of these representatives. All the sums in this expansion are extended nonnegative sums.

Fix a pair arising in the expansion. Both terms have level $`j`$, and their common residue $`s`$ agrees with $`\chi_S`$ and fixes frame vectors at norm at least $`X`$. Set $`t=\max(j-\varrho,0)`$, $`m=\min(j,\varrho)`$, and

```math
D=\begin{cases}
d,&j>\varrho,\\
\tau^{13}d_1/(\tau^{32})^j,&j\le\varrho.
\end{cases}
```

Let $`V=\mathrm{link}^\circ(\gamma,\gamma')`$ be the [common link](../definitions/grh_common_link.md) and $`\Delta=\mathrm{disc}(L_c\cap V)`$ the [discriminant of the class lattice](../definitions/grh_lattice_disc.md) on $`V`$. The space $`V`$ is unchanged on interchanging the two terms, by commutativity of the intersection defining the common link. Let $`o_\gamma`$ be the frame-value index at the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',\gamma)`$ with scalar $`1`$ and subspace $`V`$, and let $`u_\gamma`$ be the saturation index at that position. Use the same notation for $`\gamma'`$. Applying [the integral splitting of the link with a class-gauge bound](grh_exists_link_split_le_class_gauge.md) in both orders gives $`\Delta>0`$ and $`o_\gamma,o_{\gamma'}\ge1`$. Applying [the positivity of the row index, saturation index, and class gauge](grh_one_le_x_rows_index_and_saturation_index.md) to each term gives $`u_\gamma,u_{\gamma'}\ge1`$ and $`a_\gamma,a_{\gamma'}>0`$. In particular, the indices used in the reciprocal weights are positive. By [the product bound for pair invariants](grh_pair_invariant_mul_le.md), there is an $`i\in\mathbb N`$ with $`k\le\dim_E V+i+t`$ such that $`i=0`$ implies $`\mathrm{link}(\gamma)=\mathrm{link}(\gamma')`$. Put $`Y=X`$ if $`j>\varrho`$ and $`i=0`$, and $`Y=1`$ otherwise. The product bound of that lemma, with the pair invariants expanded, is

```math
\Delta^2 o_\gamma o_{\gamma'}u_\gamma u_{\gamma'}Y^2
\le (2/g)^{2if}a_\gamma a_{\gamma'}.
```

As $`Y\ge1`$, all four indices are at least $`1`$, and $`2/g\le1`$, this implies $`a_\gamma a_{\gamma'}\ge\Delta^2`$. Also $`2\le b`$, so the same bound gives

```math
a_\gamma a_{\gamma'}\ge
\Delta^2 o_\gamma o_{\gamma'}u_\gamma u_{\gamma'}Y^2(g/b)^{2if}.
```

Use the first lower bound for one factor of $`(a_\gamma a_{\gamma'})^{k+1}`$ and the second for the other $`k`$ factors. Taking square roots gives

```math
\sqrt{(a_\gamma a_{\gamma'})^{k+1}}
\ge \Delta^{k+1}\sqrt{(o_\gamma o_{\gamma'}u_\gamma u_{\gamma'})^k}\,Y^k(g/b)^{ifk}.
```

Let $`W_{12}=\mathsf w_j(c,c';\gamma,\gamma')`$ and $`W_{21}=\mathsf w_j(c,c';\gamma',\gamma)`$ denote the real values of the two ordered [pair weights](../definitions/grh_pair_weight.md). The applicability conditions in the definition of the pair weight hold by the common residue, the representative conditions, and level $`j`$. Put $`h=\max(k-\dim_E V,0)`$, so $`h\le i+t`$. The [term weight](../definitions/grh_term_weight.md) $`\mathsf w^{\mathrm{term}}_{j,h}`$ uses the indices $`J=\{a\in\{0,\ldots,\varrho-1\}:a< j\}`$, with $`|J|=m`$. Let $`A=\mathbb A_{E,f}`$ and let $`O\subset A`$ be the ring of integral finite adeles. The primitive $`5040`$th root makes $`E`$ [stably unramified](../definitions/grh_stably_unram.md), so [the integral finite adeles form an adelic subring](grh_is_adelic_ohat.md) of the locally compact Polish ring $`A`$ with its conjugation involution. The idele $`g`$ is a unit of $`A`$, and the [level-prime product is integral at every finite place](grh_g_idele_mem.md). Thus $`gI_J`$ is invertible over $`A`$, has entries in $`O`$, and has column lattice $`gO^J\subseteq O^J`$. This subgroup is open because multiplication by $`g`$ is a homeomorphism, so the quotient of the compact group $`O^J`$ is finite.

By the [index formula for the column lattice of an integral invertible matrix](grh_submodule_index_col_lattice_int_vectors.md), the additive index $`[O^J:gO^J]`$, viewed in $`\mathbb R`$, is the [generalized index](../definitions/grh_gen_index_2.md) of $`\det(gI_J)=g^m`$. By multiplicativity, [the underlying adele of the level-product idele](grh_g_idele_val.md), and [the generalized index of a natural number](grh_gen_index_nat_cast.md), this is
```math
\mathrm{ind}_A(g^m)=\mathrm{ind}_A(g)^m=(g^{2f})^m=g^{2fm}.
```
For $`m=0`$ the determinant and the index are both $`1`$. The counting weight at $`h`$ is $`M_0q^h`$. Positivity of the index, the counting weight, $`\Delta`$, and the frame-value and saturation indices gives the real reciprocal formulas

```math
W_{12}=\frac{1}{M_0 q^h\Delta^{k+1}g^{2mfk}(o_\gamma u_{\gamma'})^k},
\qquad
W_{21}=\frac{1}{M_0 q^h\Delta^{k+1}g^{2mfk}(o_{\gamma'}u_\gamma)^k}.
```

Since $`q\ge1`$, replacing $`h`$ by $`i+t`$ in these denominators gives lower bounds for the weights. The formula for $`\mathrm{size}_j`$ gives the product of the two sizes as $`\tau^4 D`$ divided by $`M_0g^{2mfk}\sqrt{(a_\gamma a_{\gamma'})^{k+1}}`$. Use the lower bound for this square root and the two weight formulas. The resulting ratio of the factors in the denominators is bounded by $`q^{i+t}(b/g)^{ifk}/Y^k=q^t\delta^i/Y^k`$. Consequently,

```math
\mathrm{size}_j(a_\gamma)\,\mathrm{size}_j(a_{\gamma'})
\le \frac{\tau^4 D q^t\delta^i}{Y^k}\sqrt{W_{12}W_{21}}.
```

We bound the coefficient by $`C/\tau^3`$. For $`j=0`$, the pair supplies a term in $`T`$ of normal form zero over a residue in $`\Omega`$. The coefficient is at most $`\tau^{17}d_1\le C/\tau^3`$. For $`1\le j\le\varrho`$, it is at most $`\tau^{17-32j}d_1\le C/\tau^3`$. For $`j>\varrho`$, one has $`j=\varrho+1`$ and $`t=1`$. If $`i=0`$, the links are equal and the pair lies outside the diagonal indexed by $`R`$, so this common link lies outside $`R`$. The top-level hypothesis gives $`\tau^{12}d/X^k\le C`$, and the coefficient is $`2\tau^6d/X^k\le 2C/\tau^6\le C/\tau^3`$. If $`i\ge1`$, then $`\delta^i\le\delta`$ and the coefficient is at most $`2\tau^6\delta d\le2\tau^{-12}d_1\le C/\tau^3`$. These comparisons use $`\tau\ge2`$.

Because $`\sqrt{W_{12}W_{21}}\le W_{12}+W_{21}`$ for nonnegative weights, the contribution of the pair to the expanded bound is at most

```math
\iota(C\nu^2/\tau^3)\bigl(\iota(W_{12})+\iota(W_{21})\bigr).
```

For fixed $`c,c'`$, the map from the indexing tuples of the expansion to ordered pairs $`(\gamma,\gamma')\in G^2`$ is injective. Each term determines its own link. The residue $`s`$ is the reduction of $`\mathrm{pos}_S(c,c',\gamma)`$ whenever $`\gamma\in \mathcal T(c,s,c')`$, so it too is determined. The remaining data in the indexing tuples are membership conditions. Thus the sum of these bounds is at most the sum over all ordered pairs in $`G^2`$. Interchanging the two entries shows that the total of the reversed weights equals the total of the forward weights. By [the bound on the total pair weight](grh_sum_pair_weight_le.md), each total, summed also over the two classes, is at most $`\iota(2\tau^2)`$. The entire contribution from the complement is therefore at most $`\iota(4C\nu^2/\tau)`$.

The unnormalized sum of squared norms, embedded in $`[0,\infty]`$, is now bounded by $`\iota(w\nu^2+4C\nu^2/\tau)`$. Both real quantities in this comparison are nonnegative. Passing back to real numbers and dividing by $`\nu^2>0`$ gives a real energy bound of $`w+4C/\tau`$.

Finally put $`r=\varrho+1-j`$. Since $`0\le r\le n=\varrho+1`$, $`n\ge1`$, and $`f\ge1`$, we have $`r+31\le n+31\le10^5 n^9 f`$. Apply [the bound on powers](grh_pow_le_tail_scale.md) of $`b`$ by the tail scale with exponent $`r+31`$ to get $`b^{r+31}\le\tau`$. Because $`b\ge4`$, we have $`4b^{30}4^r\le b^{r+31}`$. With $`C\ge0`$, these two inequalities give $`4C/\tau\le C/(b^{30}4^r)`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeEnergy.lean#L108-L160)

```lean
/-- Put 𝖽₁ = `Filling.besselEnergy`, 𝖽 = `Filling.mainEnergy`, τ = `Filling.tailScale`, ν =
`Filling.unipCovolume`; "s fixes X" is `Filling.FixesNormAtLeast` s X.
T stable of level j, all s ∈ Ω fixing X ≥ 1; C ≥ 𝖽₁, ≥ τ²⁰𝖽₁ if a term has `IsNormalForm`
0, ≥ τ¹²𝖽/X^|κ| if j > ϱ and R omits a link. If cut `Filling.linkEnergy` ≤ wν², the cut energy
is ≤ w + C/(b³⁰4^(ϱ+1−j)).

Incoherent and degenerate pairs are negligible. -/
lemma Filling.energy_le_of_level_pairs j R (hc : ∀ γ ∈ T, S.HasLevel j γ) (h₂ : 𝔰.ϱ < j →
  (∃ Λ, Λ ∉ R) → S.tailScale ^ 12 / X ^
  𝔰.k * S.mainEnergy ≤ C) (h : linkEnergy T Ω R ≤ .ofReal (w * S.unipCovolume ^ 2)) : energy
  (S.amplitudeSum T) Ω ≤ w + C / S.b ^ 30 / 4 ^ j.rev.1 := S.of_size_bounds fun g t u z v y ↦ by
  intros; simp_rw [energy, ← Finset.sum_div]; grw [div_le_iff₀, ← ofReal_le_ofReal_iff, add_mul,
    ofReal_add, ← h, ← (?_ : ∑ c, ∑ c', ∑' (a) (b),
    .ofReal (C / S.tailScale ^ 3 * S.unipCovolume ^ 2) * (S.pairWeight j c
    c' b a + S.pairWeight j c c' a b) ≤ .ofReal _), linkEnergy] <;> try positivity
  simp (disch := intros; positivity) [← Finset.sum_subtype_eq_sum_filter, ofReal_sum_of_nonneg]
  have m {α β : Type} (f : α → ℝ≥0∞) g : tsum f * tsum g = ∑' p : α × β, f p.1 * g p.2 := by simp
  have B Λ := enorm_amplitudeSum_le_classSize (T :=
    T ∩ link ⁻¹' {Λ}) (by grind [IsStable, link_besselU_mul]) (hc · ·.1)
  simp_rw [amplitudeSum, ← ((summable_amplitude T ..).hasSum.tsum_fiberwise (link ∘ (·.1))).tsum_eq]
  grw [enorm_tsum_le_tsum_enorm]; simp_rw [← tsum_image _ injOn_subtype_val, tsum_subtype
    (_ '' _), preimage_comp, Subtype.image_preimage_coe, T.inter_right_comm _ (_ ⁻¹' _),
    ← tsum_subtype, ← amplitudeSum.eq_1, sq, m, ← ENNReal.summable.tsum_add_tsum_compl
    (s := Function.diag '' R) (by simp), Finset.sum_add_distrib]
  gcongr; exact ((Equiv.Set.image _ R fun _ _ ↦ by simp).tsum_eq _).ge
  grw [ENNReal.sum_le_tsum, B, B]; simp_rw [m, ← ENNReal.tsum_mul_left, ← ENNReal.tsum_sigma]
  refine (ENNReal.tsum_le_tsum fun ⟨s, π, ⟨γ, ⟨⟨m, e⟩, a⟩, n⟩, γ', ⟨⟨m', e'⟩, a'⟩, _⟩ ↦ ?_).trans
    (tsum_comp_le_tsum_of_injective (f := fun ⟨_, _, a, b⟩ ↦ ⟨a, b⟩) ?_ _);
  (iterate 2 rintro ⟨⟨⟩, ⟨⟨⟩⟩, ⟨_, ⟨⟨⟨_, ⟨⟩⟩, ⟨⟩, ⟨⟩, ⟨⟩⟩⟩⟩, _, ⟨⟨⟨_, ⟨⟩⟩⟩⟩⟩); rintro ⟨⟩; rfl; dsimp
  have k := hc _ m; apply hc at m'; specialize hq _ s.2; obtain ⟨⟨i, r, l, L⟩, ⟨-, ⟨d⟩⟩, ⟨-, ⟨d'⟩⟩,
    ⟨⟨_, p⟩, -⟩, ⟨⟨-, q⟩⟩⟩ := pairInvariant_mul_le n.1 a k hq a' m',
    one_le_xRowsIndex_and_saturationIndex a k, one_le_xRowsIndex_and_saturationIndex a' m',
    exists_link_split_le_classGauge n.1 a k hq γ', exists_link_split_le_classGauge n.1 a' m' hq γ
  unfold pairWeight termWeight invPowWeight pairInvariant commonLink classSize countWeight at *; set
    D := ite (𝔰.ϱ < j) S.mainEnergy _
  have H : S.tailScale ^ 4 * D * (2 * S.tailScale ^ 2) ^ (j - 𝔰.ϱ) * S.codimFactor ^ i / ite
    (𝔰.ϱ < j ∧ i = 0) X 1 ^ 𝔰.k ≤ C / S.tailScale ^ 3
  · clear * - t u v y h₂ h₁ l k m a e e' hz
    induction' j using lastCases with j <;> simp [Nat.sub_eq_zero_of_le, D, is_le, ← not_le]
    · cases i; · grw [← h₂ (by simp) ⟨π.1.1, by grind⟩, t]; simp [field]; bound
      grw [pow_le_of_le_one _ codimFactor_le_one, ← hz, ← ok.mainEnergy_le,
        t] <;> simp [field] <;> bound
    grw [codimFactor_le_one]; rcases j with ⟨⟨⟩⟩
    · grw [← h₁ ⟨_, m, _, _, _, s.2, a, k.1⟩]; simp [field]
    grw [← hz, ← le_self_pow₀] <;> simp [field] <;> bound
  repeat rw [ite_eq_left (by simp [*]; use s)]
  rw [inf_comm (link γ')] at *; have M := L; grw [z] at L
  nth_grw 1 [← show 1 ≤ ite _ X 1 by lia, ← d, ← d', ← g, ← p, ← q] at M; grw [tsub_le_iff_left.2
    (r.trans_eq (add_assoc ..)), ← H, mul_add, ← (ENNReal.pow_le_pow_left_iff (by simp)).1 (.trans
    ?_ ((mul_le_mul' le_self_add le_add_self).trans (sq _).ge))]; simp (disch := positivity) only
    [D, ← ofReal_mul, ← ofReal_pow, ← div_le_iff₀'] at *; nth_grw 2 [pow_succ _ 𝔰.k, ← M]
  grw +useKAbstract [← L]; simp (disch := positivity) only [mul_pow, div_pow, Real.sq_sqrt,
    (submoduleIndex ..).cast_mul, submoduleIndex_smul_intVectors S.gIdele_mem, Fintype.card_subtype,
    card_filter_val_lt, S.gIdele_val ▸
    genIndex_natCast _]; congr! 1; field; any_goals nlinarith only [t]
  simp [ENNReal.tsum_add, ← Finset.mul_sum]
  grw [ENNReal.tsum_comm.le, sum_pairWeight_le]
  simp (disch := positivity) only [← ofReal_mul, ← ofReal_add, ofReal_le_ofReal_iff, field]
  ring_nf; grw +useKAbstract [show 4 ≤ S.b by linarith, ← pow_le_tailScale (e := 𝔰.ϱ + 1 - j + 31)
    (le_mul_of_le_of_one_le (by lia) NeZero.one_le)]; ring_nf; rfl
```

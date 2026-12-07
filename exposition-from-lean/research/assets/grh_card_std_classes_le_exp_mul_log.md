---
type: lemma
title: "Exponential bound for standard unitary classes above a principal congruence level"
status: draft
source:
  kind: note
depends_on: [grh_card_classes_le, grh_le_of_has_log_bound, grh_cyclo_conductor_mem_different, grh_finrank_eq_two_mul_card_infinite_place, lib_ideal_theory_ring_of_integers, grh_adelic_cutoff_finite_volume_level, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_n, grh_data_x_2, grh_data_e, grh_short_basis_const, grh_parameters_2, grh_data_2, grh_tower_deg, grh_parameters_c, grh_has_log_bound, grh_kf, grh_principal_level, grh_std_classes, grh_kf_map, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_stdClasses_le_exp_mul_log"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "64-73"
  statement_hash: "52cc24a268f0"
  proof_hash: "fd309c37999d"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$, $`n_m`$ for the [rank](../definitions/grh_data_n.md) at stage $`m`$, and $`x=\exp(\log x)`$ for the [scale](../definitions/grh_data_x_2.md) of $`D`$. Let $`J`$ be a finite index set, let $`K`$ be a subgroup of the finite adelic unitary group $`G_f=G_f(E,J)`$ of the identity Hermitian form on $`E^J`$, and let $`G`$ be a positive natural number. Write $`K_0=G_f\cap\mathrm{GL}_J(\widehat{\mathcal O}_E)`$ for the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. The principal level $`K(G)`$ consists of the elements of $`K_0`$ whose difference from the identity has all entries in $`G\widehat{\mathcal O}_E`$.

Suppose $`|J|\le 2n_m`$ and $`K(G)\subseteq K`$. If $`\Gamma_{I_J,f}`$ is the image of the $`E`$-rational unitary group of the identity form in $`G_f`$, then

```math
\#\bigl(\Gamma_{I_J,f}\backslash G_f/K\bigr)
\le \exp\!\bigl(x^{29}(1+\log G)\bigr).
```

Here $`\Gamma_{I_J,f}\backslash G_f/K`$ is the set of standard classes at level $`K`$, and $`\#`$ is ordinary cardinality on finite sets and zero on infinite sets. Its value is viewed in $`\mathbb R`$ in the inequality, and $`\log`$ is the real natural logarithm.

## Proof

Put $`q=|J|`$, let $`f`$ be the number of infinite places of $`E`$, and set $`N=N_1(s)d`$. The conductor $`N_1(s)`$ is positive by its definition as the product of the nonzero natural numbers $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md) $`3^{\lfloor\log_3s\rfloor+5}2^s`$, and $`d`$ is prime, so $`N>0`$.

Since $`G\ge 1`$ and $`\mathcal O_E`$ has characteristic zero, the image of $`G`$ in $`\mathcal O_E`$ is nonzero. Multiplication by $`G`$ is a homeomorphism of the finite adeles, so $`G\widehat{\mathcal O}_E`$ is open. The entrywise congruences therefore define an open subgroup $`K(G)`$ of $`K_0`$. Its cosets form an open cover of the compact group $`K_0`$, so the index is finite and its natural-number cardinality is the usual coset count, by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Put $`R=\widehat{\mathcal O}_E/G\widehat{\mathcal O}_E`$. The diagonal map $`\mathcal O_E/G\mathcal O_E\to R`$ is injective. Indeed, if $`a\in\mathcal O_E`$ maps to zero, then $`a/G\in E`$ is integral at every finite place, hence lies in $`\mathcal O_E`$ by the [valuation criterion for integrality, part 3](../library/neukirch_algebraic_number_theory/assets/lib_ideal_theory_ring_of_integers.md). To see surjectivity, factor the nonzero ideal $`G\mathcal O_E`$ into prime powers as in part 1 of the same result. Given an integral adele, at each $`\mathfrak p^e`$ in this factorization choose an element of $`\mathcal O_E`$ representing its local component modulo $`\mathfrak p^e`$ in the completion. Such representatives exist because completion preserves the quotient modulo $`\mathfrak p^e`$. The Chinese remainder theorem gives one element of $`\mathcal O_E`$ with all these residues. At every remaining prime $`G`$ is a unit, so the difference belongs to $`G\widehat{\mathcal O}_E`$. Thus $`R\cong\mathcal O_E/G\mathcal O_E`$ is finite.

Apply the [entrywise homomorphism on the integral subgroup](../definitions/grh_kf_map.md) to the quotient map onto $`R`$. An element of $`K_0`$ maps to the identity in $`\mathrm{GL}_J(R)`$ exactly when every entry of its difference from the identity lies in $`G\widehat{\mathcal O}_E`$, so the kernel is the [principal level](../definitions/grh_principal_level.md) $`K(G)`$. Its index equals the size of the image. There are $`|R|^{q^2}`$ matrices over $`R`$ of this size, which gives the following bound (for $`G=1`$, $`K(G)=K_0`$ and the index is one).

```math
[K_0:K(G)]\le \bigl|\mathcal O_E/G\mathcal O_E\bigr|^{q^2}=G^{2fq^2}.
```

The absolute norm of the principal ideal generated by $`G`$ is the cardinality of $`\mathcal O_E/G\mathcal O_E`$. The additive group of $`\mathcal O_E`$ is free of rank $`[E:\mathbb Q]`$, so this quotient has cardinality $`G^{[E:\mathbb Q]}`$. Since $`E`$ is totally complex, the [degree formula for a totally complex field](grh_finrank_eq_two_mul_card_infinite_place.md) gives $`[E:\mathbb Q]=2f`$. Put $`H=K_0\cap K`$. The inclusion $`K(G)\subseteq H`$ gives a surjection from the left cosets $`uK(G)`$ in $`K_0`$ to the left cosets $`uH`$. Thus $`[K_0:H]`$ is finite and at most $`G^{2fq^2}`$.

The identity Hermitian form is positive definite at every infinite place, and $`K_0`$ is itself a level. Thus [finiteness at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md) gives a finite standard class set at $`K_0`$. Choose representatives $`t`$ for its double cosets and representatives $`u`$ for the left cosets $`uH`$ in $`K_0`$. Every $`g\in G_f`$ can be written $`g=\gamma t k_0`$ with $`\gamma\in\Gamma_{I_J,f}`$ and $`k_0\in K_0`$. Write $`k_0=uh`$ with $`h\in H`$. Because $`H\subseteq K`$, we have $`\Gamma_{I_J,f}\, gK=\Gamma_{I_J,f}\, tuK`$. The pairs $`(t,u)`$ therefore surject onto the class set at $`K`$, as in the surjectivity of the double coset map on products of representatives. This proves finiteness at $`K`$ and bounds the class number there by the class number at $`K_0`$ times $`G^{2fq^2}`$.

Since [the product](grh_cyclo_conductor_mem_different.md) $`N_1d`$ lies in the different of $`E/\mathbb Q`$, the image of $`N`$ in $`\mathcal O_E`$ belongs to the different over $`\mathbb Z`$. Applying the [explicit class-number bound for the standard definite Hermitian space](grh_card_classes_le.md) with this $`N`$ and expanding the [short-basis constant](../definitions/grh_short_basis_const.md) $`c_{E,J}(N)=6N(fq)^2`$ gives

```math
\bigl|\Gamma_{I_J,f}\backslash G_f/K\bigr|
\le G^{2fq^2} A^{4fq^2},
\qquad A=1+2\bigl(6N(fq)^2\bigr)^3.
```

Write $`L=\log x`$, $`B=\log b`$, $`T=\log B`$, and let $`c_0`$ be the [parameter constant](../definitions/grh_parameters_c.md) $`c`$ of $`P`$. The exponent satisfies $`s=22(\ell+1)`$ for some $`\ell\in\mathbb N`$, so $`s\ge 22`$, and the bound $`s\le32\log x`$ gives $`L\ge 22/32`$. The scale inequalities give $`B\ge 10^{12}L>e`$, $`L\ge100T`$, and $`c_0\le 10^{-12}T`$. In particular, $`L\ge100`$. The upper [logarithmic bounds](../definitions/grh_has_log_bound.md) for $`f`$ and for $`n_m`$ in [parts 11 and 13 of the scale bounds](grh_has_log_bound_scales.md) now give

```math
f\le \exp(11L+T/5+c_0)\le x^{12},
\qquad q\le 2n_m\le 2\exp(5.5L+12)\le x^6.
```

Indeed, $`T/5+c_0\le (1/5+10^{-12})L/100\le L`$, and $`12+\log 2\le L/2`$. Consequently $`fq^2\le x^{24}`$. Since $`x\ge e^{100}>4`$, both $`2fq^2`$ and $`4fq^2`$ are at most $`x^{25}`$.

Take $`g_0`$, the first level prime of $`D`$. Primality gives $`g_0>1`$, and the congruence $`g_0\equiv 1\pmod{N_1d}`$ gives $`N\mid(g_0-1)`$. Thus $`N\le g_0-1`$, while the upper endpoint in [part 14 of the scale bounds](grh_has_log_bound_scales.md) for the size interval $`b^{10}\le g_0\le b^{11}`$ gives $`g_0\le (\exp B)^{11}=\exp(11B)`$. Put $`M=6\exp(11B)x^{36}`$. The bounds on $`f`$ and $`q`$ give $`6N(fq)^2\le M`$. Since $`M\ge1`$, we have $`A\le 3M^3`$ and therefore

```math
\log A\le \log 3+3\log 6+33B+108L\le 10+33B+108L.
```

As $`B=e^T\le e^{L/100}\le x`$ and $`L\le x`$, this is at most $`151x\le x^4`$, using $`x\ge e^{100}`$.

The upper bound $`G^{2fq^2}A^{4fq^2}`$ is positive. For the coefficient comparison, $`f\le x^{12}`$ and $`q\le x^6`$ give $`2fq^2`$ and $`4fq^2`$ upper exponents $`24L+2`$ and $`24L+4`$, respectively, by the [numeral, exponential, product, and power rules, parts 2, 4, 5, and 10](grh_has_log_bound_rules.md). Since $`0\le\log A\le151x`$, the constant term $`4fq^2\log A`$ has upper exponent $`25L+4+\log 151`$. The lower exponents of $`x^{25}`$ and $`x^{29}`$ are $`25L`$ and $`29L`$ by the same exponential and power rules. As $`L\ge100`$, we have $`24L+2<25L`$ and $`25L+4+\log151<29L`$. The [weak comparison for logarithmic bounds](grh_le_of_has_log_bound.md) therefore gives $`2fq^2\le x^{25}`$ and $`4fq^2\log A\le x^{29}`$. Since $`G\ge1`$ and $`A\ge1`$, the logarithm satisfies

```math
\begin{aligned}
\log\bigl(G^{2fq^2}A^{4fq^2}\bigr)
&=2fq^2\log G+4fq^2\log A\\
&\le x^{25}\log G+x^{29}\\
&\le x^{29}(1+\log G).
\end{aligned}
```

Exponentiating and applying the class-number bound proves the claim. The calculation includes $`q=0`$, when $`A=1`$, and $`G=1`$, when $`\log G=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L64-L73)

```lean
/-- Let G ≥ 1 be an integer and n an index set of size at most 2𝗇_m. If K contains the principal
level K(G), then I_n has at most exp(x^29(1 + log G)) classes at level K. -/
lemma card_stdClasses_le_exp_mul_log (G : ℕ) [NeZero G] (hn : Fintype.card n ≤ 2 * D.n D.m) (h :
  principalLevel n G ≤ K) : Nat.card (StdClasses K) ≤ exp (D.x ^ 29 * (1 + .log G)) := by
  have : Fact ((G : 𝓞 D.E) ≠ 0) := ⟨out⟩
  have := FiniteIndex.mk (relIndex_ne_zero_of_isLevel _ ∘ relIndex_eq_zero_of_le_left h)
  grw [card_le_card_of_surjective _ (surjective_doubleCoset_mk_mul _ (Kf ..) K), card_prod, ← index,
    ← relIndex, relIndex_le_of_le_left h, relIndex_principalLevel_le, Ideal.absNorm_span_natCast,
    RingOfIntegers.rank, finrank_eq_two_mul_card_infinitePlace,
    card_classes_le P.cycloConductor_mem_different, shortBasisConst, hn, hn, ← le_exp_of_log_le] <;>
    simp [-cast_add, NeZero.one_le, NeZero.pos, ne, log_mul, mul_add, ← mul_assoc]
  gcongr <;> use D.le_of_hasLogBound
```

---
type: lemma
title: "Cup orthogonality and the crystalline cocycle length bound with few low jumps"
status: draft
source:
  kind: note
depends_on: [grh_mem_cup_orthogonal_of_scaled_cup_bounds, grh_kills_cokernel_of_is_unramified, grh_in_class_is_pot_crys, grh_gap_scaled_cup_bounds_of_kills_cokernel, grh_gap_exists_scaled_cup_bounds_few_low_jumps, grh_exists_has_jumps]
uses_definitions: [lib_fontaine_theta, lib_amax_bmax, grh_kummer_chart_is_unramified, grh_no_multiple_near, grh_in_class, grh_is_in_jump_window, grh_letter_jumps, grh_crys_cocycles, grh_cup_orthogonal, grh_jump, grh_universal_side, grh_different_exp, grh_letter_teich, grh_lift_pairing, grh_jump_multiplicity]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.few_low_jumps"
  module: "New.Lift.ExponentTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentTheorems.lean"
  lines: "69-99"
  statement_hash: "4c18127eb2ef"
  proof_hash: "7c50afd44af2"
---

## Statement

Let $`p\ge 5`$ be prime. Let $`\Gamma`$ be a group with a topology and a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ that is an open embedding. Let $`O`$ be a commutative discrete valuation ring of characteristic zero, equipped with a $`\mathbb Z_p`$-algebra structure for which it is finite and free as a $`\mathbb Z_p`$-module, and with finite quotients by nonzero ideals. Let $`L`$ be a finite free $`O`$-module with compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho`$ of $`\Gamma`$.

Let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$, and assume it is [unramified](../definitions/grh_kummer_chart_is_unramified.md) in the sense that $`E=z+p`$, $`e=1`$, and the [different exponent](../definitions/grh_different_exp.md) is $`\delta_k=0`$. Its letters form the group $`I=(\mathbb F_{p^f})^\times`$, where the finite field is the chart's subfield of the tilt. Fix $`\zeta\in O`$ with $`\zeta^{p^f-1}=1`$. Write $`\mathcal E=\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(O,\mathbb C_p)`$. For $`i\in I`$ let $`[i]`$ be its [Teichmüller lift](../definitions/grh_letter_teich.md) viewed in $`A_{\inf}`$, and put $`\mathcal E_i=\{g\in\mathcal E\mid g(\zeta)=\theta([i])\}`$, with the value of [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta`$ viewed in $`\mathbb C_p`$. For any family $`D`$ of finite subsets of $`\mathbb Z`$ indexed by $`\mathcal E`$, set

```math
J_i(D)=\{0\}\cup\bigcup_{g\in\mathcal E_i}D(g).
```

Write $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_Y,g)`$ for the [Hodge–Tate jump multiplicity](../definitions/grh_jump.md) of a lattice $`Y`$ at $`g\in\mathcal E`$ and $`u\in\mathbb Z`$. This is the $`\overline{\mathbb Q}_p`$-dimension, with the convention that it is zero in infinite dimension, of the space of $`g`$-semilinear maps $`\phi\colon Y\to\mathbb C_p`$ such that for every $`y\in Y`$ and for $`h`$ sufficiently near the identity in the filter pulled back along $`j`$, $`\phi(\rho_Y(h)y)=\chi(h)^{-u}j(h)\phi(y)`$, where $`\chi`$ is the cyclotomic character pulled back to $`\Gamma`$. For such a family $`D`$, let $`\mathcal C(D)`$ be the set of $`O`$-lattices $`Y`$ that [lie in the class](../definitions/grh_in_class.md) $`(\top,\bot,D)`$, with $`\top`$ the top filter on $`\Gamma`$ and $`\bot`$ the everywhere false polynomial predicate: the $`\Gamma`$-fixed periods span $`B\otimes_{\mathbb Z_p}Y`$ over $`B`$ and every $`u`$ with $`\dim\mathrm{HT}_u(\rho_Y,g)\ne 0`$ belongs to $`D(g)`$, for every $`g\in\mathcal E`$. Here $`B=B_{\mathrm{cris}}`$ is the project's crystalline period ring ([Colmez's](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$), and the action on the tensor product is diagonal via $`j`$ and $`\rho_Y`$.

Let $`U,U'`$ be families of finite subsets of $`\mathbb Z`$ indexed by $`\mathcal E`$. Take $`a,\eta,W\in\mathbb N`$, a function $`b\colon I\to\mathbb N`$, and signs $`\varepsilon\colon I\to\mathbb Z^\times=\{1,-1\}`$. Put $`R=6(a+\eta+W)`$. Assume that for each $`i\in I`$, $`b(i)+W+\eta\le(p-3)a`$, and assume $`1\le\eta`$. Assume also that $`R< b(i)`$ for each $`i`$, and that for each $`i`$ the only multiple of $`p`$ within distance $`R`$ of any of $`0,b(i),-b(i)`$ is zero. Assume $`L\in\mathcal C(U')`$ and, for every $`i\in I`$,

```math
J_i(U)\subseteq[-\eta,\eta]_{\mathbb Z}\cup(-\varepsilon(i))[b(i),b(i)+W]_{\mathbb Z},
\qquad
J_i(U')\subseteq[-\eta,\eta]_{\mathbb Z}\cup\varepsilon(i)[b(i),b(i)+W]_{\mathbb Z}.
```

Let $`Z=Z^1_f(L)`$ be the $`O`$-module of [crystalline cocycles](../definitions/grh_crys_cocycles.md), the maps $`x\colon\Gamma\to L`$ for which there exists $`v\in B\otimes_{\mathbb Z_p}L`$ such that $`1\otimes x(h)=h\cdot v-v`$ for every $`h\in\Gamma`$. Let $`T=L^{\perp_{\mathcal C(U)}}`$ be the [cup-orthogonal submodule](../definitions/grh_cup_orthogonal.md) of maps $`\Gamma\to L`$ whose cup product with every $`y\in Z^1_f(Y)`$ bounds a continuous cochain with values in $`\overline{\mathbb Q}_p^\times`$ for every $`Y\in\mathcal C(U)`$ and every [pairing](../definitions/grh_lift_pairing.md) of $`Y`$ and $`L`$. Such a pairing consists of a level $`s\in\mathbb N`$, an $`O`$-linear form $`\psi\colon Y\otimes_O L\to O(1)`$, a $`\mathbb Z_p`$-linear functional $`O\to\mathbb Z_p`$, and a crystalline cocycle $`c`$ of $`(Y\otimes_O L)^\vee(1)`$ satisfying $`p^s c(h)=h\cdot\psi-\psi`$ for every $`h\in\Gamma`$. The cup product uses the functional applied to the form modulo $`p^s`$, with the resulting values interpreted in $`\mathbb Z/p^s(1)\subseteq\overline{\mathbb Q}_p^\times`$.

Both conclusions hold. If $`(U(g)\cup U'(g))\cap[-a,0)_{\mathbb Z}=\varnothing`$ for every $`g\in\mathcal E`$, or if $`U'(g)\subseteq[-\eta,0]_{\mathbb Z}`$ for every $`g\in\mathcal E`$, then $`Z\subseteq T`$. For every $`m\in\mathbb N`$, if

```math
\sum_{u\in[-\eta,\eta]_{\mathbb Z}}\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,g)\le m\qquad\text{for every }g\in\mathcal E,
```

then, with lengths in the extended natural numbers,

```math
\mathrm{length}_O\bigl(Z/(Z\cap T)\bigr)
\le 11f\bigl(m(a+1)+\mathrm{rank}_O(L)(W+1)\bigr)\,\mathrm{length}_O(O/(p)).
```

## Proof

For $`Y\in\mathcal C(U)`$, use the [universal pairing sides](../definitions/grh_universal_side.md) $`S^{\mathrm{univ}}_Y`$ and $`S^{\mathrm{univ}}_L`$ of $`Y`$ and $`L`$. Their sets at a letter $`i`$ are $`J_i(U)`$ and $`J_i(U')`$, respectively. Their auxiliary lattices are $`Z^1_f(Y)`$ and $`Z^1_f(L)`$ with trivial action, and the maps from the auxiliary lattices to crystalline cocycles are identities. The filter inequality needed for these constructions holds because the target filter is $`\top`$. By [the criterion that scaled cup coboundary bounds imply cup orthogonality](grh_mem_cup_orthogonal_of_scaled_cup_bounds.md) at scaling exponent zero, an element $`x\in Z`$ belongs to $`T`$ as soon as the unscaled condition of that criterion holds for $`x`$ against every element on the universal side of every $`Y\in\mathcal C(U)`$ and every pairing of these sides: the cup product is a continuous coboundary for every topology on $`\Gamma`$ for which $`j`$ is an open embedding. The open-embedding hypothesis on $`j`$ gives the required cup-bound condition for the specified topology on $`\Gamma`$.

Assume the disjunction in the first conclusion. Fix $`Y\in\mathcal C(U)`$ and a pairing $`P`$ of its universal side with that of $`L`$. We verify the hypotheses of the [cup-bound theorem for side pairings whose cokernels are killed by a power](grh_gap_scaled_cup_bounds_of_kills_cokernel.md) of $`E`$ with $`\kappa=H=0`$. For a fixed $`i`$, write $`B_i=b(i)+W`$. Both letter sets are contained in $`[-B_i,B_i]_{\mathbb Z}`$ because $`b(i)>6(a+\eta+W)\ge\eta`$. The far windows have opposite signs, so at least one of the two letter sets is contained in $`[-\eta,\infty)_{\mathbb Z}`$. Thus, for $`u\in J_i(U)`$ and $`v\in J_i(U')`$, we have $`u+v\ge-B_i-\eta`$. By the construction of the third side of a pairing from the tensor lattice of the two sides, the third side has letter set $`\{0\}\cup\{-u-v-1\mid u\in J_i(U),\ v\in J_i(U')\}`$. Its elements are bounded above by $`B_i+\eta`$, as are those of the two original sides. The assumed inequality $`B_i+\eta\le(p-3)a`$ therefore verifies the upper jump bound on all three sides. Applying [the cokernel annihilator for an unramified Kummer chart](grh_kills_cokernel_of_is_unramified.md) with exponents $`(0,a)`$ shows that $`E^a`$ kills each of the three cokernels at each letter.

The gap and opposite-window conditions of the cup-bound theorem are the assumed ones. If all the embedding sets avoid $`[-a,0)_{\mathbb Z}`$, their unions over each fiber avoid it as well, and the inserted zero lies outside the interval. If all the sets $`U'(g)`$ lie in $`[-\eta,0]_{\mathbb Z}`$, so do the sets $`J_i(U')`$ because that interval contains zero. In this case the additional requirements of the cup-bound theorem are precisely unramifiedness, $`p\ge 5`$, and $`\eta\ge 1`$, all of which hold. Its lower bound on $`H`$ reduces to $`0\le H`$ because $`\kappa=0`$ and $`\delta_k=0`$. The theorem gives the scaled cup condition with $`H=0`$ for every pair of auxiliary elements. The orthogonality criterion gives $`Z\subseteq T`$.

Now fix $`m\in\mathbb N`$ satisfying the hypothesis of the length conclusion. Put $`r=\mathrm{rank}_O L`$ and $`N_i=|\mathcal E_i|`$. Apply the [submodule theorem for pairing sides with few low jumps](grh_gap_exists_scaled_cup_bounds_few_low_jumps.md) to the universal side of $`L`$, with bounds $`n_i=fN_i m`$ and $`r_i=fN_i r`$. Indeed, by the definition of the [jump multiplicity above a letter](../definitions/grh_jump_multiplicity.md) $`m_L(i,u)`$, the multiplicity at a letter $`i`$ is the sum of the embedding multiplicities over $`\mathcal E_i`$. Summing over $`[-\eta,\eta]_{\mathbb Z}`$ and interchanging the finite sums gives a bound of $`N_i m`$ before multiplication by $`f`$. Also, $`L\in\mathcal C(U')`$ implies [potential crystallinity](grh_in_class_is_pot_crys.md). For every embedding $`g`$, [the multiset of Hodge–Tate jumps of a potentially crystalline representation](grh_exists_has_jumps.md) gives a multiset of $`r`$ jumps whose counts are $`\dim\mathrm{HT}_u(\rho,g)`$. Summing these counts over the finite set $`J_i(U')`$ counts at most all $`r`$ entries of the multiset. Summing over $`\mathcal E_i`$ and multiplying by $`f`$ gives the bound $`r_i`$. The other hypotheses of the submodule theorem are the unramifiedness, prime-size, gap, size, and window assumptions on the universal side of $`L`$.

The submodule theorem gives a $`\mathbb Z_p`$-submodule $`V\subseteq Z`$ such that

```math
\mathrm{length}_{\mathbb Z_p}(Z/V)
\le 11\sum_{i\in I}\bigl(n_i(a+1)+r_i(W+1)\bigr)
=11 f\bigl(m(a+1)+r(W+1)\bigr)\sum_{i\in I}N_i.
```

It gives the scaled cup condition at exponent zero for every $`x\in V`$ against every auxiliary element on any pairing side in the opposite windows, for every pairing with the universal side of $`L`$. The universal side of every $`Y\in\mathcal C(U)`$ has those windows by hypothesis. The orthogonality criterion therefore gives $`V\subseteq Z\cap T`$. Consequently $`Z/(Z\cap T)`$ is a quotient of $`Z/V`$ over $`\mathbb Z_p`$, so its $`\mathbb Z_p`$-length is at most the same upper bound. This is the monotonicity of relative length.

If $`i`$ and $`j'`$ are distinct letters, the difference of distinct Teichmüller lifts is a unit in the chart's Witt coefficient ring. The difference remains a unit under the map into $`A_{\inf}`$ and under $`\theta`$, so their $`\theta`$-values in $`\mathbb C_p`$ are distinct. Hence the fibers $`\mathcal E_i`$ are pairwise disjoint. Since the number of $`\mathbb Z_p`$-algebra embeddings equals the rank, $`\#\mathcal E=\mathrm{rank}_{\mathbb Z_p}O`$. Its algebraicity, domain, and faithful scalar-action hypotheses follow from the finite free $`\mathbb Z_p`$-algebra structure on the nonzero domain $`O`$. Set $`D=\mathrm{rank}_{\mathbb Z_p}O`$ and $`A=11 f\bigl(m(a+1)+r(W+1)\bigr)`$. The fiber count gives $`\sum_i N_i\le D`$, so $`\mathrm{length}_{\mathbb Z_p}\bigl(Z/(Z\cap T)\bigr)\le AD`$.

Let $`\kappa_O`$ be the residue field of $`O`$. Because $`O`$ is finite free of positive rank $`D`$ over $`\mathbb Z_p`$, the module $`O/(p)`$ is an $`\mathbb F_p`$-vector space of dimension $`D`$. In particular $`pO`$ is proper, and $`\kappa_O`$ is a nonzero quotient of $`O/(p)`$. Write $`d=[\kappa_O:\mathbb F_p]`$, so $`0< d<\infty`$. Every $`O`$-module of finite $`\mathbb Z_p`$-length also has finite $`O`$-length, since each chain of $`O`$-submodules is a chain of $`\mathbb Z_p`$-submodules. Its $`O`$-composition factors are copies of $`\kappa_O`$, each of $`\mathbb Z_p`$-length $`d`$. Additivity of length gives the restriction-of-scalars formula for length. In particular, $`D=d\,\mathrm{length}_O(O/(p))`$, and

```math
d\,\mathrm{length}_O\bigl(Z/(Z\cap T)\bigr)
=\mathrm{length}_{\mathbb Z_p}\bigl(Z/(Z\cap T)\bigr)
\le A d\,\mathrm{length}_O(O/(p)).
```

Cancelling $`d`$ gives the claimed bound for the relative length, which is the length of $`Z/(Z\cap T)`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentTheorems.lean#L69-L99)

```lean
/-- Unramified chart, p ≥ 5, L crystalline, U and U' in opposite windows, size and gap conditions.
Z_f(L) is orthogonal to crystalline lattices with jumps in U if neither U nor U' meets
[−a, 0), or U' lies in [−η, 0]; with ≤ m jumps in [−η, η], the defect has length ≤
11f(m(a+1) + (W+1) rk
L)·len(O/p). Orthogonal: in `Lift.cupOrthogonal`; defect: Z_f(L) modulo that part; U' holds the
jumps of L; p^f − 1 is the number of letters.

Length bound for crystalline classes with few low weights. -/
lemma KummerChart.few_low_jumps (hk : IsUnramified) (hp : 5 ≤ p) {a η W} {b : _ → ℕ} {ε : _ →
  _} (ha : ∀ n, b n + W + η ≤ (p - 3) * a) (hη : 1 ≤ η) (hb : ∀ n, 6 * (a + η + W) < b n) (hs : ∀ n,
  NoMultipleNear p (6 * (a + η + W)) (b n)) (hL : InClass ⊤ ⊥ U' L) (hV : ∀ i, IsInJumpWindow η
  (-ε i) (b i) W (k.letterJumps ζ U i) ∧ IsInJumpWindow η (ε i) (b i) W (k.letterJumps ζ U' i)) :
  ((∀ g u, u ∈ U g ∨ u ∈ U' g → u ∉ Ico (-↑a) 0) ∨ (∀ g, U' g ⊆ Icc (-η) 0) → crysCocycles L.ρ ≤
  cupOrthogonal (InClass ⊤ ⊥ U) L) ∧ ∀ m, (∀ g, ∑ u ∈ Icc (-↑η) ↑η, jump L.ρ g u ≤ m) →
  relLength (crysCocycles L.ρ) (cupOrthogonal (InClass ⊤ ⊥ U) L) ≤
  ↑(11 * (k.f * (m * (a + 1) + finrank O L * (W + 1)))) * length O (O ⧸ Ideal.span {(p : O)}) := by
  obtain M := k.mem_cupOrthogonal_of_scaledCupBounds ζ ho le_top le_rfl hL 0
  refine ⟨fun h₀ x m ↦ ?_, fun m hm ↦ (ENat.mul_le_mul_right_iff length_pos.ne' length_ne_top).1
    ((length_restrictScalars ℤ_[p] ..).ge.trans ?_)⟩
  · simpa using M ⟨x, m⟩ fun _ _ Q
      _ ↦ by apply Q.scaledCupBounds_of_killsCokernel (κ := 0) _ hs hV <;> (try intro <;>
      and_intros <;> apply PairingSide.killsCokernel_of_isUnramified) <;> simp [*,
      hk.2] <;> clear * - h₀ ha hb hV <;> grind [letterJumps]
  rw [mul_assoc, ← length_restrictScalars, ← map_natCast (algebraMap ℤ_[p] O),
    ← Set.image_singleton, ← Ideal.map_span, ← PadicInt.maximalIdeal_eq_span_p,
    length_eq_of_surjective residue_surjective (R := _ ⧸ _) (M := O ⧸ _),
    @length_eq_finrank _ _ (Ideal.Quotient.divisionRing _), finrank_quotient_map]
  refine ((k.universalSide ζ le_top hL).exists_scaledCupBounds_few_low_jumps hk hp ha hb hs
    (hV · |>.2) (by intro; grw [← mul_sum, sum_comm, hm]) (by intro; grw [← mul_sum, sum_comm,
    sum_le_sum fun g _ ↦ (hL.isPotCrys.exists_hasJumps g).rec fun J ⟨a, e⟩ ↦ funext e ▸ a ▸
    (sum_le_sum_of_ne_zero (by simp)).trans_eq J.toFinset_sum_count_eq]) hη).rec fun V H ↦
    ((relLength_mono le_rfl (T := ((cupOrthogonal ..).submoduleOf _).restrictScalars _) fun x y ↦ by
    simpa using! M x fun _ _ a _ ↦ H.2 _ a _ (hV · |>.1) _ y).trans (H.1.trans (mod_cast
    ?_))).trans_eq'
    (by rw [relLength_eq_length_map_mkQ, Submodule.map_top, Submodule.range_mkQ, length_top]; rfl)
  simp [← mul_sum, ← sum_mul]
  grw [← card_biUnion fun _ _ _ _ h ↦ disjoint_filter.2 fun _ _ a ↦ by simpa [a]
    using! (((isUnit_teichmuller_sub (Units.ext.mt h)).map (algebraMap ..)).map theta).ne_zero,
    card_le_univ, card_algHom_eq_finrank]; lia
```

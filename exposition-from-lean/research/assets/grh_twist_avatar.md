---
type: lemma
title: "Twisting a labelled column by the ℓ-adic avatar of an algebraic Hecke character"
status: draft
source:
  kind: note
depends_on: [grh_local_clauses_twist, grh_avatar_conj_gal_mul, grh_avatar_compat_at_of_stably_unram, grh_char_unramified_at_to_algebraic, grh_is_chosen_iff, grh_is_labelled_at_avatar, grh_is_chosen_chosen_place, grh_not_star, grh_is_good_at_iff]
uses_definitions: [grh_is_labelled_column, grh_has_weight, grh_is_apt, grh_is_chosen, grh_has_weight_to_algebraic, grh_char_name, grh_faithful_char, grh_places_above_g, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_data_twist, grh_conj_gal_2, grh_is_good_at, grh_is_tame_exponent, grh_poly_kills_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLabelledColumn.twist_avatar"
  module: "New.Selmer.LabelledColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LabelledColumns.lean"
  lines: "167-182"
  statement_hash: "23b4505fe15a"
  proof_hash: "99320b05ff4d"
---

## Statement

Let $`\ell`$ be prime, let $`F=\overline{\mathbb Q}_\ell`$, and fix the ring isomorphism $`\iota_\ell:\mathbb C\to F`$. Let $`P`$ be the [admissible parameters](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and $`E`$ the associated CM field, with its prescribed embedding in $`\Omega=\overline{\mathbb Q}`$. Write $`G_E=\mathrm{Gal}(\Omega/E)`$ and $`g_0,g_1`$ for the two level primes of $`D`$. Let $`r,n,m`$ be finite types, $`O`$ an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$, and $`\vartheta\in\mathrm{Twist}`$ a [twist](../definitions/grh_data_twist.md) of $`D`$. For $`i`$ in the chosen index set $`I=I_{\mathrm{ch}}`$ of $`O`$, put $`w_i=w^{\mathrm{ch}}_i`$ and let $`\kappa_i`$ be the residue field at $`w_i`$.

Let $`c=(c_i)_{i\in I}`$ with $`c_i\in\kappa_i[X]`$, let $`R:G_E\to\mathrm{GL}_m(F)`$ be a group homomorphism with rows and columns indexed by $`m`$, let $`k\in\mathbb N`$, let $`S`$ be a set of finite places of $`E`$, and let $`J`$ assign a multiset of integers to each embedding $`\sigma:E\to\mathbb C`$. Let $`a`$ be a continuous circle-valued character of the norm-one ideles of $`E`$ trivial on the rational points, let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\psi=(\psi_v)_v`$ be a family of multiplicative characters of the residue fields at the finite places with values in $`\mathbb C`$. Let $`b\in\mathbb N`$. Assume that $`R`$ is a [labelled column](../definitions/grh_is_labelled_column.md) for $`O`$, $`c`$, $`k`$, $`J`$ and $`S`$, and that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e`$ and tame part $`\psi`$.

Let $`k',j\in\mathbb Z`$ satisfy

```math
\max(b-1,0)+(2j-k')=\max(k-1,0),
```

where each maximum is the natural-number subtraction cast to $`\mathbb Z`$. Let $`d=(d_i)_{i\in I}`$ be a family with $`d_i\in\kappa_i[X]`$ and assume that $`O`$ and $`d`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$. Assume that for every finite place $`v`$ of $`E`$, if $`v`$ is outside the chosen places of $`D`$, then $`\psi_v=1`$. The chosen places of $`D`$ are the prime divisors of the image in $`E`$ of $`\overline{\pi_G}`$.

Let $`\Theta=a^{\mathrm{alg}}_{k',j}`$ be the [algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md) associated to the given weight data and the integers $`k',j`$, and let $`\alpha:G_E\to F^\times`$ be its $`\ell`$-adic avatar. If $`u`$ is the infinite place induced by $`\sigma`$, the infinity type $`N_\Theta(\sigma)`$ is $`j+e(u)-k'`$ for the distinguished embedding $`\Phi(u)`$ of the CM type and $`j-e(u)`$ for its conjugate. For each $`i`$, let $`T_i=\omega_{\kappa_i}`$ be the [chosen faithful multiplicative character](../definitions/grh_faithful_char.md) on $`\overline{\kappa_i}`$ and let $`\lambda_i=\mathrm{name}_{T_i}(\psi_{w_i})\in\kappa_i^\times`$ be the [name](../definitions/grh_char_name.md) of $`\psi_{w_i}`$. Define $`J'(\sigma)`$ by sending each entry $`x`$ of $`J(\sigma)`$ to $`x-N_\Theta(\sigma)`$, with multiplicities, and put $`c'_i=c_i^{(\lambda_i)}`$, the polynomial with roots scaled by $`\lambda_i`$. For $`c_i\ne0`$, this is $`\lambda_i^{\deg c_i}c_i(X/\lambda_i)`$, and for $`c_i=0`$ it is zero. Then $`R'(g)=\alpha(g)R(g)`$ is a labelled column for $`O`$, $`c'`$, $`b`$, $`J'`$ and $`S`$.

## Proof

Write $`L`$ for the one-dimensional representation afforded by $`\alpha`$, and write $`\chi`$ for the $`\ell`$-adic cyclotomic character with values in $`F^\times`$. The avatar is continuous by the continuity of the $`p`$-adic avatar of an algebraic Hecke character, so $`R'`$ is continuous by continuity of scalar multiplication and of $`R`$. The spans of $`R'(G_E)`$ and $`R(G_E)`$ in the matrix algebra coincide because every $`\alpha(g)`$ is nonzero. For a matrix $`M`$ in that common span, $`\mathrm{tr}(MR'(g))=\alpha(g)\mathrm{tr}(MR(g))`$ for every $`g`$. Thus trace nondegeneracy transfers from $`R`$ to $`R'`$.

Set $`K=\max(k-1,0)`$, $`B=\max(b-1,0)`$ and $`W=2j-k'`$, with $`K`$ and $`B`$ viewed as integers. Write $`g^c`$ for the image of $`g`$ under [conjugation by the chosen complex conjugation](../definitions/grh_conj_gal_2.md), elsewhere written $`g^{\mathsf c}`$. The original conjugate-trace identity gives $`\mathrm{tr}R(g^c)=\chi(g)^{-K}\mathrm{tr}R(g^{-1})`$. By [the cyclotomic product of an avatar and its complex conjugate](grh_avatar_conj_gal_mul.md), one has $`\alpha(g^c)\alpha(g)=\chi(g)^W`$, hence $`\alpha(g^c)=\chi(g)^W\alpha(g^{-1})`$. Since $`B+W=K`$, it follows that

```math
\begin{aligned}
\mathrm{tr} R'(g^c)
&=\alpha(g^c)\chi(g)^{-K}\mathrm{tr}R(g^{-1})\\
&=\chi(g)^{W-K}\alpha(g^{-1})\mathrm{tr}R(g^{-1})\\
&=\chi(g)^{-B}\mathrm{tr}R'(g^{-1}).
\end{aligned}
```

Let $`G`$ be the set of finite places above either $`g_0`$ or $`g_1`$, and let $`S_\ell`$ be the set above $`\ell`$. Fix a finite place $`v\notin S\setminus(S_\ell\cup G)`$ and a valuation subring $`A`$ of $`\Omega`$ lying over $`v`$. The local condition on $`R`$ gives finite type and jump multiset $`J`$ at $`A`$. The stable unramifiedness of the prescribed field $`E`$ allows [the local compatibility of avatars over stably unramified CM fields](grh_avatar_compat_at_of_stably_unram.md) to be applied to $`\Theta`$ at $`v`$. Evaluated at $`A`$, its first two clauses give finite type for $`L`$ and the singleton jump multiset $`\{-N_\Theta(\sigma)\}`$ at each compatible embedding indexed by $`\sigma`$. The finite-type and jump clauses of [the local properties of a Galois representation under a character twist](grh_local_clauses_twist.md), applied to the pointwise identity $`R'(g)=\alpha(g)R(g)`$, give finite type for $`R'`$ and translate each jump of $`R`$ by the corresponding singleton jump of $`L`$. This gives exactly $`J'`$.

If $`v\notin G`$, its conjugate $`\bar v`$ is also outside $`G`$, since complex conjugation fixes the rational integers $`g_0`$ and $`g_1`$. Every chosen place of $`D`$ belongs to $`G`$ because [every chosen finite place lies above one of the two level primes](grh_is_chosen_iff.md), so the support assumption gives $`\psi_v=\psi_{\bar v}=1`$. The finite-idele character of $`\Theta`$ is therefore unramified at $`v`$ by [the unramifiedness of the associated algebraic Hecke character](grh_char_unramified_at_to_algebraic.md). For every $`s`$ in the inertia group $`I_A`$, its inverse $`s^{-1}`$ also lies in $`I_A`$, so $`s^{-1}`$ stabilizes $`A`$ and acts on its residue field by $`z\mapsto z^{q_v^0}`$, where $`q_v`$ is the residue-field cardinality of $`v`$. Clause 3 of the local avatar compatibility with $`m=0\le 1`$ therefore yields $`x\in E_v^\times`$ with normalized additive valuation $`\mathrm{ord}_v(x)=0`$ (that is, multiplicative valuation $`1`$) such that $`X-\iota_\ell(\chi_\Theta([x]_v))`$ annihilates $`L`$ at $`(A,s)`$, where $`\chi_\Theta`$ denotes the finite-idele character of $`\Theta`$ and $`[x]_v`$ is the finite idele with component $`x`$ at $`v`$ and $`1`$ elsewhere. Since $`\chi_\Theta`$ is unramified at $`v`$, one has $`\chi_\Theta([x]_v)=1`$, so $`X-1`$ annihilates $`L`$ at $`(A,s)`$ for every $`s\in I_A`$. Combining this with the finite-type property of $`L`$ at $`A`$ established above, [the goodness criterion](grh_is_good_at_iff.md) gives that $`L`$ is [good](../definitions/grh_is_good_at.md) at $`A`$ (covering both places away from $`\ell`$ and places above $`\ell`$, where goodness is crystallinity). The local hypothesis gives that $`R`$ is good at the same $`A`$. The good-place clause of the local properties under a character twist gives that $`R'`$ is good at $`A`$. This verifies the local conditions on the entire required set of places.

For the labelling condition, fix $`i\in I`$, a valuation subring $`A`$ of $`\Omega`$, an element $`s\in G_E`$ and an exponent $`u\in\mathbb N`$ that is a [tame exponent](../definitions/grh_is_tame_exponent.md) of $`s`$ at $`A`$ (for $`w_i`$, $`T_i`$ and $`|r|!`$). The level-place equality in aptness and [the fact that chosen level places are chosen](grh_is_chosen_chosen_place.md) imply that $`w_i`$ is chosen for $`D`$. [The conjugate of a chosen place is not chosen](grh_not_star.md), so $`\psi_{\bar w_i}=1`$. Also $`\bar w_i\ne w_i`$ by the apartness of the level places, so $`w_i`$ is split in the sense required by [the tame inertia label of the rank-one avatar](grh_is_labelled_at_avatar.md). Apply that theorem at $`A`$ with $`f=|r|!`$. It labels $`L`$ by $`X-\lambda_i`$, whose root multiset is the singleton $`\{\lambda_i\}`$. In particular,

```math
X-\beta\ \text{annihilates}\ L\ \text{at}\ (A,s),
\qquad \beta=\iota_\ell\bigl((T_i^u)(\lambda_i)\bigr)\in F^\times,
```

in the sense of [polynomial annihilation at a valuation place](../definitions/grh_poly_kills_at.md). Here and below $`X-\beta`$ denotes the polynomial with constant term $`-\beta`$, and $`T_i^u`$ denotes the power in the multiplicative-character group. In particular its value at zero is zero, including when $`u=0`$.

Let $`M_i`$ and $`M'_i`$ be the multisets of algebraic roots of $`c_i`$ and $`c'_i`$ in $`\overline{\kappa_i}`$. The algebraic-root multiset of the zero polynomial is empty. For $`c_i\ne0`$, factorization over $`\overline{\kappa_i}`$ and the formula for scaling roots show that $`M'_i`$ is obtained by multiplying every entry of $`M_i`$ by $`\lambda_i`$, with multiplicities. For $`c_i=0`$ both multisets are empty, so the same relation holds.

Write $`P_i`$ and $`Q_i`$ for the polynomials over $`F`$ obtained from $`M_i`$ and $`M'_i`$, respectively, by taking the product of $`X-\iota_\ell((T_i^u)(x))`$ over their entries $`x`$. The original labelling condition gives that $`P_i`$ annihilates $`R`$ at $`(A,s)`$. By multiplicativity of $`T_i^u`$ and of $`\iota_\ell`$, the factor of $`Q_i`$ indexed by $`\lambda_i x`$ becomes $`\beta\bigl(X-\iota_\ell((T_i^u)(x))\bigr)`$ after substituting $`\beta X`$ for $`X`$. Multiplying over the multiset gives

```math
Q_i(\beta X)=\beta^{|M_i|}P_i(X).
```

This identity includes the empty product case. Thus $`P_i`$ divides $`Q_i(\beta X)`$, so $`Q_i(\beta X)`$ also annihilates $`R`$ at $`(A,s)`$. Together with the linear annihilator $`X-\beta`$ for $`L`$, the polynomial clause of the local properties under a character twist now gives that $`Q_i`$ annihilates $`R'`$ at $`(A,s)`$. This is precisely the required labelling by $`c'_i`$ for the arbitrary tame-exponent test. The global, local and labelling conditions establish the asserted labelled column.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LabelledColumns.lean#L167-L182)

```lean
/-- Twisting a labelled column by the avatar of an algebraic character whose tame part ψ is trivial
off the chosen places gives a labelled column: the jumps shift by the weight, and the roots of each
label are scaled by the label of ψ. -/
lemma IsLabelledColumn.twist_avatar {J a e ψ b} (h : IsLabelledColumn O k J c S R) (hμ :
  AutChar.HasWeight a e ψ) (k' j : ℤ) (hb : (b - 1 : ℕ) + (2 * j - k') = (k - 1 :)) {d} (hc :
  IsApt O d ϑ) (hH : ∀ v, ¬D.IsChosen v → ψ v = 1) : IsLabelledColumn O b (fun σ ↦ (J σ).map
  (· + -(hμ.toAlgebraic k' j).1.2.toAdd σ)) (fun i ↦ (c i).scaleRoots (charName (faithfulChar
  (ResField (O.chosenPlace i))) (ψ _)).1) S (twistByChar (hμ.toAlgebraic k' j).avatar R) := by
  choose x u z w using fun {A μ} ↦ local_clauses_twist A (r' := twistByChar μ R) (by tauto)
  use ⟨⟨.of_coeHom_comp (.smul (by fun_prop) (.comp (by fun_prop) h.continuous)),
    h.nondeg.twist _, by simp [eq_sub_of_add_eq' hb, h.trace_conj, zpow_sub₀, field,
     eq_mul_inv_of_mul_eq (avatar_conjGal_mul ..)]⟩, fun v hv A a ↦ (h.local_conditions v hv a).imp
    (x · (avatarCompatAt_of_stablyUnram _ a).1) (.imp (z · (avatarCompatAt_of_stablyUnram _ a).2.1)
    fun f n ↦ u (f n) ((avatarCompatAt_of_stablyUnram _).sphericalClause_of_unramified (by simp_all
    [hμ.charUnramifiedAt_toAlgebraic, placesAboveG, D.isChosen_iff.not]) a).1)⟩, fun i A s y hy ↦
    w ((h.labelled hy).of_dvd ?_) (by simpa using isLabelledAt_avatar hμ _ _ (hH _
    (isChosen_chosenPlace hc.1 i).1.not_star) (O.isConjApart_chosenPlace.2 i i) hy)
  by_cases c i = 0 <;> simp_all [aroots, map_scaleRoots, roots_scaleRoots, multiset_prod_comp,
    Multiset.prod_dvd_prod_of_dvd, dvd_iff_isRoot]
```

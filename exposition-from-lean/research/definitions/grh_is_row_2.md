---
type: definition
title: "Row conditions for an ℓ-adic Galois representation"
status: draft
depends_on: [grh_is_row_type, grh_ell_val, grh_crude_unit, grh_is_column, grh_is_chosen, grh_tame_generator, grh_id_or_conj_inv, grh_padic_iso, grh_is_trace_nondeg, grh_conj_gal_2, grh_is_finite_type_at, grh_has_jumps_at, grh_is_good_at, grh_cm_sign, grh_chosen_group_order, grh_is_lattice_in]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRow"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "50-59"
  statement_hash: "791ea9d2fbed"
  proof_hash: "dcbb94d566c5"
uses_definitions: [grh_closure_place, grh_cyc_char, grh_inertia_above, grh_is_place_over_2]
---

## Statement

Let $`\ell`$ be a prime with the [chosen ring isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Let $`P`$ be a parameter object, $`D`$ admissible data for $`P`$, and $`E`$ the CM field of $`D`$, with its fixed embedding in $`\Omega=\overline{\mathbb Q}`$. Write $`r`$, $`m`$, $`t=5r`$, $`h`$, $`h_2=r^8`$, $`b_1`$, $`b_2`$ and $`k=\max(r+1-m,0)`$ for the parameters of $`D`$. Let $`n`$ be a finite index set, put $`\varrho=|n|`$, and take $`t_0\in\mathbb N`$, a multiset $`J(\sigma)`$ of integers for each embedding $`\sigma\colon E\to\mathbb C`$, and a group homomorphism $`R\colon\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$. Write $`I`$ for the identity matrix, $`\chi_\ell`$ for the $`\ell`$-adic cyclotomic character, and $`g_0,g_1`$ for the two level primes of $`D`$. Let $`T`$ be the set of finite places of $`E`$ above $`g_0`$ or $`g_1`$. A finite place is [chosen](grh_is_chosen.md) if its prime ideal contains the complex conjugate of the image of $`\pi_G`$ in $`\mathcal O_E`$. For a valuation subring $`A\in\mathrm{Spv}(\Omega)`$ of $`\Omega`$ (closure places), write $`v_A`$ for its multiplicative valuation and $`I_A`$ for its inertia subgroup in $`\mathrm{Gal}(\Omega/E)`$.

We say that $`R`$ satisfies the row conditions (for $`t_0`$ and $`J`$) if the following five conditions hold.

1. $`R`$ is a [column of level](grh_is_column.md) $`\varnothing`$. It is continuous, the [trace form is nondegenerate on the span](grh_is_trace_nondeg.md) of $`R(\mathrm{Gal}(\Omega/E))`$, and for every $`g\in\mathrm{Gal}(\Omega/E)`$,

   $`\displaystyle \mathrm{tr}R(g^{\mathsf c})=\chi_\ell(g)^{-\max(t_0-1,0)}\mathrm{tr}R(g^{-1}),`$

   where $`g^{\mathsf c}=\mathsf c g\mathsf c`$ is [conjugation](grh_conj_gal_2.md) by the chosen complex conjugation $`\mathsf c`$. For every finite place $`v`$ of $`E`$ and every $`A`$ lying over $`v`$, $`R`$ [is of finite type](grh_is_finite_type_at.md) at $`A`$ and $`R`$ [has Hodge–Tate jumps](grh_has_jumps_at.md) $`J`$ at $`A`$. The first requires $`R(s)=I`$ for all $`s\in I_A`$ sufficiently near the identity if $`v_A(\ell)=1`$, and potential crystallinity of the decomposition representation for every $`\ell`$-adic embedding in $`\mathrm{Emb}_\ell(A)`$. The second requires the Hodge–Tate jumps, with multiplicity, to agree with $`J`$ for the compatible embeddings, using $`\iota_\ell`$. If $`v\notin T`$, then also $`R`$ [is good](grh_is_good_at.md) at $`A`$. This requires $`R(s)=I`$ for every $`s\in I_A`$ if $`v_A(\ell)=1`$, and crystallinity of the decomposition representation for every element of $`\mathrm{Emb}_\ell(A)`$.

2. $`J`$ has [row type](grh_is_row_type.md) $`(\varrho,t_0)`$. In detail, $`1\le \varrho\le r`$ and $`t_0\le t=5r`$. There exists a single $`j\in\mathbb N`$ with $`j\le m`$ such that for every embedding $`\sigma\colon E\to\mathbb C`$ and every $`u\in J(\sigma)`$, either $`h_2\le 2|u|`$ and $`|u|\le h_2^2`$, or

   $`\displaystyle \bigl|\mathrm{sgn}_\Phi(\sigma)u+w(j,[\sigma])\bigr|\le t.`$

   Here $`[\sigma]`$ is the infinite place of $`\sigma`$, and the [sign](grh_cm_sign.md) $`\mathrm{sgn}_\Phi(\sigma)`$ is $`+1`$ if $`\sigma`$ is the embedding selected at that place and $`-1`$ otherwise. The weight $`w(j,[\sigma])`$ is $`b_1+jh+h_2`$ at a thick place and $`b_2+jh+h_2`$ otherwise. For every $`\sigma`$, the number of entries of $`J(\sigma)`$ with $`|u|\le 2h_2^2`$, counted with multiplicity and multiplied by $`k`$, is at most $`\varrho m`$. For every $`\sigma`$, the sum of the numbers of negative entries in $`J(\sigma)`$ and $`J(\bar\sigma)`$, counted with multiplicity, is at most $`\varrho`$, where $`\bar\sigma`$ is the conjugate embedding.

3. For every $`v\in T`$ away from $`\ell`$ and every valuation subring $`A`$ of $`\Omega`$ lying over $`v`$, there exist $`\gamma\in I_A`$ and $`N\in\mathbb N`$ with the following properties. If $`v`$ is chosen, then $`\gamma`$ equals the [chosen tame inertia generator](grh_tame_generator.md) $`\tau_A`$. The natural number $`N`$, viewed in $`\Omega`$, satisfies $`v_A(N)=1`$, and $`R(s^N)=I`$ for every $`s\in I_A`$. For each of the two elements $`\delta=\gamma`$ and $`\delta=(\gamma^{\mathsf c})^{-1}`$ (the [identity-or-conjugate-inverse](grh_id_or_conj_inv.md) of $`\gamma`$), one has

   $`\displaystyle v_\ell^+\bigl(\det(R(\delta)-I)\bigr)\le \varrho\,\mathrm{cr}_\ell.`$

   The [truncated](grh_ell_val.md) $`\ell`$-adic valuation $`v_\ell^+`$ takes the value $`+\infty`$ at zero and $`\max(0,-\log_\ell\|x\|_\ell)`$ at $`x\ne 0`$. The [crude unit](grh_crude_unit.md) $`\mathrm{cr}_\ell`$ is $`v_\ell(\#\mathcal G_{rt})+2^{-\ell}`$, where $`v_\ell`$ here denotes the exponent of the prime $`\ell`$ and $`\#\mathcal G_{rt}`$ is the [order](grh_chosen_group_order.md) of the product of $`\mathrm{GL}_{rt}(\kappa(w))`$ over the chosen places $`w`$, with $`\kappa(w)`$ their residue fields.

4. For every sufficiently large coefficient ring $`O`$, ordered by inclusion, the following holds for every multiplicative monoid homomorphism $`u\colon\mathrm{Gal}(\Omega/E)\to\mathrm{Mat}_n(O)`$ that is an integral form of $`R`$. The coefficient rings are the rings of integers of finite Galois extensions of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$. Being an integral form means that a single $`Q\in\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ satisfies $`u(g)=Q^{-1}R(g)Q`$ after extending entries to $`\overline{\mathbb Q}_\ell`$, for every $`g`$. The $`O`$-linear span of the range of $`u`$ is all of $`\mathrm{Mat}_n(O)`$, and there exist $`g\in\mathrm{Gal}(\Omega/E)`$, $`i\in\{0,1\}`$, and $`\alpha\in O`$ such that

   $`\displaystyle \chi_\ell(g)=g_i^\varrho\quad\text{in }\mathbb Z_\ell,\qquad u(g)=\alpha I.`$

5. There exist $`\gamma\in\mathrm{Gal}(\Omega/E)`$ and $`y\in\overline{\mathbb Q}_\ell`$ such that $`\gamma`$ belongs to the union of the inertia groups $`\bigcup_{A\mid T'}I_A`$, where $`T'`$ is the set of $`v\in T`$ away from $`\ell`$, and $`R(\gamma)=yI`$ as matrices. For every $`a\in\mathbb N`$ and every $`j\in\mathbb N`$ with $`1\le j\le 4\varrho+2`$, they satisfy

```math
\left\|\left(y^{\ell^a}\right)^j-1\right\|_\ell=1.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L50-L59)

```lean
/-- A row: `IsColumn` with S empty, jumps as in `IsRowType`, bounded v(det(R(γ) −
1)) at places above g, lattices spanning all matrices, and two elements acting by scalars,
one inertial and residually of large order. -/
structure IsRow extends IsColumn D t J ∅ R, IsRowType D (Fintype.card n) t J where
  inertia_above_g : ∀ v ∈ placesAboveG D \ placesDividing _ ℓ,
    ∀ ⦃A : ClosurePlace⦄ (h : IsPlaceOver A v), ∃ γ N, (D.IsChosen v → γ = h.tameGenerator) ∧
    A.valuation N.cast = 1 ∧ (∀ i ∈ inertiaGroup _ A, R (i ^ N) = 1) ∧
    ∀ b, ellVal ((R (idOrConjInv b γ)).1 - 1).det ≤ Fintype.card n * crudeUnit ℓ D
  span_and_scalar : ∀ᶠ O in .atTop, ∀ u, IsLatticeIn (O := O) R u → Submodule.span O
    (.range u) = ⊤ ∧ ∃ g i α, (cycChar Ω ℓ g).1 = D.g i ^ Fintype.card n ∧ u g = (α : ↑O) • 1
  exists_scalar_inertia : ∃ᵉ (γ ∈ inertiaAbove (placesAboveG D \ placesDividing _ ℓ)) (y :
    PadicAlgCl ℓ), (R γ).1 = y • 1 ∧
    ∀ᵉ (a) (j ∈ Set.Icc 1 (4 * Fintype.card n + 2)), ‖(y ^ ℓ ^ a) ^ j - 1‖ = 1
```

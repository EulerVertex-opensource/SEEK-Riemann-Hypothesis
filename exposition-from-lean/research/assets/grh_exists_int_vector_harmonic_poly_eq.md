---
type: lemma
title: "Monomial coefficient identity"
status: draft
source:
  kind: note
depends_on: [grh_range_to_poly, grh_fock_pairing_to_poly_nabla_basis, grh_sum_schur_smul_nabla_basis, grh_map_nabla_basis, grh_schur_square_part_mul_vec, grh_ext_weyl_eval]
uses_definitions: [grh_data_2, grh_l_value_data, grh_l_value_data_aux_pair, grh_harmonic_poly, grh_nabla_basis, grh_weyl_rep, grh_weyl_index, grh_mixed_weight, grh_aux_pair_det_exp, grh_rename_rows_cols, grh_to_poly, grh_hook_number, grh_fock_pairing, grh_row_subst, grh_schur_2, grh_mixed_cartan_embedding, grh_data_e]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_int_vector_harmonicPoly_eq"
  module: "New.Rows.MonomialCoefficientVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MonomialCoefficientVector.lean"
  lines: "80-94"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over the parameter pair $`P=(N_0,d)`$, and let $`s`$ be its exponent. Write $`K=\mathbb Q(\sqrt{-d})`$ and let $`E=K(\zeta_{N_1(s)})`$ be the [field attached](../definitions/grh_data_e.md) to $`D`$, where $`\zeta_{N_1(s)}`$ is a primitive root of unity of the order $`N_1(s)`$ attached to $`P`$ and $`s`$. Let $`\Phi`$ be the set of infinite places of $`E`$, let $`n`$ be a finite index set, and let $`X`$ be an $`L`$-value [datum](../definitions/grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`d_\tau`$ for the jet degree of $`X`$ at $`\tau`$, $`O`$ for its [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md), $`\kappa`$ for the [mixed weight](../definitions/grh_mixed_weight.md) of $`O`$, and $`I`$ for the [Weyl index set](../definitions/grh_weyl_index.md) for $`n`$ and $`\kappa`$. The [determinant exponent](../definitions/grh_aux_pair_det_exp.md) $`d_O\colon\Phi\to\mathbb Z`$ vanishes because $`O`$ has no negative columns.

For $`r\in\mathbb N`$, put $`[r]=\{i\in\mathbb N:i< r\}`$. Let $`e\colon[r]\hookrightarrow n`$ be an injection and $`\alpha`$ a finitely supported exponent multi-index on $`\Phi\times[r]\times\{*\}`$ such that $`\sum_{i\in[r]}\alpha(\tau,i,*)=d_\tau`$ for every $`\tau\in\Phi`$. Write $`x^\alpha`$ for the monomial with exponent $`\alpha`$ and coefficient $`1`$, and $`\alpha!=\prod_\iota\alpha(\iota)!`$. The [row renaming](../definitions/grh_rename_rows_cols.md) $`e_*`$ is the algebra map sending $`x_{\tau,i,*}`$ to $`x_{\tau,e(i),*}`$.

There exists an integral coordinate vector $`v\in\mathbb Z^I`$ with both of the following properties.

1. Let $`v_{\mathbb C}`$ be the coordinatewise image of $`v`$ in $`\mathbb C^I`$. Write $`H_O(\eta)`$ for the [harmonic polynomial](../definitions/grh_harmonic_poly.md) of a vector $`\eta\in\mathbb C^I`$ for $`O`$. Then

   $`\displaystyle H_O(\overline{v_{\mathbb C}}) =\frac{\prod_{\tau\in\Phi}d_\tau!}{\alpha!}\,e_*(x^\alpha).`$

2. For every field $`R`$ of characteristic zero and every tuple $`g\colon\Phi\to\mathrm{GL}_n(R)`$, write $`A_\tau`$ for the underlying matrix of $`g_\tau`$. Let $`\rho`$ denote the [Weyl representation](../definitions/grh_weyl_rep.md) of weight $`\kappa`$ and determinant exponent $`d_O`$ over $`R`$. If $`A_\tau(b,e(a))`$ is $`1`$ when $`b=e(a)`$ and $`0`$ otherwise, for all $`\tau\in\Phi`$, $`a\in[r]`$, and $`b\in n`$, then $`\rho(g)`$ fixes the coordinatewise image $`w`$ of $`v`$ in $`R^I`$, so $`\rho(g)w=w`$.

## Proof

In the basis polynomial ring $`P_R=R[x_{(\tau,b),c}\mid \tau\in\Phi,\ b\in n,\ c\in\mathbb N]`$, let $`\delta`$ be the pushforward of $`\alpha`$ along $`(\tau,i,*)\mapsto((\tau,e(i)),0)`$. Define $`v(k)=[x^\delta]b_k^{\mathbb Z}`$, where $`b_k^R`$ is the $`k`$-th $`\nabla`$-basis [polynomial](../definitions/grh_nabla_basis.md) for $`n`$ and $`\kappa`$ over $`R`$. The exponent map is injective, so $`\delta!=\alpha!`$, and the [change of coefficients for basis polynomials](grh_map_nabla_basis.md) along $`\mathbb Z\to R`$ gives $`[x^\delta]b_k^R`$ equal to the image of $`v(k)`$ in $`R`$.

The weight $`\kappa`$ has $`d_\tau`$ columns of height one at each $`\tau`$, with all other multiplicities zero. Under the upper triangular substitution on columns at $`\tau`$, each column-zero variable is scaled by the first diagonal entry. Hence the placewise degree condition gives $`x^\delta`$ the Borel weight prescribed by $`\kappa`$. By the [range theorem](../assets/grh_range_to_poly.md), there is $`\xi\in\mathbb C^I`$ with $`T(\xi)=x^\delta`$, where $`T`$ is the [map from Weyl coordinates to basis polynomials](../definitions/grh_to_poly.md) for $`n`$ and $`\kappa`$.

Write $`\langle\cdot,\cdot\rangle_R`$ for the [Fock pairing](../definitions/grh_fock_pairing.md) over $`R`$ and $`H=\prod_{\tau\in\Phi}d_\tau!`$. The [Fock pairing identity for the basis](../assets/grh_fock_pairing_to_poly_nabla_basis.md) evaluates $`\langle T(\xi),b_k^{\mathbb C}\rangle_{\mathbb C}`$ as the [hook number](../definitions/grh_hook_number.md) times $`\xi(k)`$. The highest polynomial has one leading entry at each place raised to $`d_\tau`$, since every column has height one and $`|n|>1`$. Its Fock pairing with itself is therefore the product $`H`$ of the exponent factorials. Evaluating the same pairing on the monomial $`x^\delta`$ gives

```math
\alpha!\,v_{\mathbb C}(k)=H\,\xi(k).
```

Applying the linear map $`T`$ to $`v_{\mathbb C}=(H/\alpha!)\xi`$ gives $`T(v_{\mathbb C})=(H/\alpha!)x^\delta`$. In the harmonic polynomial ring $`\mathbb C[x_{\tau,b,*}\mid \tau\in\Phi,\ b\in n]`$, put $`M=e_*(x^\alpha)`$. The injective renaming $`\jmath`$ from that ring to $`P_{\mathbb C}`$ sends $`(\tau,b,*)`$ to $`((\tau,b),0)`$, so $`\jmath(M)=x^\delta`$.

To compare the two polynomial maps, identify the mixed Cartan target with the positive coordinates by dropping the unique empty negative tableau. Its basis polynomial and its sole Gram entry are both $`1`$ (the zero-weight kernel is the constant $`1`$), so its Schur action is trivial and its polynomial factor is $`1`$. Over $`\mathbb C`$, the top-vector normalization of the [mixed Cartan embedding](../definitions/grh_mixed_cartan_embedding.md) now fixes the evaluation vector $`u`$ at the identity permutation array. Its intertwining identity has determinant twist $`1`$ because all negative multiplicities vanish. Thus the embedding fixes $`S_\kappa(g)u`$ for every tuple of invertible matrices $`g`$.

For any array $`y`$ whose first $`|n|`$ columns form an invertible matrix at every place, take $`g`$ to be these square blocks in the chosen row ordering. The [Schur action of the square part](grh_schur_square_part_mul_vec.md) identifies $`S_\kappa(g)u`$ with $`(b_k^{\mathbb C}(y))_{k\in I}`$. The embedding and the identity thus agree on all evaluations with nonzero product of block determinants. By [extensionality on Weyl evaluations](grh_ext_weyl_eval.md), applied with the infinite set $`\mathbb C`$, determinant exponent one at each place and target $`\mathbb C^I`$, they agree on every coordinate vector.

It follows that the harmonic polynomial of any $`\eta\in\mathbb C^I`$ is obtained from $`T(\eta)`$ by the positive-letter substitution. All its basis polynomials use only column zero, since each minor has height one. The sole letter $`*`$ has sign $`+1`$ and order zero, so the substitution sends $`x_{(\tau,b),0}`$ to $`x_{\tau,b,*}`$. Applying $`\jmath`$ reverses this substitution, giving $`T(v_{\mathbb C})=\jmath(H_O(v_{\mathbb C}))`$. Since $`\overline{v_{\mathbb C}}=v_{\mathbb C}`$, injectivity of $`\jmath`$ gives the claimed harmonic polynomial identity.

Over a field $`R`$ of characteristic zero, the fixed columns of $`A_\tau`$ imply that [row substitution](../definitions/grh_row_subst.md) by $`A^\top=(A_\tau^\top)_\tau`$ fixes every variable $`x_{(\tau,e(a)),0}`$ and hence fixes $`x^\delta`$. For polynomials $`F,Q`$, the coefficient formula for the Fock pairing gives $`\langle F,Q\rangle_R=(F(\partial)Q)(0)`$. Write $`\partial_{\tau,i,c}`$ for differentiation in $`x_{(\tau,i),c}`$. Since $`A`$ acts on rows separately in each block and column, the chain rule gives

```math
\partial_{\tau,i,c}\bigl(Q(Ax)\bigr)
=\sum_{j\in n}A_\tau(j,i)\,(\partial_{\tau,j,c}Q)(Ax).
```

Iterating for each monomial of $`F`$ and evaluating at $`x=0`$ gives $`\langle F,Q(Ax)\rangle_R=\langle F(A^\top x),Q\rangle_R`$. For $`F=x^\delta`$ and $`Q=b_k^R`$, the right side equals $`\langle x^\delta,b_k^R\rangle_R`$ because $`A^\top`$ fixes the monomial. The [basis expansion under row substitution](../assets/grh_sum_schur_smul_nabla_basis.md) for the same row set on both sides then gives

```math
\langle x^\delta,b_k^R\rangle_R
=\langle x^\delta,b_k^R(Ax)\rangle_R
=\sum_{j\in I} S_\kappa(A)_{kj}\langle x^\delta,b_j^R\rangle_R,
```

where $`S_\kappa(A)`$ is the [Schur matrix](../definitions/grh_schur_2.md). Since $`d_O=0`$, this matrix is $`\rho(g)`$. Each pairing $`\langle x^\delta,b_j^R\rangle_R`$ equals $`\alpha!\,w(j)`$. Cancelling the nonzero scalar $`\alpha!`$ in $`R`$ yields $`\rho(g)w=w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MonomialCoefficientVector.lean#L80-L94)

```lean
lemma exists_int_vector_harmonicPoly_eq {P} {D : Data P} {n} [Fintype n] (X :
  LValueData D.E n) {r} (e : Fin r ↪ n) {α : _ →₀ ℕ} (hα : ∀ τ, ∑ i, α (τ, i, ()) = X.jetDeg τ) :
  ∃ v : _ → ℤ, X.auxPair.harmonicPoly (star ((↑) ∘ v)) = ((∏ τ, (X.jetDeg τ)!) / α.prod fun _ k ↦
  (k ! : ℂ)) • renameRowsCols e id (monomial α 1) ∧ ∀ {R} [Field R] [CharZero R]
  {g : _ → GL n R} {w}, w = (↑) ∘ v → (∀ i a b, (g i).1 b (e a) = ite (b = e a) 1 0) →
  weylRep _ X.auxPair.detExp g *ᵥ w = w := ⟨fun k ↦ (nablaBasis ℤ _ _ k).coeff ?δ,
  rename_injective _ (by simp) ((X.toPoly_eq_rename_harmonicPoly _).symm.trans ((range_toPoly.ge
  (by simp [aeval_monomial, X.one_lt_card, mixedWeight, ← hα, ← Finsupp.prod_finsetSum_index,
  prod_prod_type, ← Finset.prod_pow_eq_pow_sum]; intros; ring)).elim fun ξ m ↦ .trans (congrArg _
  (funext (by simpa [m, field, ← map_nablaBasis (algebraMap ℤ ℂ), X.hookNumber_eq_prod_factorial,
  Finset.prod_eq_zero_iff] using fockPairing_toPoly_nablaBasis ξ))) m)), fun {R _ _ g w} k h ↦ by
  simpa [k, funext_iff, ↓← sum_schur_smul_nablaBasis, weylRep, coeff_sum, mulVec_eq_sum,
    ← map_nablaBasis (algebraMap ℤ R)]
    using congr(fockPairing R $(show IsFixedPt (rowSubst (g · |>.1.transpose)) (monomial ?δ 1) by
    simp [IsFixedPt, rowSubst, h, monomial_eq]) ∘ nablaBasis R _ _)⟩
```

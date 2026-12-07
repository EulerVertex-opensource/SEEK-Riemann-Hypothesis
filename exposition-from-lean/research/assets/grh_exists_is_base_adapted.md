---
type: lemma
title: "Existence of a base-adapted hyperbolic splitting with prescribed signs"
status: draft
source:
  kind: note
depends_on: [grh_is_ortho_integral_hyp_space]
uses_definitions: [grh_space_2, grh_splitting, grh_is_base_adapted, grh_splitting_of_gram, grh_remove_planes, grh_rat_map, grh_space_reindex, grh_weil_data, grh_hyp_sum, grh_neg_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isBaseAdapted"
  module: "New.Exchange.EqualRankValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/EqualRankValue.lean"
  lines: "24-29"
  statement_hash: "d46b0261f711"
  proof_hash: "894a461e0a72"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,r,p`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ be a sign function. Write $`\widetilde{B}`$ for the entrywise diagonal adelic image of a matrix $`B`$ over $`E`$, and write $`B^*`$ for its conjugate transpose. Let $`W=(J,x)`$ be a space with adelic point indexed by $`n`$ and with signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*\widetilde Jx`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

For any sign function $`t:r\to\mathbb Z^\times`$, suppose that

```math
|r|=|n|+2|p|,\qquad \#\{a\in r:t(a)=-1\}=|p|+\#\{a\in n:s(a)=-1\}.
```

Then there exist a space with adelic point $`W'=(J',x')`$ indexed by $`r`$ with signs $`t`$, and a base-adapted splitting of $`W'`$ over $`W`$ indexed by $`p`$. The splitting consists of matrices $`k,\ell\in\mathrm{Mat}_{r\times p}(E)`$ and $`i\in\mathrm{Mat}_{r\times n}(E)`$ satisfying

```math
k^*J'k=\ell^*J'\ell=0,\qquad \ell^*J'k=I_p,\qquad i^*J'i=J,\qquad i^*J'k=i^*J'\ell=0,
```

with the rank equality above. Base adaptation means that the adelic matrix

```math
\bigl[\,x'^{-1}\widetilde\ell\mid x'^{-1}\widetilde k\mid x'^{-1}\widetilde i\,x\,\bigr]
```

has orthonormal columns for the usual positive-definite Hermitian inner product at every infinite place and has all entries in $`\widehat{\mathcal O_E}`$ in its finite part.

## Proof

Let $`V=\mathbb H_p\oplus W=(J_0,x_0)`$, the [orthogonal sum](../definitions/grh_hyp_sum.md) of the hyperbolic space indexed by $`p\sqcup p`$ and $`W`$. Its index set is $`I=(p\sqcup p)\sqcup n`$. Its sign function $`\sigma`$ is $`+1`$ on the first copy of $`p`$, $`-1`$ on the second, and $`s`$ on $`n`$. Thus $`|I|=2|p|+|n|`$ and $`\#\sigma^{-1}(-1)=|p|+\#s^{-1}(-1)`$, in terms of the number of negative signs. The hypotheses make these counts equal to the corresponding counts for $`t`$. Since the only integer units are $`+1`$ and $`-1`$, the positive and negative fibers have matching sizes separately. Choosing a bijection on each fiber gives a bijection $`\varepsilon:r\to I`$ with $`\sigma\circ\varepsilon=t`$. This is the existence of a sign-preserving bijection.

Let $`P`$ have rows indexed by $`r`$ and columns by $`I`$, with $`P_{ab}=1`$ if $`\varepsilon(a)=b`$ and $`0`$ otherwise. The bijection gives $`P^*P=I_I`$ and $`PP^*=I_r`$, and the same identities hold for $`\widetilde P`$. [Relabel](../definitions/grh_space_reindex.md) $`V`$ along $`\varepsilon^{-1}`$, giving $`(\varepsilon^{-1})_*V`$. The resulting data are

```math
J'=PJ_0P^*,\qquad x'=\widetilde P x_0\widetilde P^*.
```

Indeed, the entries of each reindexed matrix at $`(a,b)`$ are the old entries at $`(\varepsilon(a),\varepsilon(b))`$. Consequently $`x'^*\widetilde{J'}x'`$ is obtained from $`x_0^*\widetilde{J_0}x_0`$ by the same relabelling. Its infinite diagonal is $`\sigma\circ\varepsilon=t`$, and its finite part is still the identity. Thus $`W'`$ has the required adelic point and signs.

The identity $`P^*J'P=J_0`$ and the given rank equality provide the inputs to the [construction of a splitting from Gram identities](../definitions/grh_splitting_of_gram.md). In fact, $`J_0`$ has zero diagonal blocks on the two copies of $`p`$, identity blocks pairing those copies, and the block $`J`$ on $`n`$, with zero cross terms between $`n`$ and the two copies of $`p`$. Hence the three column blocks of $`P`$, taken in the order $`\ell,k,i`$, satisfy the six required Gram identities. If $`\ell_0,k_0,i_0`$ are the coordinate inclusions of the three summands in $`I`$, these blocks are $`P\ell_0,Pk_0,Pi_0`$. The coordinate inclusions give the [tautological splitting](../definitions/grh_remove_planes.md) $`s^{\mathrm{taut}}_{p,W}`$ of $`V`$ over $`W`$.

Let $`F_0`$ be the combined adelic matrix of that tautological splitting, with column blocks $`x_0^{-1}\widetilde{\ell_0}`$, $`x_0^{-1}\widetilde{k_0}`$, and $`x_0^{-1}\widetilde{i_0}x`$. Write $`x_H`$ for the adelic frame of $`\mathbb H_p`$. Since $`x_0=\mathrm{diag}(x_H,x)`$ and $`\ell_0,k_0,i_0`$ are the coordinate inclusions in that order, the first two blocks of $`F_0`$ are the columns of $`x_H^{-1}`$ in the hyperbolic summand, and the last block restricts to $`x^{-1}x=I_n`$ on the $`n`$ summand. Thus $`F_0=\mathrm{diag}(x_H^{-1},I_n)`$. Apply the [hyperbolic frame and inverse lemma](grh_is_ortho_integral_hyp_space.md) to the finite index set $`p`$ with the given Weil data. It gives orthonormal columns at infinity and integral finite entries for $`x_H^{-1}`$. Indeed, the hyperbolic frame is unitary at infinity, and its finite inverse has entries formed from the integral trace-one element, the integral norm-minus-one unit and their conjugates. The identity block has the same two properties, so the block diagonal matrix $`F_0`$ has them as well. From the formula for $`x'`$ one has $`x'^{-1}\widetilde P=\widetilde P x_0^{-1}`$. Thus in each of the three blocks the new adelic matrix is the corresponding old block multiplied on the left by $`\widetilde P`$, including the third block with its right factor $`x`$. The combined matrix is therefore $`\widetilde P F_0`$. At every infinite place left multiplication by this permutation matrix preserves the column Gram matrix, and in the finite part it merely permutes the rows, preserving integrality. This shows that the constructed splitting is [base-adapted](../definitions/grh_is_base_adapted.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/EqualRankValue.lean#L24-L29)

```lean
/-- If t is a sign vector of length rk W + 2|p| with |p| more negative signs than W, then some
space W′ of signs t has an adapted splitting over W with |p| hyperbolic planes. -/
lemma exists_isBaseAdapted t (h : card r = card n + 2 * card p) (h' : negCount t =
  card p + negCount s) : ∃ (W' : Space E r t) (A : W'.Splitting W p), IsBaseAdapted A :=
  (exists_equiv_of_card_neg (by simpa +arith) (by simpa)).rec fun ε hε ↦ ⟨(hypSum p W).reindex
  ε.symm hε, splittingOfGram (submatrix 1 ε id) (by simp) h, ⟨.of_eq_submatrix_mul .one ε.symm
  (IsBaseAdapted.isOrthoIntegral (D := removePlanes p W)) (by simp [entrywise, lAdelic, kAdelic,
  iAdelic, Space.ratMap, removePlanes, splittingOfGram, Space.reindex, reindex_equiv ε.symm])⟩⟩
```

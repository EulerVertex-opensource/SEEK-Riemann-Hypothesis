---
type: lemma
title: "Two-stage factorization of a base-adapted splitting"
status: draft
source:
  kind: note
depends_on: [grh_is_ortho_integral_hyp_space]
uses_definitions: [grh_splitting, grh_is_base_adapted, grh_remove_planes, grh_splitting_of_gram, grh_space_sum, grh_weil_data, grh_hyp_sum, grh_hyp_space, grh_to_adele_2, grh_k_adelic, grh_i_adelic, grh_is_ortho_integral, grh_splitting_comp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isBaseAdapted_stage"
  module: "Lib.SiegelWeil.SingularForms.SingularForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/SingularForms.lean"
  lines: "41-47"
  statement_hash: "d28508a9817f"
  proof_hash: "2cb79d273217"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m,p,q,n_1`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`t:m\to\{\pm1\}`$ be sign functions, and let $`V\in\mathrm{Space}(E,n,s)`$ and $`V'\in\mathrm{Space}(E,m,t)`$. These spaces carry Gram matrices over $`E`$ and invertible adelic frames in which the forms have the indicated diagonal signs at every infinite place and are the identity on the finite part.

Let $`D\in\mathrm{Spl}_p(V',V)`$ be a [splitting](../definitions/grh_splitting.md) of $`V'`$ over $`V`$ indexed by $`p`$, with isotropic frames $`k_D,l_D`$ and embedding $`i_D`$. Assume $`D`$ is [base-adapted](../definitions/grh_is_base_adapted.md). This means that its adelic frame, in column order $`(l_D^{\mathbb A},k_D^{\mathbb A},i_D^{\mathbb A})`$, has orthonormal columns at every infinite place and integral entries at every finite place. The first two blocks are obtained by mapping the entries to the adeles and multiplying on the left by the inverse frame of $`V'`$. For the embedding block, one also multiplies on the right by the frame of $`V`$.

For every bijection $`e:n_1\sqcup q\to p`$, put $`W=\mathbb H_q\oplus V`$, the [orthogonal sum with a framed hyperbolic space](../definitions/grh_hyp_sum.md), where $`\mathbb H_q`$ is the specified [hyperbolic space](../definitions/grh_hyp_space.md) on $`q\sqcup q`$ with signs $`+1,-1`$ on the two copies of $`q`$ and with its designated adelic frame. Let $`B=s^{\mathrm{taut}}_{q,V}`$ be the [tautological splitting](../definitions/grh_remove_planes.md) of $`W`$ over $`V`$, given by the coordinate inclusions of the first copy of $`q`$ for $`l_B`$, the second copy for $`k_B`$, and $`n`$ for $`i_B`$. Then there exists a base-adapted splitting $`A_1`$ of $`V'`$ over $`W`$ indexed by $`n_1`$ such that

```math
k_{A_1\circ B}(a,u)=k_D(a,e(u))\quad(a\in m,\ u\in n_1\sqcup q),
\qquad i_{A_1\circ B}=i_D.
```

## Proof

Write $`J'`$ and $`J`$ for the Gram matrices of $`V'`$ and $`V`$, and write $`X'`$ and $`X`$ for their adelic frames. Let $`X_H`$ be the adelic frame of $`\mathbb H_q`$. Write $`\iota(F)`$ for the entrywise image of a matrix $`F`$ over $`E`$ under the [diagonal adelic embedding](../definitions/grh_to_adele_2.md) $`\iota`$, and write $`F^*`$ for conjugate transpose. For $`j=1,2`$, let $`l_j,k_j`$ be the column restrictions of $`l_D,k_D`$ along the restriction of $`e`$ to the $`j`$-th summand of $`n_1\sqcup q`$. Thus $`l_1,k_1`$ are indexed by $`n_1`$ and $`l_2,k_2`$ by $`q`$. Set $`N=[l_2\ k_2\ i_D]`$ and $`M=[l_1\ k_1\ N]`$, with column set $`(n_1\sqcup n_1)\sqcup((q\sqcup q)\sqcup n)`$.

By the Gram identity of a splitting, the Gram matrix of $`[l_D\ k_D\ i_D]`$ for $`J'`$ is block diagonal with the hyperbolic block $`\begin{pmatrix}0&I_p\\I_p&0\end{pmatrix}`$ and the block $`J`$. The columns of $`M`$ are a permutation of those columns, so the Gram matrix of $`M`$ is obtained by applying the same permutation to both indices of this Gram matrix. The two restrictions of $`e`$ have disjoint images and are injective. Consequently the identity pairing between the $`l_D`$ and $`k_D`$ blocks restricts to the identity on each of $`n_1`$ and $`q`$, and its cross terms between these sets are zero. The blocks pairing $`i_D`$ with either isotropic frame remain zero. Hence

```math
M^*J'M=\mathrm{diag}\left(\begin{pmatrix}0&I_{n_1}\\I_{n_1}&0\end{pmatrix},\begin{pmatrix}0&I_q\\I_q&0\end{pmatrix},J\right).
```

By the Gram matrix of $`\mathbb H_q`$ and the definition of the [orthogonal sum](../definitions/grh_space_sum.md) $`\oplus`$, the last two diagonal blocks form $`J_W`$ and the entire matrix is the Gram matrix of $`\mathbb H_{n_1}\oplus W`$. Moreover, the rank condition of $`D`$ and the bijection $`e`$ give $`|m|=|n|+2|p|=(|n|+2|q|)+2|n_1|`$, as required for a splitting over $`W`$. Applying the [splitting read off from a hyperbolic Gram matrix](../definitions/grh_splitting_of_gram.md) to $`M`$ gives $`A_1=D_M`$ with $`l_{A_1}=l_1`$, $`k_{A_1}=k_1`$, and $`i_{A_1}=N`$.

To check adaptedness, let $`U`$ be the full adelic frame of $`D`$ and let $`U_{\mathrm{reord}}`$ be its column permutation in the order used for $`M`$. By the definitions of the adelic frames $`\tilde\ell`$ (obtained by applying $`\iota`$ to the $`l`$-block and multiplying on the left by $`(X')^{-1}`$), $`\tilde k`$ [↗](../definitions/grh_k_adelic.md), and $`\tilde\iota`$ [↗](../definitions/grh_i_adelic.md) in standard coordinates,

```math
U_{\mathrm{reord}}=(X')^{-1}[\iota(l_1)\ \iota(k_1)\ \iota(l_2)\ \iota(k_2)\ \iota(i_D) X].
```

The frame of $`W`$ is $`\mathrm{diag}(X_H,X)`$. Therefore the adelic embedding block of $`A_1`$ is $`(X')^{-1}\iota(N)\mathrm{diag}(X_H,X)`$, while the first two blocks are $`(X')^{-1}\iota(l_1)`$ and $`(X')^{-1}\iota(k_1)`$. Its full adelic frame is thus $`U_{\mathrm{reord}}C`$, where $`C=\mathrm{diag}(I_{n_1\sqcup n_1},X_H,I_n)`$. The matrix $`U_{\mathrm{reord}}`$ has orthonormal columns at every infinite place and integral entries at every finite place, since both properties are preserved by column permutation and $`D`$ is base-adapted. The matrix $`X_H`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md) by the first part of [unitarity and integrality of the hyperbolic frame](grh_is_ortho_integral_hyp_space.md). Since the identity matrix has this property and it passes to block-diagonal matrices, $`C`$ has it too. At each infinite place $`w`$ the column Gram matrix of the product is $`C_w^*I C_w=I`$. Each entry of its finite part is a finite sum of products of elements of the integral finite-adele subring, so it is integral. This proves that $`A_1`$ is base-adapted.

Finally, by the definition of the [composition of splittings](../definitions/grh_splitting_comp.md), the two required blocks of the composite are $`[k_1\ N k_B]`$ and $`N i_B`$. The coordinate inclusion $`k_B`$ selects the $`k_2`$ columns of $`N`$, and $`i_B`$ selects its $`i_D`$ columns. Hence the composite has $`k`$-block $`[k_1\ k_2]`$, which is exactly $`k_D`$ reindexed by $`e`$, and embedding block $`i_D`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/SingularForms.lean#L41-L47)

```lean
/-- An adapted splitting D of V′ over V factors in two stages: for a bijection e from n₁ ⊕ q to p,
some adapted splitting of V′ over V plus q planes, followed by removing these planes, has the frame
k (reindexed) and embedding i of D. -/
lemma exists_isBaseAdapted_stage (e : _ ≃ p) : ∃ A₁ : V'.Splitting _ n₁, IsBaseAdapted A₁ ∧
    (A₁.comp (removePlanes q V)).k = D.k.submatrix id e ∧ (A₁.comp (removePlanes ..)).i = D.i :=
  let ε := (sumAssoc ..).symm.trans (((sumSumSumComm ..).trans (e.sumCongr e)).sumCongr 1)
  by refine' ⟨splittingOfGram _ (congr(submatrix $D.gram_eq_hypSum ε _).trans _) _,
    ⟨h.1.of_eq_submatrix_mul ε (.block_diag .one (isOrthoIntegral_hypSpace.1.block_diag .one)) _⟩,
    _⟩ <;> simp +arith [D.card_eq, entrywise, ε, ← card_congr e, removePlanes,
    sum, splittingOfGram, toCols₁, toCols₂]
```

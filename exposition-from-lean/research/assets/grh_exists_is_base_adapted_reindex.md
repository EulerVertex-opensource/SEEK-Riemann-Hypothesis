---
type: lemma
title: "Reindexing a base-adapted splitting by a singleton"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_splitting, grh_is_base_adapted, grh_splitting_of_gram, grh_weil_data, grh_is_ortho_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isBaseAdapted_reindex"
  module: "Lib.SiegelWeil.SingularForms.SingularForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/SingularForms.lean"
  lines: "33-36"
  statement_hash: "bbb666760bf8"
  proof_hash: "b9b14261d7b5"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign functions, and let $`V`$ and $`V'`$ be spaces with index sets and signs $`(n,s)`$ and $`(m,t)`$, respectively. Each space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ in which its Gram matrix is the diagonal matrix of its signs at every infinite place and the identity at the finite places.

Let $`D\in\mathrm{Spl}_p(V',V)`$ be a [base-adapted](../definitions/grh_is_base_adapted.md) [splitting](../definitions/grh_splitting.md) of $`V'`$ over $`V`$ indexed by $`p`$. Thus its rational column blocks $`k_D,\ell_D`$ are indexed by $`p`$ and $`i_D`$ is indexed by $`n`$, with all rows indexed by $`m`$. Base adaptation means that the concatenated adelic matrix $`(\ell_{D,\mathbb A}\mid k_{D,\mathbb A}\mid i_{D,\mathbb A})`$ has orthonormal columns at every infinite place and integral entries at every finite place. For every bijection $`e:U\to p`$, where $`U=\{\ast\}`$ is a one-element set, there exists a base-adapted splitting $`A'\in\mathrm{Spl}_U(V',V)`$ of $`V'`$ over $`V`$ indexed by $`U`$ such that

```math
k_{A'}(r,u)=k_D(r,e(u))\quad(r\in m,\ u\in U),\qquad i_{A'}=i_D.
```

## Proof

Write $`M=(\ell_D\mid k_D\mid i_D)`$ and $`J'=J_{V'}`$. The columns of $`M`$ are indexed by $`(p\sqcup p)\sqcup n`$, in the displayed block order. Define the bijection $`\sigma:(U\sqcup U)\sqcup n\to(p\sqcup p)\sqcup n`$ by applying $`e`$ on each of the first two summands and the identity on $`n`$. Let $`M'`$ have entries $`M'_{r,a}=M_{r,\sigma(a)}`$.

By the Gram identity of a splitting, together with the Gram matrices of an orthogonal sum and of the hyperbolic space,

```math
M^*J'M=\begin{pmatrix}0&I_p&0\\ I_p&0&0\\0&0&J_V\end{pmatrix},
```

where $`*`$ denotes conjugate transpose. For any two column indices $`a,b`$ of $`M'`$, expanding the product over the row indices of $`M'`$ gives $`(M'^*J'M')_{a,b}=(M^*J'M)_{\sigma(a),\sigma(b)}`$. Pulling back each off-diagonal identity block between the two copies of $`p`$ gives the identity block on $`U`$, since $`e(u)=e(v)`$ if and only if $`u=v`$. The zero blocks remain zero and the last diagonal block remains $`J_V`$. Thus $`M'^*J'M'`$ is the Gram matrix of the hyperbolic space indexed by $`U`$ orthogonally summed with $`V`$. The rank condition for the [splitting read off from a hyperbolic Gram matrix](../definitions/grh_splitting_of_gram.md) follows from $`|m|=|n|+2|p|`$, the rank condition of $`D`$, and $`|p|=|U|`$ since $`e`$ is a bijection. Applying that construction to $`M'`$ gives a splitting $`A'=D_{M'}`$ whose $`\ell`$, $`k`$, and $`i`$ blocks are the first, second, and third blocks of $`M'`$, respectively. This gives the asserted formulas for $`k_{A'}`$ and $`i_{A'}`$.

Let $`x'`$ and $`x`$ be the adelic frames of $`V'`$ and $`V`$, and write $`B_{\mathbb A}`$ for the entrywise image of a rational matrix $`B`$ under the diagonal embedding $`E\to\mathbb A_E`$. By the definitions of the adelic blocks, the concatenated matrix for $`D`$ is

```math
N=\bigl((x')^{-1}(\ell_D)_{\mathbb A}\mid (x')^{-1}(k_D)_{\mathbb A}\mid (x')^{-1}(i_D)_{\mathbb A}x\bigr).
```

Entrywise embedding and left multiplication commute with selection of columns, since each column of the product depends only on the corresponding column of the right factor. The third rational block stays fixed, so its adelic block, including the right factor $`x`$, also stays fixed. Consequently the concatenated adelic matrix $`N'`$ for $`A'`$ satisfies $`N'_{r,a}=N_{r,\sigma(a)}`$.

For an infinite place $`w`$, the $`(a,b)`$ entry of $`N_w'^*N_w'`$ is $`(N_w^*N_w)_{\sigma(a),\sigma(b)}`$. By base adaptation of $`D`$, this is $`\delta_{\sigma(a),\sigma(b)}=\delta_{a,b}`$, using injectivity of $`\sigma`$. Every finite component of an entry of $`N'`$ is integral at every finite place because it is the finite component of an entry of $`N`$. Thus $`N'`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md), which is base adaptation of $`A'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/SingularForms.lean#L33-L36)

```lean
lemma exists_isBaseAdapted_reindex (e : Unit ≃ p) : ∃ A' : V'.Splitting V _, IsBaseAdapted A' ∧
  A'.k = D.k.submatrix id e ∧ A'.i = D.i := ⟨splittingOfGram _ (congr(submatrix $D.gram_eq_hypSum
  (.map (.map e e) _) _).trans (by aesop)) (card_congr e ▸ D.card_eq),
  ⟨h.1.of_eq_submatrix_mul (.map (.map e e) _) .one (by aesop)⟩, rfl, rfl⟩
```

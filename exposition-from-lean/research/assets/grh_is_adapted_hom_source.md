---
type: lemma
title: "Adaptedness of the splitting induced on the source of a Hom space"
status: draft
source:
  kind: note
depends_on: [grh_frame_at_hom_source]
uses_definitions: [grh_is_base_adapted, grh_adapted_hom_basis, grh_std_form_2, grh_k_adelic, grh_i_adelic, grh_is_ortho_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isAdapted_homSource"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "181-184"
  statement_hash: "945f04286497"
  proof_hash: "d0bca2cf9bbc"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n',r,p`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$, and $`t:r\to\mathbb Z^\times`$ be sign vectors. Write $`J_{\sigma,\mathbb A}`$ for the [standard adelic form](../definitions/grh_std_form_2.md) with diagonal $`\sigma`$ at each infinite place and identity at the finite places. Let $`W,W',T`$ be framed Hermitian spaces over $`E`$ indexed by $`n,n',r`$ with signs $`s,s',t`$, respectively. Thus each has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ satisfying $`x^*Jx=J_{\sigma,\mathbb A}`$ after mapping $`J`$ to the adeles, where $`\sigma`$ is its sign vector.

Let $`A`$ be a splitting of $`W'`$ over $`W`$ with hyperbolic index set $`p`$. Assume $`A`$ is [base-adapted](../definitions/grh_is_base_adapted.md), meaning that the matrix $`[\tilde\ell_A\mid\tilde k_A\mid\tilde\iota_A]`$ has orthonormal columns at every infinite place and integral finite adelic entries. Here $`\tilde k_A`$ is the [isotropic frame](../definitions/grh_k_adelic.md) $`k`$ in standard adelic coordinates, $`\tilde\ell_A`$ is the frame $`l`$ in the same coordinates, and $`\tilde\iota_A`$ is the [splitting embedding in standard coordinates](../definitions/grh_i_adelic.md). Then the induced splitting $`\mathrm{Hom}(A,T)`$ of $`\mathrm{Hom}(W',T)`$ over $`\mathrm{Hom}(W,T)`$, with hyperbolic index set $`r\times p`$, is adapted at the identity of the adelic unitary group to the [adapted Hom basis](../definitions/grh_adapted_hom_basis.md)

```math
B=B_T=(x_T^{-1})^*\otimes I_p\in\mathrm{GL}_{r\times p}(\mathbb A_E).
```

That is, its adelic splitting frame evaluated at the identity and $`B`$ has orthonormal columns at every infinite place and integral finite adelic entries.

## Proof

Write $`L=\tilde\ell_A`$, $`K=\tilde k_A`$, and $`U=\tilde\iota_A`$. Set $`Q=(p\sqcup p)\sqcup n`$ and $`M=[L\mid K\mid U]`$, with columns indexed by $`Q`$ in that order. Bars denote the entrywise adelic involution and $`{}^*`$ denotes conjugate transpose. Call a matrix [orthonormal and integral](../definitions/grh_is_ortho_integral.md) when it satisfies the two conditions in the statement.

Let $`F`$ be the frame of $`\mathrm{Hom}(A,T)`$ at the identity and $`B`$. The [formula for the adelic frame of the induced Hom splitting at the identity](grh_frame_at_hom_source.md) gives its three blocks as $`I_r\otimes(\tilde k^{\vee}_A)^{\mathsf T}`$, $`J_{t,\mathbb A}\otimes(\tilde\ell^{\vee}_A)^{\mathsf T}`$, and $`I_r\otimes(\tilde\iota^{\vee}_A)^{\mathsf T}`$, where $`\tilde k^{\vee}_A,\tilde\ell^{\vee}_A,\tilde\iota^{\vee}_A`$ are the coordinate matrices of $`A`$. These coordinate matrices are $`L^*J_{s',\mathbb A}`$, $`K^*J_{s',\mathbb A}`$, and $`J_{s,\mathbb A}U^*J_{s',\mathbb A}`$, respectively. Transposing these products reverses the order of their factors, and the standard forms are diagonal, so

```math
F=\bigl[I_r\otimes(J_{s',\mathbb A}\overline L)\ \bigm|\ J_{t,\mathbb A}\otimes(J_{s',\mathbb A}\overline K)\ \bigm|\ I_r\otimes(J_{s',\mathbb A}\overline U J_{s,\mathbb A})\bigr].
```

By base adaptedness, $`M`$ is orthonormal and integral. Its entrywise conjugate $`\overline M`$ is also orthonormal and integral. Indeed, at each infinite place $`w`$, the adelic involution acts as complex conjugation in the $`w`$-coordinate, so $`(\overline M)_w=\overline{M_w}`$ and $`(\overline{M_w})^*=\overline{M_w^*}`$; taking entrywise complex conjugates of $`M_w^*M_w=I_Q`$ gives $`(\overline{M_w})^*\,\overline{M_w}=\overline{M_w^*}\,\overline{M_w}=\overline{M_w^*M_w}=I_Q`$. At the finite places, for any $`x\in\widehat{\mathcal O}_E`$ and any finite place $`w`$ of $`E`$, the $`w`$-component of $`\overline x`$ is the image of the $`\overline w`$-component of $`x`$ under the valued-field isomorphism $`E_{\overline w}\to E_w`$ induced by CM conjugation on $`E`$, which preserves valuations and hence carries the valuation ring $`\mathcal O_{\overline w}`$ onto $`\mathcal O_w`$; thus $`(\overline x)_w\in\mathcal O_w`$ for every finite place $`w`$, so $`\overline x\in\widehat{\mathcal O}_E`$, and the finite adelic entries of $`\overline M`$ are integral. The identity matrix $`I_r`$ is orthonormal and integral, and Kronecker products preserve this property: at each infinite place $`w`$, $`(I_r\otimes\overline M)_w=I_r\otimes\overline{M_w}`$ satisfies $`(I_r\otimes\overline{M_w})^*(I_r\otimes\overline{M_w})=(I_r^*I_r)\otimes\bigl((\overline{M_w})^*\,\overline{M_w}\bigr)=I_r\otimes I_Q=I_{r\times Q}`$, while each finite entry of $`I_r\otimes\overline M`$ is a product of entries in the subring $`\widehat{\mathcal O}_E`$. Hence $`I_r\otimes\overline M`$ is orthonormal and integral. The matrix $`I_r\otimes J_{s',\mathbb A}`$ is the standard form for the signs $`(a,b)\mapsto s'(b)`$ on $`r\times n'`$. Since standard forms are orthonormal and integral and products preserve this property, the matrix

```math
N=(I_r\otimes J_{s',\mathbb A})(I_r\otimes\overline M)
```

is also orthonormal and integral. Its columns are indexed by $`r\times Q`$.

Put $`P=((r\times p)\sqcup(r\times p))\sqcup(r\times n)`$. Let $`e:P\to r\times Q`$ send $`(a,j)`$ in any block to $`(a,j)`$ with the same block tag on $`j`$. The original block tag and both coordinates can be recovered from the image, so $`e`$ is injective. Let $`N_e`$ have the same rows as $`N`$ and columns selected by $`e`$. Let $`C`$ be the standard adelic form on $`P`$ whose signs on the three blocks are $`1`$, $`t(a)`$, and $`s(j)`$, respectively. On these three blocks, right multiplication by $`C`$ multiplies the column indexed by $`(a,j)`$ by $`1`$, $`(J_{t,\mathbb A})_{aa}`$, and $`(J_{s,\mathbb A})_{jj}`$, respectively. Before this multiplication, the blocks of $`N_e`$ are $`I_r\otimes(J_{s',\mathbb A}\overline L)`$, $`I_r\otimes(J_{s',\mathbb A}\overline K)`$, and $`I_r\otimes(J_{s',\mathbb A}\overline U)`$. Because $`J_{t,\mathbb A}`$ and $`J_{s,\mathbb A}`$ are diagonal, the three column scalings give exactly the displayed blocks of $`F`$. Hence $`F=N_eC`$.

The matrix $`C`$ is orthonormal and integral, being a standard form. The injectivity of $`e`$ ensures that column selection preserves orthonormality and integrality, and multiplication by $`C`$ preserves both conditions; applied to $`F=N_eC`$ this shows that $`F`$ is orthonormal and integral. This is the required assertion that $`\mathrm{Hom}(A,T)`$ is adapted at the identity to $`B`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L181-L184)

```lean
lemma isAdapted_homSource [h : IsBaseAdapted A] : (A.homSource T).IsAdapted 1
  (adaptedHomBasis p T) := .of_eq_submatrix_mul (.mul (.of_stdForm (s' ·.2)) (.kronecker .one h.1))
  ((prodSumDistrib ..).2 ∘ .map (prodSumDistrib ..).2 id) (.of_stdForm (1 ⊕ᵥ (t ·.1) ⊕ᵥ (s ·.2)))
  (Matrix.ext (by simp [↓frameAt_homSource, kCoord, lCoord, iCoord, ← Pi.one_def]; grind))
```

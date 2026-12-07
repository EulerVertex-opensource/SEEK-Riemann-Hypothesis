---
type: lemma
title: "Frame discriminant of a Weyl element times a middle-space isometry"
status: draft
source:
  kind: note
depends_on: [grh_frame_gram_weyl_elem_mul]
uses_definitions: [grh_form_frame_gram, grh_frame_disc, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameDisc_weylElem_mul"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "87-91"
  statement_hash: "c717e48c65b2"
  proof_hash: "93e0266e1d79"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`A`$ be a field with involution $`a\mapsto\bar a`$, and let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Put $`I_\varrho=\{a\in\mathbb N:a<\varrho\}`$. Order the three blocks of the full basis as $`(e_a)_{a\in I_\varrho}`$, the middle basis indexed by $`\kappa\sqcup\{z\}`$, and $`(e_a^*)_{a\in I_\varrho}`$. Let $`J`$ have middle block $`T`$, identity blocks pairing the first and third blocks in both directions, and zero blocks elsewhere. Write $`h(x,y)=\bar x^{\mathsf T}Jy`$ and $`G_T=\{g\in\mathrm{GL}(A):\bar g^{\mathsf T}Jg=J\}`$, where the matrices act on this full basis.

For the ordered frame $`(f_0,\ldots,f_\varrho)=(e_0,\ldots,e_{\varrho-1},z)`$, put $`Z_T(g)=(h(f_i,gf_j))_{0\le i,j\le\varrho}`$, the [frame Gram matrix](../definitions/grh_form_frame_gram.md). For a matrix $`M`$ indexed by the frame, let $`D_\varrho(M)=\Delta_{<\varrho}(M)`$ be the leading principal minor, the determinant of its upper-left $`\varrho\times\varrho`$ block, and write $`\mathfrak d_N(M)`$ for the [frame discriminant](../definitions/grh_frame_disc.md)

```math
\mathfrak d_N(M)=\det(M)\,\overline{\det(M)}-N^2D_\varrho(M)\,\overline{D_\varrho(M)}.
```

Let $`\sigma\in G_T`$ and $`p:\mathbb N\to A^\times`$, and write $`p_a`$ for the scalar underlying $`p(a)`$. Assume $`\sigma\in\mathrm{GT}(\varrho)`$, the subgroup of $`G_T`$ fixing $`e_a`$ and $`e_a^*`$ for every $`a\in I_\varrho`$. Let $`w_{T,\varrho}(p)\in G_T`$ be the [Weyl element](../definitions/grh_weyl_elem.md) of length $`\varrho`$, which sends $`e_a`$ to $`p_a e_a^*`$ and $`e_a^*`$ to $`(\overline{p_a})^{-1}e_a`$ and fixes the middle basis. For every $`N\in A`$, with $`t=Z_T(\sigma)_{\varrho,\varrho}=h(z,\sigma z)`$ and $`d=\prod_{a\in I_\varrho}p_a`$, one has

```math
\mathfrak d_N\bigl(Z_T(w_{T,\varrho}(p)\sigma)\bigr)=d\bar d\,(t\bar t-N^2).
```

The empty product and the determinant of the $`0\times0`$ block are both $`1`$.

## Proof

For each $`a\in I_\varrho`$, the fixed-vector hypothesis gives $`w_{T,\varrho}(p)\sigma e_a=p_a e_a^*`$. Thus $`h(e_b,w_{T,\varrho}(p)\sigma e_a)=p_a\delta_{ba}`$ for every $`b\in I_\varrho`$, and $`h(z,w_{T,\varrho}(p)\sigma e_a)=0`$ by the block structure of $`J`$.

For the last column, $`\sigma`$ preserves $`h`$ and fixes both vectors in every hyperbolic pair. Hence, for every $`b\in I_\varrho`$,

```math
h(e_b,\sigma z)=h(\sigma e_b,\sigma z)=h(e_b,z)=0,
\qquad
h(e_b^*,\sigma z)=h(\sigma e_b^*,\sigma z)=h(e_b^*,z)=0.
```

For any vector $`v`$, the values $`h(e_b,v)`$ and $`h(e_b^*,v)`$ are its coefficients at $`e_b^*`$ and $`e_b`$, respectively, because the two off-diagonal pairing blocks of $`J`$ are identity matrices. All hyperbolic coordinates of $`\sigma z`$ therefore vanish. The Weyl element fixes the middle block pointwise, so $`w_{T,\varrho}(p)\sigma z=\sigma z`$. The last column has zeros at the first $`\varrho`$ positions and last entry $`t`$. This gives the diagonal form of $`Z_T(w_{T,\varrho}(p)\sigma)`$ in [the frame Gram matrix after multiplication by the full Weyl element](grh_frame_gram_weyl_elem_mul.md).

Set $`M=Z_T(w_{T,\varrho}(p)\sigma)`$. Restricting the rows and columns of $`M`$ to the first $`\varrho`$ positions gives the diagonal matrix with entries $`p_a`$ for $`a\in I_\varrho`$. The determinant of a diagonal matrix is the product of its diagonal entries, since only the identity permutation can contribute to its determinant expansion. Consequently $`D_\varrho(M)=d`$ and $`\det(M)=dt`$, including $`\varrho=0`$, when the leading block is empty and the full diagonal consists of $`t`$ alone. Multiplicativity of the involution and commutativity of $`A`$ give

```math
\mathfrak d_N(M)=(dt)\,\overline{dt}-N^2d\bar d
=d\bar d\,t\bar t-d\bar d\,N^2
=d\bar d\,(t\bar t-N^2).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L87-L91)

```lean
/-- For σ in the unitary group of the middle space, t = h(z, σz) and d the product of the first
ϱ units of p, `frameDisc` N of Z(w_p σ) is d d̄ (t t̄ − N²); Z = `Shape.Form.frameGram`,
w_p = `weylElem` ϱ p. -/
lemma Filling.frameDisc_weylElem_mul (hσ : σ ∈ GT 𝔰.ϱ) N :
    let t := T.frameGram σ 𝔰.top 𝔰.top; let d := ∏ a : Fin 𝔰.ϱ, (p a).1
      frameDisc N (T.frameGram (weylElem 𝔰.ϱ p * σ).1.1) =
        d * star d * (t * star t - N ^ 2) := by simp [field, ↓frameGram_weylElem_mul hσ, frameDisc,
  leadingMinor, submatrix_diagonal, castLE_injective, prod_univ_castSucc, snoc]
```

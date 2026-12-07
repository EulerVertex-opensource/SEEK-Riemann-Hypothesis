---
type: lemma
title: "Invariance of leading Bessel frame Gram minors under left and right unipotent multiplication"
status: draft
source:
  kind: note
depends_on: [grh_frame_gram_inv_mul_mul, grh_frame_matrix_unitriangular]
uses_definitions: [grh_form_frame_gram, grh_bessel_u, grh_frame_matrix, grh_split_gram, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.leadingMinor_frameGram_besselU_mul"
  module: "Lib.DiscreteSeries.Bruhat.EichlerMaps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/EichlerMaps.lean"
  lines: "34-42"
  statement_hash: "57bfa44f375e"
  proof_hash: "622a517c4908"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`[\varrho]=\{0,\ldots,\varrho-1\}`$, $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, and $`I_{\mathrm{Bessel}}=[\varrho]\sqcup I_{\mathrm{mid}}\sqcup[\varrho]`$, with the two copies of $`[\varrho]`$ distinct. Let $`T`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$, and form the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ on $`I_{\mathrm{Bessel}}`$ given by

```math
J_T=\begin{pmatrix}0&0&1_{[\varrho]}\\0&T&0\\1_{[\varrho]}&0&0\end{pmatrix},
```

where $`1_{[\varrho]}`$ is the identity matrix. Write $`U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*J_Tg=J_T\}`$ for its unitary group, with $`*`$ denoting conjugate transpose. The [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ assigns level $`i`$ to index $`i`$ in the first block, level $`\varrho`$ to each middle index, and level $`2\varrho-i`$ to index $`i`$ in the last block. Let $`\mathsf U`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md) of $`U(J_T)`$, whose elements agree with the identity in every entry whose row level is at least its column level.

Let $`F`$ be the ordered frame consisting of the first copy of $`[\varrho]`$ in increasing order, followed by $`z`$. For an $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrix $`g`$, let $`Z_T(g)=(J_Tg)_{F,F}`$ be the [frame Gram matrix](../definitions/grh_form_frame_gram.md). For an $`(\varrho+1)\times(\varrho+1)`$ matrix $`X`$, let $`\Delta_{< l}(X)`$ be the leading principal minor, the determinant of its first $`l`$ rows and first $`l`$ columns, with $`\Delta_{<0}(X)=1`$. For every $`\gamma,u,u'\in U(J_T)`$ with $`u\in\mathsf U`$ and $`u'\in\mathsf U`$, and every $`l\in\{0,\ldots,\varrho+1\}`$,

```math
\Delta_{< l}\bigl(Z_T(u^{-1}\gamma u')\bigr)=\Delta_{< l}\bigl(Z_T(\gamma)\bigr).
```

## Proof

By the transformation rule for the frame Gram matrix under left and right Bessel unipotent multiplication, $`Z_T(u^{-1}\gamma u')=B_u^*Z_T(\gamma)B_{u'}`$, where $`B_v=v[F,F]`$. These frame submatrices are upper unitriangular because $`v\in\mathsf U`$. For an upper unitriangular $`B`$, the leading $`l\times l`$ block of $`XB`$ is $`X_lB_l`$ with $`\det B_l=1`$, so $`\Delta_{< l}(XB)=\Delta_{< l}(X)`$. Applying this to conjugate transposes gives $`\Delta_{< l}(B^*X)=\Delta_{< l}(X)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/EichlerMaps.lean#L34-L42)

```lean
lemma Filling.leadingMinor_frameGram_besselU_mul {u u'} (hu : u ∈ besselU) (hu' : u' ∈ besselU) l :
    leadingMinor (T.frameGram (u⁻¹ * γ * u').1) l = leadingMinor (T.frameGram γ) l := by
  have {u} (h : u ∈ T.besselU) Z : leadingMinor (Z * frameMatrix u) l =
    star (leadingMinor Zᴴ l) := by
    have := frameMatrix_unitriangular h
    refine (det_eq_of_eq_mul_det_one _ (det_eq_one_of_unitriangular (lev := id) ?_) (ext fun _ _ ↦
      .symm (sum_of_injective _ (castLE_injective l.is_le) _ _ ?_ (by aesop)))).trans
      (det_conjTranspose _) <;> simp_all; grind
  simp [*, ↓frameGram_inv_mul_mul]
```

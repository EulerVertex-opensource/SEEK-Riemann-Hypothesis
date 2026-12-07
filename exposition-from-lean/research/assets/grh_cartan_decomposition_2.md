---
type: lemma
title: "Cartan decomposition at the last floor for a frame entry of modulus greater than one"
status: draft
source:
  kind: note
depends_on: [lib_kak_decomposition, grh_cell_chart_mem_2, grh_exists_to_bessel_h_eq, grh_floor_group_apply, grh_inv_mul_mem_of_orbit_point_eq, grh_unitri_group_inf_floor_group_last]
uses_definitions: [grh_real_frame_gram, grh_shape_top, grh_embed_h, grh_cell_chart_2, grh_shape_z]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "cartan_decomposition"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "117-126"
  statement_hash: "141d317f3dc9"
  proof_hash: "c9d7f340bdf2"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`X_0=\mathbb C^\kappa`$ with its standard Hermitian form and coordinate basis $`(x_k)_{k\in\kappa}`$. On the whole complex space, take the orthogonal direct sum of $`X_0`$, the line $`\mathbb C z`$ with $`h(z,z)=-1`$, and $`\varrho`$ hyperbolic planes with basis pairs $`(e_j,e_j^*)`$ satisfying $`h(e_j,e_j^*)=h(e_j^*,e_j)=1`$ and $`h(e_j,e_j)=h(e_j^*,e_j^*)=0`$. Write $`G_1`$ for the unitary group of this form, and $`H_\varrho`$ for the subgroup fixing each $`e_j`$ and $`e_j^*`$. For $`k\in U(X_0)`$, let $`\iota_{\mathfrak s,1}(k)`$ be the [embedding of the unitary group](../definitions/grh_embed_h.md) of $`X_0`$ into $`G_1`$: it acts by $`k`$ on $`X_0`$ and by the identity on the other basis vectors.

Let $`c\in\mathbb C`$ and $`\sigma\in G_1`$. Suppose $`\sigma\in H_\varrho`$, $`Z(\sigma)_{nn}=c`$ for the last frame index $`n=\varrho+1`$ in $`(e_1,\ldots,e_\varrho,z)`$, and $`|c|>1`$. Here $`Z(\sigma)_{nn}=h(z,\sigma z)`$, with $`h`$ linear in its second argument. For this range of $`c`$, put $`t=\sqrt{|c|^2-1}`$. The [cell chart](../definitions/grh_cell_chart_2.md) $`s^{\mathrm{cell}}_\varrho(c)`$ acts on the ordered basis $`(x_{k_0},z)`$ by the matrix

```math
\begin{pmatrix}\overline c&t\\-t&-c\end{pmatrix}
```

and fixes every other basis vector. There exist $`k,k'\in U(X_0)`$ such that

```math
\sigma=\iota_{\mathfrak s,1}(k)\,s^{\mathrm{cell}}_\varrho(c)\,\iota_{\mathfrak s,1}(k').
```

## Proof

The group $`H_\varrho`$ is the unitary group of the restriction of $`h`$ to $`V=X_0\oplus\mathbb Cz`$, a form of signature $`(|\kappa|,1)`$, and the [KAK decomposition](../library/knapp_lie_groups_beyond/assets/lib_kak_decomposition.md) of $`U(|\kappa|,1)`$ writes $`\sigma`$ as $`k_1a_0k_2`$ with $`k_1,k_2\in U(X_0)\times U(\mathbb Cz)`$ and $`a_0`$ a boost in a plane $`\mathbb Cx\oplus\mathbb Cz`$. We make this explicit with the given representative, which also absorbs the $`U(1)`$ factors.

Since $`\sigma`$ fixes every $`e_j`$ and $`e_j^*`$ and preserves $`h`$, it preserves the $`h`$-orthogonal complement $`V`$ of their span. Write $`\sigma z=x+\beta z`$ with $`x\in X_0`$ and $`\beta\in\mathbb C`$. Then $`c=h(z,\sigma z)=\beta\,h(z,z)=-\beta`$, so $`\sigma z=x-cz`$, and

```math
-1=h(\sigma z,\sigma z)=\lVert x\rVert^2-|c|^2,
```

so $`\lVert x\rVert=\sqrt{|c|^2-1}=t>0`$, where $`\lVert\cdot\rVert`$ is the standard norm of $`X_0`$.

Since $`|c|>1`$, the [cell chart](../definitions/grh_cell_chart_2.md) is the displayed matrix with $`a=c`$; reading off its columns, $`s^{\mathrm{cell}}_\varrho(c)`$ sends $`z`$ to $`t\,x_{k_0}-cz`$ and fixes every $`e_j`$ and $`e_j^*`$. As $`\lVert t\,x_{k_0}\rVert=t=\lVert x\rVert`$, there is $`k\in U(X_0)`$ with $`k(t\,x_{k_0})=x`$ (extend $`x_{k_0}`$ and $`x/t`$ to orthonormal bases of $`X_0`$). Then

```math
\iota_{\mathfrak s,1}(k)\,s^{\mathrm{cell}}_\varrho(c)\,z=\iota_{\mathfrak s,1}(k)\bigl(t\,x_{k_0}-cz\bigr)=x-cz=\sigma z .
```

Put $`\tau=\bigl(\iota_{\mathfrak s,1}(k)\,s^{\mathrm{cell}}_\varrho(c)\bigr)^{-1}\sigma\in G_1`$. It fixes $`z`$ and every $`e_j`$, $`e_j^*`$, so it preserves the $`h`$-orthogonal complement of their span, which is $`X_0`$. On $`X_0`$ the form $`h`$ is the standard Hermitian form, so $`k'=\tau|_{X_0}\in U(X_0)`$, and $`\tau`$ and $`\iota_{\mathfrak s,1}(k')`$ agree on every basis vector. Hence $`\tau=\iota_{\mathfrak s,1}(k')`$ and $`\sigma=\iota_{\mathfrak s,1}(k)\,s^{\mathrm{cell}}_\varrho(c)\,\iota_{\mathfrak s,1}(k')`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L117-L126)

```lean
/-- Cartan decomposition of H_ϱ = U(V_ϱ): if σ ∈ H_ϱ has Z(σ)_{nn} = c, n = ϱ+1, with |c| > 1,
then σ = h w_ϱ(c) h' for some h, h' in U(X₀), w_ϱ(c) the boost `cellChart`. -/
lemma cartan_decomposition {σ} (h : σ ∈ GT 𝔰.ϱ) (e : realFrameGram σ 𝔰.top 𝔰.top =
  c) (hc : 1 < ‖c‖) : ∃ k k', σ = embedH k * cellChart 𝔰 𝔰.ϱ c * embedH k' := by
  have d := congr(diag $(σ.2) 𝔰.z)
  simp [floorGroup_apply h, neg_eq_iff_eq_neg, add_neg_eq_iff_eq_add] at d e
  refine (exists_unitary_mulVec_eq (√(‖c‖ ^ 2 - 1) • Pi.single 𝔰.k₀ 1) ?_).imp fun u f ↦
    (exists_toBesselH_eq (unitriGroup_inf_floorGroup_last.le
    (inv_mul_mem_of_orbitPoint_eq (mul_mem (embedH_mem_floorGroup u) cellChart_mem) h
    (by simpa [e, -splitGram, -middleGram, hc, floorGroup_apply h]
    using f)))).imp fun _ ↦ eq_mul_of_inv_mul_eq
  simp [← ofReal_mul, *]
```

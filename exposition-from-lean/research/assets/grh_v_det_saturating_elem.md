---
type: lemma
title: "Determinant valuation of a saturating matrix at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_sat, grh_saturating_elem, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Sat.v_det_saturatingElem"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "89-92"
  statement_hash: "79103ebb08ae"
  proof_hash: "b30c99725545"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`\iota`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. For a subring $`R`$ of a commutative ring $`F`$, write $`\mathrm M_\iota(R)`$ for the ring of $`\iota\times\iota`$ matrices with entries in $`R`$, and for $`a,z\in\mathrm{GL}_\iota(F)`$ recall that $`z`$ [saturates](../definitions/grh_sat.md) $`a`$ relative to $`\mathrm M_\iota(R)`$ when $`z`$ and $`az`$ have entries in $`R`$ and there exist $`L,M\in \mathrm M_\iota(R)`$ with $`z^{-1}=L+Ma`$.

Fix $`b\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$, a finite place $`w`$ of $`E`$, and $`x,y\in\mathrm{GL}_\iota(E_w)`$, where $`E_w`$ is the completion at $`w`$. Let $`\mathcal O_w`$ be its valuation ring and $`v_w`$ its multiplicative valuation with values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined. Let $`u_b`$ be the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`b`$, so $`u_b`$ saturates $`b`$ relative to $`\mathrm M_\iota(\widehat{\mathcal O}_E)`$. If the entrywise $`w`$-component $`b_w`$ of $`b`$ equals $`x`$ and $`y`$ saturates $`x`$ relative to $`\mathrm M_\iota(\mathcal O_w)`$, then

```math
v_w\bigl((\det u_b)_w\bigr)=v_w(\det y).
```

## Proof

Saturation is preserved by evaluation at $`w`$, so $`(u_b)_w`$ and $`y`$ both saturate $`x=b_w`$ relative to $`\mathrm M_\iota(\mathcal O_w)`$. Writing $`(u_b)_w^{-1}=L+Mx`$ and $`y^{-1}=L'+M'x`$ with integral $`L,M,L',M'`$ shows that $`(u_b)_w^{-1}y`$ and its inverse $`y^{-1}(u_b)_w`$ both have entries in $`\mathcal O_w`$, so $`\det((u_b)_w^{-1}y)`$ is a unit of $`\mathcal O_w`$. Since evaluation at $`w`$ is a ring homomorphism, $`(\det u_b)_w=\det((u_b)_w)`$, and the two valuations agree.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L89-L92)

```lean
/-- Let u be the matrix chosen by `Sat.exists_saturating` with uÔⁿ = Ôⁿ ∩ b⁻¹Ôⁿ. If y satisfies
`Sat` over O_w for the component of b at w, then det u at w and det y have the same
valuation. -/
lemma Sat.v_det_saturatingElem {x y} (e : b.map (evalAt w) = x) (h : Sat (LocInt w).matrix x y) :
    v ((saturatingElem b).1.1.det w) = v y.1.det := have s := e ▸ (saturatingElem b).2.map_evalAt w
             eq_of_inv_mul_eq_one (by simpa [← evalAt_apply] using (mem_intGL_iff_det.1
               (mem_intGL (g := _ * _).2 ⟨s.inv_mul_mem _ _ h, h.inv_mul_mem _ _ s⟩)).2)
```

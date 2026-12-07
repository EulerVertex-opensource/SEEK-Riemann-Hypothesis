---
type: lemma
title: "Local constancy of finite adelic Heisenberg orbits on the finite part"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_vac_elem]
uses_definitions: [grh_space_finite_part, grh_space_u3f1, grh_fin_vec_2, grh_fin_heis_op, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isLocallyConstant_rho_finVec"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "36-45"
  statement_hash: "7cb3cb8db124"
  proof_hash: "031de8a3c114"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\alpha\in\mathbb A_{E,f}^{\times}`$ for its finite idele. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,s)`$. Thus $`V`$ is given by a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`g`$ such that $`g^*(J\text{ embedded in }\mathbb A_E)g`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Let $`f\in\mathcal S(V)`$, the Banach space model of the adelic Heisenberg representation. If $`f`$ belongs to the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$, the complex linear span of all $`\varrho_f(z)\varphi^\circ_V`$ for $`z\in\mathbb A_{E,f}^{n}`$, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) and $`\varphi^\circ_V`$ the vacuum, then the map

```math
\mathbb A_{E,f}^{n}\longrightarrow\mathcal S(V),\qquad x\longmapsto\varrho_V(\lambda_f(x))f
```

is locally constant for the product topology on $`\mathbb A_{E,f}^{n}`$. Here the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f(x)`$ has zero archimedean component and finite component $`\alpha x`$.

## Proof

The vectors $`f`$ for which the map is locally constant form a linear subspace, so it suffices to treat $`f=\varrho_f(z)\varphi^\circ_V`$. For $`d`$ with $`x-d\in\widehat{\mathcal O}_E^{\,n}`$, insert $`\varphi^\circ_V=\varrho_f(x-d)\varphi^\circ_V`$, which holds because the standard lattice fixes the vacuum; the composition law then gives $`\varrho_V(\lambda_f(d))\varrho_f(z)\varphi^\circ_V=\psi_0(P(d))\,\varrho_V(\lambda_f(x+z))\varphi^\circ_V`$ for a continuous finite-adelic expression $`P(d)`$. Since the standard lattice is open and $`\psi_0`$ is locally constant, this vector is constant for $`d`$ in a neighbourhood of $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L36-L45)

```lean
/-- For f in the finite part 𝒲_f, the map x ↦ ϱ(αx)f on finite adelic vectors x is locally
constant. -/
lemma isLocallyConstant_rho_finVec : f ∈ V.finitePart → IsLocallyConstant fun x ↦
  V.ϱ (finVec x) f := by
  apply span_induction <;> simp_all [of_constant, comp₂]
  refine fun z ↦ (iff_exists_open _).2 fun x ↦
    ⟨_, (stdLattice.isOpen_stdLattice.preimage_of_continuous (f := (x - ·))).and
    ((isLocallyConstant_psi₀ {_}).preimage ?_), ⟨by simp, rfl⟩, fun d h ↦ by
    nth_rw 1 [← finHeisOp_vacElem h.1]
    simp [finHeisOp, ↓rho_finVec, smul_smul, ← AddChar.map_add_eq_mul]
    rw [h.2]; ring⟩
  fun_prop
```

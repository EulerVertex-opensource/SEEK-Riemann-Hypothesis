---
type: lemma
title: "Equivariance on a jump lattice from its basis values"
status: draft
source:
  kind: note
depends_on: [grh_apply_eq_of_mem_frac_span, grh_mk_one_mem_ainf_lattice]
uses_definitions: [grh_basis_values, grh_jump_lattice_conj_form, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_functional]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.equivariant_iff_basisValues"
  module: "Lib.PadicHodge.WachKisin.FrameTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/FrameTheorem.lean"
  lines: "31-39"
  statement_hash: "622c84dae946"
  proof_hash: "9339e1ace5f4"
---

## Statement

Let $`p`$ be prime and let $`G`$ be a group equipped with a homomorphism $`j:G\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for this group over $`G_p`$, a [coefficient datum](../definitions/grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](../definitions/grh_jump_lattice.md) $`L`$ over $`O`$. Write $`T`$ for the underlying $`\mathbb Z_p`$-module of $`L`$ and $`\rho`$ for its representation. Put $`d=\mathrm{rank}_{\mathbb Z_p}T`$ and $`I=\{0,\ldots,d-1\}`$, with $`I=\varnothing`$ when $`d=0`$. Let $`(e_i)_{i\in I}`$ be a fixed chosen $`\mathbb Z_p`$-basis of $`T`$. For $`g\in G`$, let $`[\rho(g)]_e`$ be the matrix of $`\rho(g)`$ in this basis, with its entries mapped from $`\mathbb Z_p`$ to $`B_{\mathrm{dR}}`$. Write $`\sigma_g`$ for the action of $`j(g)`$ on $`B_{\mathrm{dR}}`$ and its entrywise action on matrices and row vectors.

A [functional](../definitions/grh_functional.md) $`\nu`$ is an $`A_{\inf}`$-linear map $`W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$. Write $`\mathrm{ev}_{1\otimes e}(\nu)=(\nu(1\otimes e_i))_{i\in I}`$ for its [basis values](../definitions/grh_basis_values.md), as a row vector. Fix a functional $`\mu`$, an element $`g\in G`$, a matrix $`A\in M_I(B_{\mathrm{dR}})`$, and a functional $`\mu'`$. Assume that $`A`$ is invertible and that $`[\rho(g)]_e\sigma_g(A)=A`$. Then

```math
\bigl(\forall t\in T,\ \mu'(1\otimes\rho(g)t)=\sigma_g(\mu(1\otimes t))\bigr)
\quad\Longleftrightarrow\quad
\mathrm{ev}_{1\otimes e}(\mu')A=\sigma_g\bigl(\mathrm{ev}_{1\otimes e}(\mu)A\bigr).
```

## Proof

Since $`\sigma_g`$ is a field automorphism, $`\sigma_g(A)`$ is invertible and $`\sigma_g(\mathrm{ev}_{1\otimes e}(\mu)A)=\sigma_g(\mathrm{ev}_{1\otimes e}(\mu))\sigma_g(A)`$; using $`A=[\rho(g)]_e\sigma_g(A)`$ and cancelling $`\sigma_g(A)`$, the right-hand identity becomes $`\mathrm{ev}_{1\otimes e}(\mu')[\rho(g)]_e=\sigma_g(\mathrm{ev}_{1\otimes e}(\mu))`$, whose $`j`$th entry reads $`\mu'(1\otimes\rho(g)e_j)=\sigma_g(\mu(1\otimes e_j))`$. Both sides of the left-hand condition are $`\mathbb Z_p`$-linear in $`t`$, because $`\sigma_g`$ is additive and fixes the image of $`\mathbb Z_p`$, so that condition holds for all $`t\in T`$ exactly when it holds on the basis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/FrameTheorem.lean#L31-L39)

```lean
lemma equivariant_iff_basisValues {μ g A μ'} (hA : IsUnit A) (H :
  (repMatrix L.ρ (finBasis ..) g).map (↑) * A.map (toGp g • ·) = A) : (∀ t, μ' (.mk 1 (L.ρ g t)) =
  toGp g • μ (.mk 1 t)) ↔ basisValues μ' ᵥ* A = toGp g • basisValues μ ᵥ* A := by
  erw [(funext ((toRingHom ..).map_vecMul A _) : toGp g • _ ᵥ* A = _), ← congr(_ ᵥ* $H),
    ← vecMul_vecMul, (vecMul_injective_of_isUnit (hA.map (toRingHom ..).mapMatrix)).eq_iff]
  simpa [funext_iff, repMatrix, toMatrixAlgEquiv_apply, ← smul_def', ← commutes,
    ← map_smul_of_tower, ← map_sum, -LinearMap.map_smulₛₗ] using ⟨by tauto, fun h t ↦ by
    simpa [inv_smul_eq_iff] using apply_eq_of_mem_fracSpan (conjForm μ' g) μ (funext (by simp [h]))
      (le_saturateBy (mk_one_mem_ainfLattice t))⟩
```

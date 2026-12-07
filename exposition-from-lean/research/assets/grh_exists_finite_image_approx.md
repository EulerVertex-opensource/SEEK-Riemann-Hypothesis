---
type: lemma
title: "Rational approximation preserving a finite Heisenberg translate"
status: draft
source:
  kind: note
depends_on: [grh_is_locally_constant_rho_fin_vec]
uses_definitions: [grh_space_2, grh_space_finite_part, grh_std_lattice_2, grh_space_u3f1, grh_fin_vec_2, grh_weil_data, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_finiteImage_approx"
  module: "Lib.Weil.Construction.FockThetaFunctions"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FockThetaFunctions.lean"
  lines: "32-35"
  statement_hash: "29e3f28c6c00"
  proof_hash: "8c09c3e628a1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\alpha\in\mathbb A_{E,f}^\times`$ for the finite idele in the Weil data and $`\iota_f\colon E\to\mathbb A_{E,f}`$ for the diagonal embedding into the finite adeles. Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`\varepsilon`$. Thus $`V`$ consists of a matrix $`J\in M_n(E)`$ and a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`g^*J_{\mathbb A}g`$ is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$. Let $`F\in\mathcal S(V)`$ belong to the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$, the complex span of the translates of the vacuum by the [finite Heisenberg operators](../definitions/grh_fin_heis_op.md) $`\varrho_f(y)`$.

For $`\gamma\in E^n`$, write $`c_f(\gamma)`$ for its finite adelic image, so $`c_f(\gamma)_i=\alpha^{-1}\iota_f(\gamma_i)`$. For $`y\in\mathbb A_{E,f}^n`$, write $`\lambda_f(y)`$ for the [corresponding adelic vector](../definitions/grh_fin_vec_2.md) with zero archimedean part, $`\lambda_f(y)_i=(0,\alpha y_i)`$, and write $`\varrho_V(z)`$ for the [Heisenberg operator](../definitions/grh_space_u3f1.md) on $`\mathcal S(V)`$ at $`z\in\mathbb A_E^n`$. Then for every $`x\in\mathbb A_{E,f}^n`$ there exists $`\gamma\in E^n`$ such that

```math
c_f(\gamma)-x\in\widehat{\mathcal O}_E^{\,n}
\quad\text{and}\quad
\varrho_V\bigl(\lambda_f(c_f(\gamma))\bigr)F
=\varrho_V\bigl(\lambda_f(x)\bigr)F,
```

where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place.

## Proof

The set of $`y\in\mathbb A_{E,f}^n`$ with $`y-x\in\widehat{\mathcal O}_E^{\,n}`$ and $`\varrho_V(\lambda_f(y))F=\varrho_V(\lambda_f(x))F`$ contains $`x`$ and is open, because the standard lattice is open and $`y\mapsto\varrho_V(\lambda_f(y))F`$ is locally constant for $`F\in\mathcal W_f(V)`$. Since $`E`$ is dense in $`\mathbb A_{E,f}`$ (strong approximation for the additive group) and multiplication by $`\alpha^{-1}`$ is a homeomorphism, the image of $`c_f`$ is dense in $`\mathbb A_{E,f}^n`$, so this open set contains some $`c_f(\gamma)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FockThetaFunctions.lean#L32-L35)

```lean
lemma exists_finiteImage_approx {V : Space E n ε} {F} (hF : F ∈ V.finitePart) x :
    ∃ γ, finiteImage γ - x ∈ stdLattice .. ∧ V.ϱ (finVec (finiteImage γ)) F = V.ϱ (finVec x) F :=
  denseRange_finiteImage.exists_mem_open ((isOpen_stdLattice.preimage_of_continuous (f :=
  (· - _))).and (isLocallyConstant_rho_finVec hF {_})) ⟨x, by simp⟩
```

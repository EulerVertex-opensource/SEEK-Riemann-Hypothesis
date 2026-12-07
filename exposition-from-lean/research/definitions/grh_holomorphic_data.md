---
type: definition
title: "Fock Vectors with Holomorphic Scalar Orbit Functions of Weight $u$"
status: draft
depends_on: [grh_is_hol_of_weight, grh_real_pair_weil, grh_real_weil]
uses_definitions: [grh_is_hol_of_weight, grh_pair_fock, grh_real_pair_weil]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "holomorphicData"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "42-43"
  statement_hash: "34c45eda7bb0"
  proof_hash: "cddcb7bc065d"
---

## Statement

Let $`E`$ be a number field with set of infinite places $`\Phi`$. Let $`n`$ and $`n'`$ be finite index sets, and fix $`s\colon n\to\mathbb Z^\times`$, $`s'\colon n'\to\mathbb Z^\times`$, $`o\colon n\to\mathbb Z`$, $`u\colon\Phi\times n\to\mathbb Z`$, and $`\gamma,e\colon\Phi\to\mathbb Z`$. Write $`M=\mathrm{Mat}_{n\times n}(\mathbb C)`$ and $`U_s=\{h\in\mathrm{GL}_n(\mathbb C)\mid h^*\mathrm{diag}(s)h=\mathrm{diag}(s)\}`$, with $`U_{s'}`$ defined in the same way.

Let $`\mathcal F=\mathcal F_{s,s'}`$ be the [Fock space of the pair](grh_pair_fock.md) over $`E`$. This is the Fock space on $`W=\mathbb C^{\Phi\times n'\times n}`$ with diagonal sign matrix $`D`$ having entries $`s'(i)s(j)`$ at $`(\tau,i,j)`$. Its vectors are integrable functions $`v\colon W\to\mathbb C`$ satisfying the pointwise reproducing identity

```math
v(x)=\int_W v(y)\,\beta(y,x)\,\exp(-\|x-y\|_2^2/2)\,d\mu(y),\qquad
\beta(x,y)=\exp\bigl((y^*Dx-x^*Dy)/2\bigr),
```

where $`\mu`$ is Lebesgue measure scaled by $`\pi^{-|\Phi\times n'\times n|}`$. The norm on $`\mathcal F`$ is the $`L^1(\mu)`$ norm. Let $`\Omega_{\gamma,e}`$ be the [pair Weil representation](grh_real_pair_weil.md) with weights $`\gamma`$ and $`e`$ on $`U_s^\Phi\times U_{s'}^\Phi`$. At $`(h,1)`$ it is the Fock Weil operator for the coordinate action $`z_\tau\mapsto z_\tau h_\tau^{-1}`$, multiplied by $`\prod_{\tau\in\Phi}(\det h_\tau)^{-e(\tau)}`$. Here $`1`$ is the identity tuple in $`U_{s'}^\Phi`$.

The set $`\mathcal F^{\mathrm{hol}}(s,s',o,u,\gamma,e)`$ consists of those $`v\in\mathcal F`$ with the following property. For every bounded complex-linear functional $`\ell\colon\mathcal F\to\mathbb C`$, there exists a function $`A\colon M^\Phi\to\mathbb C`$ such that for every $`h\in U_s^\Phi`$ and every $`b\in M^\Phi`$ satisfying, at each $`\tau\in\Phi`$, $`\det b_\tau\ne 0`$ and $`(b_\tau)_{ij}=0`$ whenever $`o(j)< o(i)`$, the function $`A`$ is complex analytic at $`z=(h_\tau b_\tau)_{\tau\in\Phi}`$ and satisfies

```math
A(z)=\left(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{\,u(\tau,i)}\right)\ell\bigl(\Omega_{\gamma,e}(h,1)v\bigr).
```

The default auxiliary sign vector in the [definition of holomorphicity of a prescribed weight](grh_is_hol_of_weight.md) is identically $`+1`$, so its commutation conditions are automatic. The powers are total integer powers on $`\mathbb C`$, with $`0^0=1`$ and $`0^k=0`$ for each nonzero integer $`k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L42-L43)

```lean
/-- The subspace of Fock vectors v such that x ↦ ℓ(Ω(x,1)v)
(Ω = `realPairWeil` γ e) is holomorphic of weight u for the
order o, for every bounded linear functional ℓ. -/
def holomorphicData : Set (PairFock E s s') := {v | ∀ ℓ : _ →L[ℂ] ℂ,
  IsHolOfWeight s o u (ℓ <| realPairWeil γ e ⟨·, 1⟩ v)}
```

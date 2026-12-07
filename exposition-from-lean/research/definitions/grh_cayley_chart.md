---
type: definition
title: "Cayley chart for the unitary group of a Hermitian involution"
status: draft
depends_on: [grh_u_of, grh_cayley_denom, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cayleyChart"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "28-31"
  statement_hash: "848c25f29ee5"
  proof_hash: "ded83a8986cd"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set, let $`J\in\mathbb C^{n\times n}`$ satisfy $`J^*=J`$ and $`J^2=I`$, and let $`y\in\mathbb R^{n\times n}`$. Here $`^*`$ denotes conjugate transpose, and $`I`$ is the identity matrix. Let $`Y=\mathrm{sk}(y)`$ be the [skew-Hermitian matrix](grh_skew_of_real.md) of $`y`$, given by

```math
Y_{ab}=\begin{cases}
\mathrm i\,y_{aa}, & a=b,\\
\dfrac{(1+\mathrm i)y_{ab}-(1-\mathrm i)y_{ba}}{\sqrt{2}}, & a\ne b,
\end{cases}
```

where the real entries are viewed as complex numbers. Put $`X=\tfrac12 J^{-1}Y`$ and let $`D=I-X`$ be the [Cayley denominator](grh_cayley_denom.md). We write $`C_J(y)`$ for the Cayley chart at $`y`$: the element of

```math
U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}
```

with underlying matrix

```math
M=2D^{-1}-I=\begin{cases}
(I+X)(I-X)^{-1}, & D\text{ is invertible},\\
-I, & D\text{ is singular}.
\end{cases}
```

In $`2D^{-1}-I`$, the matrix inverse of a singular matrix is taken to be the zero matrix. The element $`C_J(y)`$ consists of $`M`$ as an invertible matrix together with the identity $`M^*JM=J`$; the invertibility of $`M`$ follows from this identity and the invertibility of $`J`$, as in the [construction of elements](grh_u_of.md) of $`U(J)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L28-L31)

```lean
/-- The Cayley chart: the element of U(J) with matrix (1+X)(1−X)⁻¹, X = ½J⁻¹Y, Y = `skewOfReal` y
skew-hermitian; it is −1 when 1−X is singular. -/
@[simps! -isSimp coe_val] def cayleyChart : U J :=
  U.of isUnit ((2 : ℂ) • (cayleyDenom J y)⁻¹ - 1) <| (cayleyDenom J
  y).nonsing_inv_cancel_or_zero.elim (fun ⟨_, e⟩ ↦ have e := congr((cayleyDenom J y)⁻¹ᴴ * J * $e)
  by have := congr($eᴴ); simp [isHermitian.eq, two_smul] at *; grind) (by aesop)
```

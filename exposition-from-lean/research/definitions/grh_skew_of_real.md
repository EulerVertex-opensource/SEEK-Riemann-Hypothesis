---
type: definition
title: "Real-linear map from real matrices to skew-Hermitian matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "skewOfReal"
  module: "Lib.DiscreteSeries.Haar.UnitaryNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/UnitaryNorm.lean"
  lines: "27-29"
  statement_hash: "8a3f2c8b788a"
  proof_hash: "8e35535c6247"
---

## Statement

For any index set $`n`$, let $`M_n(\mathbb R)`$ and $`M_n(\mathbb C)`$ denote the spaces of all $`n\times n`$ matrices over $`\mathbb R`$ and $`\mathbb C`$, respectively, with pointwise operations. We write $`\mathrm{sk}\colon M_n(\mathbb R)\to M_n(\mathbb C)`$ for the $`\mathbb R`$-linear map with defining entries

```math
(\mathrm{sk}(y))_{ab}=\begin{cases}
 i\,y_{aa}, & a=b,\\[4pt]
 \dfrac{(1+i)y_{ab}-(1-i)y_{ba}}{\sqrt{2}}, & a\ne b.
\end{cases}
```

Here real entries and the positive real square root $`\sqrt{2}`$ are viewed in $`\mathbb C`$. In the defining expression, the denominator on the diagonal is $`2`$, so the numerator $`2i\,y_{aa}`$ gives the displayed diagonal entry. The map is $`\mathbb R`$-linear: $`\mathrm{sk}(y+z)=\mathrm{sk}(y)+\mathrm{sk}(z)`$ for all $`y,z\in M_n(\mathbb R)`$ and $`\mathrm{sk}(ry)=r\mathrm{sk}(y)`$ for all $`r\in\mathbb R`$ and $`y\in M_n(\mathbb R)`$. Its values are skew-Hermitian, but it is regarded as a map into all of $`M_n(\mathbb C)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/UnitaryNorm.lean#L27-L29)

```lean
/-- The real linear map sending a real matrix y to the skew-hermitian matrix with entries i·y_aa
on the diagonal and ((1+i)y_ab − (1−i)y_ba)/√2 off it. -/
noncomputable def skewOfReal :
  Matrix n n ℝ →ₗ[ℝ] Matrix n n ℂ := by use! (fun y ↦ Matrix.of fun a b ↦ ((1 +
  Complex.I) * y a b - (1 - Complex.I) * y b a) / ite (a = b) 2 √2) <;> simp [funext_iff] <;> grind
```

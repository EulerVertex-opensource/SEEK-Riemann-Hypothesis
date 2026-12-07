---
type: definition
title: "Holomorphicity of a prescribed weight"
status: draft
depends_on: []
uses_definitions: [grh_u_sign, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsHolOfWeight"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "171-174"
  statement_hash: "7b68b9360999"
  proof_hash: "8b68dec9027a"
---

## Statement

This property says that a function on a finite product of indefinite unitary groups admits a single function on the ambient matrix space that is complex analytic at every permitted product and satisfies the prescribed weight identity there.

Let $`n`$ and $`\Phi`$ be finite sets, let $`\varepsilon,\varepsilon':n\to\mathbb Z^\times=\{\pm1\}`$, let $`o:n\to\mathbb Z`$, and let $`u:\Phi\to(n\to\mathbb Z)`$. Write $`M=\mathrm{Mat}_{n\times n}(\mathbb C)`$ and
```math
J_s=\mathrm{diag}(s_i)_{i\in n},\qquad
U(J_\varepsilon)=\{g\in\mathrm{GL}_n(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\},
```
where $`g^*`$ is the conjugate transpose, so that $`U(J_\varepsilon)`$ is the indefinite unitary group of $`\varepsilon`$. Let $`F:(\Phi\to U(J_\varepsilon))\to\mathbb C`$. We say that $`F`$ is holomorphic of weight $`u`$ (for $`\varepsilon`$, $`o`$ and $`\varepsilon'`$) if there exists a function
```math
F':(\Phi\to M)\to\mathbb C
```
such that, for every $`h:\Phi\to U(J_\varepsilon)`$ and every $`b:\Phi\to M`$, the conditions
```math
\forall\tau\in\Phi,\quad
\bigl(\forall i,j\in n,\ o(j)< o(i)\Rightarrow (b_\tau)_{ij}=0\bigr)
\ \land\ \det(b_\tau)\ne0
```
and
```math
\forall\tau\in\Phi,\quad
h_\tau J_{\varepsilon'}=J_{\varepsilon'}h_\tau
\ \land\ 
b_\tau J_{\varepsilon'}=J_{\varepsilon'}b_\tau
```
imply, on setting $`z_\tau=h_\tau b_\tau`$, that $`F'`$ is complex analytic at $`z`$ in the full ambient space $`\Phi\to M`$ and
```math
F'(z)=\left(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{\,u(\tau)(i)}\right)F(h).
```
The first condition places each $`b_\tau`$ in the group $`\mathsf B_o`$ of invertible block upper-triangular matrices, with blocks indexed by the level sets of $`o`$ in increasing order. The second says that $`h_\tau`$ and $`b_\tau`$ lie in the block-diagonal subalgebra $`\mathfrak k_{\varepsilon',\mathbb C}`$. The product over $`i`$ is the diagonal monomial $`\mathrm{diag}(b_\tau)^{u(\tau)}`$. If $`o`$ is injective on each sign block of $`\varepsilon'`$, the admissible matrices are upper triangular within each sign block, so their diagonal entries are nonzero and multiply componentwise. In that case the monomial is a character. Here group elements are identified with their underlying matrices. Complex analyticity means having a convergent complex power-series expansion at the point. The parameter $`\varepsilon'`$ defaults to the constant function $`1`$. A zero diagonal entry raised to a negative integer has value $`0`$, since this takes the inverse of a positive power of zero, by item 1 of the [total-function conventions](grh_formalization_conventions.md). Its zeroth power is $`1`$. Empty products equal $`1`$. Neither finite set is required to be nonempty, and no injectivity or ordering condition on $`o`$ is assumed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L171-L174)

```lean
def IsHolOfWeight (u : Φ → _) (F : _ → ℂ) (ε' : n → ℤˣ := 1) := ∃ F', ∀ h b : Φ → _,
  (∀ τ, IsBorelMatrix o (b τ)) →
  (∀ τ, ↑(h τ : USign ε) ∈ blockDiagAlg ε' ∧ b τ ∈ blockDiagAlg ε') → letI z τ := h τ * b τ
  AnalyticAt ℂ F' z ∧ F' z = (∏ τ, diagChar (u τ) (b τ)) * F h
```

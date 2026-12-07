---
type: lemma
title: "Holomorphic extension of left-translated products of weight minors"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_is_hol_of_weight, grh_weight_minors, grh_is_k_dominant]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isHolOfWeight_weightMinors"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "86-89"
  statement_hash: "6da73e538219"
  proof_hash: "4875eaa72e93"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index sets, let $`\varepsilon,\varepsilon'\colon n\to\{1,-1\}`$, and let $`o\colon n\to\mathbb Z`$ and $`u\colon\Phi\to(n\to\mathbb Z)`$. Assume that $`o`$ is injective. Let $`a\in M_n(\mathbb C)`$. Assume that for every $`\tau\in\Phi`$ and every $`i,j\in n`$ with $`\varepsilon'_i=\varepsilon'_j`$ and $`o(i)< o(j)`$, one has $`u(\tau)_j\le u(\tau)_i`$; that is, each $`u(\tau)`$ is $`K`$-dominant for the order $`o`$ with respect to the signs $`\varepsilon'`$. Assume also that $`\det a\ne0`$.

For a sign vector $`s`$, put $`D_s=\mathrm{diag}(s)`$ and $`U_s=\{h\in\mathrm{GL}_n(\mathbb C):h^*D_sh=D_s\}`$, where $`h^*`$ is the conjugate transpose. For $`w\colon n\to\mathbb Z`$ and $`x\in M_n(\mathbb C)`$, the [weight minors](../definitions/grh_weight_minors.md) of $`x`$ are
```math
m_w(x)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\det(x_{S_t,S_t})}{d_t(x)},\qquad S_t=\{i\in n:w_i\ge t\},\qquad d_t(x)=\begin{cases}\det x,&t\le0,\\1,&t>0.\end{cases}
```
Here the finite product over $`\mathbb Z`$ multiplies the factors different from $`1`$ if there are finitely many, and has value $`1`$ otherwise. The empty minor has determinant $`1`$, and division by zero has value $`0`$.

The function $`F\colon U_\varepsilon^\Phi\to\mathbb C`$ given by $`F(g)=\prod_{\tau\in\Phi}m_{u(\tau)}(a g_\tau)`$ is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$ relative to $`o`$ and $`\varepsilon'`$. Explicitly, there exists a function $`\widetilde F\colon M_n(\mathbb C)^\Phi\to\mathbb C`$ such that for every $`h\in U_\varepsilon^\Phi`$ and every $`b\in M_n(\mathbb C)^\Phi`$ satisfying, for each $`\tau\in\Phi`$,

- $`\det b_\tau\ne0`$ and $`(b_\tau)_{ij}=0`$ whenever $`o(j)< o(i)`$,
- both $`h_\tau`$ and $`b_\tau`$ commute with $`D_{\varepsilon'}`$,

$`\widetilde F`$ is complex analytic at $`z=(h_\tau b_\tau)_{\tau\in\Phi}`$ and satisfies
```math
\widetilde F(z)=\left(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{\,u(\tau)_i}\right)F(h).
```
The powers are integer powers, with the inverse of zero defined as zero.

## Proof

Take $`\widetilde F(y)=\prod_{\tau\in\Phi}m_{u(\tau)}(ay_\tau)`$. Each $`m_{u(\tau)}`$ is a finite product of principal minors divided by powers of the determinant, hence analytic at matrices of nonzero determinant, and $`\det(ah_\tau b_\tau)\ne0`$, so $`\widetilde F`$ is analytic at $`z`$. Fix $`\tau`$ and write $`x=ah_\tau`$, $`b=b_\tau`$, $`w=u(\tau)`$ and $`D=\mathrm{diag}(b_{ii})`$. If $`j\in S_t`$ and $`b_{ij}\ne0`$, commutation with $`D_{\varepsilon'}`$ gives $`\varepsilon'_i=\varepsilon'_j`$, and triangularity gives $`o(i)\le o(j)`$. Equality forces $`i=j`$ by injectivity of $`o`$. In the strict case dominance gives $`w_i\ge w_j`$. Thus $`i\in S_t`$, so only indices in $`S_t`$ contribute to the restricted product $`(xb)_{S_t,S_t}=x_{S_t,S_t}b_{S_t,S_t}`$. In the order induced by $`o`$, both $`b`$ and its restriction are upper triangular. Hence $`\det b=\prod_i b_{ii}\ne0`$, and the restricted determinant is $`\prod_{i\in S_t}b_{ii}`$. It follows that $`xb`$ and $`Dx`$ have the same determinant and the same principal minor on every $`S_t`$, so $`m_w(xb)=m_w(Dx)`$.

Put $`B=\sum_i|w_i|`$. Since $`-B\le w_i\le B`$ and both $`x`$ and $`Dx`$ are invertible, the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) applies to both matrices with bounds $`-B,B`$. Scaling row $`i`$ by $`b_{ii}`$ multiplies the determinant term $`(\det x)^{-B}`$ by $`b_{ii}^{-B}`$ and contributes one factor $`b_{ii}`$ for each threshold $`-B< t\le w_i`$. Each $`b_{ii}`$ is nonzero, so its total exponent is $`-B+(w_i+B)=w_i`$, including when $`w_i<0`$. Thus $`m_w(xb)=m_w(x)\prod_i b_{ii}^{w_i}`$, with both sides equal to $`1`$ for empty $`n`$. Multiplying over $`\tau`$ gives the asserted formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean#L86-L89)

```lean
lemma isHolOfWeight_weightMinors a (hw : ∀ τ, IsKDominant ε' o (u τ)) (ha : a.det ≠ 0 := by simp) :
  IsHolOfWeight ε o u (fun g ↦ ∏ τ, weightMinors (u τ) (a * g τ)) ε' := ⟨∏ τ, (weightMinors (u τ) <|
  a * proj (R := ℂ) τ ·), fun h b T k ↦ ⟨by fun_prop (disch := aesop), by simp_all [← mul_assoc,
  (hw _).weightMinors_mul_borel ho, field, -IsBorelMatrix]⟩⟩
```

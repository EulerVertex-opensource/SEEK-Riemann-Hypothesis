---
type: definition
title: "An upper bound for the integrality index of a family of rows"
status: draft
depends_on: [grh_data_rows, grh_data_theta, grh_integral_forms, grh_m_fold_twist, grh_good_forms, grh_space_y, grh_iota_at_level, grh_weyl_gauge, grh_columns_y, grh_last_entry]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.IndexLe"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "130-132"
  statement_hash: "fc8667254de6"
  proof_hash: "41006f80e6f7"
uses_definitions: []
---

## Statement

For fixed parameters $`P`$ and admissible data $`D`$ for $`P`$, we say that a family of rows $`y`$ has integrality index at most $`\delta`$ if a single real-valued error function bounds every finite partial sum by $`\delta`$ and permits the following integral changes of rows at every prime and every place.

Let $`n\in\mathbb N`$, let $`y=(y_0,\ldots,y_{n-1})`$ be a family of elements of the [space of rows](grh_data_rows.md) $`\mathcal R_D`$, and let $`\delta\in\mathbb R`$. The exact definition is that $`y`$ has integrality index at most $`\delta`$ if and only if
```math
\begin{aligned}
\exists \eta:\mathbb N\to\mathbb R,\;&
\left(\forall U\subseteq\mathbb N\text{ finite},\ \sum_{l\in U}\eta(l)\le\delta\right)\\
&\land\ \forall l\in\mathbb N\text{ prime},\ \forall\,l\text{-adic places }\iota_l,\
\forall\vartheta\in \mathrm{Twist}^{(m)},\\
&\qquad \gcd(l,\mathrm{N}(\vartheta))=1\ \Longrightarrow\\
&\qquad \exists u\in M_n(\mathcal O_{\iota_l}),\quad
\exp(-\eta(l))\le\left\|\iota_l(\det u)\right\|\\
&\hspace{105pt}\land\ \forall i\in\{0,\ldots,n-1\},\quad
\Theta_\vartheta\!\left(\sum_{k=0}^{n-1}u_{ik}\,y_k\right)
\in\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota_l).
\end{aligned}
```
Here an $`l`$-adic place is a ring homomorphism $`\iota_l:\mathbb C\to\mathbb C_l`$, and
```math
\mathcal O_{\iota_l}=\{z\in\mathbb C:\|\iota_l(z)\|\le1\}
```
is the valuation subring of $`\mathbb C`$ defined by $`\iota_l`$. The determinant is viewed in $`\mathbb C`$ before applying $`\iota_l`$, and scalar multiplication of rows uses the inclusion $`\mathcal O_{\iota_l}\subseteq\mathbb C`$. Both matrix indices range over $`\{0,\ldots,n-1\}`$. The twists $`\vartheta`$ range over the $`m`$-fold [twists](grh_m_fold_twist.md) of $`D`$, with $`m`$ the number of theta lifts of $`D`$, and $`\mathrm{N}(\vartheta)`$ is the product of the norms of the tame level places of $`\vartheta`$.

The row space is $`\mathcal R_D=\mathcal F_D^{\mathrm{good}}(Y_0)`$, the [good forms](grh_good_forms.md) on the [chosen framed space](grh_space_y.md) $`Y_0`$, and $`\Theta_\vartheta`$ is the [level-valued lift](grh_data_theta.md), the [theta-lift chain at the prescribed level](grh_iota_at_level.md) $`\iota^{\mathrm{lev}}_{\vartheta}`$ composed with the inclusion of this row subspace. In its target space of level forms, membership of a form $`\varphi`$ in the [integral forms](grh_integral_forms.md) $`\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota_l)`$ means
```math
\forall g,\qquad \lVert\varphi(g)\rVert_{\iota_l,g}\le1,
\qquad \kappa=c_Y,\quad \epsilon=e_m,
```
where $`g`$ ranges over the finite adelic group of that level-form space, $`\lVert\cdot\rVert_{\iota_l,g}`$ is the $`l`$-adic [Weyl gauge](grh_weyl_gauge.md) for the weights $`\kappa`$ and $`\epsilon`$, $`c_Y`$ is the [number of columns](grh_columns_y.md) for the weight on $`Y_m`$, and $`e_m`$ is the [determinant exponent](grh_last_entry.md) at $`m`$.

The function $`\eta`$ is chosen before all primes, places, and twists; the matrix may depend on all three. There is no separate nonnegativity or summability requirement on $`\eta`$. Finite sets $`U`$ include the empty set and may contain nonprimes. The definition also allows $`n=0`$, with empty sums equal to $`0`$ and the empty determinant equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L130-L132)

```lean
def Data.IndexLe {n} (y : Fin n → D.rows) δ := ∃ e : ℕ → ℝ, (∀ U, ∑ l ∈ U, e l ≤ δ) ∧
  ∀ l [Fact l.Prime] (ι : PadicPlace l) ϑ, l.Coprime ϑ.levelNorm → ∃ u :
  Matrix _ _ embValRing, (-e l).exp ≤ ‖ιₚ u.det‖ ∧ ∀ i, D.Θ ϑ (∑ k, u i k • y k) ∈ integralForms ι
```

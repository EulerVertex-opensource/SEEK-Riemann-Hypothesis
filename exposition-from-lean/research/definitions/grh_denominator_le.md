---
type: definition
title: "Determinant denominator bound for projected tested forms"
status: draft
depends_on: [grh_integral_forms, grh_is_tested, grh_cm_type_2, grh_weil_data, grh_aux_pair_2, grh_chosen_gl, grh_form_v, grh_weyl_gauge, grh_hecke_poly_on_forms, grh_test_value, grh_aux_pair_det_exp, grh_aux_pair_kappa, grh_fin_place, grh_group_alg_action, grh_level_places_places, grh_padic_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "DenominatorLe"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "50-53"
  statement_hash: "e20a0c50691a"
  proof_hash: "d6eb221c6f7c"
uses_definitions: [grh_inner_at]
---

## Statement

The determinant denominator bound requires a uniform $`\ell`$-adic bound on determinants of pairings with orthogonal projections, for families satisfying the specified integrality and testing conditions.

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md) and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$, let $`r,n`$ be finite index sets, let $`\ell`$ be a prime natural number, and fix
```math
\iota:\mathbb C\overset{\sim}{\longrightarrow}\overline{\mathbb Q}_\ell,\qquad O\text{ an auxiliary pair for }(E,r,n),\qquad e_0\in\mathbb C[\mathcal G^{\mathrm{ch}}_{O,r}],\qquad Z\leq_{\mathbb C}\mathcal F_V.
```
Here $`O`$ is an [auxiliary pair](grh_aux_pair_2.md), $`\mathcal G^{\mathrm{ch}}_{O,r}`$ is the [product of general linear groups at the chosen places](grh_chosen_gl.md) of $`O`$, $`\mathcal F_V`$ is the space of [algebraic forms at auxiliary level](grh_form_v.md), $`\iota`$ is a ring isomorphism onto the fixed algebraic closure $`\overline{\mathbb Q}_\ell`$ of $`\mathbb Q_\ell`$, and $`e_0`$ is an arbitrary element of the indicated group algebra. Let $`\mathrm{pr}_Z:\mathcal F_V\to \mathcal F_V`$ be the orthogonal projection onto $`Z`$ followed by inclusion in $`\mathcal F_V`$. For $`\beta\in\mathbb R`$, we say that the projected denominators of $`(\iota,O,e_0,Z)`$ are at most $`\beta`$ if
```math
\begin{aligned}
&\forall d\in\mathbb N,\quad \dim_{\mathbb C}Z=d\ \Longrightarrow\\
&\forall y,y':\{0,\ldots,d-1\}\to \mathcal F_V,\\
&\bigl(\forall a\in\{0,\ldots,d-1\},\ \forall j\text{ an }\ell\text{-adic place},\ y_a\in \mathcal A_{\kappa_O,e_O}^{\mathrm{int}}(j)\bigr)\ \Longrightarrow\\
&\bigl(\forall b\in\{0,\ldots,d-1\},\ y'_b\in \mathcal A_{\kappa_O,e_O}^{\mathrm{int}}(j_\iota)\ \text{and}\ y'_b\text{ is tested for }(e_0,Z^\perp)\bigr)\ \Longrightarrow\\
&\left\|\iota\!\left(\det\left[\langle y_a,\mathrm{pr}_Zy'_b\rangle_{\mathbb C}\right]_{a,b=0}^{d-1}\right)\right\|
\leq \exp\!\left(d\,\bigl(|r|\beta\bigr)\right).
\end{aligned}
```
An $`\ell`$-adic place $`j`$ of $`\mathbb C`$ consists of a ring homomorphism $`j:\mathbb C\to\mathbb C_\ell`$. The distinguished place is the composite of $`\iota`$ with the inclusion of $`\overline{\mathbb Q}_\ell`$ in its completion $`\mathbb C_\ell`$:
```math
j_\iota=\bigl(\overline{\mathbb Q}_\ell\hookrightarrow\mathbb C_\ell\bigr)\circ\iota.
```
Here $`\mathcal A_{\kappa_O,e_O}^{\mathrm{int}}(j)\subseteq\mathcal F_V`$ is the module of [integral forms](grh_integral_forms.md) at $`j`$: its underlying set consists of forms $`\varphi`$ satisfying
```math
\forall g,\qquad \lVert\varphi(g)\rVert_{j,g}\leq1,
```
where $`\lVert\cdot\rVert_{j,g}`$ is the [Weyl gauge](grh_weyl_gauge.md) with the level and weight parameters of $`\mathcal F_V`$. It is a submodule over the valuation subring obtained by pulling back the $`\ell`$-adic valuation along $`j`$.

For a complex subspace $`W\leq \mathcal F_V`$, being [tested](grh_is_tested.md) for $`(e_0,W)`$ means precisely
```math
v\text{ is tested for }(e_0,W)\quad:\Longleftrightarrow\quad
\forall w\in\Sigma_f(E)\text{ with }\overline w\ne w\text{ and }w\notin S\cup\overline S,\qquad
v\in\left(\mathrm{im}\rho_O(e_0)\cap\ker\bigl(H_{O,w}(X_O(w))\bigr)\cap W\right)^\perp,
```
where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, $`S`$ is the set of level places of $`O`$ and $`S\cup\overline S`$ its conjugation closure, $`\rho_O(e_0)`$ is the group algebra action of $`e_0`$, $`H_{O,w}`$ is the [Hecke polynomial operator on auxiliary-pair forms](grh_hecke_poly_on_forms.md), and $`X_O(w)`$ is the [test value](grh_test_value.md) of $`O`$ at $`w`$.
Thus the definition uses this predicate with $`W=Z^\perp`$. On $`\mathcal F_V`$, the complex inner product is the [index-normalized level-form pairing](grh_inner_at.md) at the identity automorphism of $`\mathbb C`$, taken at the auxiliary level of $`O`$. It includes the index of the auxiliary level subgroup in the standard lattice stabilizer. It is conjugate-linear in its first argument and linear in its second, and it determines every orthogonal complement and the projection $`\mathrm{pr}_Z`$ above. The norm in the determinant inequality is the norm on $`\overline{\mathbb Q}_\ell`$. Natural numbers in the exponential are cast to real numbers. The families are arbitrary and need not be bases or lie in $`Z`$. The level-form space $`\mathcal F_V`$ is finite-dimensional, so $`\dim_{\mathbb C}Z`$ is the ordinary complex dimension of its subspace $`Z`$, viewed as a natural number. For $`d=0`$, the indexing set is empty and the determinant is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L50-L53)

```lean
def DenominatorLe β := ∀ d, finrank ℂ Z = d → ∀ y y' : Fin d → _,
  (∀ a (j : PadicPlace ℓ), y a ∈ integralForms j) →
  (∀ b, y' b ∈ integralForms ⟨(algebraMap _ ℂ_[ℓ]).comp ι.toRingHom⟩ ∧ O.IsTested e₀ Zᗮ (y' b)) → ‖ι
  (of fun a b ↦ inner ℂ (y a) (Z.starProjection (y' b))).det‖ ≤ .exp (d * (Fintype.card r * β))
```

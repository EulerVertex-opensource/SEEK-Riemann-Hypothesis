---
type: definition
title: "Integral algebraic forms of fixed level at an ℓ-adic place"
status: draft
depends_on: [grh_integral_forms_at, grh_to_smooth_form, grh_weyl_gauge, grh_level_form, grh_gauge_le, grh_level_places, grh_place_at, grh_weyl_index, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.integralForms"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "186-188"
  statement_hash: "7730c4a86fed"
  proof_hash: "ca66e708a923"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau\in V_E^\infty`$, and let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](grh_level_places.md) consisting of finite chosen and twist index sets and a family $`(w_i)_{i\in I}`$ of [finite places](grh_place_at.md) of $`E`$ indexed by their disjoint union $`I`$. The combined family is injective and satisfies $`\overline{w_i}\ne w_j`$ for all $`i,j\in I`$. Write $`k_{w_i}`$ for the residue field of the completion of $`E`$ at $`w_i`$. Fix a subgroup $`H\le\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$, a multiplicative monoid homomorphism $`\chi:H\to\mathbb C`$, and weight data $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Let $`\ell\in\mathbb N`$ be prime and let $`j:\mathbb C\to\mathbb C_\ell`$ be the unital ring homomorphism specifying an $`\ell`$-adic place. Its valuation ring in $`\mathbb C`$ is

```math
\mathcal O_j=\{a\in\mathbb C\mid |j(a)|_\ell\le 1\}.
```

Write $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1\}`$ for the finite adelic unitary group of the standard definite Hermitian space $`I_n`$, where $`g^*`$ is conjugate transpose. Let $`I_{n,\kappa}`$ be the finite [Weyl index set](grh_weyl_index.md), whose elements are families of chosen standard fillings, one at each infinite place. Write $`\mathcal A_{\kappa,e}`$ for the space of [level forms](grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$. This is the complex space of functions $`\varphi:G_f(E,n)\to\mathbb C^{I_{n,\kappa}}`$ with open right stabilizer and rational equivariance $`\varphi(\gamma_f g)=\rho^{I_n}_{\kappa,e}(\gamma)\varphi(g)`$ for every rational unitary element $`\gamma`$ and every $`g\in G_f(E,n)`$. Here $`\gamma_f`$ is its finite adelic image and $`\rho^{I_n}_{\kappa,e}`$ is the [weight representation](grh_weight_rep.md) of $`I_n`$. The level condition is $`\varphi(gk)=\chi(\mathrm{red}(k))\varphi(g)`$ for all $`g\in G_f(E,n)`$ and all $`k\in K`$, where $`K`$ is the inverse image of $`H`$ under simultaneous reduction at the $`w_i`$ in the stabilizer of the standard finite adelic lattice, and $`\mathrm{red}:K\to H`$ is that reduction map.

For each $`\tau`$, let $`A_\tau(g)`$ be obtained from the matrix $`g^{-1}`$ by taking its component at the finite place induced by $`x\mapsto j(\Phi_\tau(\overline{x}))`$ and applying the continuous extension of this embedding to each entry. For $`\xi\in\mathbb C^{I_{n,\kappa}}`$ define the real-valued [Weyl gauge](grh_weyl_gauge.md) by

```math
\lVert\xi\rVert_{j,g}=\left\|\rho_{\kappa,e}\bigl((A_\tau(g))_\tau\bigr)\,(j\circ\xi)\right\|_{\infty,\ell}.
```

Here $`\rho_{\kappa,e}`$ is the Weyl matrix: the Schur matrix for $`\kappa`$ multiplied by $`\prod_\tau\det(A_\tau(g))^{e(\tau)}`$. The map $`j`$ is applied coordinatewise, and the norm is the maximum of the $`\ell`$-adic absolute values of the coordinates, with value zero for an empty coordinate set.

We write $`\mathcal A_{\kappa,e}^{\mathrm{int}}(j)`$ for the integral forms, the $`\mathcal O_j`$-submodule of $`\mathcal A_{\kappa,e}`$ with underlying set

```math
\mathcal A_{\kappa,e}^{\mathrm{int}}(j)=\{\varphi\in \mathcal A_{\kappa,e}\mid \forall g\in G_f(E,n),\ \lVert\varphi(g)\rVert_{j,g}\le 1\}.
```

The zero form, addition, and scalar multiplication are inherited from $`\mathcal A_{\kappa,e}`$, with scalars restricted along $`\mathcal O_j\subseteq\mathbb C`$. The submodule is the preimage, under the [inclusion](grh_to_smooth_form.md) of $`\mathcal A_{\kappa,e}`$ into the smooth algebraic forms $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ with these restricted scalars, of the module $`S^{\mathrm{int}}_{j,1}`$ of [forms integral](grh_integral_forms_at.md) at $`1`$ for the full space $`S=\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$. Here the group argument $`1`$ is the identity of $`G_f(E,n)`$, so the [gauge bound](grh_gauge_le.md) is taken at $`g\cdot1=g`$. The preimage has exactly the displayed underlying set, with its zero, addition, and scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L186-L188)

```lean
/-- The module, over the valuation ring of j: ℂ → ℂ_l, of forms φ with every value φ(g) of gauge
at most 1 for Weyl's lattice at g under j. -/
def integralForms : Submodule embValRing (S.LevelForm H χ κ e) :=
  .copy ((integralFormsAt ⊤ 1).comap (toSmoothForm.restrictScalars _)) {φ | ∀ g,
  weylGauge κ e g (φ g) ≤ 1} (by unfold integralFormsAt GaugeLe; aesop (add simp top_inf_eq))
```

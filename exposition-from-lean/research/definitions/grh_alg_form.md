---
type: definition
title: "Algebraic forms of weight $(\\kappa,e)$ on the standard definite unitary space"
status: draft
depends_on: [grh_smooth_form, grh_std_space_2, grh_weight_rep, grh_weyl_index, grh_std_tableau, grh_rank_at, grh_conj_weyl_matrix, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AlgForm"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "72-72"
  statement_hash: "6b7cdc8c84db"
  proof_hash: "5aba53155896"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\sigma_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set, and let $`V_E^\infty`$ be the set of infinite places of $`E`$. Fix arbitrary functions $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$.

The [standard definite space](grh_std_space_2.md) $`I_n`$ has Hermitian matrix $`J=1_n`$ and adelic point $`x=1_n`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and set

```math
\Gamma=\{\gamma\in\mathrm{GL}_n(E)\mid\gamma^*\gamma=1_n\},\qquad
G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1_n\}.
```

Here $`*`$ is conjugate transpose for the CM involution on $`E`$ and its extension to $`\mathbb A_{E,f}`$, respectively. Let $`\iota_f\colon\Gamma\to G_f`$ be the entrywise finite adelic embedding, and let $`\iota_\infty(\gamma)=(\sigma_w(\gamma))_{w\in V_E^\infty}`$, with each embedding applied entrywise.

Set $`W=\mathbb C^{I_{n,\kappa}}`$, the space of complex-valued functions on the [Weyl index set](grh_weyl_index.md) $`I_{n,\kappa}`$. An index is a family choosing at each $`w`$ a filling in the set $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa(w))`$ of [chosen standard tableaux](grh_std_tableau.md), with row set $`n`$, height parameter the [rank](grh_rank_at.md) $`|n|`$, and multiplicities $`\kappa(w)`$. The [weight representation](grh_weight_rep.md) $`\rho^{I_n}_{\kappa,e}\colon\Gamma\to\mathrm{GL}(W)`$ acts by the [matrix](grh_conj_weyl_matrix.md) of $`\overline\rho_{\kappa,e}(\iota_\infty(\gamma))`$ in the Weyl basis, so $`\rho^{I_n}_{\kappa,e}(\gamma)=\overline\rho_{\kappa,e}(\iota_\infty(\gamma))`$, where $`\overline\rho_{\kappa,e}`$ is the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md).

We write $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ for the space of algebraic forms of weight $`(\kappa,e)`$: the complex linear subspace of all functions $`\phi\colon G_f\to W`$ satisfying both conditions

```math
\{k\in G_f\mid \forall g\in G_f,\ \phi(gk)=\phi(g)\}\text{ is open in }G_f,
```

```math
\forall\gamma\in\Gamma\;\forall g\in G_f,\qquad
\phi(\iota_f(\gamma)g)=\rho^{I_n}_{\kappa,e}(\gamma)\phi(g).
```

Addition and complex scalar multiplication are pointwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L72-L72)

```lean
/-- Algebraic forms of weight (κ, e) on I_n: functions φ on the finite adelic unitary group with
open right stabiliser and φ(γg) = ρ(γ)φ(g) for rational γ, ρ = `Space.weightRep`. -/
abbrev AlgForm := SmoothForm (stdSpace E n).embFin (weightRep κ e _)
```

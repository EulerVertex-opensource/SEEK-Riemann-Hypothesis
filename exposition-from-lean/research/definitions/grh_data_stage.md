---
type: definition
title: "Space of smooth algebraic forms at stage $j$"
status: draft
depends_on: [grh_alg_form, grh_data_x, grh_data_kappa, grh_last_entry, grh_tops, grh_weyl_index, grh_rank_at, grh_weight_rep, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Stage"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "74-74"
  statement_hash: "900047686ee6"
  proof_hash: "9ff1a97e600c"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, and $`j\in\mathbb N`$. Let $`E`$ be the field attached to $`D`$, the cyclotomic extension of the imaginary quadratic field $`K`$ of $`P`$ of order $`N_1(s)`$, where $`s`$ is the exponent of $`D`$, and let $`\Phi`$ be the set of infinite places of $`E`$. Let $`k`$ and $`t`$ be the natural numbers attached to $`D`$, and $`n_j=k+j(t+1)`$. The stage index set $`X_j`$ is the disjoint union of $`\{i\in\mathbb N:i<\max(n_j-1,0)\}`$ and a singleton indexing the last basis vector.

The weight is $`(\kappa,e_j)`$. For $`\tau\in\Phi`$ and a natural-number column height $`q`$, the column multiplicity is

```math
\kappa(\tau,q)=
\begin{cases}
a & q=1\text{ and }\tau\in \mathrm{Tops},\\
0 & q=1\text{ and }\tau\notin \mathrm{Tops},\\
\max\!\left(w(1,\tau)-\left\lfloor\dfrac{k+t+1}{2}\right\rfloor,0\right) & q\ne 1\text{ and }q=k,\\
\max(h-(t+1),0) & q\ne 1,\ q>k,\text{ and }t+1\mid q-k,\\
0 & \text{otherwise}.
\end{cases}
```

Here $`a`$ is the rounded weight scale of $`D`$, $`\mathrm{Tops}`$ is the set of [infinite places with trivial class modulo](grh_tops.md) $`N_0`$, $`w(1,\tau)`$ is the weight of $`D`$ at stage $`1`$ and $`\tau`$, and $`h`$ is the gap of $`D`$. The determinant exponent is the integer

```math
e_j(\tau)=
\begin{cases}
0 & j=0,\\
\left\lfloor\dfrac{n_{j-1}}{2}\right\rfloor-w(j,\tau) & j\ge 1.
\end{cases}
```

Let $`I=I_{X_j,\kappa}`$ be the [set of families of chosen standard fillings](grh_weyl_index.md) that choose one of the project's standard tableaux at each $`\tau\in\Phi`$, with row index set $`X_j`$, height range given by the [number of elements](grh_rank_at.md) $`|X_j|`$ of that row index set, and column multiplicities $`\kappa(\tau,\cdot)`$. Put $`W=\mathbb C^I`$. Let $`G_f`$ be the group of invertible $`X_j`$-indexed matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`*`$ is conjugate transpose. Let $`\Gamma`$ be the group given by the same condition over $`E`$, and let $`\iota_f:\Gamma\to G_f`$ be the finite adelic embedding. The action $`\rho_j`$ of $`\Gamma`$ on $`W`$ is the [weight representation](grh_weight_rep.md) $`\rho^{V}_{\kappa,e_j}`$ for the standard definite Hermitian space $`V`$ with identity Gram matrix and standard lattice. It is obtained by applying the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e_j}`$ of weight $`(\kappa,e_j)`$ to the tuple of matrices given by the chosen complex embedding of $`E`$ at each infinite place.

We write $`\mathcal A^{\mathrm{sm}}_j`$ for the complex linear subspace of functions $`f:G_f\to W`$, with pointwise operations, consisting exactly of those $`f`$ satisfying both

```math
 f(\iota_f(\gamma)g)=\rho_j(\gamma)f(g)
 \qquad\text{for every }\gamma\in\Gamma\text{ and }g\in G_f
```

and the condition that the right stabilizer $`\{u\in G_f:f(gu)=f(g)\text{ for every }g\in G_f\}`$ is open in $`G_f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L74-L74)

```lean
/-- The space of smooth algebraic forms on X_j of weight (κ, e_j), with e_j = `Data.lastEntry` j. -/
abbrev Stage := AlgForm (D.X j) D.κ (D.lastEntry j)
```

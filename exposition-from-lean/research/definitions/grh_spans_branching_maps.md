---
type: definition
title: "Spanning the space of branching maps"
status: draft
depends_on: [grh_block_scalar, grh_weyl_rep, grh_weyl_index_fam, grh_is_std_tableau_set, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SpansBranchingMaps"
  module: "Lib.GLn.Branching.Branching"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/Branching.lean"
  lines: "139-141"
  statement_hash: "a745e0cb1a33"
  proof_hash: "02020fe9ceea"
uses_definitions: []
---

## Statement

Let $`\Phi`$ be a finite set, and let $`n=(n_\tau)_{\tau\in\Phi}`$ and $`N=(N_\tau)_{\tau\in\Phi}`$ be families of finite sets. For each $`\tau`$, fix a bijection $`\iota_\tau:n_\tau\sqcup\{*\}\to N_\tau`$. Let $`\kappa,\kappa_0:\Phi\to(\mathbb N\to\mathbb N)`$ and $`e_0,e:\Phi\to\mathbb Z`$. For a family of finite sets $`m`$ and column data $`\lambda`$, write $`I_{m,\lambda}`$ for the [Weyl index set](grh_weyl_index_fam.md). An element of this index set chooses, for each $`\tau`$, a filling in a fixed finite set chosen once among the [standard tableau sets](grh_is_std_tableau_set.md) for row labels $`m_\tau`$. The filling assigns an $`h`$-tuple of row labels to each of $`\lambda_\tau(h)`$ columns for each $`0\le h<|m_\tau|`$.

For $`b\in\prod_{\tau\in\Phi}\mathrm{GL}(m_\tau,\mathbb C)`$ and $`d:\Phi\to\mathbb Z`$, write $`\rho^m_{\lambda,d}`$ for the [determinant-twisted Weyl representation](grh_weyl_rep.md)

```math
\rho^m_{\lambda,d}(b)=\left(\prod_{\tau\in\Phi}\det(b_\tau)^{d_\tau}\right)S_{\lambda}\bigl((b_\tau)_{\tau\in\Phi}\bigr),
```

where $`S_\lambda`$ is the [Schur matrix](grh_schur_2.md) applied to the family of underlying matrices. Write $`\mathrm{diag}(g_\tau,1)`$ for the [block diagonal matrix](grh_block_scalar.md) with blocks $`g_\tau`$ and the $`1\times 1`$ matrix $`[1]`$, with both indices transported by $`\iota_\tau`$.

Let $`A`$ be a complex matrix with row index $`I_{n,\kappa_0}`$ and column index $`I_{N,\kappa}`$. We say that $`A`$ spans the branching maps (for $`\iota,e_0,e`$) if the following holds. For every complex matrix $`T`$ with those same indices, suppose that for every $`g\in\prod_{\tau\in\Phi}\mathrm{GL}(n_\tau,\mathbb C)`$ satisfying $`g_\tau^*g_\tau=I_{n_\tau}`$ for each $`\tau`$, where $`*`$ denotes conjugate transpose, there exists $`x\in\prod_{\tau\in\Phi}\mathrm{GL}(N_\tau,\mathbb C)`$ whose underlying matrix at each $`\tau`$ is $`\mathrm{diag}(g_\tau,1)`$ and for which

```math
T\,\rho^N_{\kappa,e}(x)=\rho^n_{\kappa_0,e_0}(g)\,T.
```

Then there exists $`a\in\mathbb C`$ such that $`T=aA`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/Branching.lean#L139-L141)

```lean
/-- The property of A that every complex matrix T with Tρ_{κ,e}(diag(g,1)) = ρ_{κ₀,e₀}(g)T for
all tuples g of unitary matrices (ρ = `weylRep`) is a scalar multiple of A. -/
def SpansBranchingMaps := ∀ T, (∀ g : ∀ _, GL _ ℂ, (∀ τ, (g τ).1ᴴ * (g τ).1 = 1) → ∃ x,
    (∀ τ, (x τ).1 = blockScalar ι (g · |>.1) 1 τ) ∧ T * weylRep κ e x = weylRep κ₀ e₀ g * T) →
  ∃ a : ℂ, T = a • A
```

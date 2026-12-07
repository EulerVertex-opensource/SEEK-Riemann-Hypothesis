---
type: definition
title: "Bounded automorphic form of type $e$"
status: draft
depends_on: [grh_g_inf_2, grh_space_2, grh_std_form_2, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsForm"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "174-176"
  statement_hash: "c74db32be1fe"
  proof_hash: "2f29c7cb4df2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and fix a [Hermitian space with a chosen adelic point](grh_space_2.md) $`V=(J,x)`$ for $`(E,n,s)`$. Here $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`x^*J_{\mathbb A_E}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A_E}`$ is the entrywise adelic image of $`J`$ and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Let $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))`$ be the [archimedean unitary group](grh_g_inf_2.md), let $`G_f`$ be the unitary group of the identity matrix over the finite adeles of $`E`$, and set $`G=G_\infty\times G_f`$. Write $`\Gamma_V`$ for the image in $`G`$ of the rational unitary group of $`J`$ under the adelic embedding followed by conjugation $`u\mapsto x^{-1}ux`$. Write $`\mu_\infty`$ for the product measure on $`G_\infty`$. The measure on each unitary factor is the [Cayley-chart Haar measure](grh_haar_u.md) $`\mu_{\mathrm{diag}(s)}`$.

For $`e:G_\infty\to\mathbb C`$ and $`F:G\to\mathbb C`$, we say that $`F`$ is a bounded automorphic form of type $`e`$ on $`V`$ if the following conditions hold.

1. $`F`$ is continuous on $`G`$.
2. For every $`\gamma\in\Gamma_V`$ and every $`g\in G`$, $`F(\gamma g)=F(g)`$.
3. There exists an open subgroup $`K\le G_f`$ such that for every $`k\in K`$ and every $`g\in G`$, $`F(g(1,k))=F(g)`$.
4. There exists $`C\in\mathbb R`$ such that for every $`g\in G`$, $`|F(g)|\le C`$.
5. If $`e`$ is Bochner integrable with respect to $`\mu_\infty`$, then $`R_\infty(e)F=F`$ as functions on $`G`$, where $`R_\infty`$ is the right convolution over $`G_\infty`$: for every $`g\in G`$,

```math
(R_\infty(e)F)(g)=\int_{G_\infty} e(h)F\bigl(g(h,1)\bigr)\,d\mu_\infty(h).
```

Conditions 1 to 3 say that $`F`$ is automorphic for $`V`$. The integral uses the convention that a nonintegrable integrand has integral zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L174-L176)

```lean
/-- F is a form of type e, for a function e on G_∞: F is automorphic, bounded, and R(e)F = F if
e is integrable. -/
structure IsForm (e : GInf E s → ℂ) (F : G E s → ℂ) extends V.IsAutomorphic F where
  bounded : ∃ C, ∀ g, ‖F g‖ ≤ C
  realConv_eq : Integrable e → realConv e F = F
```

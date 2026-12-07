---
type: definition
title: "Polynomial annihilation of a Frobenius–Galois pair"
status: draft
depends_on: [grh_is_pot_crys, grh_linear_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsKilledBy"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "113-113"
  statement_hash: "bf8e75bba4de"
  proof_hash: "1a9a7b4f23d4"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and $`T`$ an $`R`$-module equipped with a compatible $`\mathbb Z_p`$-module structure via $`\mathbb Z_p\to R`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Fix $`s\in\Gamma`$, $`m\in\mathbb N`$, and $`P\in R[X]`$.

Write $`B=B_{\mathrm{cris}}`$ for the period ring $`B^+[1/\mu]`$ (Colmez’s $`B_{\max}`$), and put $`V=B\otimes_{\mathbb Z_p}T`$. Let $`D_{\mathrm{pcris}}(\rho)`$ be the set of $`d\in V`$ for which there exists a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that $`(j(g)\otimes\rho(g))(d)=d`$ for every $`g\in\Gamma`$ with $`j(g)\in U`$.

Let $`\beta_{s,m}`$ [↗](grh_linear_frob.md) be the chosen $`B`$-linear endomorphism of $`V`$ agreeing on $`D_{\mathrm{pcris}}(\rho)`$ with the $`\mathbb Z_p`$-linear map given on pure tensors by $`b\otimes t\mapsto \varphi^m(j(s)(b))\otimes\rho(s)(t)`$, where $`\varphi`$ is Frobenius on $`B`$. If there is no such extension, the choice returns an arbitrary $`B`$-linear endomorphism. For $`a\in R`$, let $`L_a\in\mathrm{End}_B(V)`$ act by $`L_a(b\otimes t)=b\otimes(at)`$.

For $`P(X)=\sum_{i=0}^{N}a_iX^i`$, we say that $`P`$ kills $`\beta_{s,m}`$ on $`\rho`$ if $`\rho`$ is [potentially crystalline](grh_is_pot_crys.md) and $`P(\beta_{s,m})=0`$. Explicitly, the two conditions are

```math
\mathrm{span}_B D_{\mathrm{pcris}}(\rho)=V
\qquad\text{and}\qquad
\sum_{i=0}^{N}L_{a_i}\circ\beta_{s,m}^{\,i}=0
\quad\text{in }\mathrm{End}_B(V),
```

where powers are taken under composition and $`\beta_{s,m}^{0}=\mathrm{id}_V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L113-L113)

```lean
/-- The polynomial P over R kills (s, m): T is potentially crystalline and P(β_{s,m}) = 0 on
B⊗T, the coefficients acting through T. -/
def IsKilledBy P := IsPotCrys ρ ∧ Polynomial.eval₂ (coefEnd R T) (linearFrob ρ s m) P = 0
```

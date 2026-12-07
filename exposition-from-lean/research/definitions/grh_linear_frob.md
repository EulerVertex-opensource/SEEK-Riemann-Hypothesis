---
type: definition
title: "Chosen linear extension of the Frobenius–Galois action on crystalline periods"
status: draft
depends_on: [lib_amax_bmax, grh_frob_gal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "linearFrob"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "105-106"
  statement_hash: "c5cb402f28f3"
  proof_hash: "260e497617b9"
---

## Statement

Let $`p`$ be a prime natural number and let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and let $`T`$ be an abelian group with $`R`$- and $`\mathbb Z_p`$-module structures satisfying the scalar tower condition for $`\mathbb Z_p\to R`$. Fix an $`R`$-linear representation $`\rho`$ of $`\Gamma`$ on $`T`$.

Write $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ for [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$, where $`B^+=A_{\max}[1/p]`$, and put $`V=B\otimes_{\mathbb Z_p}T`$. The $`B`$-module structure on $`V`$ is multiplication in the first tensor factor. Define

```math
D_{\mathrm{pcris}}(\rho)=\bigl\{d\in V\mid \exists U\text{ a neighborhood of }1\text{ in }G_p,\ \forall g\in\Gamma,\ j(g)\in U\implies (j(g)\otimes\rho(g))(d)=d\bigr\}.
```

Here $`j(g)\otimes\rho(g)`$ is the $`\mathbb Z_p`$-linear operator sending $`b\otimes t`$ to $`j(g)(b)\otimes\rho(g)(t)`$, using the Galois action on $`B`$.

For $`s\in\Gamma`$ and $`m\in\mathbb N`$, let $`A_{s,m}`$ be the $`\mathbb Z_p`$-linear endomorphism of $`V`$ given on pure tensors by

```math
A_{s,m}(b\otimes t)=\varphi^m\bigl(j(s)(b)\bigr)\otimes\rho(s)(t),
```

where $`\varphi`$ is the Frobenius on $`B`$ and $`\varphi^0`$ is the identity. We write $`\beta_{s,m}`$ for an element of $`\mathrm{End}_B(V)`$ chosen to satisfy

```math
\forall d\in D_{\mathrm{pcris}}(\rho),\qquad \beta_{s,m}(d)=A_{s,m}(d).
```

If a $`B`$-linear endomorphism satisfying this condition exists, $`\beta_{s,m}`$ is one of them. Otherwise $`\beta_{s,m}`$ is an unspecified element of $`\mathrm{End}_B(V)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L105-L106)

```lean
/-- β_{s,m}: a chosen B-linear endomorphism of B⊗T agreeing with φ^m j(s) ⊗ ρ(s) on D_pcris(T),
if one exists (arbitrary otherwise). -/
def linearFrob := Classical.epsilon fun β : End Bcris _ ↦ ∀ d ∈ Dpcris ρ,
  β d = tensorAction _ (⟨.ofAdd m, toGp s⟩ : FrobGal) (ρ s) d
```

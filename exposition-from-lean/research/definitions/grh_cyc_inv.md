---
type: definition
title: "Inverse $\\ell$-adic cyclotomic character of $\\mathrm{Gal}(\\Omega/E)$ with values in a $\\mathbb Z_\\ell$-algebra $\\Lambda$"
status: draft
source:
  kind: note
  location: "Appendix A, item A.214 of the paper"
depends_on: [grh_cyc_char_in]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "cycInv"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "83-83"
---

## Statement

The map $`\chi_{\Lambda}^{-1}`$ is the pointwise inverse of the $`\ell`$-adic cyclotomic character of $`\mathrm{Gal}(\Omega/E)`$, viewed as a monoid homomorphism into the $`\mathbb Z_\ell`$-algebra $`\Lambda`$.

**Scope and conventions.** $`\ell`$ is a prime, $`E`$ is a CM number field with a fixed embedding into $`\Omega=\overline{\mathbb Q}`$, and $`\Lambda`$ is a commutative ring that is a $`\mathbb Z_\ell`$-algebra. Write $`\Gamma=\mathrm{Gal}(\Omega/E)`$. The definition is independent of $`e,\nu`$.

Let $`\chi_\ell:\Gamma\to\mathbb Z_\ell^\times`$ be the cyclotomic character, namely the restriction to $`\Gamma`$ of the $`\ell`$-adic cyclotomic character $`\chi_{\mathrm{cyc}}\colon\mathrm{Gal}(\Omega/\mathbb Q)\to\mathbb Z_\ell^\times`$. Let $`\iota:\mathbb Z_\ell\to\Lambda`$ be the structure map. Then $`\chi_{\Lambda}`$ is the homomorphism

```math
\chi_{\Lambda}:\Gamma\to\Lambda^\times,\qquad g\mapsto \iota(\chi_\ell(g)).
```

The definition is

```math
\chi_{\Lambda}^{-1}:\Gamma\to^{*}\Lambda,\qquad \chi_{\Lambda}^{-1}(g)=\big(\chi_{\Lambda}(g)^{-1}\big)\in\Lambda .
```

The inverse is taken in the commutative group $`\Lambda^\times`$, so it is pointwise inversion. The inverse character is the composition of the monoid homomorphism $`\Gamma\to\Lambda^\times`$, $`g\mapsto\chi_{\Lambda}(g)^{-1}`$, with the coercion $`\Lambda^\times\to\Lambda`$. Equivalently, $`\chi_{\Lambda}^{-1}(g)=\iota(\chi_\ell(g)^{-1})`$, and $`\chi_{\Lambda}^{-1}(gh)=\chi_{\Lambda}^{-1}(g)\,\chi_{\Lambda}^{-1}(h)`$.

The upstream formalization uses the following definition.

- The $`\ell`$-adic cyclotomic character with values in the units of an algebra [↗](grh_cyc_char_in.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L83-L83)

```lean
def cycInv := (Units.coeHom _).comp (cycCharIn (Γ := Gal(Ω/E)) Λ Ω ℓ)⁻¹
```

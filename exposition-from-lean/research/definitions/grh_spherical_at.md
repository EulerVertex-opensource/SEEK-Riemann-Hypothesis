---
type: definition
title: "Submodule of vectors spherical at a finite place"
status: draft
source:
  kind: note
  location: "Appendix A, item A.286 of the paper"
depends_on: [grh_gf_at_place, grh_max_compact_at]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "sphericalAt"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "30-30"
---

## Statement

For a representation of the finite adelic unitary group, the vectors spherical at a finite place are those fixed by every element of the integral subgroup whose components away from that place and its conjugate are the identity.

Let $`n`$ be a finite index type, $`E`$ a CM number field, $`A`$ a commutative ring, $`W`$ an $`A`$-module, and $`\pi:G\to\mathrm{End}_A(W)`$ a representation, where

```math
G=G_f(E,n)=U(1_n,\mathbb A_f(E)).
```

For any finite place $`w`$ of $`E`$, set

```math
K_0=K_f(E,n)=\mathrm{GL}_n(\widehat{\mathcal O}_E)\cap G,
\qquad
K_w=K_0\cap\bigcap_{\substack{u\in\Sigma_f(E)\\u\ne w\;\land\;\overline{u}\ne w}}
\ker({r^{G_f}}_u).
```

Here the intersection defining $`K_0`$ means restriction of the integral general linear subgroup to $`G`$, $`\overline{u}`$ denotes the conjugate of the finite place $`u`$, and $`{r^{G_f}}_u`$ is the [finite-place component homomorphism (Definition A.117)](grh_gf_at_place.md) at $`u`$. The $`A`$-submodule of vectors spherical at $`w`$ is the fixed submodule

```math
W^{K_w}
=
\{v\in W:\ \forall k\in K_w,\ \pi(k)(v)=v\}.
```

Its addition and scalar multiplication are inherited from $`W`$. The character defining the level space is the constant character $`k\mapsto1_A`$, so its condition $`\pi(k)(v)=1_A\cdot v`$ is precisely the displayed fixed-vector condition. There is no split-place hypothesis on $`w`$ and no nonemptiness hypothesis on $`n`$.

Deeper direct dependencies in the upstream formalization, whose natural-language translations are omitted from the paper and available in the companion repository and offline Proof Atlas.

- [Integral adelic unitary subgroup supported at a finite place and its conjugate](grh_max_compact_at.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L30-L30)

```lean
noncomputable abbrev sphericalAt w := levelSpace π (maxCompactAt n w)
```

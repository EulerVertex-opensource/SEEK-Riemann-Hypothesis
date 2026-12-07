---
type: definition
title: "Absolute Galois group of the field attached to D"
status: draft
source:
  kind: note
  location: "Appendix A, item A.534 of the paper"
depends_on: [grh_parameters_2, grh_data_2, grh_data_e, grh_unram_cm_field]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "AbsGal"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "25-25"
---

## Statement

Let $`P=(N_0,d)`$ be an admissible parameter pair ([Definition A.363 on admissible parameter pairs](grh_parameters_2.md), so $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$), and let $`D`$ be an admissible datum over $`P`$ ([Definition A.373 on admissible data](grh_data_2.md)), with tower exponent $`s=s_D\in\mathbb N`$. Let $`E=E_D=E(P,s)`$ be the CM number field attached to $`D`$ ([Definition A.351 on the CM field attached to the datum](grh_data_e.md)), namely the splitting field over $`K=\mathbb Q(i\sqrt d)`$ of the $`N_1`$-th cyclotomic polynomial $`\Phi_{N_1}`$, where $`N_1=N_0\cdot 3^{\ell_3(s)+5}\cdot 2^s`$ with $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$ and $`\ell_3(0)=0`$. Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`\mathbb Q(\zeta_{N_1 d})\subseteq\Omega`$ be the cyclotomic subfield fixed by the subgroup of $`\mathrm{Gal}(\Omega/\mathbb Q)`$ fixing every $`(N_1 d)`$-th root of unity.

Let $`j_{P,s}\colon E\hookrightarrow\mathbb Q(\zeta_{N_1 d})`$ be the chosen $`\mathbb Q`$-algebra embedding into the cyclotomic field of order $`N_1 d`$, and let

```math
\iota\colon E\xrightarrow{j_{P,s}}\mathbb Q(\zeta_{N_1 d})\hookrightarrow\Omega
```

be its composition with the canonical inclusion into $`\Omega`$. This fixed $`\mathbb Q`$-embedding makes $`\Omega`$ an $`E`$-algebra. Moreover, since $`18480\mid N_0`$ and $`3\mid 3^{\ell_3(s)+5}`$, we have $`11\cdot 5040=3\cdot 18480\mid N_1`$, so $`5040\mid N_1`$; raising a primitive $`N_1`$-th root of unity in $`E`$ to the $`(N_1/5040)`$-th power yields a primitive $`5040`$-th root of unity in $`E`$. Thus $`\iota`$ equips the CM number field $`E`$ with the specified embedded stably unramified CM field structure ([Definition A.210 on embedded stably unramified CM fields](grh_unram_cm_field.md)) whose algebra structure map is $`\iota\colon E\hookrightarrow\Omega`$.

The absolute Galois group attached to $`D`$ is the group of $`E`$-algebra automorphisms of $`\Omega`$ with respect to this fixed embedding $`\iota`$:

```math
G_E(D):=\mathrm{Gal}(\Omega/E)=\mathrm{Aut}_{E}(\Omega)=\{\sigma:\Omega\xrightarrow{\sim}\Omega\text{ a field automorphism}\mid \forall x\in E,\ \sigma(\iota(x))=\iota(x)\},
```

with group operation composition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L25-L25)

```lean
abbrev AbsGal := Gal(Ω/D.E)
```

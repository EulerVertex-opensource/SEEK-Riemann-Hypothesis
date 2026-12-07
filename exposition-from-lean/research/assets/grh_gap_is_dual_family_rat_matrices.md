---
type: lemma
title: "Trace characters form a dual family for the rational matrix lattice"
status: draft
source:
  kind: note
depends_on: [lib_adele_ring_self_dual]
uses_definitions: [grh_is_dual_family_2, grh_std_add_char, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isDualFamily_ratMatrices"
  module: "Lib.Adelic.Adeles.AdeleSelfDual"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleSelfDual.lean"
  lines: "35-40"
---

## Statement

Let $`E`$ be a totally complex number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, let $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, and let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md), applied entrywise to matrices. Let $`m,n`$ be finite index sets and let $`\psi_E`$ be the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$, viewed as a complex-valued function. For $`M\in E^{n\times m}`$ define $`\chi_M\colon\mathrm{Mat}_{m\times n}(\mathbb A_E)\to\mathbb C`$ by

```math
\chi_M(x)=\psi_E\bigl(\mathrm{tr}(\iota(M)\,x)\bigr).
```

Then $`(\chi_M)_{M\in E^{n\times m}}`$, indexed by the additive group $`E^{n\times m}`$, is a [dual family](../definitions/grh_is_dual_family_2.md) for the rational matrix lattice $`\mathrm{Mat}_{m\times n}(E)\subseteq\mathrm{Mat}_{m\times n}(\mathbb A_E)`$.

## Proof

For $`M\in E^{n\times m}`$ and $`x\in\mathrm{Mat}_{m\times n}(\mathbb A_E)`$,
```math
\mathrm{tr}(\iota(M)\,x)=\sum_{j\in n}\sum_{i\in m}\iota(M_{ji})\,x_{ij}.
```
We check the six conditions of a dual family.

Conditions 2, 3 and 4 hold because $`M\mapsto\mathrm{tr}(\iota(M)x)`$ and $`x\mapsto\mathrm{tr}(\iota(M)x)`$ are additive and $`\psi_E`$ is a character with values in the unit circle. For condition 1, $`\chi_M`$ is continuous because $`\psi_{E,f}`$ is continuous, the archimedean factor of $`\psi_E`$ is continuous, and $`x\mapsto\mathrm{tr}(\iota(M)x)`$ is continuous. For periodicity, if $`\gamma=\iota(X)`$ with $`X\in E^{m\times n}`$, then $`\mathrm{tr}(\iota(M)\gamma)=\iota(\mathrm{tr}(MX))`$, so it suffices that $`\psi_E(\iota(a))=1`$ for $`a\in E`$. This holds because $`E`$ is totally complex: $`\sum_{w}2\mathrm{Re}\Phi_w(a)=\mathrm{Tr}_{E/\mathbb Q}(a)`$, so the archimedean factor is $`\exp(-2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$, while $`\psi_{E,f}(\iota_f(a))=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$, where $`\iota_f\colon E\to\mathbb A_{E,f}`$ is the diagonal embedding into the finite adeles.

Both nondegeneracy conditions are tested on matrix units. For $`j\in n`$, $`i\in m`$ and $`b\in E`$, let $`M=bE_{ji}`$ have the single nonzero entry $`b`$ at $`(j,i)`$; then $`\chi_M(x)=\psi_E(\iota(b)x_{ij})`$.

Condition 5: if $`\chi_M(x)=1`$ for every $`M`$, then $`\psi_E(\iota(b)x_{ij})=1`$ for every $`b\in E`$, so $`x_{ij}\in\iota(E)`$ by [the characterization of diagonal adeles by the character](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md). Choosing $`X_{ij}\in E`$ with $`x_{ij}=\iota(X_{ij})`$ for all $`i,j`$ shows $`x\in\mathrm{Mat}_{m\times n}(E)`$.

Condition 6: suppose $`\chi_M(x)=1`$ for every $`x`$. For $`u\in\mathbb A_E`$ and $`i\in m`$, $`j\in n`$, let $`x=uE_{ij}`$ have the single nonzero entry $`u`$ at $`(i,j)`$. Then $`\chi_M(x)=\psi_E(\iota(M_{ji})u)=1`$ for every $`u`$, so $`\iota(M_{ji})=0`$ by [nondegeneracy of the standard character pairing](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md). Since $`\iota`$ is injective, $`M_{ji}=0`$, and hence $`M=0`$.

## Formalization

```lean
instance isDualFamily_ratMatrices :
  IsDualFamily (ratMatrices E m n) (stdAddChar E <| trace <| @map n m E _ · toAdele * ·) :=
```

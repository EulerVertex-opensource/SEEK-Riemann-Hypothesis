---
type: lemma
title: "A multiplier between period lattices is an isogeny of some degree"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_isogeny, grh_is_appell_humbert, grh_sigma_sign]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_isIsogeny_of_mul_mem_lattice"
  module: "Lib.CM.Sigma.SigmaFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/SigmaFunction.lean"
  lines: "90-93"
---

## Statement

Let $`L`$ and $`M`$ be period pairs with period lattices $`\Lambda_L`$ and $`\Lambda_M`$, and let $`a\in\mathbb C`$ satisfy $`ax\in\Lambda_M`$ for every $`x\in\Lambda_L`$. Then there is $`N\in\mathbb N`$ such that multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`L\to M`$ of degree $`N`$; that is, $`a\Lambda_L\subseteq\Lambda_M`$ and

```math
a\overline a\,\mathrm{area}(L)=N\mathrm{area}(M).
```

## Proof

**Conventions.** A period pair $`P`$ consists of two complex numbers $`\omega_1(P),\omega_2(P)`$ that are linearly independent over $`\mathbb R`$. Its period lattice is $`\Lambda_P=\mathbb Z\omega_1(P)+\mathbb Z\omega_2(P)`$, so $`x\in\Lambda_P`$ exactly when $`x=m\,\omega_1(P)+n\,\omega_2(P)`$ for some $`m,n\in\mathbb Z`$. In particular $`\omega_1(P),\omega_2(P)\in\Lambda_P`$. Write

```math
t_P=\mathrm{Im}\bigl(\overline{\omega_1(P)}\,\omega_2(P)\bigr)\in\mathbb R,
```

so that $`\mathrm{area}(P)=|t_P|`$, as in the definition of an [isogeny](../definitions/grh_is_isogeny.md).

**Claim 1 (imaginary part of $`\bar u v`$ on a lattice).** Let $`P`$ be a period pair and $`u,v\in\Lambda_P`$. Then $`\mathrm{Im}(\bar u v)=k\,t_P`$ for some $`k\in\mathbb Z`$.

*Proof of Claim 1.* Write $`\omega_1=\omega_1(P)`$, $`\omega_2=\omega_2(P)`$, $`u=m\omega_1+n\omega_2`$ and $`v=c\omega_1+d\omega_2`$ with $`m,n,c,d\in\mathbb Z`$. Since complex conjugation is additive and fixes integers, $`\bar u=m\overline{\omega_1}+n\overline{\omega_2}`$. Expanding,

```math
\bar u v=mc\,|\omega_1|^2+nd\,|\omega_2|^2+md\,\overline{\omega_1}\omega_2+nc\,\overline{\omega_2}\omega_1 .
```

The first two terms are real, so their imaginary part is $`0`$. The fourth factor satisfies $`\overline{\omega_2}\omega_1=\overline{\overline{\omega_1}\omega_2}`$, so its imaginary part is $`-t_P`$. The imaginary part is $`\mathbb R`$-linear and $`m,n,c,d`$ are real, hence

```math
\mathrm{Im}(\bar u v)=md\,t_P-nc\,t_P=(md-nc)\,t_P ,
```

and $`k=md-nc\in\mathbb Z`$ works. $`\square`$

**Main argument.** Put $`u=a\,\omega_1(L)`$ and $`v=a\,\omega_2(L)`$. Since $`\omega_1(L),\omega_2(L)\in\Lambda_L`$, the hypothesis gives $`u,v\in\Lambda_M`$. By Claim 1 applied to $`P=M`$, there is $`k\in\mathbb Z`$ with

```math
\mathrm{Im}(\bar u v)=k\,t_M .
```

On the other hand, $`\bar u v=\bar a a\,\overline{\omega_1(L)}\,\omega_2(L)`$ and $`\bar a a=|a|^2`$ is a real number, so

```math
\mathrm{Im}(\bar u v)=|a|^2\mathrm{Im}\bigl(\overline{\omega_1(L)}\,\omega_2(L)\bigr)=|a|^2\,t_L .
```

Hence $`|a|^2t_L=k\,t_M`$ in $`\mathbb R`$. Taking absolute values and using $`|a|^2\ge0`$,

```math
|a|^2\mathrm{area}(L)=|a|^2|t_L|=|k|\,|t_M|=|k|\mathrm{area}(M).
```

Let $`N=|k|\in\mathbb N`$. Since $`a\overline a=|a|^2`$, viewing the last real equality in $`\mathbb C`$ gives

```math
a\overline a\,\mathrm{area}(L)=N\mathrm{area}(M).
```

Together with the hypothesis $`ax\in\Lambda_M`$ for all $`x\in\Lambda_L`$, this is exactly the statement that multiplication by $`a`$ is an isogeny $`L\to M`$ of degree $`N`$. (The case $`a=0`$ is included: then $`u=v=0`$ and the construction may give $`N=0`$; no positivity of $`\mathrm{area}(M)`$ is needed, because the argument never divides by it.) $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/SigmaFunction.lean#L90-L93)

```lean
lemma exists_isIsogeny_of_mul_mem_lattice {M a} (ha : ∀ x ∈ L.lattice, a * x ∈ lattice M) : ∃ N,
  L.IsIsogeny M a N := (isAppellHumbert_hermitianForm.le_dualLattice (ha _ L.ω₁_mem_lattice) _
```

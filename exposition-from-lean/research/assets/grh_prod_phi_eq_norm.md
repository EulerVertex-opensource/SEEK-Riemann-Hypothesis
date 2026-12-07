---
type: lemma
title: "The relative norm from E to K is the product of the CM-type embeddings"
status: draft
source:
  kind: note
depends_on: [grh_phi_algebra_map, lib_norm_product_galois_conjugates]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_k, grh_parameters_e, grh_parameters_phi, grh_gal_of_place, grh_cm_type_2, grh_tower_deg]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.prod_phi_eq_norm"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "249-250"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`s\in\mathbb N`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ be the [imaginary quadratic field](../definitions/grh_parameters_k.md) of $`P`$, with inclusion $`\iota_{\mathbb C}\colon K\hookrightarrow\mathbb C`$, and let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K`$ of order $`N_1(P,s)`$ [↗](../definitions/grh_parameters_n1.md). Let $`V_E^\infty`$ be the [set of infinite places](../definitions/grh_parameters_phi.md) of $`E`$, let $`v\mapsto\sigma_v\in\mathrm{Gal}(E/K)`$ be the [isomorphism from places to Galois elements](../definitions/grh_gal_of_place.md), with $`\lambda\colon E\hookrightarrow\mathbb C`$ the fixed $`K`$-algebra embedding used there, and let $`\Phi_v=\lambda\circ\sigma_v\colon E\hookrightarrow\mathbb C`$ be the embedding chosen at $`v`$ by the [CM type structure](../definitions/grh_cm_type_2.md) of $`E`$. Then for every $`y\in E`$,

```math
\prod_{v\in V_E^\infty}\Phi_v(y)=\iota_{\mathbb C}\bigl(\mathrm{N}_{E/K}(y)\bigr).
```

## Proof

Write $`\iota_E\colon K\to E`$ for the structure map, $`\mathrm{Gal}(E/K)`$ for the group of $`K`$-algebra automorphisms of $`E`$, and $`N_1=N_1(P,s)`$.

**Claim 1.** $`E/K`$ is a finite Galois extension.

*Proof.* By definition, $`E`$ is a [splitting field](../definitions/grh_parameters_e.md) over $`K`$ of the $`N_1`$-th cyclotomic polynomial $`\Phi_{N_1}`$, where $`N_1=N_0\,3^{\ell_3(s)+5}2^s`$. The parameter record has $`N_0\mid 2(d+1)`$, and $`2(d+1)\neq0`$, so $`N_0\ge1`$ and therefore $`N_1\ge1`$. In $`\mathbb Z[X]`$, and hence in $`K[X]`$, $`\Phi_{N_1}`$ divides $`X^{N_1}-1`$. The polynomial $`g=X^{N_1}-1`$ is separable over $`K`$. Indeed, its derivative is $`g'=N_1X^{N_1-1}`$, and $`N_1\neq0`$ in $`K`$ because $`K`$ has characteristic $`0`$. So $`X\,g'-N_1\,g=N_1`$ is a nonzero constant, hence $`g`$ and $`g'`$ are coprime. A divisor of a separable polynomial is separable, so $`\Phi_{N_1}`$ is a nonzero separable polynomial over $`K`$. Part 1 of [Splitting fields of separable polynomials are Galois, and the norm is the product of the Galois conjugates](../library/lang_algebra/assets/lib_norm_product_galois_conjugates.md) now shows that $`E/K`$ is finite Galois. $`\square`$

**Claim 2.** For every $`y\in E`$,

```math
\iota_E\bigl(\mathrm{N}_{E/K}(y)\bigr)=\prod_{\sigma\in\mathrm{Gal}(E/K)}\sigma(y).
```

*Proof.* Claim 1 lets us apply part 2 of the [same library result](../library/lang_algebra/assets/lib_norm_product_galois_conjugates.md) to $`L/F=E/K`$. $`\square`$

**Claim 3.** For the identity element $`1`$ of the group $`\Phi`$, $`\Phi_1=\lambda`$. Moreover $`\lambda(\iota_E(x))=\iota_{\mathbb C}(x)`$ for every $`x\in K`$.

*Proof.* The [map](../definitions/grh_gal_of_place.md) $`v\mapsto\sigma_v`$ is a multiplicative isomorphism $`\Phi\to\mathrm{Gal}(E/K)`$, so it sends the identity of $`\Phi`$ to the identity automorphism: $`\sigma_1=\mathrm{id}_E`$. The [CM type structure](../definitions/grh_cm_type_2.md) on $`E`$ is defined by $`\Phi_v=\lambda\circ\sigma_v`$, so $`\Phi_1=\lambda`$. By [the chosen infinite-place embeddings restrict to the inclusion of the base field](grh_phi_algebra_map.md) at $`v=1`$, we get $`\iota_{\mathbb C}(x)=\Phi_1(\iota_E(x))=\lambda(\iota_E(x))`$ for all $`x\in K`$. $`\square`$

**Conclusion.** Fix $`y\in E`$. Apply the ring homomorphism $`\lambda\colon E\to\mathbb C`$ to Claim 2. A ring homomorphism preserves finite products, and Claim 3 with $`x=\mathrm{N}_{E/K}(y)\in K`$ applies, so

```math
\iota_{\mathbb C}\bigl(\mathrm{N}_{E/K}(y)\bigr)=\lambda\Bigl(\iota_E\bigl(\mathrm{N}_{E/K}(y)\bigr)\Bigr)=\prod_{\sigma\in\mathrm{Gal}(E/K)}\lambda(\sigma(y)).
```

The map $`v\mapsto\sigma_v`$ is a bijection from the finite set $`\Phi`$ onto $`\mathrm{Gal}(E/K)`$. Reindexing the finite product along it gives

```math
\prod_{\sigma\in\mathrm{Gal}(E/K)}\lambda(\sigma(y))=\prod_{v\in\Phi}\lambda(\sigma_v(y))=\prod_{v\in\Phi}\Phi_v(y),
```

where the last equality is the definition $`\Phi_v=\lambda\circ\sigma_v`$. Combining the two displays gives $`\prod_{v\in\Phi}\Phi_v(y)=\iota_{\mathbb C}(\mathrm{N}_{E/K}(y))`$. $`\blacksquare`$

## Formalization

```lean
lemma Parameters.prod_phi_eq_norm : ∏ v, Φ v y = Algebra.norm P.K y := by
```

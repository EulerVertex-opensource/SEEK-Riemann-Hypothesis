---
type: lemma
title: "The Bessel subgroup S normalizes the unipotent group U"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitri_group, grh_unitri_group_dual_row]
uses_definitions: [grh_split_gram, grh_fi_level, grh_bessel_u, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselS_le_normalizer_besselU"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "43-46"
  statement_hash: "0a9234b9775b"
  proof_hash: "23149b605b4a"
---

## Statement

Let $`R`$ be a commutative ring with involution and $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic planes. Take $`T`$ a Gram matrix on $`V_\varrho`$, and let $`G=U(J_T)`$ be the unitary group of the whole space, where $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$. The basis index set is $`\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$, with indices $`e_a`$, the middle indices, and $`e^*_a`$. The [level function](../definitions/grh_fi_level.md) is $`\mathrm{lev}(e_a)=a`$, $`\mathrm{lev}(m)=\varrho`$ for every middle index $`m`$, and $`\mathrm{lev}(e^*_a)=2\varrho-a`$. Set $`n=\varrho+1`$. Let $`\mathsf U=\{g\in G : g_{ij}=\delta_{ij}\text{ whenever }\mathrm{lev}(j)\le\mathrm{lev}(i)\}`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md). Let $`\mathsf S=Q_n`$ be the Bessel subgroup, where $`Q_n=\{g\in G : g_{ij}=\delta_{ij}\text{ whenever }\mathrm{lev}(j)\le\mathrm{lev}(i)\text{ and }(\max(\mathrm{fl}(j),\mathrm{lev}(j))< n\text{ or }n< n)\}`$. Here the [floor](../definitions/grh_floor_of.md) is $`\mathrm{fl}(e_a)=\mathrm{fl}(e^*_a)=a`$, $`\mathrm{fl}(k)=n`$ for every index $`k`$ of the basis of $`X_0`$, and $`\mathrm{fl}(z)=\varrho`$. Then $`\mathsf S\le N_G(\mathsf U)`$, the normalizer of $`\mathsf U`$ in $`G`$. That is, for all $`s\in\mathsf S`$ and $`y\in G`$, $`y\in\mathsf U`$ if and only if $`sys^{-1}\in\mathsf U`$.

## Proof

Every $`s\in\mathsf S`$ is block upper triangular for $`\mathrm{lev}`$: in a row $`i`$ not of the form $`e_a^*`$, the columns of smaller level are columns $`e_c`$, where the defining condition of $`\mathsf S`$ gives $`s_{ij}=\delta_{ij}=0`$, and the row $`e_a^*`$ of an element of $`Q_n`$ agrees with the identity row outside the columns $`e_b^*`$ with $`b< a`$, which have larger level. Since $`\mathsf U=G\cap N_{\mathrm{lev}}(R)`$ and conjugation by a block upper triangular matrix preserves the block upper unitriangular group $`N_{\mathrm{lev}}(R)`$, both $`sys^{-1}`$ and $`s^{-1}ys`$ lie in $`\mathsf U`$ for $`y\in\mathsf U`$, which gives the equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L43-L46)

```lean
lemma besselS_le_normalizer_besselU : T.besselS ≤ .normalizer T.besselU :=
  Subgroup.le_normalizer_iff.2 fun s h _ ↦ (conj_mem_unitriangular ((parabolic _).2 (x :=
  s) fun _ ↦ by have := (unitriGroup_dual_row h (a := ·) (by lia))
                simp_all [mem_unitriGroup]; grind) ·.out)
```

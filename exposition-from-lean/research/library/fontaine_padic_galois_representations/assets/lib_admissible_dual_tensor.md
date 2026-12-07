---
type: theorem
title: "Admissible representations are stable under tensor products and duals"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Theorem 3.14 with Definitions 3.9, 3.12, §3.1.2, p. 67-69 (PDF p. 77-79); B_cris regular: Proposition 8.7, §8.1.2, p. 195 (PDF p. 205); Frobenius compatibility only for D_st, Remark 8.53, p. 214 (PDF p. 224), dual phi-module (iii), p. 198 (PDF p. 208), D_cris = D_st^{N=0}: Lemma 8.12(3), p. 197 (PDF p. 207) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a topological group and let $`B`$ be a topological $`\mathbb Q_p`$-algebra that is a domain, with a continuous action of $`G`$ by ring automorphisms. Suppose $`B`$ is $`(\mathbb Q_p,G)`$-regular: $`B^G=(\mathrm{Frac}B)^G=:E`$, and every nonzero $`b\in B`$ such that the line $`\mathbb Q_pb`$ is $`G`$-stable is a unit of $`B`$. For a finite-dimensional continuous $`\mathbb Q_p`$-representation $`V`$ of $`G`$ put $`D_B(V)=(B\otimes_{\mathbb Q_p}V)^G`$. Then the natural map $`B\otimes_ED_B(V)\to B\otimes_{\mathbb Q_p}V`$ is injective, so $`\dim_ED_B(V)\le\dim_{\mathbb Q_p}V`$, and $`V`$ is called $`B`$-admissible when equality holds. The $`B`$-admissible representations form a full subcategory stable under subobjects, quotients, direct sums, tensor products and duals $`V^\vee=\mathrm{Hom}_{\mathbb Q_p}(V,\mathbb Q_p)`$, and on it the natural maps
```math
D_B(V)\otimes_ED_B(V')\xrightarrow{\ \sim\ }D_B(V\otimes_{\mathbb Q_p}V'),\qquad D_B(V^\vee)\xrightarrow{\ \sim\ }\mathrm{Hom}_E(D_B(V),E)
```
are isomorphisms.

For a finite extension $`K`$ of $`\mathbb Q_p`$ with maximal unramified subextension $`K_0`$, Fontaine's crystalline period ring $`B_{\mathrm{cris}}`$ is $`(\mathbb Q_p,G_K)`$-regular with $`E=K_0`$, and the isomorphisms above commute with the Frobenius $`\varphi`$. Hence tensor products and duals of crystalline representations of $`G_K`$ are crystalline, with the [crystalline period functor](../definitions/lib_crystalline_representation.md) $`D_{\mathrm{cris}}`$ of the dual equal to the dual $`K_0`$-vector space with the contragredient Frobenius.

---
type: definition
title: "The local reciprocity map via the invariant and the cup product"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Characterization: Ch. XIV, §1, Prop. 3 and Cor., p. 205 (PDF p. 210), from Ch. XI, §3, Prop. 2 (***), pp. 169-170 (PDF pp. 175-176); definition: Ch. XIII, §4, pp. 196-197 (PDF pp. 201-202); Frobenius/inertia: Ch. XIII, §4, Prop. 13 and Cor., pp. 197-198 (PDF pp. 202-203); Ch. XIV, §6, Cor. 2 ii), p. 219 (PDF p. 224)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a nonarchimedean local field (a field complete for a discrete valuation with finite residue field), $`K^s`$ a separable closure, $`G_K=\mathrm{Gal}(K^s/K)`$ with its Krull topology, and $`G_K^{\mathrm{ab}}=G_K/\overline{[G_K,G_K]}`$ its topological abelianization. Let

```math
\mathrm{inv}_K\colon\mathrm{Br}(K)=H^2(G_K,K^{s\times})\xrightarrow{\ \sim\ }\mathbb Q/\mathbb Z
```

be the invariant isomorphism of local class field theory. For a continuous character $`\chi\in H^1(G_K,\mathbb Q/\mathbb Z)=\mathrm{Hom}_{\mathrm{cont}}(G_K,\mathbb Q/\mathbb Z)`$, with $`\mathbb Q/\mathbb Z`$ discrete, let $`\delta\chi\in H^2(G_K,\mathbb Z)`$ be its image under the connecting homomorphism of $`0\to\mathbb Z\to\mathbb Q\to\mathbb Q/\mathbb Z\to0`$; for $`x\in K^\times=H^0(G_K,K^{s\times})`$ the cup product $`x\cup\delta\chi`$ lies in $`\mathrm{Br}(K)`$.

The local reciprocity map is the unique homomorphism

```math
\mathrm{Art}_K\colon K^\times\to G_K^{\mathrm{ab}}
```

such that for every continuous character $`\chi`$ of $`G_K`$ and every $`x\in K^\times`$,

```math
\chi\bigl(\mathrm{Art}_K(x)\bigr)=\mathrm{inv}_K(x\cup\delta\chi).
```

It is unique because the continuous characters separate the points of the profinite abelian group $`G_K^{\mathrm{ab}}`$. With this normalization $`\mathrm{Art}_K`$ maps every uniformizer of $`K`$ to an element acting on the maximal unramified extension of $`K`$ as the arithmetic Frobenius, and maps $`\mathcal O_K^\times`$ onto the image of the inertia subgroup.

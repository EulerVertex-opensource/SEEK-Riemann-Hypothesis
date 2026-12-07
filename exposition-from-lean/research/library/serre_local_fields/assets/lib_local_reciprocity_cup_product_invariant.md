---
type: theorem
title: "Characters on the local reciprocity image via the cup product and the invariant"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. XIV, §1, definition of (χ, b) and Prop. 3, pp. 204-205 (PDF pp. 209-210); finite level: Ch. XI, §3, Prop. 2, formula (***), pp. 169-170 (PDF pp. 175-176); inv_K iso: Ch. XIII, §3, Prop. 6, p. 193 (PDF p. 198)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a nonarchimedean local field with separable closure $`\overline K`$ and absolute Galois group $`G_K`$, let $`\mathrm{inv}_K\colon\mathrm{Br}(K)=H^2(G_K,\overline K^\times)\to\mathbb Q/\mathbb Z`$ be the invariant map of local class field theory, and let $`\mathrm{Art}_K\colon K^\times\to G_K^{\mathrm{ab}}`$ be the local reciprocity map, with the normalizations of local class field theory via Galois cohomology. Let $`\chi\in H^1(G_K,\mathbb Q/\mathbb Z)=\mathrm{Hom}_{\mathrm{cont}}(G_K,\mathbb Q/\mathbb Z)`$, and let $`\delta\chi\in H^2(G_K,\mathbb Z)`$ be its image under the connecting homomorphism of $`0\to\mathbb Z\to\mathbb Q\to\mathbb Q/\mathbb Z\to0`$. For $`x\in K^\times=H^0(G_K,\overline K^\times)`$, the cup product $`x\cup\delta\chi`$ lies in $`\mathrm{Br}(K)`$, and

```math
\chi(\mathrm{Art}_K(x))=\mathrm{inv}_K(x\cup\delta\chi).
```

Since $`\mathrm{inv}_K`$ is an isomorphism, $`\chi(\mathrm{Art}_K(x))=0`$ if and only if $`x\cup\delta\chi=0`$ in $`\mathrm{Br}(K)`$.

In particular, let $`F`$ be a number field, $`w`$ a finite place of $`F`$ with completion $`F_w`$, and $`D_w\subseteq G_F`$ a decomposition group at $`w`$, identified with $`G_{F_w}`$ by a choice of embedding $`\overline F\to\overline F_w`$. For $`\chi\in H^1(G_F,\mathbb Q/\mathbb Z)`$ and $`x\in F_w^\times`$, $`\chi`$ vanishes on the image of $`x`$ under the local reciprocity map at $`w`$ if and only if the class $`x\cup\delta(\chi|_{D_w})`$ is zero in $`\mathrm{Br}(F_w)`$.

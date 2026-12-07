---
type: definition
title: "Crystalline $p$-adic representations"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Definition 8.9(ii) with (8.3) and Proposition 8.10(1), §8.1.2, p. 195-196 (PDF p. 205-206); regularity: Proposition 8.7, p. 195 (PDF p. 205); B-admissibility: Definitions 3.6, 3.13 and Theorem 3.14(1), §3.1, p. 66-68 (PDF p. 76-78); coefficient convention: Definition 9.33, p. 241 (PDF p. 251) and Remark 2.2(3)(ii), p. 48 (PDF p. 58) [numbering of the authors' 2022 manuscript]"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ inside an algebraic closure $`\overline K`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$, and let $`K_0`$ be the maximal unramified subextension of $`K/\mathbb Q_p`$. Let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring, a $`K_0`$-algebra with a continuous action of $`G_K`$ satisfying $`B_{\mathrm{cris}}^{G_K}=K_0`$. Let $`V`$ be a $`p`$-adic representation of $`G_K`$, that is a finite-dimensional $`\mathbb Q_p`$-vector space with a continuous $`\mathbb Q_p`$-linear action of $`G_K`$, and let $`G_K`$ act on $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ diagonally, $`g(b\otimes v)=g(b)\otimes g(v)`$. Put

```math
D_{\mathrm{cris}}(V)=(B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)^{G_K},
```

a $`K_0`$-vector space with $`\dim_{K_0}D_{\mathrm{cris}}(V)\le\dim_{\mathbb Q_p}V`$. The representation $`V`$ is crystalline if $`\dim_{K_0}D_{\mathrm{cris}}(V)=\dim_{\mathbb Q_p}V`$, that is, if $`V`$ is $`B_{\mathrm{cris}}`$-admissible. Since $`B_{\mathrm{cris}}`$ is [regular](../assets/lib_admissible_dual_tensor.md) for the pair $`(\mathbb Q_p,G_K)`$, the natural map

```math
\alpha_V\colon B_{\mathrm{cris}}\otimes_{K_0}D_{\mathrm{cris}}(V)\to B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V
```

is always injective, and $`V`$ is crystalline if and only if $`\alpha_V`$ is an isomorphism, equivalently if and only if the $`G_K`$-invariant elements of $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ span it as a $`B_{\mathrm{cris}}`$-module (for the action of $`B_{\mathrm{cris}}`$ on the left factor). A representation on a finite-dimensional vector space over a finite extension $`E`$ of $`\mathbb Q_p`$ is called crystalline if it is crystalline as a $`\mathbb Q_p`$-representation.

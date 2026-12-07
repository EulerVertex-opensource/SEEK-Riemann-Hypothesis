---
type: definition
title: "Potentially crystalline $p$-adic representations"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Def. 8.46 (potentially B-admissible), §8.3.1, p. 211 (PDF p. 221), with Def. 8.9(ii), p. 195 (PDF p. 205) and Def. 8.49 (potentially semi-stable), p. 212 (PDF p. 222); the term 'potentially crystalline' is used, not separately defined, in Prop. 9.7(1), p. 220 (PDF p. 230) [numbering of the authors' 2022 manuscript]"
depends_on: [lib_crystalline_representation, lib_dpcris]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ inside an algebraic closure $`\overline K`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$, and let $`V`$ be a $`p`$-adic representation of $`G_K`$ (a finite-dimensional $`\mathbb Q_p`$-vector space with a continuous linear $`G_K`$-action). The representation $`V`$ is potentially crystalline if there is a finite extension $`L`$ of $`K`$ in $`\overline K`$ such that the restriction $`V|_{G_L}`$ is a crystalline representation of $`G_L=\mathrm{Gal}(\overline K/L)`$. Equivalently, the elements of $`D_{\mathrm{pcris}}(V)=\bigcup_L(B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)^{G_L}`$, the elements of $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ fixed by an open subgroup of $`G_K`$, span $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ as a $`B_{\mathrm{cris}}`$-module; equivalently $`\dim_{\mathbb Q_p^{\mathrm{ur}}}D_{\mathrm{pcris}}(V)=\dim_{\mathbb Q_p}V`$. A representation over a finite extension $`E`$ of $`\mathbb Q_p`$ is potentially crystalline if it is so as a $`\mathbb Q_p`$-representation.

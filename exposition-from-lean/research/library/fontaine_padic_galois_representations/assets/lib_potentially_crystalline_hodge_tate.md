---
type: theorem
title: "Potentially crystalline representations are de Rham, hence Hodge–Tate"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "crystalline ⇒ semi-stable ⇒ de Rham: Propositions 8.10(2) and 8.11, §8.1.2, p. 196 (PDF p. 206); potentially B_dR-admissible = de Rham: Proposition 8.48 and paragraph after Definition 8.49, §8.3.1, p. 211-212 (PDF p. 221-222); de Rham ⇒ Hodge-Tate: Proposition 6.33, §6.2.4, p. 148 (PDF p. 158); Hodge-Tate decomposition: proof of Proposition 6.5 and Definition 6.6, §6.1, p. 137 (PDF p. 147), with Corollary 4.45, p. 105 (PDF p. 115) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$, let $`\mathbb C_p`$ be the completion of $`\overline K`$, and let $`\chi\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character. For $`k\in\mathbb Z`$ write $`\mathbb C_p(k)`$ for $`\mathbb C_p`$ with the action $`g\cdot x=\chi(g)^k g(x)`$. Let $`V`$ be a finite-dimensional $`\mathbb Q_p`$-vector space with a continuous linear action of $`G_K`$. Let $`B_{\mathrm{dR}}`$ be [Fontaine's de Rham period field](../../fontaine_corps_periodes_padiques/definitions/lib_bdr.md). Call $`V`$ de Rham if $`\dim_K(B_{\mathrm{dR}}\otimes_{\mathbb Q_p}V)^{G_K}=\dim_{\mathbb Q_p}V`$, and Hodge–Tate if $`\sum_{k\in\mathbb Z}\dim_K(\mathbb C_p(k)\otimes_{\mathbb Q_p}V)^{G_K}=\dim_{\mathbb Q_p}V`$.

1. Every crystalline representation is de Rham. For a finite extension $`L`$ of $`K`$, $`V`$ is de Rham if and only if $`V|_{G_L}`$ is de Rham. Hence every potentially crystalline representation (one whose restriction to $`G_L`$ is crystalline for some finite extension $`L`$ of $`K`$) is de Rham.
2. Every de Rham representation is Hodge–Tate.
3. $`V`$ is Hodge–Tate if and only if there are integers $`k_1,\dots,k_d`$, $`d=\dim_{\mathbb Q_p}V`$, and an isomorphism of $`\mathbb C_p`$-vector spaces with semilinear $`G_K`$-action

   $`\displaystyle \mathbb C_p\otimes_{\mathbb Q_p}V\;\cong\;\bigoplus_{j=1}^{d}\mathbb C_p(k_j).`$

   The multiset $`\{k_1,\dots,k_d\}`$ is then unique: the multiplicity of $`k`$ in it is $`\dim_K(\mathbb C_p(-k)\otimes_{\mathbb Q_p}V)^{G_K}`$. It is the multiset of Hodge–Tate weights of $`V`$, up to the sign convention ($`k_j`$ or $`-k_j`$) chosen for Hodge–Tate weights.

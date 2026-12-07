---
type: theorem
title: "The Tate twists of $\\mathbb Q_p$ are crystalline with one Hodge–Tate weight"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Lemma 9.5 and its proof, with Def. 9.4, §9.1.2, pp. 218-219 (PDF pp. 228-229); Prop. 9.3, p. 218 (PDF p. 228); phi(t) = pt, §7.1.3, p. 157 (PDF p. 167); t = log[eps] and g(t) = chi(g)t, §6.2.3, pp. 144-145 (PDF pp. 154-155); D_st(Q_p(1)) = K_0<1>, proof of Cor. 9.30, p. 237 (PDF p. 247) [numbering of the authors' 2022 manuscript]"
depends_on: [lib_t_galois_frobenius_action]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ with maximal unramified subextension $`K_0`$, let $`\chi\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character, let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring, and write $`B_{\mathrm{cris}}^+`$ and $`B_{\mathrm{dR}}^+`$ for the positive crystalline and de Rham period rings, respectively. Let $`t\in B_{\mathrm{cris}}^+\subset B_{\mathrm{dR}}^+`$ be Fontaine's element $`t=\log[\varepsilon]`$, where $`\varepsilon`$ is a compatible system of $`p`$-power roots of unity with nontrivial $`p`$-th root and $`[\varepsilon]`$ is its Teichmüller lift. For $`c\in\mathbb Z`$ let $`\mathbb Q_p(c)`$ be $`\mathbb Q_p`$ with $`g`$ acting by $`\chi(g)^c`$, with basis $`e_c=1`$. Then $`\mathbb Q_p(c)`$ is crystalline: the element $`t^{-c}\otimes e_c`$ of $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}\mathbb Q_p(c)`$ is fixed by $`G_K`$ and spans the [crystalline period module](../definitions/lib_crystalline_representation.md) $`D_{\mathrm{cris}}(\mathbb Q_p(c))`$ over $`K_0`$, and
```math
\varphi(t^{-c}\otimes e_c)=p^{-c}\,(t^{-c}\otimes e_c).
```
Here $`\varphi`$ is the Frobenius on $`B_{\mathrm{cris}}`$ acting on the first tensor factor.

The filtered module $`D_{\mathrm{dR}}(\mathbb Q_p(c))=K\,(t^{-c}\otimes e_c)`$ has a single jump: $`\mathrm{Fil}^iD_{\mathrm{dR}}=D_{\mathrm{dR}}`$ for $`i\le -c`$ and $`\mathrm{Fil}^iD_{\mathrm{dR}}=0`$ for $`i>-c`$. Finally $`\mathbb C_p\otimes_{\mathbb Q_p}\mathbb Q_p(c)=\mathbb C_p(c)`$, so $`\mathbb Q_p(c)`$ is Hodge–Tate with the single Hodge–Tate weight $`c`$ or $`-c`$, according to the sign convention.

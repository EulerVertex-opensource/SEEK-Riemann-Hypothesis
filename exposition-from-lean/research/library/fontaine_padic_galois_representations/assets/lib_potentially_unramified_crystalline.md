---
type: theorem
title: "Potentially unramified representations are potentially crystalline with Hodge–Tate weights 0"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Part 1: Prop. 9.3, §9.1.1, p. 218 (PDF p. 228); part 2: Prop. 9.7(1), §9.1.2, p. 220 (PDF p. 230); part 3: Prop. 4.44, §4.3.5, p. 105 (PDF p. 115) with Def. 3.6/3.13, pp. 66, 68 (PDF pp. 76, 78) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$, let $`\overline K`$ be an algebraic closure of $`K`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$ with inertia subgroup $`I_K`$, let $`\mathbb C_p`$ be the completion of $`\overline K`$, and let $`K_0`$ be the maximal unramified subextension of $`K/\mathbb Q_p`$. Let $`V`$ be a finite-dimensional $`\mathbb Q_p`$-vector space with a continuous linear action of $`G_K`$.

1. If $`V`$ is unramified, that is $`I_K`$ acts trivially on $`V`$, then $`V`$ is crystalline: $`D_{\mathrm{cris}}(V)=(B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)^{G_K}`$ has dimension $`\dim_{\mathbb Q_p}V`$ over $`K_0`$, where $`B_{\mathrm{cris}}`$ is Fontaine's crystalline period ring.
2. If $`I_K`$ acts on $`V`$ through a finite quotient, then there is a finite extension $`L`$ of $`K`$ in $`\overline K`$ such that $`I_L=I_K\cap G_L`$ acts trivially on $`V`$; hence $`V|_{G_L}`$ is crystalline and $`V`$ is potentially crystalline.
3. In the situation of 2, $`V`$ is Hodge–Tate with all Hodge–Tate weights equal to $`0`$: there is an isomorphism $`\mathbb C_p\otimes_{\mathbb Q_p}V\cong\mathbb C_p^{\dim V}`$ of $`\mathbb C_p`$-vector spaces with semilinear $`G_K`$-action, $`G_K`$ acting on $`\mathbb C_p^{\dim V}`$ coordinatewise.

---
type: theorem
title: "Crystallinity is preserved by duals with a cyclotomic twist"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Fontaine–Ouyang, Theorem 3.14(2), §3.1.2, pp. 68–69 (PDF pp. 78–79), with Proposition 8.7 and Definition 8.9(ii), §8.1.2, p. 195 (PDF p. 205); Lemma 9.5(1), §9.1.2, p. 219 (PDF p. 229); Proposition 9.10(3), §9.1.4, pp. 221–222 (PDF pp. 231–232); Definition 8.46 and the subsequent restriction assertion, §8.3.1, pp. 211–212 (PDF pp. 221–222) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ with absolute Galois group $`G_K`$, let $`E`$ be a finite extension of $`\mathbb Q_p`$, and let $`\chi_{\mathrm{cyc}}\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character. For a finite-dimensional continuous $`E`$-linear representation $`V`$ of $`G_K`$, call $`V`$ crystalline (resp. potentially crystalline) if its underlying $`\mathbb Q_p`$-representation is crystalline (resp. becomes crystalline on restriction to $`G_L`$ for some finite extension $`L/K`$). Then:

1. if $`V`$ and $`V'`$ are crystalline (resp. potentially crystalline), so are $`V\otimes_EV'`$ and the dual $`V^\vee=\mathrm{Hom}_E(V,E)`$;
2. for every $`c\in\mathbb Z`$, the character $`E(\chi_{\mathrm{cyc}}^{c})`$, that is $`E`$ with $`G_K`$ acting through $`\chi_{\mathrm{cyc}}^{c}`$, is crystalline.

Hence, if $`V`$ is crystalline (resp. potentially crystalline), $`c\in\mathbb Z`$, and $`W`$ is a representation of $`G_K`$ with a $`G_K`$-equivariant $`E`$-linear isomorphism $`W\cong\mathrm{Hom}_E(V,E)\otimes_E E(\chi_{\mathrm{cyc}}^{c})`$, then $`W`$ is crystalline (resp. potentially crystalline). The same holds for a $`G_K`$-stable $`\mathcal O_E`$-lattice $`T`$ in $`V`$, called crystalline when $`T[1/p]`$ is, and $`W=\mathrm{Hom}_{\mathcal O_E}(T,\mathcal O_E)(\chi_{\mathrm{cyc}}^{c})`$, since $`W[1/p]=\mathrm{Hom}_E(V,E)\otimes_EE(\chi_{\mathrm{cyc}}^{c})`$.

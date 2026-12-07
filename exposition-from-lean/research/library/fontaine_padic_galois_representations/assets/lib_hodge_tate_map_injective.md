---
type: theorem
title: "Injectivity of the Hodge–Tate map for C-representations"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Prop. 6.4, §6.1, p. 136 (PDF p. 146), with Thm. 3.14(1), §3.1.2, p. 68 (PDF p. 78) and Prop. 6.2, p. 136; for general C-representations only the k = 0 summand: Thm. 4.40, §4.3.4, p. 104 (PDF p. 114) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field of characteristic $`0`$, complete for a discrete valuation, with perfect residue field of characteristic $`p>0`$ (for example a finite extension of $`\mathbb Q_p`$). Let $`C`$ be the completion of an algebraic closure $`\overline K`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$, and let $`\chi\colon G_K\to\mathbb Z_p^\times`$ be the cyclotomic character. A $`C`$-representation of $`G_K`$ is a finite-dimensional $`C`$-vector space $`W`$ with a continuous semilinear action of $`G_K`$, that is $`g(cw)=g(c)\,g(w)`$ for $`g\in G_K`$, $`c\in C`$, $`w\in W`$. For $`k\in\mathbb Z`$ let $`W(k)`$ be $`W`$ with the action $`g\cdot w=\chi(g)^k g(w)`$, and let $`W\{k\}=W(k)^{G_K}`$, a $`K`$-vector space. Then the $`C`$-linear map
```math
\bigoplus_{k\in\mathbb Z}C(-k)\otimes_K W\{k\}\longrightarrow W,\qquad c\otimes w\longmapsto cw,
```
is $`G_K`$-equivariant and injective. In particular
```math
\sum_{k\in\mathbb Z}\dim_K W\{k\}\le\dim_C W,
```
so $`W\{k\}=0`$ for all but finitely many $`k`$.

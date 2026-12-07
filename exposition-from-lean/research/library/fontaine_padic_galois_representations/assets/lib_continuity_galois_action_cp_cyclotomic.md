---
type: proposition
title: "Continuity of the Galois action on C_p and of the cyclotomic character"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Extension to C: §4.1.2 before Question 4.8, p. 91 (PDF p. 101); continuous isometric action on C asserted implicitly in Example 10.3 with the standing hypotheses of §10.1.1, p. 257-258 (PDF p. 267-268); cyclotomic character: §2.1.2 (1), (2.5)-(2.9), p. 50 (PDF p. 60) with Definition 2.4 and Example 2.6, p. 48 (PDF p. 58); Definition 4.10, p. 93 (PDF p. 103) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`\overline{\mathbb Q}_p`$ be an algebraic closure of $`\mathbb Q_p`$, let $`\mathbb C_p`$ be its completion, and let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with its profinite (Krull) topology. Each $`\sigma\in G_p`$ extends uniquely by continuity to an isometric field automorphism of $`\mathbb C_p`$, and this defines an action of $`G_p`$ on $`\mathbb C_p`$.

1. The action map $`G_p\times\mathbb C_p\to\mathbb C_p`$, $`(\sigma,x)\mapsto\sigma(x)`$, is continuous for the profinite topology on $`G_p`$ and the $`p`$-adic topology on $`\mathbb C_p`$.
2. The $`p`$-adic cyclotomic character $`\chi_{\mathrm{cyc}}\colon G_p\to\mathbb Z_p^\times`$, characterized by $`\sigma(\zeta)=\zeta^{\chi_{\mathrm{cyc}}(\sigma)\bmod p^n}`$ for every $`n\ge1`$ and every $`p^n`$-th root of unity $`\zeta\in\overline{\mathbb Q}_p`$, is a continuous group homomorphism for the $`p`$-adic topology on $`\mathbb Z_p^\times`$.

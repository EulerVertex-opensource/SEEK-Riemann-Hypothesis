---
type: theorem
title: "Stickelberger's valuation of Gauss sums"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "Proposition 6.13 (case q = p), §6.2, p. 96 (PDF p. 110); setup pp. 87-88 and 95-96 (PDF pp. 101-102, 109-110); Lemma 6.12, p. 96"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`\zeta_p`$ be a primitive $`p`$-th root of unity, let $`\zeta_{p-1}`$ be a primitive $`(p-1)`$-th root of unity, and let $`L=\mathbb Q(\zeta_{p-1},\zeta_p)`$. Let $`\mathfrak P`$ be a prime of $`L`$ above $`p`$. Then $`\mathfrak P`$ has ramification index $`p-1`$ over $`p`$ and residue field $`\mathbb F_p`$, and $`v_{\mathfrak P}(\zeta_p-1)=1`$. Let $`\omega\colon\mathbb F_p^\times\to\mu_{p-1}`$ be the Teichmüller character at $`\mathfrak P`$, determined by $`\omega(x)\equiv x\pmod{\mathfrak P}`$. For a character $`\chi\colon\mathbb F_p^\times\to\mu_{p-1}`$ let

```math
g(\chi)=\sum_{x\in\mathbb F_p^\times}\chi(x)\,\zeta_p^{x}
```

be its Gauss sum. Then for every integer $`a`$ with $`0\le a< p-1`$,

```math
v_{\mathfrak P}\bigl(g(\omega^{-a})\bigr)=a,
```

that is, $`\mathrm{ord}\bigl(g(\omega^{-a})\bigr)=a/(p-1)`$ for the valuation $`\mathrm{ord}`$ at $`\mathfrak P`$ normalized by $`\mathrm{ord}(p)=1`$. The value does not depend on the choice of $`\zeta_p`$.

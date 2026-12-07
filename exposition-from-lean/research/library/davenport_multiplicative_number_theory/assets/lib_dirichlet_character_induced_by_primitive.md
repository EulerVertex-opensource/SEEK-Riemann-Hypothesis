---
type: theorem
title: "Every Dirichlet character is induced by a unique primitive character"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "§5 (Primitive Characters), pp. 35–36 (PDF pp. 46–47), display (2); uniqueness used without proof on p. 93 (PDF p. 104)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`N\ge1`$ be an integer and let $`\chi`$ be a Dirichlet character modulo $`N`$. A Dirichlet character modulo $`N`$ is called induced by a character $`\chi^*`$ modulo a divisor $`M`$ of $`N`$ if $`\chi(n)=\chi^*(n)`$ for every integer $`n`$ coprime to $`N`$ (and $`\chi(n)=0`$ otherwise); a character modulo $`M`$ is primitive if it is not induced by any character modulo a proper divisor of $`M`$. Then there is a unique divisor $`M`$ of $`N`$, the conductor of $`\chi`$, and a unique primitive character $`\chi^*`$ modulo $`M`$ such that $`\chi`$ is induced by $`\chi^*`$; that is,
```math
\chi=\chi^*\chi_0,
```
where $`\chi_0`$ is the principal character modulo $`N`$.

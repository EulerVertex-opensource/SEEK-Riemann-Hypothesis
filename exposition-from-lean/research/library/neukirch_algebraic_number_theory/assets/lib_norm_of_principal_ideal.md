---
type: theorem
title: "Norm of a principal ideal"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, §6, displayed identity before Prop. (6.1) (unnumbered, with proof), p. 34-35 (PDF p. 50-51)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with ring of integers $`\mathcal O_K`$. For a nonzero ideal $`\mathfrak a`$ of $`\mathcal O_K`$ let $`\mathfrak N(\mathfrak a)=(\mathcal O_K:\mathfrak a)`$ be its absolute norm. For every nonzero $`\alpha\in\mathcal O_K`$,

```math
\mathfrak N(\alpha\mathcal O_K)=|N_{K/\mathbb Q}(\alpha)|,
```

where $`N_{K/\mathbb Q}`$ is the field norm.

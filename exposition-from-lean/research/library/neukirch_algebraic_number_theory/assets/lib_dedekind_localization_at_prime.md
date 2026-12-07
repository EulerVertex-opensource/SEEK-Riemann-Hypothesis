---
type: theorem
title: "Localization of a Dedekind domain at a prime is the valuation ring of the prime"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, §11: Cor. (11.2), p. 66 (PDF p. 82); units of a local ring and Def. (11.3) with the valuation of a DVR, p. 67 (PDF p. 83); Prop. (11.5), p. 68 (PDF p. 84); v_𝔭 equals the exponent in the prime factorization, p. 69 (PDF p. 85)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathcal O`$ be a Dedekind domain with field of fractions $`E`$, let $`\mathfrak p`$ be a nonzero prime ideal of $`\mathcal O`$, and let $`v_{\mathfrak p}`$ be the $`\mathfrak p`$-adic valuation of $`E`$ (written multiplicatively, so that $`v_{\mathfrak p}(x)\le1`$ means that $`\mathfrak p`$ occurs with nonnegative exponent in $`x\mathcal O`$, and $`v_{\mathfrak p}(0)=0`$). Then:

1. the valuation ring $`W=\{x\in E: v_{\mathfrak p}(x)\le1\}`$ equals the localization $`\mathcal O_{\mathfrak p}=\{a/b: a\in\mathcal O,\ b\in\mathcal O\setminus\mathfrak p\}`$; it is a discrete valuation ring, in particular a local ring, with maximal ideal $`\mathfrak p\mathcal O_{\mathfrak p}=\{x\in E: v_{\mathfrak p}(x)<1\}`$, and every $`b\in\mathcal O\setminus\mathfrak p`$ is a unit of $`W`$;
2. the inclusion $`\mathcal O\subseteq W`$ induces a ring isomorphism $`\mathcal O/\mathfrak p\cong W/\mathfrak p\mathcal O_{\mathfrak p}`$; in particular the residue field of $`W`$ has $`\#(\mathcal O/\mathfrak p)`$ elements.

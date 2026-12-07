---
type: proposition
title: "The integral finite adeles form a compact open subring, preserved by field automorphisms"
status: draft
source:
  kind: textbook
  paper_id: cassels_global_fields
  location: "Ch. II, §13 Definition and Lemmas, p. 62-63 (scan p. 40); §14, p. 63 (scan p. 40); §7 Theorem, p. 49 (scan p. 33). Part 3 not in Ch. II; action of automorphisms on primes and completions: Ch. VII (Tate), §1.1, p. 163 (scan p. 90) and §7.1, p. 176 (scan p. 97)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with ring of integers $`\mathcal O_K`$. For each finite place $`v`$ of $`K`$ let $`K_v`$ be the completion and $`\mathcal O_v`$ its valuation ring. Let $`\mathbb A_{K,f}=\prod'_v K_v`$ be the ring of finite adeles, the restricted product of the $`K_v`$ with respect to the $`\mathcal O_v`$, with the restricted product topology (a basis of open sets is given by the products $`\prod_v U_v`$ with $`U_v\subseteq K_v`$ open and $`U_v=\mathcal O_v`$ for almost all $`v`$). Let $`\iota\colon K\to\mathbb A_{K,f}`$ be the diagonal embedding, and put $`\widehat{\mathcal O}_K=\prod_v\mathcal O_v\subseteq\mathbb A_{K,f}`$.

1. $`\mathbb A_{K,f}`$ is a locally compact Hausdorff topological ring, and $`\widehat{\mathcal O}_K`$ is a compact open subring of $`\mathbb A_{K,f}`$ (in particular it is also closed).
2. $`\iota(\mathcal O_K)\subseteq\widehat{\mathcal O}_K`$.
3. Every field automorphism $`\sigma`$ of $`K`$ induces a ring automorphism $`\sigma_{\mathbb A}`$ of $`\mathbb A_{K,f}`$ which is a homeomorphism, satisfies $`\sigma_{\mathbb A}(\iota(a))=\iota(\sigma(a))`$ for every $`a\in K`$, and maps $`\widehat{\mathcal O}_K`$ onto $`\widehat{\mathcal O}_K`$. Explicitly, $`\sigma`$ induces for each finite place $`v`$ an isomorphism of complete valued fields $`\sigma_v\colon K_v\to K_{\sigma v}`$ carrying $`\mathcal O_v`$ onto $`\mathcal O_{\sigma v}`$, where $`\sigma v`$ is the place with $`|\sigma(a)|_{\sigma v}=|a|_v`$, and $`\sigma_{\mathbb A}((x_v)_v)_{\sigma v}=\sigma_v(x_v)`$.

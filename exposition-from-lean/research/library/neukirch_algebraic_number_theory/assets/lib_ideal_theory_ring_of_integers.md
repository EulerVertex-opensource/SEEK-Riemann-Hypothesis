---
type: theorem
title: "Ideal theory of the ring of integers of a number field"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I: Thm. (3.1), p. 17 (PDF p. 33); Thm. (3.3), p. 18 (PDF p. 34); finite index, p. 35 (PDF p. 51) via Prop. (2.12), p. 15 (PDF p. 31); Prop. (6.1) and multiplicativity, p. 35 (PDF p. 51); 𝔑(𝔭) = p^f, proof of Thm. (6.3), p. 36 (PDF p. 52); primes above p, p. 45 (PDF p. 61); Prop. (8.2), p. 46 (PDF p. 62); 𝒪 = ∩ 𝒪_𝔭, proof of Prop. (11.5), p. 68 (PDF p. 84), with v_𝔭 and prime factorization, p. 69 (PDF p. 85)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field of degree $`d=[K:\mathbb Q]`$ with ring of integers $`\mathcal O_K`$. For a nonzero ideal $`\mathfrak a`$ of $`\mathcal O_K`$ let $`\mathfrak N(\mathfrak a)=(\mathcal O_K:\mathfrak a)`$ be its absolute norm, and for a nonzero prime ideal $`\mathfrak p`$ let $`v_{\mathfrak p}`$ be the normalized $`\mathfrak p`$-adic valuation on $`K^\times`$.

1. Every nonzero ideal $`\mathfrak a`$ of $`\mathcal O_K`$ has finite index, and $`\mathfrak a`$ factors as a product $`\mathfrak a=\prod_{\mathfrak p}\mathfrak p^{k_{\mathfrak p}}`$ of nonzero prime ideals with exponents $`k_{\mathfrak p}\ge0`$, almost all zero; the exponents are uniquely determined by $`\mathfrak a`$. The absolute norm is multiplicative: $`\mathfrak N(\mathfrak a\mathfrak b)=\mathfrak N(\mathfrak a)\mathfrak N(\mathfrak b)`$ for nonzero ideals $`\mathfrak a,\mathfrak b`$.
2. Every nonzero prime ideal $`\mathfrak p`$ contains exactly one rational prime $`p`$, and $`\mathfrak N(\mathfrak p)=p^{f_{\mathfrak p}}`$ with $`f_{\mathfrak p}\ge1`$. If $`p\mathcal O_K=\mathfrak p_1^{e_1}\cdots\mathfrak p_r^{e_r}`$ with distinct $`\mathfrak p_i`$, then $`\mathfrak p_1,\dots,\mathfrak p_r`$ are exactly the prime ideals containing $`p`$ and $`\sum_{i=1}^r e_if_{\mathfrak p_i}=d`$; in particular at most $`d`$ prime ideals contain $`p`$.
3. $`\mathcal O_K=\{x\in K:\ x=0\text{ or }v_{\mathfrak p}(x)\ge0\text{ for every nonzero prime ideal }\mathfrak p\}`$.

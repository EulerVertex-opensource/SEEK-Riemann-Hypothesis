---
type: theorem
title: "Deligne–Lusztig characters of $\\mathrm{GL}_n$ twisted by a character of the determinant"
status: draft
source:
  kind: textbook
  paper_id: digne_representations_finite_groups
  location: "Proposition 10.1.6(i), §10.1, p. 152 (PDF p. 160); C(H)_{p'}: Definition 7.3.2, p. 124 (PDF p. 132); also used as 'R_T^G(θ)ŝ = R_T^G(θŝ)' in the proof of Proposition 11.4.8(ii), p. 182 (PDF p. 190)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathbf G=\mathrm{GL}_n`$ over $`\overline{\mathbb F}_q`$ with the standard Frobenius $`F`$, so that $`\mathbf G^F=\mathrm{GL}_n(\mathbb F_q)`$. Let $`\mathbf T`$ be an $`F`$-stable maximal torus of $`\mathbf G`$, let $`\theta`$ be a complex character of $`\mathbf T^F`$, and let $`R_{\mathbf T}^{\mathbf G}(\theta)`$ be the Deligne–Lusztig virtual character of $`\mathrm{GL}_n(\mathbb F_q)`$. For every character $`\chi\colon\mathbb F_q^\times\to\mathbb C^\times`$,

```math
R_{\mathbf T}^{\mathbf G}(\theta)\cdot(\chi\circ\det)=R_{\mathbf T}^{\mathbf G}\bigl(\theta\cdot(\chi\circ\det)|_{\mathbf T^F}\bigr).
```

If $`\mathbf T^F`$ is $`\mathrm{GL}_n(\mathbb F_q)`$-conjugate to the subgroup $`\prod_i\mathbb F_{q^{d_i}}^\times\subseteq\prod_i\mathrm{GL}_{d_i}(\mathbb F_q)\subseteq\mathrm{GL}_n(\mathbb F_q)`$, with $`\sum_id_i=n`$ and $`t_i\in\mathbb F_{q^{d_i}}^\times`$ acting on $`\mathbb F_{q^{d_i}}\cong\mathbb F_q^{d_i}`$ by multiplication, then, under this identification $`\mathbf T^F\cong\prod_i\mathbb F_{q^{d_i}}^\times`$, $`(\chi\circ\det)|_{\mathbf T^F}`$ is the character $`(t_i)_i\mapsto\prod_i\chi\bigl(N_{\mathbb F_{q^{d_i}}/\mathbb F_q}(t_i)\bigr)`$.

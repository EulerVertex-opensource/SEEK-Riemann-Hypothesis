---
type: theorem
title: "Equivalent forms of GRH for Dirichlet $L$-functions, and GRH implies RH"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "Not stated as one result. Ingredients: §5 (3) p. 37 (PDF 48); §9 (8), (11), (14) pp. 69–71 (PDF 80–82); §8 pp. 59, 62 (PDF 70, 73); §13 p. 84 (PDF 95); §14 pp. 90, 93 (PDF 101, 104); GRH p. 124 (PDF 135)"
depends_on: [lib_dirichlet_l_functional_equation, lib_dirichlet_character_induced_by_primitive, lib_dirichlet_l_nonvanishing_re_ge_one]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet]
tags: [grh-lean, cited-standard]
---

## Statement

With the notation of the definition of RH and GRH for Dirichlet $`L`$-functions, the following hold.

1. The three propositions GRH, GRH for primitive characters, and the nonvanishing form of GRH (namely $`L(s,\chi)\ne0`$ for every Dirichlet character $`\chi`$ and every $`s`$ with $`\mathrm{Re}s>\tfrac12`$, except the pole $`s=1`$ of $`L(s,\chi_0)`$) are equivalent.

2. RH is equivalent to the statement that every zero of $`\zeta(s)`$ other than the trivial zeros $`-2,-4,-6,\ldots`$ has real part $`\tfrac12`$: indeed $`\zeta(s)\ne0`$ for $`\mathrm{Re}s\ge1`$, $`s\ne1`$, and in $`\mathrm{Re}s\le0`$ the only zeros of $`\zeta(s)`$ are the trivial zeros.

3. GRH implies RH, since $`\zeta(s)=L(s,\chi)`$ for the unique character $`\chi`$ modulo $`1`$.

The equivalences in item 1 rest on three facts: $`L(s,\chi)\ne0`$ for $`\mathrm{Re}s\ge1`$ (except the pole); if $`\chi`$ modulo $`q`$ is induced by the primitive character $`\chi^*`$, then
```math
L(s,\chi)=L(s,\chi^*)\prod_{p\mid q}\bigl(1-\chi^*(p)p^{-s}\bigr),
```
and the finite product has no zeros in $`\mathrm{Re}s>0`$; and for primitive $`\chi`$ the functional equation carries a zero $`\rho`$ of $`L(s,\chi)`$ in the critical strip to the zero $`1-\rho`$ of $`L(s,\overline\chi)`$.

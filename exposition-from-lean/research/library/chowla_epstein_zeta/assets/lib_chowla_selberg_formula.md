---
type: theorem
title: "Chowla–Selberg formula"
status: draft
source:
  kind: paper
  paper_id: chowla_epstein_zeta
  location: "§12, formula (2), p. 110 (PDF p. 26); hypotheses, Lemma 1 (definition of Delta) and formula (1) on p. 109 (PDF p. 25)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`-D<0`$ be the discriminant of an imaginary quadratic field $`K`$, let $`h`$ be its class number, $`w`$ the number of roots of unity in $`K`$, and $`\chi(m)=\bigl(\frac{-D}{m}\bigr)`$ the associated Kronecker character. For each ideal class $`[\mathfrak a]`$ of $`K`$ choose $`\tau_{\mathfrak a}`$ in the upper half plane such that the lattice $`\mathbb Z+\mathbb Z\tau_{\mathfrak a}`$ is homothetic to an ideal in that class, and let $`\Delta(\tau)=q\prod_{n\ge1}(1-q^n)^{24}=\eta(\tau)^{24}`$, $`q=e^{2\pi i\tau}`$. Then
```math
\prod_{[\mathfrak a]}\mathrm{Im}(\tau_{\mathfrak a})^{6}\,\bigl|\Delta(\tau_{\mathfrak a})\bigr|=\Bigl(\frac{1}{4\pi\sqrt D}\Bigr)^{6h}\prod_{m=1}^{D-1}\Gamma\Bigl(\frac mD\Bigr)^{3w\chi(m)},
```
the product on the left running over the $`h`$ ideal classes (each factor is independent of the choice of $`\tau_{\mathfrak a}`$).

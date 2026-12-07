---
type: definition
title: "Chosen integral finite idele generating the kernel of reduction modulo a modulus"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.generator"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "80-80"
  statement_hash: "c6f4d006afd0"
  proof_hash: "61bd12e593ee"
uses_definitions: [grh_modulus_2, grh_modulus_reduction]
---

## Statement

Let $`E`$ be a number field that is a CM field, and let $`\mathfrak m`$ be a [modulus](grh_modulus_2.md) of $`E`$. So $`\mathfrak m`$ has a nonzero ideal $`I\subseteq\mathcal O_E`$, and for every finite place $`w`$, if $`I\le w`$ then $`\neg(I\le \bar w)`$. Let $`\hat O_E\subseteq\mathbb A_{E,f}`$ be the integral finite adeles, and let $`\rho=\mathrm{red}_{\mathfrak m}:\hat O_E\to\mathcal O_E/I`$ be the [reduction map of the modulus](grh_modulus_reduction.md). Since $`I\ne 0`$, this chosen map extends reduction on $`\mathcal O_E`$ and has kernel $`I\hat O_E`$.

**Definition.** We write $`t_{\mathfrak m}\in\mathbb A_{E,f}^{\times}`$ for the finite idele $`t`$ chosen (by the axiom of choice) from the third conjunct of the specification of $`\rho`$. This conjunct says that there exists a unit $`t\in\mathbb A_{E,f}^\times`$ such that

1. $`t\in\hat O_E`$.
2. For every finite place $`w`$ with $`\neg(I\le w)`$, the component $`t_w=1`$.
3. For every $`x\in\hat O_E`$, $`\rho(x)=0\iff t^{-1}x\in\hat O_E`$.

   and, in addition,

4. For every finite place $`w`$, $`v_w(t_w)=\exp\!\big(-\mathrm{mult}_{w}(I)\big)`$, where $`n_w=\mathrm{mult}_w(I)`$ is the multiplicity of the prime $`w`$ in $`I`$. For $`x\ne 0`$, $`v_w(x)=\exp(-\mathrm{ord}_w(x))`$, with $`\mathrm{ord}_w(\varpi_w)=1`$ for a local uniformizer $`\varpi_w`$ and $`\exp`$ denoting passage to multiplicative value-group notation.
5. For every $`y\in\mathbb A_{E,f}`$, $`(\forall c\in I,\ c\cdot y\in\hat O_E)\iff t\,y\in\hat O_E`$.

To see existence, take $`u_w=\varpi_w^{n_w}`$ at the primes dividing $`I`$ and $`u_w=1`$ elsewhere. Since $`I\ne 0`$, only finitely many $`n_w`$ are positive, so these components give an integral finite idele $`u`$. The contraction of $`u\hat O_E`$ to $`\mathcal O_E`$ is $`I`$, since divisibility by $`u_w`$ at every $`w`$ tests membership in each prime power $`w^{n_w}`$ in the factorization of $`I`$. This contraction contains a nonzero element, so its extension recovers $`u\hat O_E`$. Thus $`u\hat O_E=I\hat O_E=\ker\rho`$, giving item 3. For item 5, let $`\mathcal O_w`$ be the local ring of integers. Since $`I\mathcal O_w=u_w\mathcal O_w`$, the condition $`cy_w\in\mathcal O_w`$ for every $`c\in I`$ is equivalent to $`u_w y_w\in\mathcal O_w`$. Requiring this at every $`w`$ gives the asserted equivalence.

The generator $`t_{\mathfrak m}`$ is chosen from the witnesses satisfying items 1–5 for this same $`\rho`$. The uniformizer powers exhibit one such witness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L80-L80)

```lean
def generator := (exists_reduction_and_idele_generator 𝔪.2).choose_spec.2.2.choose
```

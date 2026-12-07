---
type: definition
title: "Reduction map of a modulus from the integral finite adeles to the residue ring"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Modulus.reduction"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "55-55"
  statement_hash: "3e07415f37b1"
  proof_hash: "e5f94f6a7d80"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$, and let $`\mathfrak m`$ be a [modulus](grh_modulus_2.md) of $`E`$. Its underlying ideal $`I\subseteq\mathcal O_E`$ is nonzero by the definition of a modulus. Write $`\widehat{\mathcal O}_E`$ for the ring of integral finite adeles of $`E`$, $`\iota\colon\mathcal O_E\to\widehat{\mathcal O}_E`$ for the diagonal map, and $`[a]`$ for the class of $`a`$ in the residue ring $`\mathcal O_E/I`$.

The reduction of $`\mathfrak m`$ is a chosen ring homomorphism from $`\widehat{\mathcal O}_E`$ to $`\mathcal O_E/I`$. It extends the canonical quotient map on $`\mathcal O_E`$ and has kernel $`I\widehat{\mathcal O}_E`$.

**Definition.** Since $`I\ne(0)`$, there exists a ring homomorphism $`\rho\colon\widehat{\mathcal O}_E\to\mathcal O_E/I`$ with $`\rho(\iota(a))=[a]`$ for every $`a\in\mathcal O_E`$ and $`\ker\rho=I\widehat{\mathcal O}_E`$, for which there exists a finite idele $`t\in\mathbb A_{E,f}^{\times}`$ satisfying all of the following.

1. $`t\in\widehat{\mathcal O}_E`$.
2. At every finite place $`w`$ whose prime ideal does not divide $`I`$, $`t_w=1`$.
3. For every $`x\in\widehat{\mathcal O}_E`$, $`\rho(x)=0`$ if and only if $`t^{-1}x\in\widehat{\mathcal O}_E`$.
4. At every finite place $`w`$, the multiplicative valuation satisfies $`v_w(t_w)=\exp(-k_w)`$, where $`k_w`$ is the exponent of the prime ideal of $`w`$ in $`I`$ and $`\exp`$ denotes the passage from additive to multiplicative notation.
5. For every $`y\in\mathbb A_{E,f}`$, $`ty\in\widehat{\mathcal O}_E`$ if and only if $`\iota(c)y\in\widehat{\mathcal O}_E`$ for every $`c\in I`$.

To obtain witnesses, take $`t_w=\pi_w^{k_w}`$ for a local uniformizer $`\pi_w`$ at each $`w`$. The ideal $`t\widehat{\mathcal O}_E`$ contracts to $`I`$, so the diagonal map induces an isomorphism $`\mathcal O_E/I\to\widehat{\mathcal O}_E/t\widehat{\mathcal O}_E`$ since $`I`$ contains a nonzero element. Composing the quotient map from $`\widehat{\mathcal O}_E`$ with the inverse isomorphism gives a witness for $`\rho`$. Define $`\rho_{\mathfrak m}`$ by classical choice of a homomorphism satisfying the full predicate above.

**Properties of the chosen witness.** It restricts to the quotient map on $`\mathcal O_E`$. Its kernel is $`I\widehat{\mathcal O}_E`$, the extension of $`I`$ along the diagonal map $`\iota`$. It is surjective, since each class $`[a]`$ is the image of the integral diagonal element $`\iota(a)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L55-L55)

```lean
def reduction : Ô E →+* 𝔪.ResRing := (exists_reduction_and_idele_generator 𝔪.ne_bot).choose
```

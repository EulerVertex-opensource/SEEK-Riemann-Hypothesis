---
type: lemma
title: "Everywhere-integral finite adeles are characterized by local valuations at most one"
status: draft
source:
  kind: note
  location: "Appendix A, item A.87 of the paper"
depends_on: []
uses_definitions: [grh_eval_at, grh_loc_int_2]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "mem_Ô"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "98-98"
---

## Statement

Let $`E`$ be a number field. Write $`\Sigma_f(E)`$ for the set of nonzero prime ideals $`w`$ of $`\mathcal O_E`$. For each $`w`$, write $`E_w`$ for the $`w`$-adic completion of $`E`$. Write $`v`$ for the multiplicative valuation on this completion, and its integer ring is $`\mathcal O_w=\{a\in E_w : v(a)\le 1\}`$. Write $`\mathbb A_f(E)`$ for the finite adele ring (the restricted product of the $`E_w`$ over $`\mathcal O_w`$). Write $`\mathrm{ev}_w:\mathbb A_f(E)\to E_w`$ for the evaluation ring homomorphism, so $`\mathrm{ev}_w(x)=x_w`$. Define the subring

```math
\widehat{\mathcal O}_E=\bigcap_{w\in \Sigma_f(E)}\mathrm{ev}_w^{-1}(\mathcal O_w)\subseteq \mathbb A_f(E).
```

Then for every $`x\in\mathbb A_f(E)`$,

```math
x\in \widehat{\mathcal O}_E\iff \forall\, w\in \Sigma_f(E),\ v(x_w)\le 1 .
```

Here $`x`$ ranges over $`\mathbb A_f(E)`$.

## Proof

Fix $`x\in\mathbb A_f(E)`$. For each $`w\in\Sigma_f(E)`$, set $`S_w=\mathrm{ev}_w^{-1}(\mathcal O_w)`$. The projection $`\mathrm{ev}_w`$ is a ring homomorphism (see [Evaluation of a finite adele at a finite place](../definitions/grh_eval_at.md)), and $`\mathcal O_w`$ is a subring of $`E_w`$ by [the definition of the local valuation ring](../definitions/grh_loc_int_2.md). Hence $`S_w`$ contains $`0`$ and $`1`$ and is closed under subtraction and multiplication. The same holds for the intersection of the $`S_w`$. By the [defining intersection in the statement](#statement), we have

```math
x\in\widehat{\mathcal O}_E
\iff \forall w\in\Sigma_f(E),\ x\in S_w.
```

Fix an arbitrary $`w\in\Sigma_f(E)`$. For this $`w`$, the statement introduces $`E_w`$ and takes $`v`$ to be the valuation on that completion. The accompanying definition of $`\mathcal O_w`$ uses $`v`$ on elements of the same $`E_w`$. Thus the $`v`$ in the conclusion at this $`w`$ is the canonical completion valuation $`\hat v_w`$ of [the definition of the local valuation ring](../definitions/grh_loc_int_2.md), and $`1`$ is the multiplicative identity in its value group with zero.

By the definition of preimage, $`x\in S_w`$ if and only if $`\mathrm{ev}_w(x)\in\mathcal O_w`$. The coordinate rule gives $`\mathrm{ev}_w(x)=x_w`$, and the definition of $`\mathcal O_w`$ gives $`x_w\in\mathcal O_w`$ if and only if $`v(x_w)\le 1`$ for this valuation. This equivalence holds at each $`w`$ with its own completion and valuation. Substituting it into the intersection criterion gives

```math
x\in\widehat{\mathcal O}_E
\iff \forall w\in\Sigma_f(E),\ v(x_w)\le 1.\quad\blacksquare
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L98-L98)

```lean
lemma mem_Ô {x} : x ∈ Ô E ↔ ∀ w, v (x w) ≤ 1 := Subring.mem_iInf
```

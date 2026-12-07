---
type: lemma
title: "Membership in the finite adeles that are integral outside S"
status: draft
source:
  kind: note
  location: "Appendix A, item A.113 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "mem_integralOff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "32-32"
---

## Statement

Let $`E`$ be a number field and let $`S`$ be a finite set of finite places of $`E`$. For a finite place $`w`$, let $`E_w`$ be the $`w`$-adic completion of $`E`$. Let $`v_w`$ be its canonical valuation, and let $`\mathcal O_w=\{y\in E_w : v_w(y)\le 1\}`$ be its valuation ring. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles. It is a restricted product of the $`E_w`$, and $`\mathrm{ev}_w:\mathbb A_{E,f}\to E_w`$ is the evaluation ring homomorphism.

Let $`\mathcal R_S`$ denote the subring of finite adeles integral outside $`S`$, defined by

```math
\mathcal R_S=\bigcap_{w\notin S}\mathrm{ev}_w^{-1}(\mathcal O_w)\subseteq \mathbb A_{E,f}.
```

This is the infimum in the lattice of subrings of the preimages of the valuation subrings under the evaluation maps at places outside $`S`$.

Then for every $`x\in\mathbb A_{E,f}`$,

```math
x\in \mathcal R_S\iff \forall\, w\notin S,\ v_w(x_w)\le 1 .
```

Here $`x_w=\mathrm{ev}_w(x)`$. The ambient parameter $`\mu`$ plays no role.

## Proof

Fix $`x\in\mathbb A_{E,f}`$.

1. **Infimum of subrings is an intersection.** In the complete lattice of subrings of a ring, the infimum of a family is its set-theoretic intersection. So $`x\in\bigsqcap_i R_i`$ iff $`x\in R_i`$ for all $`i`$. The index here is the nested family $`\bigsqcap_{w}\bigsqcap_{h:\,w\notin S}R_w`$, where $`R_w=\mathrm{ev}_w^{-1}(\mathcal O_w)`$. Applying the fact twice gives

   $`\displaystyle x\in\mathcal R_S\iff \forall w,\ (w\notin S)\to x\in R_w .`$

   The inner infimum is indexed by the condition $`w\notin S`$, so membership is expressed by $`w\notin S\to x\in R_w`$. Its two cases are $`R_w`$ when $`w\notin S`$ and $`\top`$ otherwise.

2. **Preimage of a subring.** By definition of the preimage of a subring, $`x\in \mathrm{ev}_w^{-1}(\mathcal O_w)\iff \mathrm{ev}_w(x)\in\mathcal O_w`$. Also the underlying subring of the valuation ring $`\mathcal O_w`$ has the same membership.

3. **Evaluation.** $`\mathrm{ev}_w`$ is the ring homomorphism given by projection onto the $`w`$-factor, so $`\mathrm{ev}_w(x)=x_w`$, the $`w`$-component of the restricted-product element.

4. **Valuation ring membership.** $`\mathcal O_w`$ is the valuation subring of $`v_w`$ on $`E_w`$. So $`y\in\mathcal O_w\iff v_w(y)\le1`$. This holds by definition of the valuation subring.

5. **Combine.** Steps 1 to 4 give

   $`\displaystyle x\in\mathcal R_S\iff \forall w\notin S,\ v_w(x_w)\le 1 .`$

   This is the claim. The argument needs no finiteness of $`S`$, no number-field hypothesis and no restricted-product condition beyond the evaluation map being defined. $`\qquad\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L32-L32)

```lean
lemma mem_integralOff {x} : x ∈ integralOff S ↔ ∀ w ∉ S, v (x w) ≤ 1 := by simp [integralOff]; rfl
```

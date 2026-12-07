---
type: lemma
title: "The integral finite adeles are their own annihilator under the filling character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_shape_2, grh_filling_2, grh_af, grh_self_dual_char, grh_psi_f]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.forall_selfDualChar_mul_eq_one_iff"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "142-145"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md), meaning a choice, for each infinite place of $`E`$, of a complex embedding inducing that place. Let $`\mathfrak s`$ be an arbitrary [shape](../definitions/grh_shape_2.md) and $`S`$ a [filling](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. For every $`a`$ in the [finite adele ring](../definitions/grh_af.md) $`\mathbb A_{E,f}`$,
```math
\bigl(\forall r \in \widehat{\mathcal O}_E,\ \psi_S(r a) = 1\bigr) \iff a \in \widehat{\mathcal O}_E,
```
where $`\psi_S`$ is the [self-dual additive character](../definitions/grh_self_dual_char.md) of $`S`$ and $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles of $`E`$.

## Proof

Let $`\varpi`$ be the generator of the different of $`E/\mathbb Q`$ supplied by $`S`$, and view elements of $`E`$ in the finite adeles via the diagonal embedding. Write $`\psi_f`$ for the [standard circle-valued additive character](../definitions/grh_psi_f.md) of the finite adeles. Unfolding $`\psi_S`$ and using the injective inclusion of the circle into $`\mathbb C`$, the left-hand side is equivalent to $`\psi_f(rx)=1`$ for every $`r\in\widehat{\mathcal O}_E`$, where $`x=-\varpi^{-1}a`$.

We show that $`\psi_f(rx)=1`$ for all $`r\in\widehat{\mathcal O}_E`$ if and only if $`dx\in\widehat{\mathcal O}_E`$ for every $`d`$ in the different $`\mathfrak D`$ of $`E/\mathbb Q`$. Choose $`y\in E`$ with $`x-y\in\widehat{\mathcal O}_E`$ (as in the definition of $`\psi_f`$). For any $`r\in\widehat{\mathcal O}_E`$, we have $`r(x-y)\in\widehat{\mathcal O}_E`$, so $`\psi_f(rx)=\psi_f(ry)`$. For any $`b\in\mathcal O_E`$ viewed diagonally in $`\widehat{\mathcal O}_E`$, the defining formula for $`\psi_f`$ gives $`\psi_f(by)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(by))`$, so $`\psi_f(by)=1`$ for all $`b\in\mathcal O_E`$ holds if and only if $`\mathrm{Tr}_{E/\mathbb Q}(by)\in\mathbb Z`$ for all $`b\in\mathcal O_E`$, i.e., $`y\in\mathfrak D^{-1}`$, the trace dual of $`\mathcal O_E`$. By the Chinese remainder theorem, $`\mathcal O_E`$ is dense in $`\widehat{\mathcal O}_E`$, and the map $`r\mapsto\psi_f(ry)`$ is continuous on $`\widehat{\mathcal O}_E`$ because $`\psi_f`$ factors through the quotient by the open subgroup $`\widehat{\mathcal O}_E`$. Thus $`\psi_f(rx)=\psi_f(ry)=1`$ holds for all $`r\in\widehat{\mathcal O}_E`$ if and only if $`y\in\mathfrak D^{-1}`$. On the other hand, for every $`d\in\mathfrak D\subseteq\mathcal O_E`$, we have $`dx-dy=d(x-y)\in\widehat{\mathcal O}_E`$, so $`dx\in\widehat{\mathcal O}_E`$ if and only if $`dy\in\widehat{\mathcal O}_E`$. Since $`E\cap\widehat{\mathcal O}_E=\mathcal O_E`$, requiring $`dx\in\widehat{\mathcal O}_E`$ for all $`d\in\mathfrak D`$ is equivalent to $`y\mathfrak D\subseteq\mathcal O_E`$, i.e., $`y\in\mathfrak D^{-1}`$.

Since $`\varpi`$ generates the different $`\mathfrak D`$, the elements $`d\in\mathfrak D`$ are precisely $`\varpi b`$ with $`b\in\mathcal O_E`$, so the condition $`dx\in\widehat{\mathcal O}_E`$ for all $`d\in\mathfrak D`$ becomes $`-ba\in\widehat{\mathcal O}_E`$ for every $`b\in\mathcal O_E`$. Taking $`b=1`$ gives $`a\in\widehat{\mathcal O}_E`$ by closure under negation. Conversely, if $`a\in\widehat{\mathcal O}_E`$, then every $`-ba`$ lies in $`\widehat{\mathcal O}_E`$ because $`-b\in\mathcal O_E\subseteq\widehat{\mathcal O}_E`$ and $`\widehat{\mathcal O}_E`$ is closed under multiplication.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L142-L145)

```lean
lemma forall_selfDualChar_mul_eq_one_iff a : (∀ r : Ô E, S.selfDualChar (r * a) = 1) ↔ a ∈ Ô E := by
  simpa [selfDualChar, map_eq_one_iff coeHom @Circle.ext, ← Algebra.smul_def, ← mul_neg,
    forall_ψf_mul_eq_one, ← Algebra.mul_smul_comm, S.span_ϖ, Ideal.mem_span_singleton',
    -algebraMap_smul] using ⟨(one_mul a ▸ · 1), fun h _ ↦ mul_mem (coe_mem_Ô _) h⟩
```

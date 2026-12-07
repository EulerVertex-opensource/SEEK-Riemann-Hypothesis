---
type: lemma
title: "The pure tensor of central idempotents of finite group algebras is a central idempotent of the product group algebra"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_central_proj, grh_pi_tensor_elem]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsCentralProj.piTensorElem"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "50-51"
  statement_hash: "69d42bf12132"
  proof_hash: "b2173f6f5b2e"
---

## Statement

Let $`\iota`$ be a finite index set. For each $`i\in\iota`$ let $`G_i`$ be a finite group, and let $`G=\prod_{i\in\iota}G_i`$, a finite group with componentwise multiplication. Write $`\mathbb C[H]`$ for the complex group algebra of a group $`H`$ and identify each $`e\in\mathbb C[H]`$ with its coefficient function $`e:H\to\mathbb C`$. Call $`e`$ a [central projection](../definitions/grh_is_central_proj.md) if

```math
e\cdot e=e\quad\text{and}\quad \forall g,t\in H,\ e(tgt^{-1})=e(g).
```

Let $`P:\prod_i\mathbb C[G_i]\to\mathbb C[G]`$ be the [pure tensor map](../definitions/grh_pi_tensor_elem.md) sending $`(x_i)_i`$ to the element with coefficient function

```math
s=(s_i)_i\ \longmapsto\ \prod_i x_i(s_i).
```

This map is a monoid homomorphism, with componentwise multiplication on its domain. For every family $`x=(x_i)_{i\in\iota}`$ with $`x_i\in\mathbb C[G_i]`$, if every $`x_i`$ is a central projection of $`\mathbb C[G_i]`$, then $`P(x)`$ is a central projection of $`\mathbb C[G]`$.

## Proof

For $`a\in\prod_i\mathbb C[G_i]`$ and $`s\in G`$, the coefficient of $`P(a)`$ at $`s`$ is $`\prod_i a_i(s_i)`$ by definition.

**Multiplicativity and preservation of the unit.** Let $`a,b\in\prod_i\mathbb C[G_i]`$ and $`s\in G`$. In $`\mathbb C[G]`$, the coefficient of a product is $`(uv)(s)=\sum_{t\in G}u(t)\,v(t^{-1}s)`$. Hence

```math
\bigl(P(a)P(b)\bigr)(s)=\sum_{t\in G}\prod_i a_i(t_i)\,b_i(t_i^{-1}s_i)=\prod_i\sum_{t_i\in G_i}a_i(t_i)\,b_i(t_i^{-1}s_i)=\prod_i (a_ib_i)(s_i)=P(ab)(s).
```

The second equality distributes a finite product over finite sums, using $`\prod_i\sum_{t_i\in G_i}f_i(t_i)=\sum_{t\in G}\prod_i f_i(t_i)`$. Write $`[A]`$ for the indicator of a proposition $`A`$. The unit of each group algebra has coefficient $`1`$ at the group identity and $`0`$ elsewhere. Thus $`P(1)=1`$ because $`1(s_i)=[s_i=1]`$ and $`\prod_i[s_i=1]=[s=1]`$. It follows that $`P`$ is a monoid homomorphism.

**Idempotence.** Each $`x_i`$ is idempotent, so $`x_i x_i=x_i`$ for all $`i`$. Since multiplication in $`\prod_i\mathbb C[G_i]`$ is componentwise, $`x\cdot x=x`$. Hence $`P(x)P(x)=P(xx)=P(x)`$, so $`P(x)`$ is idempotent.

**Conjugation invariance.** Fix $`g,t\in G`$. Conjugation in the product group is componentwise, so $`(tgt^{-1})_i=t_ig_it_i^{-1}`$. Each $`x_i`$ has a conjugation-invariant coefficient function, so $`x_i(t_ig_it_i^{-1})=x_i(g_i)`$. Therefore

```math
P(x)(tgt^{-1})=\prod_i x_i(t_ig_it_i^{-1})=\prod_i x_i(g_i)=P(x)(g).
```

Thus the coefficient function of $`P(x)`$ is a class function. Together with idempotence, this shows that $`P(x)`$ is a central projection. $`\blacksquare`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L50-L51)

```lean
lemma piTensorElem (h : ∀ i, IsCentralProj (x i)) :
    IsCentralProj (_root_.piTensorElem x) := ⟨.map (funext (h · |>.1) :) _, by simp [(h _).2]⟩
```

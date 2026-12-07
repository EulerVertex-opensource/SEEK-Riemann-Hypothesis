---
type: lemma
title: "The trivial twist and its m-fold lift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_twist, grh_m_fold_twist, grh_aut_char, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.twist_one_spec"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "42-43"
  statement_hash: "5a18060b04a2"
  proof_hash: "78d50de3aceb"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ for $`P`$, let $`E`$ be the CM field of $`D`$. Write $`1_{\mathrm{Twist}}`$ and $`1_{\mathrm{Twist}^{(m)}}`$ for the distinguished trivial elements of the set $`\mathrm{Twist}`$ of [twists](../definitions/grh_data_twist.md) and of the set $`\mathrm{Twist}^{(m)}`$ of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md) for $`D`$. For a twist $`t`$, write $`\chi(t)`$ for its continuous circle-valued character on the norm-one adelic group of $`E`$, trivial on the elements in the diagonal image of $`E`$, and $`Q(t)`$ for its finite set of finite places. Let $`\pi`$ be the projection that takes an $`m`$-fold twist to its underlying twist. Then
```math
\bigl(\chi(1_{\mathrm{Twist}})=1\ \land\ \pi(1_{\mathrm{Twist}^{(m)}})=1_{\mathrm{Twist}}\bigr)\ \land\ Q(1_{\mathrm{Twist}})=\varnothing,
```
where $`1`$ in the first equation is the constant character with value $`1`$ in the group $`\widehat{[U(1)]}`$ [↗](../definitions/grh_aut_char.md) of such characters of $`E`$.

## Proof

The trivial twist $`1_{\mathrm{Twist}}`$ is constructed with automorphic character $`1\in\widehat{[U(1)]}`$, finite set $`Q=\varnothing`$, and the trivial multiplicative character $`\psi_w=1`$ of the residue field $`k_w`$ at each finite place $`w`$. To verify that the constant character $`1\in\widehat{[U(1)]}`$ satisfies the [weight](../definitions/grh_has_weight.md) condition with weight $`0`$ and trivial tame part $`\psi=(\psi_w)_w`$, note first that the tame support $`\{w:\psi_w\ne 1\}`$ is empty, hence finite. Next, let $`u\in U(1)(\mathbb A_E)`$ have integral finite part $`u_f\in\widehat{\mathcal O}_E`$. Since $`u^*u=uu^*=1`$ in $`\mathbb A_E`$, the finite part $`u_f`$ has inverse $`u_f^*`$ in $`\mathbb A_{E,f}`$. At each finite place $`w`$, CM conjugation acts by $`(u_f^*)_w=c_w((u_f)_{c(w)})`$, where the induced isomorphism of completions $`c_w:E_{c(w)}\to E_w`$ carries the local ring of integers at the conjugate place $`c(w)`$ onto the local ring of integers at $`w`$; hence $`u_f^*`$ is also integral ($`u_f^*\in\widehat{\mathcal O}_E`$). Consequently, each local component $`(u_f)_w`$ is a unit in the local ring of integers of $`E_w`$ (with inverse $`(u_f^*)_w`$), so its reduction $`\mathrm{red}_w(u_f)\in k_w`$ is a unit in $`k_w`$ and in particular nonzero. Because the trivial multiplicative character $`\psi_w=1`$ equals $`1`$ on $`k_w^\times`$ (and $`0`$ at $`0`$), every finite factor satisfies $`\psi_w(\mathrm{red}_w(u_f))=1`$, so the set of finite places where the factor differs from $`1`$ is empty and the finitary product $`\prod_w^{\mathrm{fin}}\psi_w(\mathrm{red}_w(u_f))`$ equals $`1`$. At each infinite place $`v`$, the component $`u_v`$ satisfies $`u_v\overline{u_v}=1`$ (in particular $`u_v\ne 0`$) and has weight exponent $`0`$, so each archimedean factor $`u_v^0`$ equals $`1`$. Thus both sides of the weight identity equal $`1`$, establishing the weight condition. Each local character is trivial outside $`Q`$ by construction. The conjugacy and local nontriviality conditions are vacuous because $`Q`$ is empty. The product of the residue-field sizes over $`Q`$ is $`1`$, which is coprime to every natural number. Taking the two indicated projections therefore gives $`\chi(1_{\mathrm{Twist}})=1`$ and $`Q(1_{\mathrm{Twist}})=\varnothing`$.

The trivial $`m`$-fold twist $`1_{\mathrm{Twist}^{(m)}}`$ is constructed with underlying twist $`1_{\mathrm{Twist}}`$. Its extra condition asks that for every natural number $`n`$ with $`1\le n\le m`$, where $`m`$ is the number of theta lifts of $`D`$, and every $`w\in Q(1_{\mathrm{Twist}})`$, the $`n`$th power of the local character at $`w`$ differ from the trivial character. For each such $`n`$ there is no $`w`$ in the empty set, so the condition holds. Projecting to the underlying twist gives $`\pi(1_{\mathrm{Twist}^{(m)}})=1_{\mathrm{Twist}}`$. Together the three projection equalities give the stated conjunction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L42-L43)

```lean
lemma Data.twist_one_spec : ((1 : D.Twist).toAutChar = 1 ∧ (1 : D.MFoldTwist).1 = 1) ∧
  (1 : D.Twist).Q = ∅ := by tauto
```

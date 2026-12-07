---
type: definition
title: "The $`n`$th power of an $`m`$-fold twist"
status: draft
depends_on: [grh_lift_index, grh_data_twist, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_has_weight, grh_g_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.MFoldTwist.powTwist"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "39-40"
  statement_hash: "e8abb6f946d0"
  proof_hash: "08bf397e03a2"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Write $`m`$ for the number of theta lifts and $`E`$ for the CM field of $`D`$. Let $`\vartheta`$ be an $`m`$-fold [twist](grh_m_fold_twist.md) for $`D`$, with underlying automorphic character $`\chi`$, finite set $`Q`$ of finite places of $`E`$, and tame characters $`\psi_w`$ for all finite places $`w`$, where $`\psi_w`$ is a multiplicative character of the residue field $`k_w`$ at $`w`$ with values in $`\mathbb C`$. Its $`m`$-fold condition says that for every $`j\in\mathbb N`$ with $`1\le j\le m`$ and every $`w\in Q`$, one has $`\psi_w^j\ne 1`$.

For a natural number $`n`$ with $`1\le n\le m`$, we write $`\vartheta^n`$ for the [twist](grh_data_twist.md) for $`D`$ with underlying tame-character data

```math
\bigl(\chi^n,\ Q,\ (\psi_w^n)_{w\text{ a finite place of }E}\bigr).
```

Here $`\chi`$ is a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on elements coming from $`E`$. The powers are pointwise powers in the respective character groups. For a residue-field character, $`1`$ denotes the trivial character, which is $`1`$ on $`k_w^\times`$ and $`0`$ at zero.

The tame-character and twist conditions for $`\vartheta^n`$ are verified directly from those of $`\vartheta`$. First, for every finite place $`w\notin Q`$, the condition $`\psi_w=1`$ implies $`\psi_w^n=1`$ (since $`1`$ is the identity element of the character group of $`k_w`$, and pointwise on $`k_w`$ one has $`1^n=1`$ and $`0^n=0`$ as $`n\ge 1`$). In particular, $`\{w:\psi_w^n\ne 1\}\subseteq Q`$ is finite.

Next, we verify that $`\chi^n`$ has [weight](grh_has_weight.md) zero with tame part $`(\psi_w^n)_w`$. Let $`u\in U(1)(\mathbb A_E)`$ be a norm-one adele with archimedean part $`u_\infty`$ and integral finite part $`u_f\in\widehat{\mathcal O}_E`$. Because $`u`$ has norm one, its finite part satisfies $`u_f u_f^* = u_f^* u_f = 1`$ in $`\mathbb A_{E,f}`$. For each finite place $`w`$, complex conjugation on $`E`$ induces a valuation-preserving isomorphism $`E_{\overline w}\xrightarrow{\sim}E_w`$ sending the local ring of integers $`\mathcal O_{E,\overline w}`$ onto $`\mathcal O_{E,w}`$, and the $`w`$-component of $`u_f^*`$ is the image of the $`\overline w`$-component of $`u_f`$. Since $`u_f\in\widehat{\mathcal O}_E`$, every component of $`u_f^*`$ is integral as well, so $`u_f^*\in\widehat{\mathcal O}_E`$. Thus $`u_f`$ is a unit of $`\widehat{\mathcal O}_E`$ with inverse $`u_f^*`$. Because reduction $`\mathrm{red}_w:\widehat{\mathcal O}_E\to k_w`$ is a unital ring homomorphism, $`\mathrm{red}_w(u_f)\mathrm{red}_w(u_f^*)=\mathrm{red}_w(1)=1`$, so $`\mathrm{red}_w(u_f)\in k_w^\times`$ is nonzero for every finite place $`w`$.

Consequently, for every $`w\notin Q`$, both $`\psi_w`$ and $`\psi_w^n`$ are the trivial multiplicative character $`1`$ and evaluate to $`1`$ at the nonzero element $`\mathrm{red}_w(u_f)\in k_w^\times`$. Hence both finitary products $`\prod_w^{\mathrm{fin}}\psi_w(\mathrm{red}_w(u_f))`$ and $`\prod_w^{\mathrm{fin}}\psi_w^n(\mathrm{red}_w(u_f))`$ have all factors outside the finite set $`Q`$ equal to $`1`$, and therefore reduce to finite products over $`Q`$. By the weight-zero condition for $`\vartheta`$ (whose archimedean factor is $`\prod_{v\in V_E^\infty}u_\infty(v)^0=1`$), we obtain

```math
\chi(u)=\prod_w^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)=\prod_{w\in Q}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

Raising both sides to the $`n`$th power in $`\mathbb C`$ and using the pointwise definition of $`\chi^n`$ and $`\psi_w^n`$ yields

```math
\chi^n(u)=\chi(u)^n=\left(\prod_{w\in Q}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right)^n=\prod_{w\in Q}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)^n=\prod_{w\in Q}\psi_w^n\bigl(\mathrm{red}_w(u_f)\bigr)=\prod_w^{\mathrm{fin}}\psi_w^n\bigl(\mathrm{red}_w(u_f)\bigr).
```

Since the archimedean factor $`\prod_{v\in V_E^\infty}u_\infty(v)^0`$ is $`1`$ and $`\{w:\psi_w^n\ne 1\}\subseteq Q`$ is finite, $`\chi^n`$ has weight zero with tame part $`(\psi_w^n)_w`$.

Finally, the condition $`\overline w\notin Q`$ for every $`w\in Q`$ and the condition $`\gcd(gN,\prod_{w\in Q}q_w)=1`$ are inherited from $`\vartheta`$ because $`Q`$ is unchanged; here $`g`$ is the [product of the two level primes](grh_g_prod.md), $`N`$ is the chosen prime level and $`q_w`$ is the residue-field cardinality. The additional twist condition is $`\psi_w^n\ne 1`$ for every $`w\in Q`$, supplied by the $`m`$-fold condition at the chosen index $`n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L39-L40)

```lean
/-- For an m-fold twist ϑ and 1 ≤ n ≤ m, the power ϑⁿ as a twist. -/
noncomputable def Data.MFoldTwist.powTwist ϑ (n : LiftIndex D) :=
  Twist.mk (ϑ.pow n) (@pow_ne_one P D ϑ n n.2)
```

---
type: lemma
title: "The integral group at a marked prime lies in the column level"
status: draft
source:
  kind: note
depends_on: [grh_log_level_target_mem_icc, grh_pi_g_bar_mul_star, grh_pi_mul_star, grh_inf_supported_on_le_principal_level, grh_principal_level_le_column_level]
uses_definitions: [grh_parameters_2, grh_data_2, grh_is_marked, grh_data_x, grh_supported_on, grh_column_level, lib_unitary_group_hermitian_adelic, grh_parameters_c, grh_data_n_2, grh_data_pi, grh_pi_g_bar, grh_log_level_target]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsMarked.maxCompactAt_le_columnLevel"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "101-104"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$ and stage-zero [basis index set](../definitions/grh_data_x.md) $`X_0`$. Let $`p`$ be a prime number, fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$. Write $`G_0=G_f(E,X_0)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) on $`X_0`$ and $`K_f(E,X_0)\le G_0`$ for the stabilizer of the standard integral lattice. For a finite place $`\mathfrak l`$ of $`E`$ let $`G_{0,\{\mathfrak l\}}\le G_0`$ be the [subgroup supported](../definitions/grh_supported_on.md) on $`\{\mathfrak l\}`$ and its conjugate, the elements whose component at every finite place outside $`\{\mathfrak l,\overline{\mathfrak l}\}`$ is the identity. Then for every $`\mathfrak l\in\Lambda`$,

```math
K_f(E,X_0)\cap G_{0,\{\mathfrak l\}}\subseteq K^{\mathrm{col}}_0,
```

where $`K^{\mathrm{col}}_0`$ is the [column congruence subgroup](../definitions/grh_column_level.md) at stage $`0`$.

## Proof

Fix $`\mathfrak l\in\Lambda`$. Write $`g_0,g_1`$ for the two auxiliary primes of the [admissible data](../definitions/grh_data_2.md), $`N`$ for the [chosen prime level](../definitions/grh_data_n_2.md), $`b_G=\overline{\pi_G}\in\mathcal O_E`$ for the [conjugate level element](../definitions/grh_pi_g_bar.md), and $`\pi\in\mathcal O_E`$ for the [chosen element of norm](../definitions/grh_data_pi.md) $`N`$.

First these three rational primes are different from $`p`$. The [parameter constant](../definitions/grh_parameters_c.md) $`c`$ is positive: its natural-number witness and all absolute-value terms are nonnegative, and its summand $`2d+6`$ is positive. The scale inequalities of admissible data imply successively $`\log\log b>0`$, $`\log x>0`$, $`\log x_1>0`$, and

```math
\log b\ge10^6\log x_1>0.
```

The prime bounds in admissibility give $`g_i\ge\exp(10\log b)\ge\exp(\log x_1)=x_1`$. Also $`m=2^{e+1}\ge2`$ for some $`e\in\mathbb N`$. By the [bounds for the logarithmic level target](grh_log_level_target_mem_icc.md) and the defining logarithmic window of $`N`$,

```math
\log N\ge\lambda_N\ge m\log b\ge\log b\ge\log x_1,
```

so $`N\ge x_1`$. Since [markedness](../definitions/grh_is_marked.md) includes $`p< x_1`$, we obtain $`p< g_0,g_1,N`$. In particular $`p\nmid g_0g_1N`$.

By markedness, $`\mathfrak l`$ is induced by an infinite-place embedding $`\Phi_\tau`$ at the fixed $`p`$-adic place. Its defining prime ideal contains the rational integer $`p`$, since $`\iota_p\Phi_\tau`$ fixes rational numbers and $`|p|_p=p^{-1}<1`$. Hence $`\mathfrak l\cap\mathbb Z=p\mathbb Z`$. CM conjugation fixes rational integers, so the same holds for $`\overline{\mathfrak l}`$. Consequently $`g_0g_1N`$ lies in neither prime ideal.

The [conjugate-product identity](grh_pi_g_bar_mul_star.md) for $`b_G`$ and the [norm identity](grh_pi_mul_star.md) for $`\pi`$ imply

```math
(b_G\pi)\overline{(b_G\pi)}=g_0g_1N.
```

If $`b_G\pi`$ belonged to either $`\mathfrak l`$ or $`\overline{\mathfrak l}`$, this identity would put $`g_0g_1N`$ in that prime ideal, a contradiction. The [principal-level containment for supported integral unitary matrices](grh_inf_supported_on_le_principal_level.md), with $`S=\{\mathfrak l\}`$ and modulus $`b_G\pi`$, therefore gives

```math
K_f(E,X_0)\cap G_{0,\{\mathfrak l\}}\subseteq K(b_G\pi).
```

Finally the [principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md), applied at stage zero, gives $`K(b_G\pi)\subseteq K^{\mathrm{col}}_0`$. Composing these inclusions proves the claim.

## Formalization

```lean
lemma Data.IsMarked.maxCompactAt_le_columnLevel (h : D.IsMarked Λ) (a : l ∈ Λ) :
    maxCompactAt _ l ≤ D.columnLevel 0
```

Here `maxCompactAt n l` is `Kf .. ⊓ supportedOn n {l}`.

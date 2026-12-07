---
type: lemma
title: "The character attached to a linear label"
status: draft
source:
  kind: note
depends_on: [grh_green_cuspidal_mul_const_one]
uses_definitions: [grh_label_char, grh_char_name, grh_green_tau, grh_hall_green_cuspidal, grh_theta_char_2, grh_hall, grh_brauer_lift]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "labelChar_X_sub_C"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "416-423"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be an algebraically closed field with a $`k`$-algebra structure, and let $`T : K^\times \to \mathbb{C}^\times`$ be an injective multiplicative character. For any multiplicative character $`\chi : k^\times \to \mathbb{C}^\times`$, extend $`T`$ and $`\chi`$ by zero at $`0`$. Define $`\mathrm{detChar}(\chi)(g)=\chi(\det g)`$ for every endomorphism $`g`$ of a finite-dimensional $`k`$-vector space, including singular $`g`$. Write $`x_\chi = \mathrm{charName}_T(\chi) \in k^\times`$ for the [character name](../definitions/grh_char_name.md) of $`\chi`$. The [label character](../definitions/grh_label_char.md) attached to $`X - x_\chi \in k[X]`$ equals the dimension-$`1`$ part of the determinant character.

```math
\mathrm{labelChar}_T(X - x_\chi) = (\mathrm{detChar}(\chi)).\mathrm{rankPart}(1).
```

## Proof

The polynomial $`X - x_\chi`$ is monic and irreducible of degree $`1`$, with unique root $`x_\chi`$ viewed in $`K`$. By the character-name identity, the [character](../definitions/grh_theta_char_2.md) $`\theta_{x_\chi}`$ formed with $`Q=|k|`$ restricts along $`k\to K`$ to $`\chi`$, including at zero. The label character equals [Green’s class function](../definitions/grh_green_tau.md) $`\tau_{X-x_\chi}`$, which is $`(-1)^1`$ times the dimension-$`1`$ part of $`\mathrm{greenCuspidal}_k(\theta_{x_\chi})`$. Both sides of the claimed identity vanish outside dimension $`1`$.

For any $`\eta:K\to\mathbb C`$, let $`C=\mathrm{greenCuspidal}_k(\eta)`$ be [Green’s cuspidal class function](../definitions/grh_hall_green_cuspidal.md). Write $`*`$ for the [Hall product](../definitions/grh_hall.md), $`1`$ for its unit, and $`\mathbf{1}`$ for the constant-one function. Both $`C`$ and $`1-\mathbf{1}`$ vanish in dimension zero. In dimension $`1`$ the only stable subspaces are zero and the whole space, so each term of $`C*(1-\mathbf{1})`$ has a dimension-zero factor and vanishes. By the Hall unit law and the [product identity](../assets/grh_green_cuspidal_mul_const_one.md) for $`C*\mathbf{1}`$, for any endomorphism $`g`$ in dimension $`1`$ we get

```math
C(g)=(C*\mathbf{1})(g)=-\mathrm{brauerLift}_k(\eta)(g)=-\eta(\det g).
```

The last equality follows because the [Brauer lift](../definitions/grh_brauer_lift.md) sums $`\eta`$ over the roots of the characteristic polynomial $`X-\det g`$, with $`\det g`$ viewed in $`K`$. Taking $`\eta=\theta_{x_\chi}`$ and applying the sign $`(-1)^1`$ gives $`\chi(\det g)=\mathrm{detChar}(\chi)(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L416-L423)

```lean
lemma labelChar_X_sub_C χ : labelChar T (Polynomial.X - C (charName T χ).1 : k[X]) =
  (detChar χ).rankPart 1 := by
  ext _ g
  have (η : K → ℂ) := mul_apply_eq_zero_of_dim_lt (greenCuspidal_eq_zero_of_dim_lt_one η)
    (one_sub_constOne_pow_eq_zero 1) (simClassOf g)
  simp_all [greenTau, epsilon_singleton, detChar, -map_mul, mul_sub, add_eq_zero_iff_eq_neg,
    ← map_neg, aroots, thetaChar_charName,
    g.charpoly_natDegree, congr(aroots $(g.charpoly_monic.eq_X_add_C _) K)]
```

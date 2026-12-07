---
type: definition
title: "Rank twist of the character of an auxiliary pair"
status: draft
depends_on: [grh_rank_twist, grh_weil_data, grh_aux_pair_2, grh_upsilon_u1, grh_is_conj_apart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.b"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "138-138"
  statement_hash: "3245a6f1b9e6"
  proof_hash: "fa4b8859362e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`r`$ and $`n`$ be finite index sets, let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$, and write $`N=|n|`$. Let $`U_E=\{z\in\mathbb A_E:z\bar z=1\}`$ be the group of norm-one adeles. Write $`\upsilon`$ for the splitting character in the Weil data and $`\upsilon_{U(1)}`$ for its [restriction](grh_upsilon_u1.md) to $`U_E`$. We write $`b=b(O)`$ for the continuous circle-valued character of $`U_E`$, trivial on its rational points, defined by
```math
b(O)=\mu_O\,\upsilon_{U(1)}^{\lfloor N/2\rfloor}.
```
Here $`\mu_O`$ is the character field of $`O`$, so $`b(O)`$ is the [rank twist](grh_rank_twist.md) of $`\mu_O`$. Multiplication and powers are pointwise, so for every $`z\in U_E`$,
```math
b(O)(z)=\mu_O(z)\,\upsilon(z)^{\lfloor N/2\rfloor}.
```
The exponent is natural-number division of $`|n|`$ by $`2`$. When it is zero, the character power is the trivial character.

The auxiliary pair $`O`$ contains two families of finite places, the chosen places and the twist places, each indexed by a finite set. Their combined family is [conjugate-apart](grh_is_conj_apart.md): it is injective and no place in it is the conjugate of another. It also contains a sign function $`\varepsilon_O:r\to\{1,-1\}`$, a space $`W`$ given by a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_r(\mathbb A_E)`$, an injection $`u_O\colon r\hookrightarrow n`$, and a numbering function $`r\to\mathbb N`$. The Gram matrix $`x^*Jx`$, with $`J`$ viewed adelically, is $`\mathrm{diag}(\varepsilon_O)`$ at the infinite places and the identity at the finite places. The two column-count functions assign a natural number to each infinite place and each natural-number height. The character $`\mu_O`$ is continuous and circle-valued on $`U_E`$ and is trivial on $`U_E\cap\mathrm{im}(E\to\mathbb A_E)`$. Its weight is an integer-valued function on the infinite places, and its tame part is a family of complex-valued multiplicative residue-field characters $`\psi_w`$. The weight axiom requires that only finitely many $`\psi_w`$ be nontrivial and that on norm-one adeles with integral finite part, $`\mu_O`$ be the product of the infinite components raised to their weights times the finite product of the $`\psi_w`$ evaluated on the corresponding reductions. The tame characters are trivial outside the two place families, and $`|r|<|n|`$.

The Weil data require a primitive $`5040`$th root of unity in $`E`$ and include a continuous unitary idele character $`\upsilon`$ trivial on $`E^\times`$. It satisfies $`\upsilon(\bar z)=\upsilon(z)^{-1}`$ and, when the finite part of $`z`$ is an integral unit, $`\upsilon(z)=\prod_w z_w/|z_w|`$ over the infinite places. The data also include $`j\in E`$ and a finite idele $`\alpha`$, with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At each finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is the multiplicity of $`w`$ in the different of $`E/\mathbb Q`$, written multiplicatively as an element of $`\mathbb Z\cup\{0\}`$ with $`\mathbb Z`$ in multiplicative notation. At each finite place fixed by conjugation, $`\upsilon`$ takes the value $`-1`$ on the local idele of the chosen uniformizer.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L138-L138)

```lean
/-- The adelic character μ·υ^{⌊n/2⌋}, for μ the character of the auxiliary pair and n the rank
of V. -/
abbrev b := rankTwist O.μ n
```

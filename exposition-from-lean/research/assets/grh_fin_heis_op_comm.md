---
type: lemma
title: "Commutation relation for finite adelic Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_fin_heis_op]
uses_definitions: [grh_fin_heis_op, grh_std_lattice_psi0, grh_weil_data, grh_space_2, grh_adelic_heis, lib_standard_additive_character_adeles]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finHeisOp_comm"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "111-113"
  statement_hash: "cb4809bf66ce"
  proof_hash: "9d4ace87c654"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`g`$ such that $`g^*J_{\mathbb A}g`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the adelic image of $`J`$.

Write $`\mathbb A_{E,f}`$ for the finite adeles, with conjugation induced by the CM involution. Write $`\mathcal S(V)`$ for the complex Banach vacuum model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, and $`T_x=\varrho_f(x)`$ for its continuous complex-linear [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) indexed by $`x\in \mathbb A_{E,f}^n`$. Let $`\psi_0(u)=\psi_f(j\alpha\overline\alpha\,u)`$, viewed as a complex number, where $`\psi_f`$ is the standard finite adelic additive character and $`j,\alpha`$ come from the Weil data. Then for all $`x,y\in \mathbb A_{E,f}^n`$ and all $`f\in\mathcal S(V)`$,

```math
T_x(T_y f)=\psi_0\!\left(\sum_{i\in n}\overline{y_i}x_i\right)\cdot T_y(T_x f).
```

## Proof

Let $`c_0`$ be the finite adelic image of $`(1-j^{-1})/2`$ and put $`a=\sum_{i\in n}\overline{y_i}x_i`$. Because conjugation on the commutative ring $`\mathbb A_{E,f}`$ is a ring involution, we have $`\sum_{i\in n}\overline{x_i}y_i=\overline a`$, while $`y+x=x+y`$. Applying the [composition law](grh_fin_heis_op_fin_heis_op.md) to both orders therefore yields

```math
T_x(T_y f)=\psi_0(\overline{c_0}\,a)\,T_{x+y}f,
\qquad
T_y(T_x f)=\psi_0(\overline{c_0}\,\overline a)\,T_{x+y}f.
```

We next verify that $`\psi_0(\overline u)=\psi_0(-u)`$ for every $`u\in\mathbb A_{E,f}`$. First, for any $`b\in\mathbb A_{E,f}`$, by the representative formula for the [standard finite adelic additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) we may choose $`r\in E`$ such that $`b-r`$ lies in the subring $`\widehat{\mathcal O}_E`$ of integral finite adeles (with $`E`$ embedded diagonally in $`\mathbb A_{E,f}`$), and then $`\psi_f(b)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(r))`$. Since CM conjugation is a ring automorphism of $`E`$ preserving $`\mathcal O_E`$, the induced involution on $`\mathbb A_{E,f}`$ extends CM conjugation on $`E`$ and preserves $`\widehat{\mathcal O}_E`$, so $`\overline b-\overline r=\overline{b-r}\in\widehat{\mathcal O}_E`$. Because CM conjugation is a $`\mathbb Q`$-algebra automorphism of $`E`$, it preserves the field trace, $`\mathrm{Tr}_{E/\mathbb Q}(\overline r)=\mathrm{Tr}_{E/\mathbb Q}(r)`$, and hence $`\psi_f(\overline b)=\psi_f(b)`$. Now put $`t=j\alpha\overline\alpha\in\mathbb A_{E,f}`$ (with $`j`$ viewed diagonally). From the [Weil data](../definitions/grh_weil_data.md) we have $`\overline j=-j`$, so $`\overline t=\overline j\,\overline\alpha\,\alpha=-t`$. It follows that for all $`u\in\mathbb A_{E,f}`$,

```math
\psi_0(\overline u)=\psi_f(t\overline u)=\psi_f(\overline{t\overline u})=\psi_f(\overline t\,u)=\psi_f(-tu)=\psi_0(-u).
```

Finally, from the [Weil data](../definitions/grh_weil_data.md) we have $`\overline j=-j`$ and $`j\ne 0`$ (since $`j`$ has positive imaginary part at each infinite place of the CM number field $`E`$), so $`\overline{j^{-1}}=-j^{-1}`$; hence $`\overline{c_0}`$ is the finite adelic image of $`(1+j^{-1})/2`$ and $`c_0+\overline{c_0}=1`$. Using $`\psi_0(\overline{c_0}\,\overline a)=\psi_0(\overline{c_0 a})=\psi_0(-c_0 a)`$ and the additivity of the [character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$, we obtain

```math
\psi_0(a)\,\psi_0(\overline{c_0}\,\overline a)=\psi_0(a)\,\psi_0(-c_0 a)=\psi_0(a-c_0 a)=\psi_0(\overline{c_0}\,a),
```

and multiplying $`T_y(T_x f)=\psi_0(\overline{c_0}\,\overline a)\,T_{x+y}f`$ by $`\psi_0(a)`$ gives $`T_x(T_y f)=\psi_0(a)\cdot T_y(T_x f)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L111-L113)

```lean
lemma finHeisOp_comm : V.finHeisOp x (V.finHeisOp y f) =
  psi₀ E (star y ⬝ᵥ x) • V.finHeisOp y (V.finHeisOp x f) := by simp [finHeisOp_finHeisOp,
  add_comm, star_dotProduct x, ← star_mul', -star_mul, psi₀_star, ← map_add_eq_mul]; grind
```

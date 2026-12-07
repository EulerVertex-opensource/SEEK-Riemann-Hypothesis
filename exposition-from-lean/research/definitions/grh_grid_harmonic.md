---
type: definition
title: "Grid polynomial from chosen local joint harmonics"
status: draft
depends_on: [grh_joint_harmonic, grh_grid_weight, grh_grid_index, grh_grid_param, grh_grid_signs, grh_parameters_2, grh_data_2, grh_row_index, grh_grid_block_equiv, grh_data_w, grh_entry_sign, grh_row_parameter, grh_fock_dual_pair_std, grh_is_joint_harmonic, grh_is_match_2, grh_is_joint_highest]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridHarmonic"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "64-66"
  statement_hash: "3bf9fb577bea"
  proof_hash: "8b214b9b28d2"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. In argument order, take $`o\in\mathbb N`$, $`d,c\in\{\mathrm{false},\mathrm{true}\}`$, $`\ell\in\mathbb N`$, $`z\in\{\mathrm{false},\mathrm{true}\}`$, and $`a,b,i,j\in\mathbb N`$. Write $`E`$ for the CM field of $`D`$, let $`V_E^\infty`$ be the set of infinite places of $`E`$, and set $`e=0`$ for $`z=\mathrm{false}`$ and $`e=1`$ for $`z=\mathrm{true}`$. Write $`x\mathbin{\dot{-}}y=\max(x-y,0)`$ for natural-number subtraction and $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$.

For a node $`(p,q)`$ let $`I_z(p,q)`$ be the [index set of the grid node](grh_grid_index.md) $`(z,p,q)`$. This is formed from the [row index set](grh_row_index.md) $`I_Y`$ by adjoining, as disjoint blocks in order, $`e`$ singletons, $`p`$ copies of $`\mathrm{Fin}(t+e)`$, and $`q`$ copies of $`\mathrm{Fin}(t\mathbin{\dot{-}}e)`$, where $`r`$ is the row rank of $`D`$ and $`t=5r`$. The [block numbering](grh_grid_block_equiv.md) $`\beta_{z,p,q}`$ gives the coordinates

```math
\beta_{z,p,q}\colon I_z(p,q)\xrightarrow{\sim}
\bigl(\mathrm{Fin}(r+e)\sqcup(\mathrm{Fin}(p)\times\mathrm{Fin}(t+e))\bigr)
\sqcup(\mathrm{Fin}(q)\times\mathrm{Fin}(t\mathbin{\dot{-}}e)).
```

For each $`v\in V_E^\infty`$, the node weight is the integer

```math
\gamma_{p,q}(v)=\left\lfloor\frac{|I_z(p,q)|+\mathbf 1_{\{c=\mathrm{false}\}}}{2}\right\rfloor-w_{\ell+1}(v),
```

that is, the [grid weight](grh_grid_weight.md) $`\mathrm{wt}_{c,\ell}(I_z(p,q))(v)`$, where $`w_n(v)`$ is the [weight at the infinite place](grh_data_w.md) $`v`$. Here $`w_n(v)=b_1+nh+h_2`$ at a thick place of $`D`$, that is, for $`v\in\mathrm{Thick}`$, and $`w_n(v)=b_2+nh+h_2`$ at any other infinite place. Put $`k=(r+1)\mathbin{\dot{-}}m`$, where $`m`$ is the number of theta lifts of $`D`$. The node sign $`\epsilon^{o}_{z,p,q}`$ (the [signs at the grid node](grh_grid_signs.md)) takes values in $`\mathbb Z^\times=\{+1,-1\}`$. In the base coordinates it is the [entry sign](grh_entry_sign.md) $`\mathrm{sgn}_{o,q}(\eta_x)`$, where $`\eta_x=(x+1)\mathbin{\dot{-}}k`$, so its value is $`(-1)^{o+\eta_x+\min(\eta_x\mathbin{\dot{-}}o,q)}`$. Its value on both families of added blocks is $`+1`$.

Write $`l^{\mathrm{row}}_v(x)`$ for the [row parameter](grh_row_parameter.md). Its value is $`\lfloor k/2\rfloor-1-x`$ if $`x+1< k`$, and $`h_2-w_{(x+2)\mathbin{\dot{-}}k}(v)`$ otherwise. In the three sets of coordinates above, the integer vector underlying the node's doubled Harish-Chandra parameter starts from the values

```math
Y_{p,q,v}=\begin{cases}
2l^{\mathrm{row}}_v(x) & \text{at a base index }x,\\
2w_{\kappa+1}(v)+t-1-2u & \text{at }(\kappa,u)\text{ in the first family of blocks},\\
t-1-2\bigl(w_{\kappa+1+o}(v)+e\bigr)-2u & \text{at }(\kappa,u)\text{ in the second family of blocks}.
\end{cases}
```

Let $`l^{o}_{z,p,q}(v)`$, the [doubled Harish–Chandra parameter at the grid node](grh_grid_param.md), be $`Y_{p,q,v}+1`$ when $`z=\mathrm{true}`$, $`Y_{p,q,v}-1`$ when $`z=\mathrm{false}`$ and $`p+q`$ is odd, and $`Y_{p,q,v}`$ otherwise. The corrections apply at every index. Set $`\widetilde L_{p,q}(v)=(-1)^d\,l^{o}_{z,p,q}(v)`$, the conditional negation with $`d`$ read as $`1`$ for true and $`0`$ for false; thus $`\widetilde L_{p,q}(v)=-l^{o}_{z,p,q}(v)`$ when $`d=\mathrm{true}`$ and $`\widetilde L_{p,q}(v)=l^{o}_{z,p,q}(v)`$ otherwise.

Use $`R=I_z(i,j)`$ for the row indices and $`C=I_z(a,b)`$ for the column indices. At each $`v\in V_E^\infty`$, let $`T_v=T^{\mathrm{std}}_{\gamma_{a,b}(v),-\gamma_{i,j}(v)}`$ be the [standard Fock dual pair](grh_fock_dual_pair_std.md) with row signs $`\epsilon^{o}_{z,i,j}`$ and column signs $`\epsilon^{o}_{z,a,b}`$, formed with the integer arguments $`\gamma_{a,b}(v)`$ and $`-\gamma_{i,j}(v)`$. Its sign is $`+1`$, its two stored integers are $`\gamma_{a,b}(v)`$ and $`-\gamma_{i,j}(v)+|R|`$, and its indexing bijection on $`R\times C`$ is the identity. Let $`H_v\in\mathbb C[X_{\xi,\eta}:(\xi,\eta)\in R\times C]`$ be a polynomial chosen by the choice operator for the condition

```math
H\ \text{is jointly harmonic for}\ \bigl(T_v,\ \widetilde L_{i,j}(v),\ -\widetilde L_{a,b}(v)\bigr).
```

This [joint harmonicity](grh_is_joint_harmonic.md) condition requires that the indicated pair of parameters be [matched](grh_is_match_2.md) for $`T_v`$ and that $`H`$ be a [joint highest weight vector](grh_is_joint_highest.md) whose weights are those of the two corresponding lowest $`K`$-types. If such a polynomial exists, $`H_v`$ is one of them. If none exists, $`H_v`$ is an arbitrary polynomial.

We write $`P^{\mathrm{grid}}_{o,d,c,\ell}\bigl((z,a,b),(z,i,j)\bigr)`$ for the product

```math
P^{\mathrm{grid}}_{o,d,c,\ell}\bigl((z,a,b),(z,i,j)\bigr)
=\prod_{v\in V_E^\infty}\iota_{v*}(H_v)
\quad\text{in }\mathbb C[X_{v,\xi,\eta}:(v,(\xi,\eta))\in V_E^\infty\times(R\times C)],
```

where $`\iota_{v*}`$ renames the variables along $`\iota_v(\xi,\eta)=(v,(\xi,\eta))`$, which places the variables of the local polynomial in the block for $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L64-L66)

```lean
/-- The product over the infinite places of the chosen joint harmonics for the nodes (a, b), (i,
j) of grid z, weights `Data.gridWeight`, parameters negated if d is true. -/
def gridHarmonic o d c l z a b i j := jointHarmonic (D.gridWeight c l (D.GridIndex z a b))
  (D.gridWeight c l (D.GridIndex z i j)) (negIf d (D.gridParam z o a b))
  (negIf d (D.gridParam z o i j)) (D.gridSigns z o a b) (D.gridSigns z o i j)
```

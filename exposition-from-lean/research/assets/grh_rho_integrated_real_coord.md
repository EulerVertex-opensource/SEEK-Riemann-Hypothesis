---
type: lemma
title: "Archimedean and finite actions on the integrated Heisenberg representation"
status: draft
source:
  kind: note
depends_on: [grh_integrated_real_heis_op, grh_rho_integrated, grh_real_vec_real_coord_add]
uses_definitions: [grh_space_u3f1, grh_integrated, grh_real_heis_op, grh_real_coord, grh_adelic_heis, grh_weil_data, grh_space_2, grh_real_vec_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.rho_integrated_realCoord"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "49-51"
  statement_hash: "6978f791fe7e"
  proof_hash: "c746dc5a7a15"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index type, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places. Let $`\mathcal F`$ be the Fock vacuum model on $`\mathbb C^{V_E^\infty\times n}`$ with sign $`\varepsilon(\tau,i)=s(i)`$ at $`(\tau,i)`$, and let $`\mathcal S(V)`$ be the adelic vacuum model of $`V`$. Write $`\varrho_\varepsilon(u)`$ for the [Heisenberg translation operator](../definitions/grh_real_heis_op.md) on $`\mathcal F`$, $`\varrho_V(y)`$ for the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md) on $`\mathcal S(V)`$, and $`I_V(v)f`$ for the [integrated action](../definitions/grh_integrated.md).

For every $`y\in\mathbb A_E^n`$, every $`v\in\mathcal F`$, and every $`f\in\mathcal S(V)`$, write $`y_i=((y_{i,\tau})_\tau,y_{i,f})`$. Define $`y^{(f)}_i=(0,y_{i,f})`$ and let $`u=c_\infty(y)`$ be the [archimedean Fock coordinates](../definitions/grh_real_coord.md) of $`y`$, so that $`u_{\tau,i}=(2\pi\,\mathrm{Im}\Phi_\tau(j))^{1/2}y_{i,\tau}`$, where $`j`$ is the element supplied by the Weil data and $`\Phi_\tau`$ is the chosen embedding at $`\tau`$. Then

```math
\varrho_V(y)\,I_V(v)f=I_V\bigl(\varrho_\varepsilon(u)v\bigr)\varrho_V(y^{(f)})f.
```

## Proof

Put $`a=\lambda_\infty(u)`$, with $`\lambda_\infty`$ the [archimedean scaling map](../definitions/grh_real_vec_2.md), and $`b=y^{(f)}`$. The map $`\lambda_\infty`$ multiplies each coordinate at $`\tau`$ by $`(2\pi\,\mathrm{Im}\Phi_\tau(j))^{-1/2}`$ and gives the resulting vector zero finite part. The scaling factor is nonzero because $`\mathrm{Im}\Phi_\tau(j)>0`$ by the Weil data. Thus $`a`$ has the same archimedean part as $`y`$, and $`a+b=y`$, as recorded in the [reconstruction of an adelic vector from its Fock coordinates and finite part](grh_real_vec_real_coord_add.md).

Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md) and let $`\beta`$ be the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$. In its defining formula, $`\beta(a,b)`$ is the standard adelic additive character evaluated at the product of the diagonal image of $`j/2`$ and the dot product $`b^*J_{s,\mathbb A}a`$. At each infinite place, $`b^*`$ is zero. In the finite factor, $`a`$ is zero, so $`J_{s,\mathbb A}a`$ is zero there. Hence $`b^*J_{s,\mathbb A}a=0`$ in $`\mathbb A_E`$, and the additive character takes the value $`1`$ at this argument. The multiplication law of a Heisenberg representation therefore gives $`\varrho_V(a)\varrho_V(b)g=\varrho_V(y)g`$ for every $`g\in\mathcal S(V)`$.

Since the archimedean part of $`b`$ vanishes in every coordinate, the [commutation of such Heisenberg operators with the integrated archimedean action](grh_rho_integrated.md) gives $`I_V(v)\varrho_V(b)f=\varrho_V(b)I_V(v)f`$. Applying the [equivariance of the integrated Fock action under archimedean Heisenberg operators](grh_integrated_real_heis_op.md) at $`u`$ with second argument $`\varrho_V(b)f`$ gives the first equality below. The finite commutation identity and the representation law give the next two.

```math
\begin{aligned}
I_V(\varrho_\varepsilon(u)v)\varrho_V(b)f
&=\varrho_V(a)I_V(v)\varrho_V(b)f\\
&=\varrho_V(a)\varrho_V(b)I_V(v)f\\
&=\varrho_V(y)I_V(v)f.
\end{aligned}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L49-L51)

```lean
lemma rho_integrated_realCoord : V.ϱ y (V.integrated v f) =
  V.integrated (realHeisOp (realCoord y) v) (V.ϱ (0, y · |>.2) f) := by rw [integrated_realHeisOp,
  ← rho_integrated, mul, realVec_realCoord_add] <;> simp [adelicHeis, dotProduct]
```

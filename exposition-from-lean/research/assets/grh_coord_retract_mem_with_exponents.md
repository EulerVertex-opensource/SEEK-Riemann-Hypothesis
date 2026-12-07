---
type: lemma
title: "The coordinate retraction preserves the letter and Hodge exponent conditions"
status: draft
source:
  kind: note
depends_on: [grh_mem_letter_part_iff_mul_zeta, grh_value_at_coord_retract_sub_mem_hodge_fil, grh_span_kisin_loc, grh_coord_retract_sum]
uses_definitions: [grh_with_exponents, grh_coord_retract, grh_mul_zeta, grh_letter_teich, grh_kisin_loc_ainf, grh_kisin_ainf, grh_kisin_loc, grh_value_field, grh_letter_proj, grh_value_field_points, grh_forms_of_type, grh_jump_lattice_value_at, grh_ainf_lattice, grh_jump_lattice_forms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.coordRetract_mem_withExponents"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "127-132"
  statement_hash: "660b069b9662"
  proof_hash: "0dbe287aa226"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with chart ring $`S`$ and subgroup $`\Gamma'`$, a coefficient object $`O`$ for $`k`$ with distinguished root of unity $`\zeta`$, and a jump lattice $`L`$ over $`O`$. Write $`L_0`$ for its underlying lattice and $`V=W(C^\flat)\otimes_{\mathbb Z_p}L_0`$ for its ambient module. Let $`M=\mathfrak M_{\inf}^{\mathrm{loc}}(L)\subseteq V`$ and $`N=\mathfrak M^{\mathrm{loc}}(L)\subseteq M`$. Thus $`M`$ is the [saturation](../definitions/grh_kisin_loc_ainf.md) of the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ by finite products of the $`\varphi^a(E)`$ for $`a\in\mathbb N`$, and $`N`$, the [localized Kisin module](../definitions/grh_kisin_loc.md), consists of the elements of $`M`$ whose values under all forms in $`\mathcal F_L`$ lie in the [de Rham value field](../definitions/grh_value_field.md) $`\mathcal K_0`$. Let $`r_L\colon M\to N`$ be the chosen $`S`$-linear [coordinate retraction](../definitions/grh_coord_retract.md).

Let $`i\in(\mathbb F_{p^{f}})^\times`$ be a letter, where $`f`$ is the degree parameter of $`k`$, and let $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$. Write $`Z=1\otimes(\zeta\cdot-)`$ and let $`[i]\in S`$ be the [Teichmüller lift](../definitions/grh_letter_teich.md) of $`i`$. For $`a\in\mathbb N`$, write $`i_a=\sigma^{-a}(i)`$, where $`\sigma`$ is the permutation $`s\mapsto s^p`$ of the letters. For a letter $`s`$ and an integer $`u`$, a form of type $`u`$ at $`s`$ (an element of $`\mathcal F_L(s,u)`$) is an $`A_{\inf}`$-linear map $`\mu\colon V\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho_L(g)x)=j(g)\cdot\mu(1\otimes x)`$ for every $`x\in L_0`$ and $`g\in\Gamma'`$, and $`\mu(\mathrm{pr}_s(1\otimes x))\in t^{-u}B_{\mathrm{dR}}^+`$ for every $`x\in L_0`$, where $`\mathrm{pr}_s`$ is the [letter projection](../definitions/grh_letter_proj.md). All powers of $`t`$ are taken in $`B_{\mathrm{dR}}^\times`$.

Suppose $`y\in M`$ satisfies $`Zy=[i]y`$ and, for every $`a\in\mathbb N`$, every $`u\in U_{i_a}`$ (the jumps that $`L`$ attaches to $`i_a`$), and every form $`\mu`$ of type $`u`$ at $`i_a`$,
```math
\mu(\varphi^{-a}y)\in t^{c(a,u)}B_{\mathrm{dR}}^+.
```
Then the ambient vector $`r_L(y)`$ belongs to $`M`$, satisfies $`Zr_L(y)=[i]r_L(y)`$, and, for every $`a\in\mathbb N`$, every $`u\in U_{i_a}`$, and every form $`\mu`$ of type $`u`$ at $`i_a`$, satisfies
```math
\mu(\varphi^{-a}r_L(y))\in t^{c(a,u)}B_{\mathrm{dR}}^+.
```

## Proof

Since $`r_L(y)\in N`$, the definition of the [points with values](../definitions/grh_value_field_points.md) in $`\mathcal K_0`$ gives $`r_L(y)\in M`$. Multiplication by $`\zeta`$ on $`L_0`$ is $`O`$-linear and $`\Gamma`$-equivariant, since the representation on $`L_0`$ is $`O`$-linear. It therefore defines the lattice endomorphism $`\zeta\colon L\to L`$ [↗](../definitions/grh_mul_zeta.md), whose scalar extension to $`V`$ is $`Z=1\otimes(\zeta\cdot-)`$. Because $`Z`$ acts on the second tensor factor while $`W(C^\flat)`$ (and hence $`A_{\inf}`$ and $`S`$) and Frobenius $`\varphi`$ act on the first tensor factor, $`Z`$ is $`W(C^\flat)`$-linear (in particular, additive, $`A_{\inf}`$-linear, and $`S`$-linear) and commutes with $`\varphi`$ and all its iterates $`\varphi^{n+1}`$ ($`n\in\mathbb N`$) on pure tensors $`w\otimes x`$, hence on all of $`V`$ by additivity.

We first check that $`Z`$ preserves $`M`$ and $`N`$. Since $`Z`$ is $`A_{\inf}`$-linear and sends each generator $`1\otimes x`$ ($`x\in L_0`$) to $`1\otimes(\zeta x)`$, it preserves the $`A_{\inf}`$-span [of the lattice](../definitions/grh_ainf_lattice.md) $`A_{\inf}\otimes_{\mathbb Z_p}L_0`$. For any [de Rham form](../definitions/grh_jump_lattice_forms.md) $`\mu\in\mathcal F_L`$, the composite $`\mu\circ Z\colon V\to B_{\mathrm{dR}}`$ is $`A_{\inf}`$-linear, and for every $`x\in L_0`$ and $`g\in\Gamma'`$ the $`\Gamma`$-equivariance of multiplication by $`\zeta`$ gives
```math
(\mu\circ Z)(1\otimes\rho_L(g)x)=\mu(1\otimes\zeta\rho_L(g)x)=\mu(1\otimes\rho_L(g)(\zeta x))=j(g)\cdot\mu(1\otimes\zeta x)=j(g)\cdot(\mu\circ Z)(1\otimes x),
```
so $`\mu\circ Z\in\mathcal F_L`$. Now let $`x\in\mathfrak M_{\inf}(L)`$. By definition of the [Kisin module](../definitions/grh_kisin_ainf.md), there is $`m\in\mathbb N`$ with $`\tau^m x\in A_{\inf}\otimes_{\mathbb Z_p}L_0`$ (where $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$), so $`\tau^m Z(x)=Z(\tau^m x)\in A_{\inf}\otimes_{\mathbb Z_p}L_0`$; and for every $`n\in\mathbb N`$ and $`\mu\in\mathcal F_L`$, commuting $`Z`$ with $`\varphi^{n+1}`$ gives $`\mu(\varphi^{n+1}Z(x))=(\mu\circ Z)(\varphi^{n+1}x)\in B_{\mathrm{dR}}^+`$ because $`\mu\circ Z\in\mathcal F_L`$. Thus $`Z`$ preserves $`\mathfrak M_{\inf}(L)`$. If $`x\in M`$, then some finite product $`h\in A_{\inf}`$ of elements $`\varphi^d(E)`$ ($`d\in\mathbb N`$) satisfies $`hx\in\mathfrak M_{\inf}(L)`$, whence $`hZ(x)=Z(hx)\in\mathfrak M_{\inf}(L)`$ and therefore $`Z(x)\in M`$. If moreover $`x\in N`$, then for every $`\mu\in\mathcal F_L`$ we have $`\mu\circ Z\in\mathcal F_L`$ and hence $`\mu(Z(x))=(\mu\circ Z)(x)\in\mathcal K_0`$, so $`Z(x)\in N`$.

Next, by [the spanning property of the localized Kisin module](grh_span_kisin_loc.md), $`M=\mathrm{span}_{A_{\inf}}(N)`$. Since $`y\in M`$, there exist a finite index set $`I`$, coefficients $`b_\alpha\in A_{\inf}`$, and vectors $`v_\alpha\in N`$ ($`\alpha\in I`$) such that
```math
y=\sum_{\alpha\in I}b_\alpha v_\alpha.
```
Let $`\lambda_0\colon A_{\inf}\to S`$ be the chart's chosen coordinate map. Applying [the coordinate retraction formula on finite sums](grh_coord_retract_sum.md) to this representation of $`y`$ gives
```math
r_L(y)=\sum_{\alpha\in I}\lambda_0(b_\alpha)v_\alpha.
```
On the other hand, the scalar $`[i]`$ lies in $`S\subseteq A_{\inf}`$, so $`[i]y`$ belongs to $`M`$. Applying the additive and $`A_{\inf}`$-linear map $`Z`$ to the decomposition of $`y`$ yields
```math
[i]y=Zy=\sum_{\alpha\in I}b_\alpha(Zv_\alpha),
```
where each $`Zv_\alpha`$ lies in $`N`$ because $`Z`$ preserves $`N`$. Applying [the coordinate retraction formula on finite sums](grh_coord_retract_sum.md) to $`[i]y`$, and using the additivity and $`S`$-linearity of $`Z`$ together with the $`S`$-linearity of $`r_L`$, gives
```math
Zr_L(y)=Z\!\left(\sum_{\alpha\in I}\lambda_0(b_\alpha)v_\alpha\right)=\sum_{\alpha\in I}\lambda_0(b_\alpha)(Zv_\alpha)=r_L([i]y)=[i]r_L(y).
```
By [the description of the letter part by the Teichmüller eigenvalue equation](grh_mem_letter_part_iff_mul_zeta.md), this is exactly the letter condition on $`r_L(y)`$.

Fix $`a\in\mathbb N`$, $`u\in U_{i_a}`$, and a form $`\mu`$ of type $`u`$ at $`i_a`$. The definition of [forms of type](../definitions/grh_forms_of_type.md) $`(i_a,u)`$ gives $`\mu\in\mathcal F_L`$. By definition, the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md) $`\mu\circ\varphi^{-a}`$ sends an ambient vector $`x`$ to $`\mu(\varphi^{-a}x)`$. In [the preservation of Hodge congruences to value-field elements by the coordinate retraction](grh_value_at_coord_retract_sub_mem_hodge_fil.md), take the index to be $`a`$, the filtration degree to be $`c(a,u)`$, and the element of $`\mathcal K_a`$ to be $`0`$, which belongs to that field. The hypothesis of that lemma is then
```math
\mu(\varphi^{-a}y)-0\in t^{c(a,u)}B_{\mathrm{dR}}^+,
```
which holds by the assumed bound on $`y`$. The lemma yields the same bound with $`r_L(y)`$ in place of $`y`$. Subtracting zero leaves the value unchanged. Since $`a`$, $`u`$, and $`\mu`$ were arbitrary in the stated domains, all the required filtration bounds hold.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/HodgeExpansion.lean#L127-L132)

```lean
lemma coordRetract_mem_withExponents y (e : y.1 ∈ L.withExponents i c) :
  (coordRetract y).1 ∈ L.withExponents i c :=
  ⟨⟨(coordRetract y).2.1, by simpa [mem_letterPart_iff_mulZeta]
  using mulZeta.map_coordRetract y (k.letterTeich i • y) (mem_letterPart_iff_mulZeta.1 e.1.2)⟩,
  fun a u v μ m ↦ by simpa using
  valueAt_coordRetract_sub_mem_hodgeFil m.1 y (zero_mem _) (by simp_all [withExponents])⟩
```

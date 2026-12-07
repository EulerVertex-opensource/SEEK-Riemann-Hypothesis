---
type: lemma
title: "The letter projection of a Frobenius-translated Kisin element has the standard exponents"
status: draft
source:
  kind: note
depends_on: [grh_letter_proj_mem_letter_part, grh_mem_with_exponents_std_exponent_iff]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_kummer_chart_letter, grh_frob_kisin_ainf, grh_letter_proj, grh_with_exponents, grh_std_exponent, grh_letter_op, grh_letter_teich, grh_mul_zeta, grh_letter_part, grh_step_back, grh_kisin_loc_ainf, grh_jump_lattice_hom, grh_kisin_ainf, grh_ainf_lattice, grh_jump_lattice_forms, grh_semilinear_act, grh_frob_group, grh_ambient]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.letterProj_mem_withExponents"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "176-179"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$, and let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$ with ambient module $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$. Let $`l\in\mathbb N`$, let $`i`$ be a [letter](../definitions/grh_kummer_chart_letter.md) of $`k`$, and let $`x\in V`$ lie in the [Frobenius translate](../definitions/grh_frob_kisin_ainf.md) $`\varphi^l(\mathfrak M_{\inf}(L))`$ of the Kisin lattice. Then its [letter projection](../definitions/grh_letter_proj.md) $`\mathrm{pr}_i(x)`$ belongs to the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) $`X^{c_l}_i(L)`$ for the [standard exponent](../definitions/grh_std_exponent.md) $`c_l(a,u)=-u\,\mathbf 1_{a\ge l}`$.

## Proof

Write $`N=\varphi^l(\mathfrak M_{\inf}(L))`$. By its [definition](../definitions/grh_frob_kisin_ainf.md), $`N`$ is an $`A_{\inf}`$-submodule of $`V`$, where $`A_{\inf}=W(\mathcal O^\flat)`$ acts on $`V`$ through the ring map $`A_{\inf}\to W(C^\flat)`$ induced by $`\mathcal O^\flat\subseteq C^\flat`$. Let $`q=p^f-1`$ be the number of letters, let $`m_\zeta\colon T\to T`$ be the [multiplication](../definitions/grh_mul_zeta.md) by $`\zeta`$, and let $`1\otimes m_\zeta`$ be its $`W(C^\flat)`$-linear extension to $`V`$. By the [definition of the letter endomorphism](../definitions/grh_letter_op.md),

```math
D_i:=[i]^{-1}\zeta=\iota_k([i^{-1}])\,(1\otimes m_\zeta),
```

where $`[i^{-1}]\in S\subseteq A_{\inf}`$ is the [Teichmüller lift](../definitions/grh_letter_teich.md) of the letter $`i^{-1}`$ in the chart ring $`S`$, and $`\iota_k\colon S\to W(C^\flat)`$ is the inclusion into $`A_{\inf}`$ followed by $`A_{\inf}\to W(C^\flat)`$. By the [definition of the letter projection](../definitions/grh_letter_proj.md),

```math
\mathrm{pr}_i=q^{-1}\sum_{n=0}^{q-1}D_i^{\,n},
```

with $`q^{-1}\in\mathbb Z_p`$ acting through $`\mathbb Z_p\to W(C^\flat)`$.

**Step 1: $`N`$ is stable under $`1\otimes m_\zeta`$.** Write $`Z=1\otimes m_\zeta\colon V\to V`$, so $`Z(w\otimes t)=w\otimes\zeta t`$. Let $`\rho`$ be the representation of $`\Gamma`$ on $`T`$ given by $`L`$, let $`j\colon\Gamma\to G_p`$ be the structure map of $`\Gamma`$, and let $`\Gamma'\le\Gamma`$ be the subgroup attached to the chart $`k`$. The map $`m_\zeta`$ is $`O`$-linear and equivariant: $`\rho(g)(\zeta t)=\zeta\,\rho(g)t`$ for all $`g\in\Gamma`$ and $`t\in T`$ (this is part of its [definition](../definitions/grh_mul_zeta.md) as an [equivariant map](../definitions/grh_jump_lattice_hom.md) from $`L`$ to itself). Recall from the [definition](../definitions/grh_frob_kisin_ainf.md) that $`N=\{y\in V\mid\varphi^{-l}y\in\mathfrak M_{\inf}(L)\}`$, where $`\mathfrak M_{\inf}(L)`$ is the [Kisin submodule](../definitions/grh_kisin_ainf.md) over $`A_{\inf}`$, and that $`\varphi^{n}`$ ($`n\in\mathbb Z`$) denotes the action of $`(\varphi^n,1)`$ under the [Frobenius–Galois semilinear action](../definitions/grh_semilinear_act.md) of the [Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$ on the [ambient module](../definitions/grh_ambient.md) $`V`$.

*Claim 1a: $`Z(m\cdot y)=m\cdot Z(y)`$ for every $`m\in\varphi^{\mathbb Z}\times\Gamma`$ and $`y\in V`$.* Both sides are additive in $`y`$ ($`Z`$ is linear and $`y\mapsto m\cdot y`$ is additive), and every element of $`V`$ is a finite sum of pure tensors, so it suffices to take $`y=w\otimes t`$. For $`m=(\varphi^n,g)`$, the semilinear action gives $`Z(m\cdot(w\otimes t))=\varphi^n(j(g)w)\otimes\zeta\rho(g)t`$ and $`m\cdot Z(w\otimes t)=\varphi^n(j(g)w)\otimes\rho(g)(\zeta t)`$, and these agree by the equivariance of $`m_\zeta`$.

*Claim 1b: $`Z`$ maps $`P=\mathrm{span}_{A_{\inf}}\{1\otimes t\mid t\in T\}`$, the $`A_{\inf}`$-span [of the lattice](../definitions/grh_ainf_lattice.md), into itself.* $`Z`$ is $`W(C^\flat)`$-linear, hence $`A_{\inf}`$-linear (the $`A_{\inf}`$-action is through $`A_{\inf}\to W(C^\flat)`$ on the first factor), and $`Z(1\otimes t)=1\otimes\zeta t`$ is again a generator of $`P`$. So $`Z`$ sends finite $`A_{\inf}`$-combinations of generators to finite $`A_{\inf}`$-combinations of generators.

*Claim 1c: if $`\mu`$ is a [de Rham form](../definitions/grh_jump_lattice_forms.md) on $`L`$, so is $`\mu\circ Z`$.* The composite is $`A_{\inf}`$-linear, being a composite of $`A_{\inf}`$-linear maps. For $`t\in T`$ and $`g\in\Gamma'`$, using equivariance of $`m_\zeta`$ and the form condition for $`\mu`$ applied to $`\zeta t`$,

```math
(\mu\circ Z)(1\otimes\rho(g)t)=\mu(1\otimes\zeta\rho(g)t)=\mu\bigl(1\otimes\rho(g)(\zeta t)\bigr)=j(g)\cdot\mu(1\otimes\zeta t)=j(g)\cdot(\mu\circ Z)(1\otimes t).
```

*Claim 1d: $`Z`$ maps $`\mathfrak M_{\inf}(L)`$ into itself.* Let $`y\in\mathfrak M_{\inf}(L)`$. By the definition of the Kisin submodule there is $`a\in\mathbb N`$ with $`\tau^a y\in P`$, where $`\tau\in A_{\inf}`$ is the Teichmüller difference of that definition; then $`\tau^aZ(y)=Z(\tau^ay)\in P`$ by $`A_{\inf}`$-linearity of $`Z`$ and Claim 1b. For $`n\in\mathbb N`$ and a de Rham form $`\mu`$, Claim 1a with $`m=(\varphi^{n+1},1)`$ gives $`\mu(\varphi^{n+1}Z(y))=(\mu\circ Z)(\varphi^{n+1}y)`$, which lies in $`B_{\mathrm{dR}}^+`$ because $`\mu\circ Z`$ is a de Rham form by Claim 1c and $`y\in\mathfrak M_{\inf}(L)`$. Hence $`Z(y)\in\mathfrak M_{\inf}(L)`$.

*Claim 1e: $`Z(N)\subseteq N`$.* If $`y\in N`$ then $`\varphi^{-l}y\in\mathfrak M_{\inf}(L)`$, so by Claim 1a with $`m=(\varphi^{-l},1)`$ and Claim 1d, $`\varphi^{-l}Z(y)=Z(\varphi^{-l}y)\in\mathfrak M_{\inf}(L)`$, that is, $`Z(y)\in N`$.

By Claim 1e and induction on $`n`$, $`(1\otimes m_\zeta)^n x\in N`$ for every $`n\in\mathbb N`$.

**Step 2: $`D_i^{\,n}x\in N`$ for every $`n\in\mathbb N`$.** The map $`1\otimes m_\zeta`$ is $`W(C^\flat)`$-linear, so it commutes with multiplication by the scalar $`\iota_k([i^{-1}])\in W(C^\flat)`$. Hence

```math
D_i^{\,n}=\iota_k([i^{-1}])^n\,(1\otimes m_\zeta)^n=\iota_k\bigl([i^{-1}]^n\bigr)\,(1\otimes m_\zeta)^n,
```

using that $`\iota_k`$ is multiplicative. Now $`[i^{-1}]^n\in S\subseteq A_{\inf}`$, and multiplication by $`\iota_k([i^{-1}]^n)`$ on $`V`$ is the action of the element $`[i^{-1}]^n`$ of $`A_{\inf}`$. Since $`N`$ is an $`A_{\inf}`$-submodule and $`(1\otimes m_\zeta)^n x\in N`$ by Step 1, we get $`D_i^{\,n}x\in N`$.

**Step 3: $`\mathrm{pr}_i(x)\in N`$.** By Step 2 and closure of $`N`$ under addition, $`\sum_{n=0}^{q-1}D_i^{\,n}x\in N`$. The ring map $`\mathbb Z_p\to W(C^\flat)`$ factors as $`\mathbb Z_p\to A_{\inf}\to W(C^\flat)`$, since $`A_{\inf}\to W(C^\flat)`$ is a map of $`\mathbb Z_p`$-algebras ($`W`$ of a map of perfect $`\mathbb F_p`$-algebras). So multiplication by $`q^{-1}\in\mathbb Z_p`$ on $`V`$ is the action of an element of $`A_{\inf}`$, and $`\mathrm{pr}_i(x)=q^{-1}\sum_{n< q}D_i^{\,n}x\in N`$.

**Step 4: $`\mathrm{pr}_i(x)`$ lies in the letter part.** By [the letter projector takes values in the letter submodule](grh_letter_proj_mem_letter_part.md), $`\mathrm{pr}_i(x)\in V_i=V^{\zeta=[i]}`$, the [letter eigensubmodule](../definitions/grh_letter_part.md).

**Step 5: conclusion.** By Steps 3 and 4, $`\mathrm{pr}_i(x)\in\varphi^l(\mathfrak M_{\inf}(L))\cap V_i`$. The [characterization of Frobenius translates by the standard exponent conditions](grh_mem_with_exponents_std_exponent_iff.md), applied to the element $`\mathrm{pr}_i(x)`$, the letter $`i`$ and the integer $`l`$, then gives $`\mathrm{pr}_i(x)\in\mathfrak M_{\inf}^{\mathrm{loc}}(L)\cap V_i`$ and, for every $`a\in\mathbb N`$, every $`u\in U_L(\sigma^{-a}i)`$ and every $`\mu\in\mathcal F_L(\sigma^{-a}i,u)`$,

```math
\mu\bigl(\varphi^{-a}\mathrm{pr}_i(x)\bigr)\in\mathrm{Fil}^{c_l(a,u)}B_{\mathrm{dR}},\qquad c_l(a,u)=\begin{cases}0&a< l,\\-u&a\ge l.\end{cases}
```

Here $`\sigma^{-a}i`$ is the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`a`$ times, and $`c_l`$ is the [standard exponent](../definitions/grh_std_exponent.md). These are exactly the defining conditions of the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`X^{c_l}_i(L)`$, so $`\mathrm{pr}_i(x)\in X^{c_l}_i(L)`$. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/HodgeExpansion.lean#L176-L179)

```lean
lemma letterProj_mem_withExponents (H : x ∈ frobKisinAinf l) : L.letterProj i x ∈ withExponents i
  (stdExponent l) :=
```

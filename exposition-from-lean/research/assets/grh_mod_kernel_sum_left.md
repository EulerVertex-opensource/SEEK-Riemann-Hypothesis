---
type: lemma
title: "Factorization of the modulus theta kernel under a direct sum in the source"
status: draft
source:
  kind: note
depends_on: [grh_theta_box_prod_source, grh_pair_weil_box_prod_source, grh_box_prod_integrated, grh_real_box_prod_poly_vector, grh_box_prod_name, grh_hom_signs_sum_source, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_mod_kernel, grh_space_sum, grh_weil_data, grh_space_2, grh_std_form_2, grh_aut_char, grh_space_hom, grh_modulus_lift_fn, grh_name, grh_poly_vector, grh_integrated, grh_pair_weil, grh_space_theta, grh_pair_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernel_sum_left"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "94-97"
  statement_hash: "ed6c48eb64a1"
  proof_hash: "eaa849713147"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n',n_1`$ be finite index sets, fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and take sign functions $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$, and $`s_1:n_1\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ and $`s'`$ on $`n`$ and $`n'`$, respectively. Such a space of signs $`t`$ on $`I`$ has a Gram matrix $`J`$ over $`E`$ and an adelic frame $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A_E}x=J_{t,\mathbb A}`$, with [standard form](../definitions/grh_std_form_2.md) $`J_{t,\mathbb A}`$ equal to $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite places.

Take $`a,b\in\widehat{[U(1)]}`$, the group of [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one ideles of $`E`$ that are trivial on the rational norm-one elements. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its conjugate. Let $`V`$ be a space of signs $`s_1`$ on $`n_1`$, and take $`a'\in\widehat{[U(1)]}`$. Write $`R=\mathcal O_E/\mathfrak m`$ and $`V_E^\infty`$ for the set of infinite places. Take arbitrary functions $`\Psi:\mathrm{Mat}_{n',n}(R)\to\mathbb C`$ and $`\Psi':\mathrm{Mat}_{n',n_1}(R)\to\mathbb C`$, followed by complex polynomials $`P`$ and $`P'`$ in variables indexed by $`V_E^\infty\times(n'\times n)`$ and $`V_E^\infty\times(n'\times n_1)`$, respectively. Take $`g\in G(E,s)`$, $`g'\in G(E,s_1)`$, and $`h\in G(E,s')`$, where $`G(E,t)`$ uses the unitary group of $`\mathrm{diag}(t)`$ at each infinite place and the finite adelic unitary group of the identity form.

Write $`S\oplus V`$ for the space on $`n\sqcup n_1`$ with concatenated signs, block diagonal Gram matrix, and block diagonal frame. Write $`\mathrm{diag}(g,g')`$ for the block diagonal group element. For an $`n'\times(n\sqcup n_1)`$ matrix $`X`$ over $`R`$, let $`X_1,X_2`$ be its two column blocks and put $`\Psi_\oplus(X)=\Psi(X_1)\Psi'(X_2)`$. Let $`\iota_1`$ and $`\iota_2`$ be the two column inclusions into $`n\sqcup n_1`$. For $`j=1,2`$, let $`\rho_j=(\mathrm{id},\iota_j)_*`$ be the renaming of each variable indexed by $`(w,(r,c))`$ to the variable indexed by $`(w,(r,\iota_j(c)))`$. With $`\theta^{A,B}_{u,v}[F,Q]`$ denoting the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at the modulus $`\mathfrak m`$, and $`aa'`$ the pointwise product of characters,
```math
\theta^{S\oplus V,T}_{aa',b}[\Psi_\oplus,\rho_1(P)\rho_2(P')](\mathrm{diag}(g,g'),h)
=
\theta^{S,T}_{a,b}[\Psi,P](g,h)\,
\theta^{V,T}_{a',b}[\Psi',P'](g',h).
```

## Proof

Set $`W_1=\mathrm{Hom}(S,T)`$, $`W_2=\mathrm{Hom}(V,T)`$, and $`W=\mathrm{Hom}(S\oplus V,T)`$, the [Hom spaces](../definitions/grh_space_hom.md). Restriction to the two column blocks identifies the coordinates of $`W`$ with the disjoint union of those of $`W_1`$ and $`W_2`$. The sign in row $`r`$ and column $`c`$ is $`s'(r)`$ times the sign of column $`c`$, so this identification preserves signs, as in the [distributivity of Hom signs over a disjoint union of source indices](grh_hom_signs_sum_source.md). It defines the adelic box product $`\boxtimes`$ on the model spaces. Keeping the infinite-place coordinate fixed gives the corresponding sign-compatible bijection for the Fock spaces and their box product $`\boxtimes_\infty`$.

Let $`C`$ be the set of finite places dividing $`\mathfrak m`$. For a residue-matrix function $`F`$, let $`L(F)=\mathrm{infl}_{\mathfrak m}(F\circ\mathrm{vec}^{-1})`$ be its [inflation](../definitions/grh_modulus_lift_fn.md) after reading the vector of entries as a matrix. At a finite adelic matrix whose entries are integral at every place in $`C`$, this lift masks the components outside $`C`$, reduces each resulting entry by the reduction map $`\mathrm{red}_{\mathfrak m}`$, and applies $`F`$. At every other matrix the lift is zero. Thus, for every finite adelic matrix $`Y`$ on the combined coordinates,
```math
L(\Psi_\oplus)(Y)=L(\Psi)(Y_1)L(\Psi')(Y_2).
```
Indeed, the integrality condition on $`Y`$ is the conjunction of the two block conditions. If either condition fails, the combined lift and the product both vanish. If both hold, the entrywise masking and reduction commute with restriction to each block, and the equality is the definition of $`\Psi_\oplus`$.

For a Hom space $`U`$ and a residue-matrix function $`F`$ on its coordinates, write $`N_U(F)=\mathcal N_C(L(F))\varphi^\circ_U`$, the [naming map](../definitions/grh_name.md) at $`C`$ applied to $`L(F)`$ and then to the vacuum vector of $`U`$. The defining condition on $`\mathfrak m`$ makes $`C`$ disjoint from its conjugate. Since $`\mathfrak m`$ is a nonzero ideal of $`\mathcal O_E`$ coprime to its conjugate with prime-divisor set $`C`$, and the coordinate sets $`n'\times n`$ and $`n'\times n_1`$ are finite, part 6 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) shows that the two lifts $`L(\Psi)`$ and $`L(\Psi')`$ are Schwartz–Bruhat above $`C`$. With the pointwise identity for the lifts, these are the hypotheses of [the box product of named vacuum vectors](grh_box_prod_name.md), which gives
```math
N_{W_1}(\Psi)\boxtimes N_{W_2}(\Psi')=N_W(\Psi_\oplus).
```

Write $`v_Q`$ for the [polynomial vector](../definitions/grh_poly_vector.md) of a polynomial $`Q`$ with the signs of its Fock coordinates. Under the sign-compatible bijection for the Fock spaces, the two variable inclusions are precisely the renamings $`\rho_1,\rho_2`$. Hence the [external product of polynomial Fock vectors under a sign-preserving coordinate split](grh_real_box_prod_poly_vector.md) gives
```math
v_P\boxtimes_\infty v_{P'}=v_{\rho_1(P)\rho_2(P')}.
```
By definition, the datum used by the theta kernel for $`(F,Q)`$ on $`U`$ is $`I_U(v_Q)N_U(F)`$, where $`I_U`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md). Let $`D_1,D_2,D`$ be these data on $`W_1,W_2,W`$ for $`(\Psi,P)`$, $`(\Psi',P')`$, and $`(\Psi_\oplus,\rho_1(P)\rho_2(P'))`$, respectively. Applying the [compatibility of the box product with integrated Heisenberg actions](grh_box_prod_integrated.md) and substituting the preceding two identities yields
```math
D_1\boxtimes D_2
=I_W\bigl(v_P\boxtimes_\infty v_{P'}\bigr)\bigl(N_{W_1}(\Psi)\boxtimes N_{W_2}(\Psi')\bigr)
=D.
```

Write $`\omega_{u,v}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on the relevant Hom space and $`\theta_U`$ for the [theta functional](../definitions/grh_space_theta.md) of $`U`$. The [source-sum compatibility of the pair Weil action with box products](grh_pair_weil_box_prod_source.md), with common second character $`b`$ and first characters $`a,a'`$, now gives
```math
\omega_{aa',b}(\mathrm{diag}(g,g'),h)D
=\bigl(\omega_{a,b}(g,h)D_1\bigr)\boxtimes
 \bigl(\omega_{a',b}(g',h)D_2\bigr).
```
Apply $`\theta_W`$. By the [theta factorization for a direct sum in the source](grh_theta_box_prod_source.md), the value on the right is the product of $`\theta_{W_1}`$ and $`\theta_{W_2}`$ evaluated on the respective factors. The definitions of the [pair theta kernel](../definitions/grh_pair_theta.md) and of the theta kernel modulo $`\mathfrak m`$ identify the value on the left with the combined kernel and the two values on the right with the two kernels in the stated product.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L94-L97)

```lean
/-- Seesaw identity in the first space: the kernel of (S ⊕ V, T) for characters aa′, b, the
product ΨΨ′ on the two column blocks and PP′, at (g ⊕ g′, h), is θ^{S,T}_{a,b}[Ψ,P](g,h) ·
θ^{V,T}_{a′,b}[Ψ′,P′](g′,h). -/
lemma modKernel_sum_left a' Ψ Ψ' P P' g g' h : modKernel (S.sum V) T (a * a') b 𝔪 (fun x ↦ Ψ
  x.toCols₁ * Ψ' x.toCols₂) (renameRowsCols id .inl P * renameRowsCols id .inr P') (.sum (g, g')) h
  = modKernel S T a b 𝔪 Ψ P g h * modKernel V T a' b 𝔪 Ψ' P' g' h := by erw [← theta_boxProd_source,
  ← pairWeil_boxProd_source, boxProd_integrated, realBoxProd_polyVector, boxProd_name] <;> aesop
```

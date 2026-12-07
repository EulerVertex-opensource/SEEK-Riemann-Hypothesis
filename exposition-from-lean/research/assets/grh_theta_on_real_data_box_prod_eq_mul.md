---
type: lemma
title: "Factorization of the theta term at the block matrix with zero lower block"
status: draft
source:
  kind: note
depends_on: [grh_hom_signs_sum_target, grh_real_signs_comp_split, grh_box_prod_integrated, grh_pair_weil_box_prod_target, grh_rho_box_prod, grh_theta_box_prod_target]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_theta_on_real_data, grh_space_sum, grh_box_prod, grh_real_box_prod, grh_pair_theta, grh_integrated, grh_space_hom, grh_aut_char, grh_pair_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaOnRealData_boxProd_eq_mul"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "65-71"
  statement_hash: "7e5d98150b17"
  proof_hash: "6d4fc4391448"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,b`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t'\colon b\to\mathbb Z^\times`$. Let $`W_1`$ and $`V'`$ be pointed Hermitian spaces of signs $`s`$ and $`t'`$ on $`n`$ and $`b`$, respectively, that is, [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md). Such a space has a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is diagonal with the given signs at every infinite place and is the identity at the finite adeles.

Write $`\mathrm{Hom}(P,Q)`$ for the [Hermitian Hom space](../definitions/grh_space_hom.md) and $`\mathcal S(\mathrm{Hom}(P,Q))`$ for its adelic vacuum model. For signs $`r,t`$ of the source and target, write $`\mathcal F_{r,t}`$ for the Fock space with sign $`t(i)r(j)`$ at coordinate $`(w,i,j)`$, where $`w`$ is an infinite place and $`i,j`$ are target and source indices. Write $`G(E,r)`$ for the adelic unitary group of the standard form with signs $`r`$ at the infinite places and identity form at the finite adeles.

Take $`\alpha,\beta\in\widehat{[U(1)]}`$, the [continuous circle-valued characters of the norm-one adeles that are trivial on the rational norm-one elements](../definitions/grh_aut_char.md). Take arbitrary $`f\in\mathcal S(\mathrm{Hom}(W_1,V'))`$, $`F\in\mathcal S(\mathrm{Hom}(W_1,W_1))`$, $`c\in\mathrm{Mat}_{b\times n}(\mathbb A_E)`$, $`g\in G(E,s)`$, $`u\in G(E,t')`$, $`\phi\in\mathcal F_{s,t'}`$, $`v\in\mathcal F_{s,s}`$ and $`l\in G(E,s)`$.

Write $`I_{\mathrm{Hom}(P,Q)}(\xi)h`$ for the [integrated Heisenberg action](../definitions/grh_integrated.md) on $`\mathrm{Hom}(P,Q)`$, $`\theta^{a,d}_{P,Q}(h,x,p)(\xi)`$ for the [theta functional on real data](../definitions/grh_theta_on_real_data.md), and $`\theta^{P,Q}_{a,d}(h)(p)`$ for the [pair theta kernel](../definitions/grh_pair_theta.md). The external products $`\boxtimes`$ and $`\boxtimes_\infty`$ are the [box product](../definitions/grh_box_prod.md) of adelic Weil models and the [external product of Fock vectors](../definitions/grh_real_box_prod.md) for the canonical split of the target rows, with the infinite-place coordinate kept fixed for $`\boxtimes_\infty`$. With $`u\oplus l`$ the block diagonal group element, one has

```math
\theta^{\alpha,\alpha\beta}_{W_1,V'\oplus W_1}
  \left(f\boxtimes F,\begin{pmatrix}c\\0\end{pmatrix},(g,u\oplus l)\right)(\phi\boxtimes_\infty v)
=
\theta^{\alpha,\beta}_{W_1,V'}(f,c,(g,u))(\phi)\,
\theta^{W_1,W_1}_{\alpha,\alpha}\bigl(I_{\mathrm{Hom}(W_1,W_1)}(v)F\bigr)(g,l).
```

## Proof

The bijection $`(b\times n)\sqcup(n\times n)\to(b\sqcup n)\times n`$ places each row index in its designated summand and leaves the column index fixed. The sign on $`(i,j)`$ is the target sign at $`i`$ times $`s(j)`$, so it restricts to the two required sign functions. This is the compatibility of [Hom signs under a disjoint-union decomposition of the target](grh_hom_signs_sum_target.md). Keeping the infinite place fixed gives the corresponding compatibility of [coordinate signs](grh_real_signs_comp_split.md) for the Fock spaces.

Set $`A=I_{\mathrm{Hom}(W_1,V')}(\phi)f`$ and $`B=I_{\mathrm{Hom}(W_1,W_1)}(v)F`$. By the [compatibility of the box product with integrated Heisenberg actions](grh_box_prod_integrated.md), the integrated vector on the left is $`A\boxtimes B`$. Write $`\omega^{P,Q}_{a,d}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,d}`$ on $`\mathrm{Hom}(P,Q)`$ and set

```math
A'=\omega^{W_1,V'}_{\alpha,\beta}(g,u)A,
\qquad
B'=\omega^{W_1,W_1}_{\alpha,\alpha}(g,l)B.
```

By the description of the matrix of the block diagonal sum, the adelic matrix of $`u\oplus l`$ is block diagonal with the matrices of $`u`$ and $`l`$ in that order. This supplies the matrix hypothesis of the [compatibility of the Weil representation with box products under a block-diagonal target action](grh_pair_weil_box_prod_target.md), with the target-index equivalence taken to be the identity on $`b\sqcup n`$. The first character is $`\alpha`$ for both factors and the two second characters are $`\beta`$ and $`\alpha`$, in target order. Their product is $`\beta\alpha=\alpha\beta`$ by pointwise commutativity of circle-valued characters. Thus the Weil operator on the left sends $`A\boxtimes B`$ to $`A'\boxtimes B'`$.

By definition, the theta functional on real data next applies the Heisenberg operator to the vector obtained from the Weil action and then evaluates the theta functional. Under the row split, the vector of entries of the stacked matrix restricts to $`\mathrm{vec}(c)`$ in the first factor and to zero in the second. Therefore, by the [equivariance of the box product under Heisenberg operators](grh_rho_box_prod.md), this operator sends $`A'\boxtimes B'`$ to

```math
\bigl(\rho_{\mathrm{Hom}(W_1,V')}(\mathrm{vec}(c))A'\bigr)\boxtimes B',
```

where $`\rho_{\mathrm{Hom}(W_1,W_1)}(0)B'=B'`$ because a Heisenberg representation acts as the identity at zero.

The frame of the [direct sum](../definitions/grh_space_sum.md) $`V'\oplus W_1`$ is the block-diagonal matrix $`\mathrm{diag}`$ of the frames of $`V'`$ and $`W_1`$. This supplies the frame hypothesis of the [theta factorization under a block-diagonal target splitting](grh_theta_box_prod_target.md) for the same target-index equivalence. Applying that lemma to the last external product gives

```math
\theta_{\mathrm{Hom}(W_1,V')}\bigl(\rho_{\mathrm{Hom}(W_1,V')}(\mathrm{vec}(c))A'\bigr)\,
\theta_{\mathrm{Hom}(W_1,W_1)}(B').
```

The first factor is the defining expression for the asserted theta term on $`V'`$. The second is the defining expression for the pair theta kernel $`\theta^{W_1,W_1}_{\alpha,\alpha}`$ with integrated vector $`B`$ and group argument $`(g,l)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L65-L71)

```lean
/-- For the target V′ ⊕ W₁ and product data, the theta term at the map (c; 0) is the term for V′ at
c times the theta kernel of (W₁, W₁). -/
lemma thetaOnRealData_boxProd_eq_mul {E n b} {s t'} [Field E] [CMType E] [WeilData E] [Fintype n]
  [Fintype b] {W₁ : Space E n s} (V' : Space E b t') α β f F c g u φ v l : thetaOnRealData W₁
  (V'.sum W₁) α (α * β) (Space.boxProd homSigns_sum_target f F) (.fromRows c 0) (g, .sum (u, l))
  (realBoxProd (realSigns_comp_split homSigns_sum_target) φ v) =
  thetaOnRealData W₁ V' α β f c (g, u) φ * pairTheta W₁ W₁ α α (integrated _ v F) (g, l) := by
  dsimp [thetaOnRealData]; erw [← boxProd_integrated, mul_comm, pairWeil_boxProd_target,
    rho_boxProd, theta_boxProd_target, Heisenberg.Rep.rho_zero_apply] <;> bound
```

---
type: lemma
title: "Local criterion for membership in an adelic unitary level"
status: draft
source:
  kind: note
depends_on: [grh_map_split_gram_lat_middle]
uses_definitions: [grh_shape_2, grh_filling_2, grh_split_gram, grh_lat_middle, grh_filling_g_fin, grh_eval_places, grh_integral_off, grh_is_integral_off]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.mem_unitaryLevel_iff"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "91-94"
  statement_hash: "4c6e4f16bc14"
  proof_hash: "5f93dc952541"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles. For a coefficient ring $`R`$, let $`J_R`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,R}`$, with identity blocks pairing the two sets of $`\rho`$ hyperbolic indices and $`T^{\mathrm{lat}}_{S,R}`$ as the middle block. Here $`U(J_R)`$ is the group of invertible matrices $`g`$ over $`R`$ satisfying $`g^*J_Rg=J_R`$, where $`g^*`$ is the conjugate transpose.

Let $`T`$ be a finite set of finite places of $`E`$ stable under complex conjugation. Write $`E_w`$ for the completion at $`w`$ and $`\mathcal O_w`$ for its ring of integers. Set $`A_T=\prod_{w\in T}E_w`$ and $`O_T=\prod_{w\in T}\mathcal O_w`$, and let $`f_T:A\to A_T`$, $`a\mapsto a_T`$, be evaluation at the places in $`T`$. Let $`\widehat{\mathcal O}_E\subseteq A`$ be the subring of adeles integral at every finite place, and let $`\mathbb A_{E,f}^{\mathrm{int},T}\subseteq A`$ be the subring of adeles integral at every finite place outside $`T`$.

For a unit $`v\in R^\times`$, write $`\Gamma_{J_R}(v)`$ for the principal congruence subgroup of $`U(J_R)`$ modulo $`v`$, taken with respect to the subring $`\widehat{\mathcal O}_E`$ when $`R=A`$ and with respect to $`O_T`$ when $`R=A_T`$: it consists of the matrices $`g`$ for which all entries of $`g`$, $`g^{-1}`$, and $`v^{-1}(g-I)`$ lie in that subring. Let $`x\in G^{\mathrm{lat}}_f=U(J_A)`$, the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md), and $`u\in A^\times`$. Write $`x_T\in U(J_{A_T})`$ for the entrywise image of $`x`$ and $`u_T=f_T(u)\in A_T^\times`$ for the induced image of the unit. If $`u^{-1}\in \mathbb A_{E,f}^{\mathrm{int},T}`$, then

```math
x\in \Gamma_{J_A}(u)
\quad\Longleftrightarrow\quad
\bigl(\text{all entries of }x\text{ and }x^{-1}\text{ lie in }\mathbb A_{E,f}^{\mathrm{int},T}\bigr)
\ \land\ x_T\in \Gamma_{J_{A_T}}(u_T).
```

## Proof

The map $`f_T`$ commutes with the involutions and [carries](grh_map_split_gram_lat_middle.md) $`J_A`$ entrywise to $`J_{A_T}`$. Thus entrywise application of $`f_T`$ gives the unitary group homomorphism $`x\mapsto x_T`$. Entrywise evaluation preserves matrix multiplication and the identity because $`f_T`$ is a ring homomorphism. Applying it to the inverse identities shows that it sends $`x^{-1}`$ to $`x_T^{-1}`$. It also sends $`u^{-1}`$ to $`u_T^{-1}`$, so it sends $`u^{-1}(x-I)`$ to $`u_T^{-1}(x_T-I)`$.

By integrality of a finite adele on and off a finite set of places, an adele $`a`$ belongs to $`\widehat{\mathcal O}_E`$ exactly when $`f_T(a)\in O_T`$ and $`a\in \mathbb A_{E,f}^{\mathrm{int},T}`$. By the definition of $`\Gamma_{J_A}(u)`$, the entrywise characterization of the integral general linear group, and the definition of a matrix with entries in a subring, membership in the adelic level requires every entry of $`x`$, $`x^{-1}`$, and $`u^{-1}(x-I)`$ to lie in $`\widehat{\mathcal O}_E`$. Applying this characterization to each entry, the conditions at $`T`$ are exactly that every entry of $`x_T`$, $`x_T^{-1}`$, and $`u_T^{-1}(x_T-I)`$ lies in $`O_T`$. These are precisely the conditions for membership in the local level. In particular, adelic level membership implies local level membership and integrality of $`x`$ and $`x^{-1}`$ outside $`T`$.

Conversely, suppose the local level condition holds and every entry of $`x`$ and $`x^{-1}`$ belongs to $`\mathbb A_{E,f}^{\mathrm{int},T}`$. The entries of $`I`$ belong to $`\mathbb A_{E,f}^{\mathrm{int},T}`$ because it is a subring. Closure under subtraction gives that every entry of $`x-I`$ lies in $`\mathbb A_{E,f}^{\mathrm{int},T}`$, and multiplying by $`u^{-1}\in \mathbb A_{E,f}^{\mathrm{int},T}`$ gives the same for every entry of $`u^{-1}(x-I)`$. The local level condition supplies the integrality at $`T`$ for all three matrices. Applying the same characterization entrywise now gives integrality at every finite place for all three, which is the required adelic level membership.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L91-L94)

```lean
lemma mem_unitaryLevel_iff {u} (h : ↑u⁻¹ ∈ integralOff T) : x ∈ unitaryLevel (Ô E) u _ ↔
  S.IsIntegralOff T x ∧ S.toPlaces T x ∈ unitaryLevel O (u.map (evalPlaces T)) _ := by
  have i (k : x.1 ∈ _) := (k.isIntMatrix.sub .one).smul h
  simp [unitaryLevel, mem_intGL, IsIntMatrix, mem_Ô_iff T, Units.smul_def, forall_and] at i ⊢; tauto
```

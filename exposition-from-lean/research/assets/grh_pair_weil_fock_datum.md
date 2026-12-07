---
type: lemma
title: "Weil equivariance of the auxiliary Fock datum"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_integrated_all, grh_real_pair_weil_harmonic_poly, grh_pair_weil_upsilon, grh_level_of_le_kf]
uses_definitions: [grh_pair_theta_kernel, grh_fock_datum, grh_level_char, grh_conj_weyl_rep, grh_aux_pair_det_exp, grh_aux_pair_2, grh_weil_data, grh_std_space_2, grh_level_of_2, grh_place_at, grh_aux_level, grh_aux_level_char, grh_weyl_index, grh_integrated, grh_aux_datum, grh_poly_vector, grh_harmonic_poly, grh_pair_weil, grh_pair_theta_ker, grh_upsilon_u1, grh_real_pair_weil, grh_first_block_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.pairWeil_fockDatum"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "153-155"
  statement_hash: "8772b1d74a13"
  proof_hash: "8a8d1f430d82"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`r,n`$ be finite index sets, let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`r`$ and $`n`$, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`W`$ for the space of $`O`$, $`V=I_n`$ for the [standard pointed definite space](../definitions/grh_std_space_2.md), and $`N=|n|`$. Let $`K=K\bigl((w_i)_i,\bar K_O\bigr)`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) for the [combined family of level places](../definitions/grh_place_at.md) $`(w_i)_i`$ of $`O`$ and the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) $`\bar K_O=\bar K_{S_O,u_O}`$, where $`u_O\colon r\hookrightarrow n`$ is the injection of $`O`$. Thus $`K`$ consists of the elements of the standard finite adelic lattice stabilizer whose reductions fix the basis vectors indexed by the image of $`u_O`$ at the chosen places and preserve the span of the complementary basis vectors at the twist places. Let $`\chi=\chi_O`$ be the [level character](../definitions/grh_level_char.md), obtained by applying the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$ to the reduction in this residue subgroup.

For each infinite place $`\tau`$ and $`i\in\mathbb N`$, put $`\kappa(\tau,i)=k^+_O(\tau,i)+k^-_O(\tau,\max(N-i,0))`$, where $`k^\pm_O`$ are the column multiplicities of $`O`$, and let $`e(\tau)=e_O(\tau)=-\sum_{1\le i< N}k^-_O(\tau,i)`$ in $`\mathbb Z`$ be the [determinant exponent](../definitions/grh_aux_pair_det_exp.md). Write $`\rho=\overline\rho_{\kappa,e}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) on $`\mathbb C^{I_{n,\kappa}}`$, whose coordinates are indexed by the [families of chosen standard fillings](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$ at the infinite places. Write $`\phi_O`$ for the [Fock datum](../definitions/grh_fock_datum.md) of $`O`$ and $`\omega`$ for the representation of the [theta kernel](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$.

For every $`x\in G_\infty(E,\mathbf 1)=\prod_{\tau\mid\infty}U(I_n)(\mathbb C)`$, every $`k\in K`$, and every $`\xi\in\mathbb C^{I_{n,\kappa}}`$, one has in $`\mathcal S(\mathrm{Hom}(W,V))`$
```math
\omega\bigl(1,(x,\iota_K(k))\bigr)\phi_O(\overline\xi)
=\chi(k)\,\phi_O\bigl(\overline{\rho(x)\xi}\bigr).
```
Here $`1`$ is the identity of the full adelic group of $`W`$, $`\iota_K`$ is the inclusion into the finite adelic group of $`V`$, and the bar denotes coordinatewise complex conjugation.

## Proof

Let $`B=I_{\mathrm{Hom}(W,V)}`$ be the bounded complex-bilinear [integrated Heisenberg action](../definitions/grh_integrated.md) for $`\mathrm{Hom}(W,V)`$, and let $`\Upsilon=\Upsilon_O`$ be the [auxiliary finite datum](../definitions/grh_aux_datum.md), viewed in the ambient data space. For any coordinate vector $`\eta`$, let $`v_\eta`$ be the [polynomial vector](../definitions/grh_poly_vector.md) of the [harmonic polynomial](../definitions/grh_harmonic_poly.md) $`P^{\mathrm{harm}}_O(\eta)`$, with the signs of $`\mathrm{Hom}(W,V)`$ repeated at every infinite place. By the definition of $`\phi_O`$, $`\phi_O(\eta)=B(v_\eta,\Upsilon)`$.

The representation $`\omega`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ for $`W,V`$ with the characters $`a`$ and $`b`$ of $`O`$, by the definition of the [theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md). Let $`\nu`$ be the number of negative signs of $`W`$. Since $`a=\upsilon_{U(1)}^{\nu}`$, a power of the [splitting character on the norm-one ideles](../definitions/grh_upsilon_u1.md), it has constant weight $`\gamma(\tau)=\nu`$ and trivial tame part. Since the character $`\mu`$ of $`O`$ has weight $`\mathrm{wt}_O`$ and tame part $`\psi`$, the rank twist $`b`$ has weight $`\gamma'(\tau)=\mathrm{wt}_O(\tau)+\lfloor N/2\rfloor`$ and tame part $`\psi`$. These are the weight hypotheses of the [archimedean and finite factorization of the integrated Weil action](grh_pair_weil_integrated_all.md). Applying that identity with both components of the first group element equal to the identity gives
```math
\omega\bigl(1,(x,\iota_K(k))\bigr)\phi_O(\overline\xi)
=B\Bigl(\omega^\infty_{\gamma,\gamma'}(1,x)v_{\overline\xi},\ \omega\bigl(1,(1,\iota_K(k))\bigr)\Upsilon\Bigr),
```
where $`\omega^\infty_{\gamma,\gamma'}`$ is the [archimedean pair Weil representation](../definitions/grh_real_pair_weil.md). By the [equivariance of harmonic Fock vectors under the real Weil representation](grh_real_pair_weil_harmonic_poly.md), the first argument of $`B`$ is $`v_{\overline{\rho(x)\xi}}`$. That result uses the constant first weight $`\nu`$ and allows the second weight $`\gamma'`$ used here.

For the second argument, since [the level subgroup is contained in the standard lattice stabilizer](grh_level_of_le_kf.md), $`\iota_K(k)`$ has a lift to the standard lattice stabilizer of $`V`$. Let $`j`$ be the reduction of $`k`$. By the definition of that reduction map, the reduction family of the lift is the underlying family of $`j`$, which belongs to $`\bar K_O`$. The identity in the lattice stabilizer of $`W`$ reduces to the identity family, and the [first-block homomorphism](../definitions/grh_first_block_hom.md) $`\mathrm{diag}_u(\cdot,1)`$ sends that family to the identity. Hence the reduction hypothesis of the [Weil transformation law for the auxiliary datum](grh_pair_weil_upsilon.md) holds with the identity on the $`W`$ side, the lift of $`k`$ on the $`V`$ side, and $`j`$ as the residue element. Each determinant in the chosen-place product is $`1`$, so each tame character value is $`1`$ and the inverse product is $`1`$, including for an empty family. The transformation law therefore gives
```math
\omega\bigl(1,(1,\iota_K(k))\bigr)\Upsilon
=\bar\chi_O(j)\,\Upsilon
=\chi(k)\,\Upsilon.
```
Substitute the two evaluations into the bilinear expression. Complex linearity in the second argument takes $`\chi(k)`$ outside $`B`$, leaving $`B(v_{\overline{\rho(x)\xi}},\Upsilon)=\phi_O(\overline{\rho(x)\xi})`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L153-L155)

```lean
/-- For x in the real group of V and k in the level of the auxiliary pair, ω(1, (x, k)) sends
J(ξ) to χ(k) J(ρ(x)ξ), where J(ξ) is the datum `AuxPair.fockDatum` at the conjugate vector ξ̄, ρ =
`conjWeylRep`, χ = `AuxPair.levelChar`. -/
lemma AuxPair.pairWeil_fockDatum x k ξ : O.pairThetaKernel.ω (1, x, k.1) (O.fockDatum (star ξ)) =
  O.levelChar k • O.fockDatum (star (conjWeylRep _ O.detExp x ξ)) := by erw
  [pairWeil_integrated_all, realPairWeil_harmonicPoly, O.pairWeil_upsilon 1 ⟨k, _⟩] <;> aesop
```

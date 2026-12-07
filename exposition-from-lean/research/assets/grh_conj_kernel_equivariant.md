---
type: lemma
title: "Rational and level equivariance of the conjugated theta kernel"
status: draft
source:
  kind: note
depends_on: [grh_pair_theta_mul, grh_is_of_fin_order_level_char, grh_pair_weil_fock_datum]
uses_definitions: [grh_conj_kernel, grh_level_char, grh_std_space_2, grh_aux_pair_det_exp, grh_pair_theta, grh_aux_pair_a, grh_aux_pair_b, grh_pair_theta_kernel, grh_aux_pair_2, grh_weil_data, grh_level_of_2, grh_place_at, grh_aux_level, grh_aux_level_char, grh_aux_pair_kappa, grh_weyl_index, grh_weight_rep, grh_conj_weyl_rep, grh_fock_datum, grh_pair_theta_ker, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.conjKernel_equivariant"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "160-164"
  statement_hash: "7d8334556ae2"
  proof_hash: "5c142aa60096"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets, let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`r`$ and $`n`$, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`I_n`$ for the [standard Hermitian space](../definitions/grh_std_space_2.md) with identity Gram matrix and identity adelic frame. Write $`G_f(E,n)`$ for the unitary group of the identity form over the finite adeles of $`E`$, and write $`G(E,\varepsilon_O)`$ for the product of $`G_f(E,r)`$ with one copy of $`U(\mathrm{diag}(\varepsilon_O))(\mathbb C)`$ at each infinite place, where $`\varepsilon_O`$ is the sign function of $`O`$.

Let $`K_O=K\bigl((w_i)_i,\bar K_O\bigr)`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) for the [combined family of level places](../definitions/grh_place_at.md) $`(w_i)_i`$ of $`O`$ and the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) $`\bar K_O=\bar K_{S_O,u_O}`$, where $`S_O`$ is the level-places datum of $`O`$ and $`u_O\colon r\hookrightarrow n`$ its injection. Thus $`K_O`$ consists of elements of the standard integral subgroup of $`G_f(E,n)`$ whose reductions fix the basis vectors indexed by the image of $`u_O`$ at the chosen places and preserve the span of the complementary basis vectors at the twist places. Let $`\chi=\chi_O`$ be the [level character](../definitions/grh_level_char.md), the pullback of the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$ along the reduction map on $`K_O`$.

For each infinite place $`\tau`$ and each $`i\in\mathbb N`$, let $`\kappa_\tau(i)=\kappa_O(\tau,i)=k^+_O(\tau,i)+k^-_O(\tau,\max(|n|-i,0))`$ be the [mixed weight](../definitions/grh_aux_pair_kappa.md), where $`k^\pm_O`$ are the column multiplicities of $`O`$. Let $`e_\tau=e_O(\tau)=-\sum_{1\le i<|n|}k^-_O(\tau,i)`$ be the [determinant exponent](../definitions/grh_aux_pair_det_exp.md), with the sum taken in $`\mathbb Z`$ and the empty sum equal to zero. Let $`V_\kappa`$ be the space of complex-valued functions on $`I_{n,\kappa}`$, the [families of chosen standard fillings](../definitions/grh_weyl_index.md) of column data $`\kappa_\tau`$ and heights below $`|n|`$ at each infinite place. Let $`\rho=\rho^{I_n}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) of $`I_n`$ with parameters $`(\kappa,e)`$, obtained by applying the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$ to the archimedean components of a rational unitary element.

For every $`\gamma\in U(I_n)(E)`$, every $`k\in K_O`$, every $`v\in V_\kappa`$, every $`g\in G(E,\varepsilon_O)`$, and every $`x\in G_f(E,n)`$, the [conjugated theta kernel](../definitions/grh_conj_kernel.md) $`\overline{\mathcal K}_O`$ satisfies

```math
\overline{\mathcal K}_O(g,\gamma_f x k)\bigl(\chi(k)\,\rho(\gamma)v\bigr)
=\overline{\mathcal K}_O(g,x)(v),
```

where $`\gamma\mapsto\gamma_f`$ is the finite-adelic embedding of the rational unitary group and $`k`$ in the product denotes its image in $`G_f(E,n)`$.

## Proof

Write $`D=\phi_O`$ for the [Fock datum](../definitions/grh_fock_datum.md) of $`O`$. Let $`\omega`$ and $`\theta`$ be the representation and theta functional of the [theta kernel](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$ for the pair $`(W,I_n)`$, where $`W`$ is the space of $`O`$, with the [characters](../definitions/grh_aux_pair_a.md) $`a`$ and $`b`$ [↗](../definitions/grh_aux_pair_b.md). For a datum $`f`$ and an adelic pair $`p`$, put $`\Theta(f;p)=\theta(\omega(p)f)`$. By the definitions of the [theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{W,I_n}_{a,b}`$ and the [theta kernel for a pair of Hermitian spaces](../definitions/grh_pair_theta.md) $`\theta^{W,I_n}_{a,b}`$, this is the pair theta function used in $`\overline{\mathcal K}_O`$. Thus, with coordinatewise conjugation on $`V_\kappa`$,

```math
\overline{\mathcal K}_O(g,y)(u)=\overline{\Theta(D(\overline u);(g,(1,y)))}.
```

Write $`\gamma_\infty`$ for the archimedean component of the rational embedding of $`\gamma`$. Its finite component is $`\gamma_f`$ by the definitions of the [finite component of the rational embedding](../definitions/grh_emb_fin.md) and of $`\gamma\mapsto\gamma_f`$. By the definition of $`\rho^{I_n}_{\kappa,e}`$, the operator $`\overline\rho_{\kappa,e}(\gamma_\infty)`$ is $`\rho(\gamma)`$. Apply the [Weil equivariance of the auxiliary Fock datum](grh_pair_weil_fock_datum.md) at $`\gamma_\infty`$, $`k^{-1}`$, and $`v`$. This gives

```math
\omega\bigl(1,(\gamma_\infty,k^{-1})\bigr)D(\overline v)
=\chi(k^{-1})D\bigl(\overline{\rho(\gamma)v}\bigr).
```

Since $`\chi`$ is a monoid homomorphism on a group, $`\chi(k^{-1})=\chi(k)^{-1}`$. The [finite order of values of the level character](grh_is_of_fin_order_level_char.md) applies because $`\chi`$ is pulled back along the reduction map, and gives $`|\chi(k)|=1`$. Hence $`\chi(k^{-1})=\overline{\chi(k)}`$, since the inverse of a complex number of modulus one is its conjugate. The map $`D`$ is complex-linear by the linearity of the harmonic polynomial map, the polynomial-to-Fock map, and the integrated map with the finite datum fixed. The right-hand side of the preceding identity is therefore $`D(\overline{\chi(k)\rho(\gamma)v})`$.

Now take $`p=(g,(1,\gamma_f x k))`$ and $`q=(1,(\gamma_\infty,k^{-1}))`$, viewing the level elements in the finite adelic group. Componentwise multiplication gives $`pq=(g,(\gamma_\infty,\gamma_f x))`$. The [right translation of the theta kernel by the pair Weil representation](grh_pair_theta_mul.md), which moves the action of the right factor onto the datum, yields

```math
\Theta\bigl(D(\overline{\chi(k)\rho(\gamma)v});p\bigr)
=\Theta\bigl(D(\overline v);(g,(\gamma_\infty,\gamma_f x))\bigr).
```

The element $`(\gamma_\infty,\gamma_f)`$ belongs to the group of rational points of $`I_n`$ in the adelic unitary group, because it is the rational image of $`\gamma`$. Since $`(\gamma_\infty,\gamma_f x)=(\gamma_\infty,\gamma_f)(1,x)`$, applying the left invariance of the theta kernel under rational points in the first variable to the swapped theta kernel gives

```math
\Theta\bigl(D(\overline v);(g,(\gamma_\infty,\gamma_f x))\bigr)
=\Theta\bigl(D(\overline v);(g,(1,x))\bigr).
```

Taking complex conjugates of these two equalities and using the defining evaluation formula for $`\overline{\mathcal K}_O`$ proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L160-L164)

```lean
/-- For γ in U(I_n)(E), x in G_f and k in the level subgroup, the kernel `AuxPair.conjKernel` at (g,
γxk) applied to χ(k)ρ(γ)v equals the kernel at (g, x) applied to v, where χ = `AuxPair.levelChar`
and ρ = `Space.weightRep`. -/
lemma AuxPair.conjKernel_equivariant γ k v g x : O.conjKernel g (stdEmbFin γ * x * k.1) (O.levelChar
  k • (stdSpace ..).weightRep _ O.detExp γ v) = O.conjKernel g x v := congrArg star (.trans (by
  simpa [← pairTheta_mul, ↓Complex.inv_eq_conj (LevelPlaces.isOfFinOrder_level_char k).norm_eq_one,
    map_inv, Prod.mul_def] using! congr(pairTheta _ _ O.a O.b $(O.pairWeil_fockDatum _ k⁻¹ _) (_, 1,
    _ * k)).symm) (O.pairThetaKernel.swap.theta_rat_mul _ ⟨_, rfl⟩ _))
```

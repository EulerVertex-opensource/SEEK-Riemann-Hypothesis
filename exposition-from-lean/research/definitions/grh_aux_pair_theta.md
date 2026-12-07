---
type: definition
title: "Theta transform of auxiliary-pair forms"
status: draft
depends_on: [grh_form_v, grh_std_class_sum, grh_aux_pair_level_group, grh_conj_kernel, grh_class_sum, grh_cm_type_2, grh_weil_data, grh_aux_pair_2, grh_std_space_2, grh_level_of_2, grh_aux_level, grh_level_form, grh_aux_level_char, grh_mixed_weight, grh_aux_pair_det_exp, grh_pair_theta, grh_fock_datum, grh_integrated, grh_harmonic_poly, grh_aux_datum, grh_upsilon_u1, grh_rank_twist, grh_aux_pair_a, grh_aux_pair_b]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.θ"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "160-161"
  statement_hash: "a4a1c3436b15"
  proof_hash: "1da520655c19"
uses_definitions: []
---

## Statement

For a CM number field $`E`$ with a [CM type](grh_cm_type_2.md) and [Weil data](grh_weil_data.md) $`\mathcal W_E`$, finite index sets $`r,n`$, and an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`E`$, $`r`$, $`n`$, this definition assigns to each form in $`\mathcal F_V`$ a complex-valued function on the adelic unitary group of the space $`W`$ of $`O`$ by a weighted class sum of the conjugate theta kernel.

Let $`V=I_n`$ be the [standard definite space](grh_std_space_2.md), $`\Gamma=\Gamma_{I_n,f}`$ its group of rational points in $`G_f(V)`$, and $`K=K_O`$ the [level group](grh_aux_pair_level_group.md) of $`O`$, which is the [congruence level subgroup](grh_level_of_2.md) $`K`$ cut out by the [auxiliary level subgroup](grh_aux_level.md) $`\bar K_{O,u_O}`$, where $`u_O\colon r\hookrightarrow n`$ is the injection of $`O`$. The domain is precisely the space of [algebraic forms at auxiliary level](grh_form_v.md)
```math
\mathcal F_V=\mathcal A_{\kappa_O,e_O}\qquad\bigl(\text{level }\bar K_{O,u_O},\ \text{level character }\bar\chi_O\bigr),
```
the space of [algebraic forms of weight](grh_level_form.md) $`(\kappa_O,e_O)`$ with the [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$, where $`\kappa_O=\mathrm{mix}(k^+_O,k^-_O)`$ is the [mixed column multiplicity](grh_mixed_weight.md) of the column multiplicities $`k^\pm_O`$ of $`O`$ and, for each infinite place $`\tau`$ of $`E`$, the [determinant exponent](grh_aux_pair_det_exp.md) is
```math
e_O(\tau)=-\left(\sum_{1\le i<|n|}k^-_O(\tau,i)\right)\in\mathbb Z.
```
We write $`\theta_O`$ for the complex-linear map
```math
\theta_O:\mathcal F_V\longrightarrow_{\mathbb C}\bigl(G(E,\varepsilon_O)\to\mathbb C\bigr),
```
where $`\varepsilon_O`$ is the sign function of $`O`$.
For every $`\Xi\in\mathcal F_V`$ and every $`g\in G(E,\varepsilon_O)`$, its value is
```math
(\theta_O\Xi)(g)=\sum_{c\in\Gamma\backslash G_f(V)/K}^{\mathrm{fin}}
\left(\#(\Gamma\cap h_cKh_c^{-1})\right)^{-1}
\cdot\overline{\theta^{W,V}_{a,b}\bigl(\phi_O(\overline{\Xi(h_c)})\bigr)\bigl(g,(1,h_c)\bigr)}.
```
Here $`h_c`$ is a fixed representative of the double coset $`c`$, and $`\theta^{W,V}_{a,b}`$ is the [theta kernel for the pair](grh_pair_theta.md) $`(W,V)`$. The inner bar is the coordinatewise complex conjugation on the form's value space used in the [conjugated theta kernel](grh_conj_kernel.md) $`\overline{\mathcal K}_O`$; the outer bar is complex conjugation. Thus $`(\theta_O\Xi)(g)`$ is the [class sum for the standard definite space](grh_std_class_sum.md) at level $`K_O`$, an instance of the [stabilizer-weighted sum](grh_class_sum.md) $`\Sigma_{\Gamma\backslash G_f(V)/K}`$, of the function $`h\mapsto\overline{\mathcal K}_O(g,h)(\Xi(h))`$. The datum is the [Fock datum](grh_fock_datum.md)
```math
\phi_O(\xi)=I_{\mathrm{Hom}(W,V)}\bigl(P_O^{\mathrm{harm}}(\xi)\bigr)\bigl(\Upsilon_O\bigr),
```
the [integrated Heisenberg action](grh_integrated.md) of the [harmonic polynomial](grh_harmonic_poly.md) $`P_O^{\mathrm{harm}}(\xi)`$ (through its Fock vector) applied to the underlying vector of the [auxiliary finite datum](grh_aux_datum.md) $`\Upsilon_O`$, and the characters are $`a=\upsilon_{U(1)}^{\#\varepsilon_O^{-1}(-1)}`$ and $`b=\mu_O\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$. Here $`\upsilon_{U(1)}`$ is the [restriction of the splitting character to the norm-one ideles](grh_upsilon_u1.md), $`\#\varepsilon_O^{-1}(-1)`$ is the number of indices with sign $`-1`$, and $`b`$ is the [rank twist](grh_rank_twist.md) of the character $`\mu_O`$ of $`O`$; these are the [auxiliary character](grh_aux_pair_a.md) and the [rank-twisted character](grh_aux_pair_b.md) of $`O`$. The rational coefficient acts on $`\mathbb C`$ by its usual scalar action. The symbol $`\sum^{\mathrm{fin}}`$ denotes the finitary sum: it sums the nonzero terms when their support is finite and is zero otherwise. Likewise, the cardinality $`\#`$ of an infinite set is taken to be zero, and the inverse of zero in $`\mathbb Q`$ is zero. No additional finiteness or nonvanishing hypotheses are imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L160-L161)

```lean
def θ : O.FormV →ₗ[ℂ] G E O.signs → ℂ := by use ⟨fun Ξ g ↦ stdClassSum O.levelGroup fun h ↦
  O.conjKernel g h (Ξ h), ?_⟩ <;> simp [apply_eq_evalForm, classSum, Finset.mul_sum, funext_iff]
```

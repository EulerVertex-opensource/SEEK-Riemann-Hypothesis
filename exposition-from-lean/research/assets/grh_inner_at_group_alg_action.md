---
type: lemma
title: "Self-adjointness of central idempotents on auxiliary level forms"
status: draft
source:
  kind: note
depends_on: [grh_self_adjoint, grh_inner_at_form_action, grh_inner_at_eq_std_class_sum, grh_weyl_gram_pos_def, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_inner_at, grh_aux_pair_2, grh_form_v, grh_aux_pair_det_exp, grh_aux_level, grh_aux_level_char, grh_form_action, grh_group_alg_action, grh_is_central_proj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.innerAt_groupAlgAction"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "86-88"
  statement_hash: "b635c992f43e"
  proof_hash: "8de6595f974a"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`G=\prod_{i\in I_{\mathrm{ch}}}\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$, where $`I_{\mathrm{ch}}`$ is the index set of the chosen places of $`O`$, $`w^{\mathrm{ch}}_i`$ is the chosen place at $`i`$, and $`k_{w^{\mathrm{ch}}_i}`$ is the residue field of the completion of $`E`$ at $`w^{\mathrm{ch}}_i`$. Let $`\mathcal F_V`$ be the space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) on $`I_n`$ of weight $`(\kappa_O,e_O)`$, with $`e_O`$ the [determinant exponent](../definitions/grh_aux_pair_det_exp.md), at the level cut out by the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) $`\bar K_O=\bar K_{S_O,u_O}`$ of the level places of $`O`$ and the injection $`u_O`$, with the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$ pulled back by reduction. Write $`\rho=\rho_O`$ for the [determinant-twisted right translation](../definitions/grh_form_action.md) of $`G`$ on $`\mathcal F_V`$.

Fix $`e=\sum_{g\in G}a_g[g]\in\mathbb C[G]`$ with $`e^2=e`$ and $`a_{hgh^{-1}}=a_g`$ for all $`g,h\in G`$. Set $`T_e=\sum_{g\in G}a_g\rho(g)`$. For every ring automorphism $`\sigma`$ of $`\mathbb C`$, let $`\langle\cdot,\cdot\rangle_\sigma`$ be the [index-normalized twisted Weyl pairing](../definitions/grh_inner_at.md) at $`\sigma`$, semilinear in the first variable for $`\sigma^{-1}\circ\mathrm{conj}\circ\sigma`$ and complex-linear in the second. Then for every such $`\sigma`$ and all $`x,y\in \mathcal F_V`$,

```math
\langle T_e x,y\rangle_\sigma=\langle x,T_e y\rangle_\sigma.
```

## Proof

Each residue field $`k_{w^{\mathrm{ch}}_i}`$ is finite. Since $`r`$ is finite, the invertible matrices over each $`k_{w^{\mathrm{ch}}_i}`$ form a finite group, and the finite product $`G`$ is finite. To equip $`\mathcal F_V`$ with the complex inner product structure required by [the self-adjointness of central idempotents for invariant twisted sesquilinear forms](grh_self_adjoint.md), we verify that $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ (the twisted pairing at the identity automorphism) is a complex inner product. Write $`G_f`$ for the finite adelic unitary group of $`I_n`$, $`\Gamma_f\le G_f`$ for the finite adelic image of its rational points, and $`K`$ for the congruence level subgroup cut out by $`\bar K_O`$ at the level places of $`O`$. By parts 7 and 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), $`K`$ is a level subgroup and $`(\Gamma_f,K)`$ has finite type (as $`I_n`$ has all signs $`+1`$), so $`\Gamma_f\backslash G_f/K`$ is finite and every stabilizer $`\Gamma_f\cap g_cKg_c^{-1}`$ is finite; each stabilizer contains the identity, hence has positive cardinality $`|\Gamma_f\cap g_cKg_c^{-1}|>0`$. By [the class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) at the identity automorphism (applied to the level-places datum of $`O`$, the subgroup $`\bar K_O`$, the character $`\bar\chi_O`$, and the weight $`(\kappa_O,e_O)`$), for all $`\varphi,\varphi'\in\mathcal F_V`$ and chosen representatives $`g_c`$ of $`c\in\Gamma_f\backslash G_f/K`$,

```math
\langle\varphi,\varphi'\rangle_{\mathrm{id}}=\sum_{c\in\Gamma_f\backslash G_f/K}\frac{\overline{\varphi(g_c)}^{\mathsf T}G_{n,\kappa_O}\,\varphi'(g_c)}{|\Gamma_f\cap g_cKg_c^{-1}|},
```

where $`G_{n,\kappa_O}`$ is the complex Weyl Gram matrix for $`\kappa_O`$. By [positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md) (since $`n`$ and the set of infinite places of $`E`$ are finite), $`G_{n,\kappa_O}`$ is Hermitian and $`\overline{\xi}^{\mathsf T}G_{n,\kappa_O}\xi`$ is real and strictly positive for every nonzero vector $`\xi`$, hence real and nonnegative for all $`\xi`$. Because the weights $`|\Gamma_f\cap g_cKg_c^{-1}|^{-1}`$ are positive rational numbers, $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ is conjugate-symmetric and satisfies $`\langle\varphi,\varphi\rangle_{\mathrm{id}}\ge 0`$ for all $`\varphi\in\mathcal F_V`$; it is conjugate-linear in the first variable and complex-linear in the second by definition of the twisted pairing at the identity automorphism. If $`\langle\varphi,\varphi\rangle_{\mathrm{id}}=0`$, then every term in this finite sum of nonnegative real numbers vanishes, so the positivity of the weights and positive definiteness of $`G_{n,\kappa_O}`$ force $`\varphi(g_c)=0`$ for every double coset representative $`g_c`$. Since every $`g\in G_f`$ lies in $`\Gamma_f g_c K`$ for some $`c`$, the left $`\Gamma_f`$-equivariance and right $`K`$-equivariance of $`\varphi\in\mathcal F_V`$ imply $`\varphi(g)=0`$ for all $`g\in G_f`$, i.e., $`\varphi=0`$. Thus $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ makes $`\mathcal F_V`$ a complex inner product space. The idempotence of $`e`$ and the conjugation invariance of its coefficients say exactly that $`e`$ is a central projection in $`\mathbb C[G]`$.

Fix $`\sigma`$ and put $`B(u,v)=\langle u,v\rangle_\sigma`$. The pairing $`\langle\cdot,\cdot\rangle_\sigma`$ has the required semilinearity and linearity. [The invariance of the twisted pairing under the chosen residue-group action](grh_inner_at_form_action.md) gives, for every $`g\in G`$ and $`u,v\in \mathcal F_V`$,

```math
B(\rho(g)u,\rho(g)v)=B(u,v).
```

Apply the self-adjointness of central idempotents to $`\rho`$, $`e`$, $`\sigma`$, and $`B`$ with this invariance identity. It gives $`B(\rho_{\mathrm{alg}}(e)x,y)=B(x,\rho_{\mathrm{alg}}(e)y)`$ for all $`x,y\in \mathcal F_V`$, where $`\rho_{\mathrm{alg}}`$ is the algebra homomorphism extending $`\rho`$. This extension sends $`[g]`$ to $`\rho(g)`$ and is complex-linear, so $`\rho_{\mathrm{alg}}(e)=T_e`$, the operator $`\rho_O(e)`$ given by the [group algebra action on the auxiliary form space](../definitions/grh_group_alg_action.md). Substitution gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L86-L88)

```lean
/-- A central idempotent e₀ of the group algebra of ∏_{w ∈ M} GL_r(k_w) acts on forms on V
self-adjointly for the class sum metric at every σ: ⟨e₀x, y⟩_σ = ⟨x, e₀y⟩_σ. -/
lemma AuxPair.innerAt_groupAlgAction (he : IsCentralProj e₀') σ x y :
    innerAt σ (O.groupAlgAction e₀' x) y = innerAt σ x (O.groupAlgAction e₀' y) :=
  he.self_adjoint _ σ _ (O.innerAt_formAction σ) ..
```

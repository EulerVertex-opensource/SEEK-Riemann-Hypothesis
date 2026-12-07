---
type: lemma
title: "Positivity of the mass of the standard Hermitian lattice"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level, grh_exists_is_compact_finite_part, grh_class_sum_one_pos, grh_is_open_int_gl, grh_mem_ud4]
uses_definitions: [grh_cm_type_2, grh_mass_2, grh_class_sum, grh_kf, grh_place_embedding, grh_space_gamma_f, grh_std_space_2, grh_is_level_2, grh_af, grh_has_finite_type, grh_std_rat_points]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "mass_pos"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "188-188"
  statement_hash: "6a690f9014d1"
  proof_hash: "d963c2adb581"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of a complex embedding inducing each infinite place of $`E`$. For every $`\ell\in\mathbb N`$, including $`\ell=0`$, the real mass of the genus of the standard Hermitian lattice $`\mathcal O_E^\ell`$ is strictly positive.

Here the Hermitian form has Gram matrix $`I_\ell`$. Let $`G_f=\{g\in\mathrm{GL}_\ell(\mathbb A_{E,f}):g^*g=I_\ell\}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$ and $`g^*`$ is conjugate transpose for the CM involution. Let $`\Gamma`$ be the image of the $`E`$-rational unitary group of $`I_\ell`$ in $`G_f`$, and let $`K_0=G_f\cap\mathrm{GL}_\ell(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ consists of the finite adeles integral at every finite place. The mass is the class sum of the constant function $`1`$. With a representative $`g_c`$ chosen for each double coset $`c`$, it is given by

```math
\mathrm{mass}(E,\ell)=\sum_{c\in\Gamma\backslash G_f/K_0}\frac{1}{\#(\Gamma\cap g_cK_0g_c^{-1})}>0.
```

## Proof

Let $`n=\{i\in\mathbb N:i<\ell\}`$ and take the standard pointed Hermitian space $`V=I_{\bullet}(E,n)`$ ([Definition A.121](../definitions/grh_std_space_2.md)). Its Gram matrix is $`I_n`$, its adelic point is the identity, and its sign vector is constant with value $`+1`$. Thus the finite-adelic rational embedding is the entrywise diagonal embedding and $`\Gamma_f(V)=\Gamma`$ ([Definition A.123](../definitions/grh_std_rat_points.md)). By [Definition A.132](../definitions/grh_kf.md), the integral subgroup is $`K_f(E,n)=K_0`$.

The subring $`\widehat{\mathcal O}_E`$ of integral finite adeles ([Lemma A.87](grh_mem_ud4.md)) is open in $`\mathbb A_{E,f}`$, since it is the basic open set in the restricted product with empty exceptional set ([Definition A.98](../definitions/grh_af.md)). Give $`\mathrm{GL}_n(\mathbb A_{E,f})`$ the topology induced by $`g\mapsto(g,g^{-1})`$ into the product of two matrix spaces with their entrywise topologies. By [Openness of the general linear subgroup over an open subring](grh_is_open_int_gl.md), the image of $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ is open. Its preimage under the inclusion of $`G_f`$ is $`K_0`$, so $`K_0`$ is open in $`G_f`$. The equality $`K_0=K_f(E,n)`$ also gives $`K_0\subseteq K_f(E,n)`$. These are the two conditions for $`K_0`$ to be a level subgroup ([Definition A.137](../definitions/grh_is_level_2.md)).

Part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) applies to a field with a CM type, a finite index type $`n`$, a pointed Hermitian space $`W`$ over that field with sign vector identically $`+1`$, and a level subgroup $`K\le G_f(E,n)`$. It gives that $`(\Gamma_f(W),K)`$ is of [finite type](../definitions/grh_has_finite_type.md), where $`\Gamma_f(W)`$ is the image of the finite-adelic rational embedding for $`W`$. The theorem allows the empty index type. Here the field and CM type are given, $`n`$ has $`\ell`$ elements, $`V`$ has the required sign vector, and $`K_0`$ is a level by the preceding paragraph. The theorem therefore applies also when $`\ell=0`$. In particular, $`\Gamma\backslash G_f/K_0`$ and every stabilizer $`\Gamma\cap gK_0g^{-1}`$ are finite.

By [Definition A.173](../definitions/grh_mass_2.md) and the definition of the [stabilizer-weighted sum over double cosets](../definitions/grh_class_sum.md), each rational reciprocal acts on $`1\in\mathbb R`$ as the corresponding real reciprocal. The sum is finite and equals

```math
\mathrm{mass}(E,\ell)
=\sum_{c\in\Gamma\backslash G_f/K_0}
\frac{1}{\#(\Gamma\cap g_cK_0g_c^{-1})}.
```

Each stabilizer contains the identity, so every summand is positive. The identity double coset supplies a summand for every $`\ell`$. At $`\ell=0`$ the groups are trivial, so the identity double coset supplies the sole summand, of value $`1`$. Thus the mass is strictly positive, as in [Positivity of the class sum of the constant one function](grh_class_sum_one_pos.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L188-L188)

```lean
/-- The mass of the genus of the standard lattice of rank l is positive, for every l. -/
lemma mass_pos E [Field E] [CMType E] l : 0 < mass E l := classSum_one_pos
```

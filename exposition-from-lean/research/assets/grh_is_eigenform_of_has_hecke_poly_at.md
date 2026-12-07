---
type: lemma
title: "Hecke polynomials at split places off the level imply the eigenform property"
status: draft
source:
  kind: note
depends_on: [grh_is_split_of_q_prime, grh_eventually_not_mem_star_not_mem, grh_pi_g_bar_ne_zero, grh_is_primitive_root_zeta]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_split_off_level, grh_has_hecke_poly_at, grh_data_chosen, grh_parameters_2, grh_data_2, grh_parameters_e, grh_hecke_split, grh_stably_unram, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isEigenform_of_hasHeckePolyAt"
  module: "New.GaloisRep.LabelUniqueness"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/GaloisRep/LabelUniqueness.lean"
  lines: "13-16"
  statement_hash: "76c0c439af80"
  proof_hash: "1818fef370cf"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`n`$ be a finite index set, and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Write $`E=E(P,s)`$ for the associated [CM number field](../definitions/grh_parameters_e.md), where $`s`$ is the natural number of $`D`$, and $`N=|n|`$. Let $`M`$ be an arbitrary set and let $`f:G_f(E,n)\to(M\to\mathbb C)`$ be a nonzero function. Here $`G_f(E,n)`$ is the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose. Let $`Q:\Sigma_f\to\mathbb C[X]`$ be any assignment of polynomials to the finite places of $`E`$.

Identify a finite place $`w`$ with its nonzero prime ideal in $`\mathcal O_E`$. Write $`\bar w`$ for its conjugate and $`q_w=|\mathcal O_E/w|`$ for its residue-field cardinality. Let $`S_D`$ be the set of chosen places, the image of the [projection](../definitions/grh_data_chosen.md) $`(i,w)\mapsto w`$ on the sets $`\mathcal P_0,\mathcal P_1`$ of chosen places above $`g_0,g_1`$, consisting of the $`w`$ that contain both $`\overline{\pi_G}`$ and $`g_i`$ for some $`i\in\{0,1\}`$, with both elements viewed in $`\mathcal O_E`$.

For a split witness $`h_w`$ certifying $`\bar w\ne w`$, say that $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`Q(w)`$ at $`w`$ if it is fixed under right translation by $`K_w`$ (the integral subgroup supported at $`w`$ and $`\bar w`$, the subgroup of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0(E,n)`$ whose components outside $`\{w,\bar w\}`$ are the identity) and there exists a sequence $`t:\mathbb N\to\mathbb C`$ such that $`T_{w,j}f=t_jf`$ for every $`j\in\mathbb N`$ and

```math
Q(w)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t_jX^{N-j}.
```

Here $`T_{w,j}`$ is the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`w`$ for $`h_w`$, in the right regular representation on $`G_f(E,n)\to(M\to\mathbb C)`$, and $`q_w`$ is viewed as a complex scalar in the polynomial.

Suppose that for every finite place $`w`$ and every witness that $`\bar w\ne w`$, $`w\notin S_D`$, and $`\bar w\notin S_D`$, the local Hecke-polynomial condition holds with the split witness supplied by those conditions. Then $`f`$ is an eigenform for the Hecke polynomials $`Q`$. Namely, $`f\ne 0`$, and for all but finitely many finite places $`w`$ of $`E`$, if $`q_w`$ is prime, there exists a split witness for which $`f`$ has Hecke polynomial $`Q(w)`$ at $`w`$.

## Proof

By the [nonvanishing of the conjugate](grh_pi_g_bar_ne_zero.md) of $`\pi_G`$ for the admissible datum $`D`$ over $`P`$, we have $`\overline{\pi_G}\ne 0`$ in $`\mathcal O_E`$, so the principal ideal $`(\overline{\pi_G})`$ is nonzero. Because $`\mathcal O_E`$ is a Dedekind domain, only finitely many nonzero prime ideals of $`\mathcal O_E`$ divide $`(\overline{\pi_G})`$, i.e., contain $`\overline{\pi_G}`$. For each $`i\in\{0,1\}`$, every place $`w\in\mathcal P_i`$ contains $`\overline{\pi_G}`$, so $`\mathcal P_i`$ is a subset of this finite set and is therefore finite. The disjoint union $`\bigsqcup_{i\in\{0,1\}}\mathcal P_i`$ is therefore finite. Let $`S`$ be the finite image of this disjoint union under the projection that sends a pair $`(i,w)`$ to its underlying place $`w`$. By the definition of $`\mathcal P_i`$, a place belongs to this image exactly when its ideal contains both $`\overline{\pi_G}`$ and $`g_i`$ for at least one $`i\in\{0,1\}`$. Thus the underlying set of $`S`$ is $`S_D`$.

Apply the [cofinite avoidance of prescribed finite places, their conjugates, and primes above a nonzero natural number](./grh_eventually_not_mem_star_not_mem.md) with the finite set $`S`$ and the nonzero natural number $`1`$. It gives a cofinite set of places on which $`w\notin S_D`$ and $`\bar w\notin S_D`$. Fix a place in this cofinite set and suppose that $`q_w`$ is prime. Admissibility gives $`18480\mid N_0`$, and the [formula](../definitions/grh_parameters_n1.md) for $`N_1=N_1(P,s)`$ gives $`3N_0\mid N_1`$ because the exponent of $`3`$ in the tower degree is at least $`5`$. Since $`3\cdot18480=11\cdot5040`$, it follows that $`5040\mid N_1`$. For this admissible $`P`$ and natural number $`s`$, the [chosen cyclotomic element](grh_is_primitive_root_zeta.md) $`\zeta\in E(P,s)`$ has order $`N_1`$. Thus $`\zeta^{N_1/5040}`$ has order exactly $`5040`$, so $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Since [a finite place of prime absolute norm is split](grh_is_split_of_q_prime.md), there is a witness $`h_w`$ of $`\bar w\ne w`$.

By definition, the conjugation closure of $`S_D`$ is $`S_D\cup\{u:\bar u\in S_D\}`$. The two exclusions for $`w`$ put it outside this closure. Together with $`h_w`$, this shows that $`w`$ [is split and off the level](../definitions/grh_is_split_off_level.md) of $`D`$, with split component precisely $`h_w`$. Applying the hypothesis to $`w`$ and this witness shows that $`f`$ has Hecke polynomial $`Q(w)`$ at $`w`$ with split witness $`h_w`$. Hence $`h_w`$ witnesses the required existential assertion at every place of prime norm in the cofinite set. This cofinite implication and the assumed nonvanishing of $`f`$ give the two conditions for $`f`$ to be an eigenform for $`Q`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/GaloisRep/LabelUniqueness.lean#L13-L16)

```lean
lemma Data.isEigenform_of_hasHeckePolyAt {M} {f : Gf _ n → M → ℂ} (h0 : f ≠ 0) {Q} (h : ∀ w
    (h : D.IsSplitOffLevel w), HasHeckePolyAt f w h.1 (Q w)) : IsEigenform f Q :=
  ⟨h0, (eventually_notMem_star_notMem 1 (image D.chosen ⊤)).mono
  fun w _ q ↦ ⟨_, h w ⟨isSplit_of_q_prime q, by simp_all⟩⟩⟩
```

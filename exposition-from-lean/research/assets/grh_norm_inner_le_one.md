---
type: lemma
title: "Integrality of a level-form pairing after clearing stabilizer orders"
status: draft
source:
  kind: note
depends_on: [grh_inner_at_eq_std_class_sum, grh_smul_class_sum_mem, grh_gram_form_mem_emb_val_ring, grh_is_open_level_of, lib_finite_class_number_definite_groups, grh_is_compact_kf, grh_level_of_le_kf, grh_norm_map_det_gram_le]
uses_definitions: [grh_level_of_2, grh_integral_forms, grh_cm_type_2, grh_level_places, grh_place_at, grh_level_form, grh_gram_form, grh_weyl_gauge, grh_class_sum, grh_inner_at, grh_std_class_sum, grh_kf, grh_std_rat_points]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.norm_inner_le_one"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "192-195"
  statement_hash: "8d67000b50e0"
  proof_hash: "f4f0d1f0458b"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding for each infinite place, let $`n`$ be a finite indexing type, and let $`S:\mathsf{LevPlaces}(E)`$, with residue field $`k_{w^{S}(i)}`$ at the place $`w^{S}(i)`$. Fix

```math
H\leq\prod_i\mathrm{GL}_n(k_{w^{S}(i)}),\qquad
\chi:H\to\mathbb C
```

with $`\chi`$ a multiplicative monoid homomorphism, and weights $`\kappa:V^{\infty}(E)\to\mathbb N\to\mathbb N`$ and $`e:V^{\infty}(E)\to\mathbb Z`$. Let $`\varphi,\varphi'\in \mathcal A^{\mathrm{lev}}_S(H,\chi,\kappa,e)`$. Let $`\ell\in\mathbb N`$ be prime and $`j:\mathrm{Emb}_{\mathrm{adic}}(\ell)`$, with embedding $`\iota_\ell:\mathbb C\to\mathbb C_\ell`$. Write $`c`$ for complex conjugation.

Put $`G=G_f(E,n)`$, $`\Gamma=\Gamma_{I_n,f}`$, and $`K=K^{\mathrm{cong}}(w^{S},H)`$. For $`g\in G`$, set

```math
\Gamma_g=\{\gamma\in\Gamma:g^{-1}\gamma g\in K\}=\Gamma\cap gKg^{-1}.
```

For every $`A\in\mathbb N`$ such that $`\#\Gamma_g\mid A`$ for every $`g\in G`$, if

```math
\varphi\in\mathcal A_{\kappa,e}^{\mathrm{int}}(\iota_\ell\circ c),\qquad
\varphi'\in\mathcal A_{\kappa,e}^{\mathrm{int}}(\iota_\ell),
```

then

```math
\left\|\iota_\ell\bigl(A\,\langle\varphi,\varphi'\rangle_{\mathbb C}\bigr)\right\|\leq1.
```

Here membership in either integral-forms module means that, for every $`g\in G`$, the corresponding Weyl gauge of the value at $`g`$ is at most $`1`$, using the indicated embedding. The pairing is the complex inner product on the level-form space, and $`A`$ acts by repeated addition. The stabilizer cardinality is the ordinary cardinality for a finite group and is $`0`$ for an infinite group; $`0\mid A`$ means $`A=0`$. No positivity assumption on $`A`$ is imposed.

## Proof

Let $`\mathcal O_j=\{z\in\mathbb C\mid\|\iota_\ell(z)\|\leq 1\}`$ and define

```math
f(g)=\langle\cdot,\cdot\rangle_{G_{n,\kappa}}(\varphi(g),\varphi'(g)).
```

By [Definition A.164](../definitions/grh_integral_forms.md), the integral-form hypotheses give the Weyl gauge bounds

```math
q_{\iota_\ell\circ c,g}(\varphi(g))\leq 1,\qquad
q_{\iota_\ell,g}(\varphi'(g))\leq 1
```

for every $`g\in G`$. Applying [Integrality of the Weyl Gram pairing under conjugate gauge bounds](grh_gram_form_mem_emb_val_ring.md) gives $`f(g)\in\mathcal O_j`$ for every $`g\in G`$.

The combined family of level places is finite, so $`K`$ is open in $`G`$ by [Lemma A.148](grh_is_open_level_of.md). It is closed because its complement is a union of open cosets. [Lemma A.147](grh_level_of_le_kf.md) gives $`K\subseteq K_f(E,n)`$. The compactness of $`K_f(E,n)`$ follows from Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group. [↗](grh_is_compact_kf.md) Thus $`K`$ is compact.

Put $`F=E^+`$ and let $`U`$ be the unitary group of $`I_n`$ over $`F`$. Its full adelic group is $`U_\infty\times G`$, where $`U_\infty`$ is a finite product of compact complex unitary groups. Let $`\Delta`$ be the diagonal image of $`U(F)`$. Its projection to $`G`$ is $`\Gamma`$ by [Definition A.123](../definitions/grh_std_rat_points.md). If $`n=\varnothing`$, these groups are trivial and $`\Gamma\backslash G/K`$ is a singleton.

For $`n\ne\varnothing`$, view $`U`$ as a linear algebraic group over $`F`$ through its action on the underlying $`F`$-vector space of $`E^n`$. Let $`L`$ be the compact open finite-adelic factor of Borel's standard open subgroup. Borel's theorem [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, p. 19] gives finitely many full adelic double cosets with $`U_\infty\times L`$ on the left and $`\Delta`$ on the right. Inversion followed by projection to $`G`$ gives finiteness of $`\Gamma\backslash G/L`$. Since $`K`$ is open, $`G/K`$ is discrete and the image of the compact group $`L`$ in $`G/K`$ is finite. Thus each double coset $`\Gamma gL`$ is contained in the union of finitely many double cosets $`\Gamma glK`$, where $`l`$ ranges over representatives in $`L`$ of that finite image. It follows that $`\Gamma\backslash G/K`$ is finite.

For $`n\ne\varnothing`$, Borel [Borel, *Some finiteness properties of adele groups over number fields*, §1.2, p. 7] gives that $`\Delta`$ is discrete. For $`n=\varnothing`$, $`\Delta`$ is trivial and hence discrete. In either case $`\Delta`$ is closed because it is a discrete subgroup of the Hausdorff adelic group. For every $`g\in G`$, the intersection $`\Delta\cap(U_\infty\times gKg^{-1})`$ is a closed subset of a compact subgroup and is discrete, so it is finite. Its projection to $`G`$ is exactly $`\Gamma_g`$, since every element of $`\Gamma_g`$ lifts to an element of $`\Delta`$ with finite component in $`gKg^{-1}`$. Hence $`d(g)=\#\Gamma_g`$ is finite and positive, as $`\Gamma_g`$ contains the identity.

Choose the fixed representatives $`g_x`$ of $`x\in\Gamma\backslash G/K`$ used in the [Class sum for the standard definite unitary space](../definitions/grh_std_class_sum.md). Apply [Clearing denominators in a class sum](grh_smul_class_sum_mem.md) with the additive submonoid underlying $`\mathcal O_j`$. Its hypotheses hold by the finiteness just proved, the assumed divisibility $`d(g)\mid A`$, and the pointwise membership $`f(g)\in\mathcal O_j`$. This gives

```math
A\,\mathrm{cl\,sum}(\Gamma,K,f)
=\sum_{x\in\Gamma\backslash G/K}\bigl(A/d(g_x)\bigr)f(g_x)
\in\mathcal O_j.
```

Each $`A/d(g_x)`$ is a natural number, equal to zero when $`A=0`$.

The canonical inner product on level forms is the identity specialization of the [Index-normalized twisted Weyl pairing on level forms](../definitions/grh_inner_at.md), as used in the proof of [Lemma A.172](grh_norm_map_det_gram_le.md). Specializing the [Class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) to the identity automorphism and using the definition of the standard class sum gives

```math
\langle\varphi,\varphi'\rangle_{\mathbb C}
=\langle\varphi,\varphi'\rangle_{\mathrm{id}_{\mathbb C}}
=\mathrm{cl\,sum}(\Gamma,K,f).
```

Consequently $`A\langle\varphi,\varphi'\rangle_{\mathbb C}\in\mathcal O_j`$, which is the required norm bound.

*Results from the literature on which this result depends:* Borel's Theorem 5.1 gives finiteness of the full adelic double-coset set [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, p. 19]. Borel's §1.2 gives discreteness of the diagonal rational subgroup [Borel, *Some finiteness properties of adele groups over number fields*, §1.2, p. 7]. Finiteness of each $`\Gamma_g`$ follows by projecting the intersection of that closed discrete subgroup with the compact subgroup $`U_\infty\times gKg^{-1}`$, as in the proof above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L192-L195)

```lean
lemma norm_inner_le_one {A} (hA : ∀ g, Nat.card (classAut stdRatPoints (levelOf _ H) g) ∣ A)
    (a : φ ∈ integralForms ⟨j.ιₚ.comp conj⟩) (b : φ' ∈ integralForms j) : ‖j.ιₚ (A • inner ℂ φ
  φ')‖ ≤ 1 := by simpa only [inner, innerAt_eq_stdClassSum] using!
  smul_classSum_mem _ hA (gramForm_mem_embValRing j (a _) <| b ·)
```

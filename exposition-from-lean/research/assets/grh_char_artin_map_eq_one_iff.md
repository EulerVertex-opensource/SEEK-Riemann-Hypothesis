---
type: lemma
title: "Kernel of a Character of the Global Artin Map on Finite Ideles"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, grh_artin_map_principal_idele, grh_exists_local_norm_of_abelian_lift_artin_at, grh_index_ker_char_artin_map, lib_infinite_galois_theory]
uses_definitions: [grh_artin_map_2, grh_is_pro_galois, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "char_artinMap_eq_one_iff"
  module: "Lib.ClassField.Global.NormTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/NormTheorems.lean"
  lines: "62-73"
  statement_hash: "25cdf7873668"
  proof_hash: "5d3cb291795e"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`K`$ be a number field with a chosen embedding into $`\Omega`$, and let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous homomorphism, with $`\mathbb Q/\mathbb Z`$ discrete. Let $`L`$ be a number field with a chosen embedding into $`\Omega`$ and a $`K`$-algebra structure such that $`L/K`$ is Galois and the embeddings form the scalar tower $`K\to L\to\Omega`$. Require that the kernel $`\ker\chi`$, with the restricted action and subgroup topology, be a profinite Galois group of $`\Omega/L`$. Being a profinite Galois group requires that the indicated group act faithfully on $`\Omega`$ with fixed field the indicated base, that $`\Omega`$ be Galois over that base, that the group be a compact, totally disconnected topological group, and that the stabilizer of every element of $`\Omega`$ be open.

For a number field $`E`$, write $`\mathbb A_{E,f}^\times`$ for its group of finite ideles. Let $`\mathrm{Art}\colon \mathbb A_{K,f}^\times\to\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ be the [global Artin homomorphism](../definitions/grh_artin_map_2.md) for $`\Gamma`$, and let $`\chi^{\mathrm{ab}}`$ be the character induced on this quotient, with values in $`\mathbb Q/\mathbb Z`$ written multiplicatively. Write $`x\mapsto x_f`$ for the diagonal homomorphism $`K^\times\to\mathbb A_{K,f}^\times`$ and $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}\colon \mathbb A_{L,f}^\times\to\mathbb A_{K,f}^\times`$ for the map on units induced by the finite adele algebra norm. For every $`a\in\mathbb A_{K,f}^\times`$,

```math
\chi^{\mathrm{ab}}(\mathrm{Art}(a))=1
\quad\Longleftrightarrow\quad
\exists x\in K^\times\;\exists y\in\mathbb A_{L,f}^\times\;\bigl[(\forall\varphi\colon K\hookrightarrow\mathbb R,\ \varphi(x)>0)\ \land\ a=x_f\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y)\bigr].
```

The positivity condition is vacuous when $`K`$ has no real embeddings.

## Proof

The extension $`L/K`$ is the finite abelian extension cut out by $`\chi`$, and the statement is part 2 of [Artin's global reciprocity law for ideles](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md) for $`L/K`$, rewritten on finite ideles. The archimedean components are removed with a global norm of suitable signs.

**Setting up.** Since $`\Gamma`$ acts faithfully on $`\Omega`$ by field automorphisms with fixed field $`K`$, the action defines an injective group homomorphism $`\rho\colon\Gamma\to G_K=\mathrm{Gal}(\Omega/K)`$. By the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`G_K`$ is a compact, Hausdorff topological group in the Krull topology, with basic open neighborhoods of the identity given by $`\mathrm{Gal}(\Omega/M)`$ for finite subextensions $`M/K`$ of $`\Omega`$. For each such $`M`$, the preimage $`\rho^{-1}(\mathrm{Gal}(\Omega/M))`$ is a finite intersection of element stabilizers (from a finite generating set of $`M/K`$), hence open in $`\Gamma`$; therefore $`\rho`$ is continuous. Because $`\Gamma`$ is compact and $`G_K`$ is Hausdorff, the image $`\rho(\Gamma)`$ is compact and thus closed in $`G_K`$, and its fixed field is the fixed field $`K`$ of $`\Gamma`$, so $`\rho(\Gamma)=\mathrm{Gal}(\Omega/K)=G_K`$ by the same theorem. Hence $`\rho`$ is a continuous bijective homomorphism from a compact group onto a Hausdorff one, so it identifies $`\Gamma`$ with $`G_K`$ as topological groups and $`\Gamma^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$. Let $`r_K\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global norm residue symbol, the product of the local symbols, as in [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md). For a finite idele $`a`$ of $`K`$ write $`\iota(a)\in I_K`$ for the idele with the same finite components and component $`1`$ at the archimedean places, and similarly for $`L`$. By the relation recorded in the definition of the [global Artin homomorphism](../definitions/grh_artin_map_2.md), $`\mathrm{Art}(a)=r_K(\iota(a))^{-1}`$.

**The field cut out by $`\chi`$.** Since $`\chi`$ is continuous with discrete target, $`\ker\chi`$ is an open (hence closed) normal subgroup of $`\Gamma`$, and $`\Gamma/\ker\chi\cong\chi(\Gamma)\subseteq\mathbb Q/\mathbb Z`$ is finite and abelian. By hypothesis $`\ker\chi`$ is a profinite Galois group of $`\Omega/L`$, so its fixed field is the image of $`L`$ in $`\Omega`$. Under the topological isomorphism $`\rho\colon\Gamma\xrightarrow{\sim}G_K`$, $`\ker\chi`$ maps to a closed (and open) normal subgroup of $`G_K`$ with fixed field $`L`$, so by the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) its image is $`\mathrm{Gal}(\Omega/L)`$. Thus $`L/K`$ is a finite abelian extension, $`L\subseteq K^{\mathrm{ab}}`$, and an element of $`\Gamma`$ lies in $`\ker\chi`$ exactly when it fixes $`L`$. Consequently, for $`\tau\in\mathrm{Gal}(K^{\mathrm{ab}}/K)`$,

```math
\chi^{\mathrm{ab}}(\tau)=1\iff\tau|_L=1 .
```

Since $`r_K(\alpha)|_L=(\alpha,L/K)`$ for $`\alpha\in I_K`$, we get for $`a\in\mathbb A_{K,f}^\times`$:

```math
\chi^{\mathrm{ab}}(\mathrm{Art}(a))=1\iff(\iota(a),L/K)=1\iff\iota(a)\in K^\times N_{L/K}I_L,
```

the last equivalence by part 2 of the cited theorem, which says that the kernel of $`\alpha\mapsto(\alpha,L/K)`$ on $`I_K`$ is $`K^\times N_{L/K}I_L`$.

**Norms.** Here $`N_{L/K}\colon I_L\to I_K`$ is the idelic norm, with $`v`$-component $`\prod_{w\mid v}N_{L_w/K_v}(\gamma_w)`$. Because $`L\otimes_KK_v\cong\prod_{w\mid v}L_w`$, the finite adele norm has the same local description, so $`N_{L/K}(\iota(y))=\iota(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y))`$ for $`y\in\mathbb A_{L,f}^\times`$. For $`z\in L^\times`$, the idelic norm of the principal idele of $`z`$ is the principal idele of $`N_{L/K}(z)`$. More generally, the $`v`$-component of $`N_{L/K}(\gamma)`$ depends only on the components $`\gamma_w`$ with $`w\mid v`$.

**The implication from right to left.** Let $`a=x_f\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y)`$ with $`x`$ totally positive. By [the global Artin map kills totally positive principal finite ideles](grh_artin_map_principal_idele.md), $`\mathrm{Art}(x_f)=1`$, so $`r_K(\iota(x_f))=1`$. Also $`\iota(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y))=N_{L/K}(\iota(y))\in N_{L/K}I_L`$, which lies in the kernel of $`(\,\cdot\,,L/K)`$. Hence $`(\iota(a),L/K)=1`$, and $`\chi^{\mathrm{ab}}(\mathrm{Art}(a))=1`$ by the equivalence above.

**The implication from left to right.** Suppose $`\chi^{\mathrm{ab}}(\mathrm{Art}(a))=1`$. Then $`\iota(a)=x\,N_{L/K}(\gamma)`$ with $`x\in K^\times`$ and $`\gamma\in I_L`$. We first make $`x`$ totally positive. Let $`v`$ be a real place of $`K`$, with real embedding $`\sigma_v`$. The places of $`L`$ above $`v`$ are conjugate under $`\mathrm{Gal}(L/K)`$, so either all of them are complex or all of them are real.

- If they are complex, $`N_{L/K}(\gamma)_v=\prod_{w\mid v}|\gamma_w|^2>0`$. Since $`\iota(a)_v=1=\sigma_v(x)\,N_{L/K}(\gamma)_v`$, we get $`\sigma_v(x)>0`$.
- If they are real, choose one of them, $`w_v`$.

By weak approximation in $`L`$, there is $`z\in L^\times`$ with $`\tau_{w_v}(z)<0`$ for each real $`v`$ of the second kind with $`\sigma_v(x)<0`$, and $`\tau_w(z)>0`$ at every other real place $`w`$ of $`L`$; here, for each archimedean place $`w`$ of $`L`$, $`\tau_w`$ is the real embedding inducing $`w`$ if $`w`$ is real and either of the two conjugate complex embeddings inducing $`w`$ if $`w`$ is complex. For a real $`v`$ of the first kind, $`\sigma_v(N_{L/K}(z))=\prod_{w\mid v}|\tau_w(z)|^2>0`$. For a real $`v`$ of the second kind, $`\sigma_v(N_{L/K}(z))=\prod_{w\mid v}\tau_w(z)`$, which is negative exactly when $`\sigma_v(x)<0`$. Hence $`x'=x\,N_{L/K}(z)\in K^\times`$ satisfies $`\varphi(x')>0`$ for every real embedding $`\varphi`$ of $`K`$.

Put $`\gamma'=\gamma z^{-1}\in I_L`$, with $`z`$ embedded diagonally. Then $`\iota(a)=x'\,N_{L/K}(\gamma')`$. Let $`y\in\mathbb A_{L,f}^\times`$ be the finite part of $`\gamma'`$. At a finite place $`v`$ of $`K`$, the $`v`$-component of $`N_{L/K}(\gamma')`$ depends only on the finite components of $`\gamma'`$ above $`v`$, so it equals the $`v`$-component of $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y)`$. Comparing finite components gives

```math
a=x'_f\,\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y),
```

with $`x'\in K^\times`$ totally positive, as required. If $`K`$ has no real embeddings, the sign adjustment is empty and the positivity condition is vacuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/NormTheorems.lean#L62-L73)

```lean
/-- Let L/K be the extension cut out by the character χ. A finite idele a has χ(Art a) trivial
exactly when a is a totally positive element of K^× times the norm of a finite idele of L. -/
lemma char_artinMap_eq_one_iff a : abelianLift χ (artinMap Γ a) = 1 ↔ ∃ x y, IsTotallyPositive x.1 ∧
  a = principalIdele x * .map (adeleNorm K L) y := (second_inequality L (isOpen_of_mem_nhds ((⨅ φ :
  K →+* ℝ, (Units.posSubgroup ℝ).comap (Units.map φ)).map principalIdele ⊔ _)
  ((eventually_artinAt_eq_one χ).mono fun a ⟨m, t⟩ ↦ mem_sup_right (map_le_range _ _
  (mem_of_locIdele_mem (isCompact_idelesUnitOff_empty.image_auto _).isClosed
  ((FinPlace.comap_surjective _).forall.2
  ((exists_localNorm_of_abelianLift_artinAt (t _)).imp' _ fun y e ↦ ⟨locIdele_mem_idelesUnitOff
  (by simpa [mem_idelesUnitOff.1 m, ideleAt, le_antisymm_iff] using congr(‖$e.1‖ = 1)), e ▸
  adeleNorm_locIdele · y⟩)))))) (mem_sup_left ⟨·, mem_iInf.2 ·, rfl⟩) (mem_sup_right ⟨·, rfl⟩)).rec
  fun _ k ↦ by simpa [mem_sup, eq_comm] using! (congr(a ∈ $(eq_of_le_of_not_lt
  (by simpa [LE.le] using (by simp [artinMap_principalIdele (x := ·) ·]))
  (((index_ker_char_artinMap ..).trans_ge k.1).not_gt <| index_strictAnti ·))))
```

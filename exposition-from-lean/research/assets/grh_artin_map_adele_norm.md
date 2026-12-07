---
type: lemma
title: "Norm compatibility of the global Artin map on finite ideles"
status: draft
source:
  kind: note
depends_on: [lib_global_reciprocity_norm_functoriality, grh_artin_at_eq_of_local_artin_eq, grh_local_artin_adele_norm]
uses_definitions: [grh_embedded_number_field, grh_is_pro_galois, grh_artin_map_2, grh_place_over, grh_local_artin, grh_artin_at]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "artinMap_adeleNorm"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "169-179"
  statement_hash: "9c94fc76ab3e"
  proof_hash: "63f967fa11d5"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`K`$ and $`L`$ be number fields with chosen embeddings $`i_K:K\hookrightarrow\Omega`$ and $`i_L:L\hookrightarrow\Omega`$, and give $`L`$ a $`K`$-algebra structure with structure map $`\iota:K\to L`$. Let $`\Gamma`$ and $`\Gamma'`$ be groups with topologies and actions by field automorphisms on $`\Omega`$ that are [profinite Galois groups](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$ and $`\Omega/L`$, respectively. For such a group $`H`$, write $`H^{\mathrm{ab}}=H/\overline{[H,H]}`$ and write $`[s]_H`$ for the class of $`s\in H`$. Write $`\mathrm{Art}_{\Gamma}`$ and $`\mathrm{Art}_{\Gamma'}`$ for the [global Artin maps](../definitions/grh_artin_map_2.md) from the finite idele groups of $`K`$ and $`L`$ into the respective topological abelianizations. Let $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}:\mathbb A_{L,f}^\times\to\mathbb A_{K,f}^\times`$ be the map on units induced by the norm of the finite adele algebra.

Let $`y\in\mathbb A_{L,f}^\times`$, $`g\in\Gamma`$, and $`g'\in\Gamma'`$, and suppose $`\mathrm{Art}_{\Gamma'}(y)=[g']_{\Gamma'}`$. For every unital ring homomorphism $`j:\Omega\to\Omega`$ satisfying

```math
j(i_K(x))=i_L(\iota(x))\quad(x\in K),\qquad j(g\cdot z)=g'\cdot j(z)\quad(z\in\Omega),
```

one has

```math
\mathrm{Art}_{\Gamma}(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y))=[g]_{\Gamma}.
```

## Proof

**The comparison map.** The ring homomorphism $`j`$ is injective, as $`\Omega`$ is a field, and surjective, since $`\Omega`$ is algebraic over $`\mathbb Q`$ and $`j`$ permutes the finitely many roots in $`\Omega`$ of each rational polynomial. So $`j`$ is an automorphism of $`\Omega`$ with $`j\circ i_K=i_L\circ\iota`$ and $`g'=jgj^{-1}`$ as automorphisms of $`\Omega`$.

**Identifications.** Since $`\Gamma`$ acts faithfully and continuously on $`\Omega`$ with fixed field $`i_K(K)`$ and is compact, the action identifies $`\Gamma`$ with $`\mathrm{Gal}(\Omega/i_K(K))`$, and restriction identifies $`\Gamma^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$, where $`K^{\mathrm{ab}}`$ is the maximal abelian extension of $`i_K(K)`$ in $`\Omega`$; likewise for $`\Gamma'`$ and $`i_L(L)`$. By the relation recorded in the definition of the [global Artin map](../definitions/grh_artin_map_2.md), under these identifications
```math
\mathrm{Art}_\Gamma(a)=(a,K^{\mathrm{ab}}/K)^{-1}\qquad(a\in\mathbb A_{K,f}^\times),
```
where finite ideles are viewed as ideles with component $`1`$ at the infinite places, and similarly for $`\mathrm{Art}_{\Gamma'}`$. Transport the first identification along $`j`$. The automorphism $`j`$ carries $`i_K(K)`$ onto $`i_L(\iota(K))\subseteq i_L(L)`$, carries $`K^{\mathrm{ab}}`$ onto the maximal abelian extension $`K_1^{\mathrm{ab}}`$ of $`K_1=i_L(\iota(K))`$, and conjugates $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ onto $`\mathrm{Gal}(K_1^{\mathrm{ab}}/K_1)`$. The norm residue symbols correspond under this conjugation, since they are defined intrinsically from the field $`K\cong K_1`$ and its algebraic closure. Hence for $`a\in\mathbb A_{K,f}^\times`$ and $`h\in\Gamma`$,
```math
\mathrm{Art}_\Gamma(a)=[h]_\Gamma\iff(a,K_1^{\mathrm{ab}}/K_1)^{-1}=(jhj^{-1})|_{K_1^{\mathrm{ab}}}.
```

**The norm.** The finite adele algebra $`\mathbb A_{L,f}`$ is $`L\otimes_K\mathbb A_{K,f}`$, whose component over a finite place $`v`$ of $`K`$ is $`\prod_{w\mid v}L_w`$. So the algebra norm $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y)`$ has $`v`$-component $`\prod_{w\mid v}\mathrm{N}_{L_w/K_v}(y_w)`$; it is the idelic norm $`\mathrm{N}_{L/K}`$ of the idele $`y`$, whose infinite components are $`1`$, so that the infinite components of the norm are $`1`$ as well.

**Conclusion.** Apply [functoriality of the global reciprocity map under the norm](../library/neukirch_algebraic_number_theory/assets/lib_global_reciprocity_norm_functoriality.md) to the finite extension $`K_1\subseteq i_L(L)`$ inside $`\Omega`$. It gives $`K_1^{\mathrm{ab}}\subseteq L^{\mathrm{ab}}`$ and
```math
(\mathrm{N}_{L/K}y,K_1^{\mathrm{ab}}/K_1)=(y,L^{\mathrm{ab}}/L)|_{K_1^{\mathrm{ab}}}.
```
The hypothesis $`\mathrm{Art}_{\Gamma'}(y)=[g']_{\Gamma'}`$ says $`(y,L^{\mathrm{ab}}/L)^{-1}=g'|_{L^{\mathrm{ab}}}`$. Restricting to $`K_1^{\mathrm{ab}}`$ gives $`(\mathrm{N}_{L/K}y,K_1^{\mathrm{ab}}/K_1)^{-1}=g'|_{K_1^{\mathrm{ab}}}=(jgj^{-1})|_{K_1^{\mathrm{ab}}}`$. By the transported identification with $`h=g`$, this says $`\mathrm{Art}_\Gamma(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(y))=[g]_\Gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L169-L179)

```lean
/-- Norm compatibility: let j: Ω → Ω extend K → L, and g ∈ Gal(Ω/K), g' ∈ Gal(Ω/L) satisfy jg =
g'j. If Art_L y is the class of g', then Art_K of the norm of y is the class of g. -/
lemma artinMap_adeleNorm {L} [Field L] [EmbeddedNumberField L] [Algebra K L] [MulSemiringAction Γ Ω]
  [G : IsProGalois Γ K Ω] {Γ'} [Group Γ'] [TopologicalSpace Γ'] [MulSemiringAction Γ' Ω]
  [IsProGalois Γ' L Ω] {y} {g : Γ} {g' : Γ'} (hy : artinMap Γ' y = g') (j : Ω →+* Ω := 1) (hj : ∀ x,
  j (algebraMap K Ω x) = algebraMap L Ω (algebraMap K L x) := by simp) (h : ∀ z, j (g • z) =
  g' • j z := by tauto) : artinMap Γ (y.map (adeleNorm K L)) = g := (exists_galois_restrict ..).elim
  fun φ hφ ↦ G.faithful.1 (j.injective <| h _ ▸ hφ _ ·) ▸ abelianization_ext fun χ ↦ .trans
  (mem_of_locIdele_mem (H := ((abelianLift χ).comp (.comp ..)).eqLocus ((abelianLift (QZChar.comap φ
  _)).comp _)) (by apply isClosed_eq <;> simp <;> fun_prop) (FinPlace.isPlaceOver_placeOver · |>
  fun h ↦ congr(id $(by simpa [adeleNorm_locIdele, h.artinAt_eq_of_localArtin_eq (Quotient.out_eq
  _).symm] using! (congrArg _ (IsPlaceOver.artinAt_eq_of_localArtin_eq (by simp [hj ·,
  val_comap_lt_one, ← h _]) ((h.localArtin_adeleNorm _ j hφ hj).1 (by simp)))))))) (congrArg _ hy)
```

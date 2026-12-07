---
type: lemma
title: "An exponent functional from an Iwahori Hecke eigenvector"
status: draft
source:
  kind: note
depends_on: [grh_exists_eigenvector_of_functional]
uses_definitions: [lib_pro_p_iwahori_gln, grh_is_iwahori_eigen, grh_is_exponent, grh_iwahori_hecke_hom, grh_compact_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsIwahoriEigen.exists_isExponent"
  module: "Lib.LocalGL.Iwahori.SortedExponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/SortedExponents.lean"
  lines: "92-101"
  statement_hash: "1b18b562591e"
  proof_hash: "fc71bcda7770"
---

## Statement

Let $`F`$ be a field with a multiplicative valuation $`v`$ valued in $`\{0\}\cup\{\exp(m):m\in\mathbb Z\}`$, with its usual order, and assume the valuation ring $`\mathcal O_F`$ is compact. Let $`N\in\mathbb N`$, with matrices indexed by $`\{0,\ldots,N-1\}`$, and let $`(\rho,V)`$ be a smooth complex representation of $`G=\mathrm{GL}_N(F)`$. Write $`I(1)`$ for the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md), the subgroup of $`\mathrm{GL}_N(\mathcal O_F)`$ whose reduction modulo the maximal ideal is upper unitriangular. Let $`E=V^{I(1)}`$ be the space of $`I(1)`$-fixed vectors and let $`P=e_{I(1)}`$ be the [mean operator](../definitions/grh_compact_mean.md) over $`I(1)`$. For $`t\in(F^\times)^{N}`$, let $`D_t=\mathrm{diag}(t)`$ be the diagonal matrix with entries $`t_i`$, and call $`t`$ dominant if it lies in the dominant torus $`T^{+}`$, that is, $`v(t_i)\le v(t_j)`$ whenever $`i\le j`$.

Fix $`x\in V`$ and a sesquilinear form $`B`$ on $`V`$, conjugate-linear in the first variable and linear in the second. Put $`V_x=\mathrm{span}_{\mathbb C}\{\rho(g)x:g\in G\}`$. Assume $`V_x\cap E`$ is finite-dimensional and $`B`$ is a $`\rho`$-invariant inner product, meaning $`B(u,u)>0`$ for every $`u\ne0`$ and $`B(\rho(g)u,\rho(g)z)=B(u,z)`$ for all $`g\in G`$ and $`u,z\in V`$.

Let $`\xi:(F^\times)^{N}\to\mathbb C^\times`$ be a monoid homomorphism. Suppose $`y\in V`$ is nonzero, belongs to $`E`$, and satisfies $`P\rho(D_t)y=\xi(t)y`$ for every dominant $`t`$. If $`y\in V_x`$, then there exists $`w\in V_x`$ such that $`B(w,w)\ne0`$ and the functional $`B(w,\cdot)`$ is an [exponent](../definitions/grh_is_exponent.md) for $`\xi`$. Explicitly, for every dominant $`t`$ and every $`z\in V`$,
```math
B(w,\rho(D_t)Pz)=\xi(t)B(w,z).
```

## Proof

Write $`W=V_x\cap E`$. Since the compact mean takes values in the fixed vectors and fixes every invariant vector, $`P`$ maps $`V`$ into $`E`$ and acts as the identity on $`E`$. For dominant $`t`$, let $`U_t=P\rho(D_t)|_E`$ be the [Hecke operator](../definitions/grh_iwahori_hecke_hom.md). Since $`t\mapsto U_t`$ is a monoid homomorphism, $`U_tU_s=U_{ts}=U_{st}=U_sU_t`$, because dominant torus elements commute. On the algebraic dual $`E^*`$ let $`U_t^*\lambda=\lambda\circ U_t`$. These dual endomorphisms commute as well.

For $`w\in W`$, write $`\lambda_w=B(w,\cdot)|_E`$ and let $`S=\{\lambda_w:w\in W\}\subseteq E^*`$. This is a finite-dimensional complex subspace. Indeed, if $`w_1,\dots,w_d`$ is a basis of $`W`$, then the map $`w\mapsto\lambda_w`$ takes $`\sum_i a_iw_i`$ to $`\sum_i\overline{a_i}\lambda_{w_i}`$, so its image is exactly the complex span of the $`\lambda_{w_i}`$.

For $`w\in W`$ and $`u\in E`$, the self-adjointness of the compact mean with respect to $`B`$ and the fact that the adjoint of $`\rho(g)`$ is $`\rho(g^{-1})`$ give
```math
\begin{aligned}
(U_t^*\lambda_w)(u)
 &=B(w,P\rho(D_t)u)\\
 &=B(Pw,\rho(D_t)u)\\
 &=B(\rho(D_t^{-1})w,u)\\
 &=B(P\rho(D_t^{-1})w,u).
\end{aligned}
```
The last equality uses $`Pu=u`$. The vector $`P\rho(D_t^{-1})w`$ belongs to $`E`$ by the same property of the compact mean and to $`V_x`$ because compact averaging of a translate preserves the cyclic span, applied to $`D_t^{-1}`$ and $`w\in V_x`$. Thus every $`U_t^*`$ preserves $`S`$.

Evaluation at $`y\in E`$ defines a complex-linear functional $`L`$ on $`E^*`$. Since $`y\in W`$ and $`y\ne0`$, we have $`L(\lambda_y)=B(y,y)>0`$, so $`L`$ is nonzero on $`S`$. For every dominant $`t`$ and every $`\lambda\in E^*`$,
```math
L(U_t^*\lambda)=\lambda(U_ty)=\lambda(\xi(t)y)=\xi(t)L(\lambda).
```
Apply the existence of [a common eigenvector with eigenvalues prescribed by a linear functional](grh_exists_eigenvector_of_functional.md) over the algebraically closed field $`\mathbb C`$ to the family $`U_t^*`$ on $`E^*`$, the finite-dimensional invariant subspace $`S`$, and the functional $`L`$. It gives a nonzero $`\lambda\in S`$ with $`U_t^*\lambda=\xi(t)\lambda`$ for every dominant $`t`$. Choose $`w\in W`$ with $`\lambda=\lambda_w`$. Then $`w\ne0`$, since $`\lambda_0=0`$, and positive definiteness gives $`B(w,w)\ne0`$.

For any $`z\in V`$, evaluate $`U_t^*\lambda_w=\xi(t)\lambda_w`$ at $`Pz\in E`$. This gives
```math
B(w,P\rho(D_t)Pz)=\xi(t)B(w,Pz).
```
For every $`q\in V`$, self-adjointness of $`P`$ and $`Pw=w`$ give $`B(w,Pq)=B(Pw,q)=B(w,q)`$. Applying this identity to both sides yields $`B(w,\rho(D_t)Pz)=\xi(t)B(w,z)`$, the defining equation of an exponent. Since $`w\in W\subseteq V_x`$, this is the required witness.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/SortedExponents.lean#L92-L101)

```lean
/-- Let ρ be smooth with invariant scalar product B, the span V_x of translates of x having
finite-dimensional I₁-invariants. If V_x contains a ξ-eigenvector of the U_t, then (ξ,
B(w,·)) is an exponent for some w ∈ V_x with B(w,w) ≠ 0. -/
lemma IsIwahoriEigen.exists_isExponent (hB : IsUnitary ρ.ρ B) {ξ y} (H : IsIwahoriEigen ρ ξ y) (hy : y ∈ cyclicSpan ρ.ρ x) :
    ∃ w ∈ cyclicSpan ρ.ρ x, B w w ≠ 0 ∧ IsExponent ρ ξ (B w) := by
  obtain ⟨_, ⟨w, h, rfl⟩, z, e⟩ := exists_eigenvector_of_functional' (iwahoriHeckeHom ρ · |>.dualMap)
    (S := .map (B.domRestrict₁₂ ..) ((cyclicSpan _ x).submoduleOf _)) (fun | t, _, ⟨w, h, rfl⟩ => ⟨⟨_,
          compactMean_mem_levelSpace _⟩, compactMean_mem_cyclicSpan (diagGL t)⁻¹ h, by ext; simp [hB.adjoint_eq_inv, hB.compactMean_adjoint, ← hB.compactMean_adjoint w, iwahoriHeckeHom]⟩) (fun _
    _ l _ ↦ congr(l ∘ₗ $((Commute.all ..).map (iwahoriHeckeHom ρ)))) (.applyₗ ⟨y, H.2.1⟩) ((hB.1 _ H.1).ne' <|
    · ⟨⟨y, H.2.1⟩, hy, rfl⟩) fun t l ↦ (l.congr_arg (Subtype.ext (H.2.2 _ t.2))).trans (l.2 ..)
  use w, h, (hB.1 w fun _ ↦ by simp_all).ne', fun _ a z ↦
    by simpa [← hB.compactMean_adjoint, iwahoriHeckeHom] using congr($(e ⟨_, a⟩) ⟨_,
    compactMean_mem_levelSpace z⟩)
```

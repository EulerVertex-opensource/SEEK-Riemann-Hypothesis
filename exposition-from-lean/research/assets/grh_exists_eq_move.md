---
type: lemma
title: "Landherr’s theorem for Hermitian spaces with adelic points"
status: draft
source:
  kind: note
depends_on: [lib_landherr_hasse_principle_hermitian, grh_space_landherr]
uses_definitions: [grh_to_adele_2, grh_to_unitary, grh_rat_embed, grh_to_rat_coords, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.exists_eq_move"
  module: "Lib.Adelic.Landherr.Landherr"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Landherr/Landherr.lean"
  lines: "91-95"
  statement_hash: "f773f668eae9"
  proof_hash: "0c1fb30c29ba"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Assume that $`E`$ contains a primitive root of unity of order $`5040`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md) defined by the chosen embeddings at infinity and the canonical map at the finite adeles, and write $`\iota_n(M)`$ for the entrywise image of a matrix $`M`$ over $`E`$. Use $`M^*`$ for conjugate transpose with respect to the CM involution and its adelic extension.

Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the adelic matrix with component $`\mathrm{diag}(s)`$ at every infinite place and component $`I_n`$ over $`\mathbb A_{E,f}`$. For a matrix $`J`$ over a ring $`R`$ with involution, put $`U_R(J)=\{u\in\mathrm{GL}_n(R):u^*Ju=J\}`$, where the matrices are indexed by $`n`$. Set

```math
G(E,s)=\left(\prod_{w\mid\infty}U_{\mathbb C}(\mathrm{diag}(s))\right)\times U_{\mathbb A_{E,f}}(I_n),
```

and let $`\tau\colon G(E,s)\xrightarrow{\sim}U_{\mathbb A_E}(J_{s,\mathbb A})`$ be the [isomorphism that assembles the components](../definitions/grh_to_unitary.md). Let $`V=(J_V,x_V)`$ and $`W=(J_W,x_W)`$ be two spaces with these signs. This means that for each $`T\in\{V,W\}`$, $`J_T`$ is an $`n\times n`$ matrix over $`E`$, $`x_T\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x_T^*\iota_n(J_T)x_T=J_{s,\mathbb A}`$. Write $`\rho_T\colon U_E(J_T)\to G(E,s)`$ for the [homomorphism](../definitions/grh_rat_embed.md) $`\gamma\mapsto x_T^{-1}\gamma x_T`$, specified by $`\tau(\rho_T(\gamma))=x_T^{-1}\iota_n(\gamma) x_T`$.

There exist $`a\in\mathrm{GL}_n(E)`$ and $`g\in G(E,s)`$ with $`a^*J_Va=J_W`$ such that

```math
x_W=\iota_n(a)^{-1}x_V\tau(g)
\qquad\text{and}\qquad
\forall\gamma\in U_E(J_W),\quad \rho_V(a\gamma a^{-1})=g\,\rho_W(\gamma)\,g^{-1}.
```

## Proof

By [Landherr's theorem in matrix form](grh_space_landherr.md), there is $`a\in\mathrm{GL}_n(E)`$ with $`a^*J_Va=J_W`$. This is where the cited result enters. The rest of the proof constructs $`g`$ and checks how the two rational embeddings are conjugated.

Put $`h=x_V^{-1}\iota_n(a)x_W\in\mathrm{GL}_n(\mathbb A_E)`$. From $`x_V^*\iota_n(J_V)x_V=J_{s,\mathbb A}`$ we get $`(x_V^{-1})^*J_{s,\mathbb A}x_V^{-1}=\iota_n(J_V)`$, hence
```math
h^*J_{s,\mathbb A}h=x_W^*\,\iota_n(a^*J_Va)\,x_W=x_W^*\,\iota_n(J_W)\,x_W=J_{s,\mathbb A}.
```
So $`h\in U_{\mathbb A_E}(J_{s,\mathbb A})`$, and $`g=\tau^{-1}(h)\in G(E,s)`$ satisfies $`x_W=\iota_n(a)^{-1}x_V\tau(g)`$.

For $`\gamma\in U_E(J_W)`$, the element $`a\gamma a^{-1}`$ lies in $`U_E(J_V)`$, and
```math
\tau\bigl(\rho_V(a\gamma a^{-1})\bigr)=x_V^{-1}\iota_n(a)\,\iota_n(\gamma)\,\iota_n(a)^{-1}x_V=h\,\bigl(x_W^{-1}\iota_n(\gamma)x_W\bigr)\,h^{-1}=\tau(g)\,\tau(\rho_W(\gamma))\,\tau(g)^{-1}.
```
Since $`\tau`$ is an injective homomorphism, $`\rho_V(a\gamma a^{-1})=g\,\rho_W(\gamma)\,g^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Landherr/Landherr.lean#L91-L95)

```lean
/-- Landherr's theorem for spaces with a point: over stably unramified E (`StablyUnram`), any two
spaces V, W with the same signs differ by a rational change of coordinates a and moving the
point by some g in G. -/
lemma Space.exists_eq_move : ∃ (a : GL n E) (g : G E s) (h : a.1ᴴ * V.J * a = W.J), W.x =
  (a.map toAdele)⁻¹ * V.x * g.toUnitary ∧ ∀ γ, V.ratEmbed (U.conj a h γ) = g * W.ratEmbed γ * g⁻¹ :=
  (V.landherr W).imp fun a h ↦ ⟨G.toUnitary.symm ⟨_, gram_mul_of_gram_eq (gram_inv_of_gram_eq V.3)
  (gram_mul_of_gram_eq (x := a.map toAdele) (by simp [← h]) W.3)⟩,
  h, by simp [ratEmbed, toRatCoords, U.map, MulEquiv.symm_apply_eq, mul_assoc]⟩
```

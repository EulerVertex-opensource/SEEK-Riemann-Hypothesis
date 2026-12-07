---
type: lemma
title: "Archimedean coordinate flip on polynomial Fock vectors"
status: draft
source:
  kind: note
depends_on: [grh_hol_coord_eq]
uses_definitions: [grh_flip_coords, grh_poly_vector, grh_flip_poly, grh_real_map, grh_weil_data, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realMap_flipCoords_polyVector"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "86-89"
  statement_hash: "33d39574c150"
  proof_hash: "e3fa52ba7495"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`a`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t,t':a\to\mathbb Z^\times`$, and let $`c\in\widehat{\mathcal O}_E^\times`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. Assume $`\overline c c=-1`$ in the finite adele ring and $`t'=-t`$ pointwise.

Write $`V_E^\infty`$ for the set of infinite places, $`I=V_E^\infty\times(n\times a)`$, and $`J=V_E^\infty\times(a\times n)`$. Equip them with signs $`\epsilon_{\tau,i,j}=s_i t_j`$ and $`\epsilon'_{\tau,j,i}=t'_j s_i`$, respectively. For a sign function $`\eta`$ on a finite set $`K`$, write $`v^\eta_Q`$ for the [polynomial vector](../definitions/grh_poly_vector.md) of $`Q`$ in the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\eta`$, given by $`x\mapsto Q(\zeta_\eta(x))G_K(x)`$, where $`G_K(x)=\exp(-\tfrac12\sum_{k\in K}|x_k|^2)`$ and $`\zeta_\eta(x)_k=\overline{x_k}`$ when $`\eta_k=1`$ and $`x_k`$ when $`\eta_k=-1`$.

Let $`\mathfrak F_{c,s,t}`$ be the [adelic coordinate flip](../definitions/grh_flip_coords.md) for these data, with identity scalar twist and archimedean part $`\phi_\infty`$. Let $`\phi_\infty^*`$ be its [archimedean pullback](../definitions/grh_real_map.md) from $`\mathcal F_\epsilon`$ to $`\mathcal F_{\epsilon'}`$. Let $`F=\mathrm{sw}_{t',s}:\mathbb C[X_p\mid p\in I]\to\mathbb C[Y_q\mid q\in J]`$ be the [signed transposition of variables](../definitions/grh_flip_poly.md), the complex algebra homomorphism given by $`F(X_{\tau,i,j})=-s_i t'_jY_{\tau,j,i}`$. Then for every $`P\in\mathbb C[X_p\mid p\in I]`$, one has the following equality in $`\mathcal F_{\epsilon'}`$.

```math
\phi_\infty^*\bigl(v^\epsilon_P\bigr)=v^{\epsilon'}_{F(P)}.
```

## Proof

The pullback $`\phi_\infty^*`$ is precomposition with $`(\phi_\infty x)_{\tau,i,j}=s_it_j\,\overline{x_{\tau,j,i}}`$, which preserves the Gaussian. Since $`t'=-t`$ reverses the sign at each swapped index, checking the cases $`s_it_j=\pm1`$ gives $`\zeta_\epsilon(\phi_\infty x)_{\tau,i,j}=-s_it'_j\,\zeta_{\epsilon'}(x)_{\tau,j,i}`$, so $`P(\zeta_\epsilon(\phi_\infty x))=F(P)(\zeta_{\epsilon'}(x))`$, both sides being algebra homomorphisms in $`P`$ that agree on the variables. Hence $`(\phi_\infty^*v^\epsilon_P)(x)=v^{\epsilon'}_{F(P)}(x)`$ for every $`x`$, and the two Fock vectors are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L86-L89)

```lean
lemma realMap_flipCoords_polyVector P : (flipCoords (s := s) hc ht).realMap (polyVector _ P) =
  polyVector _ (flipPoly t' s P) := by
  ext; simp [realMap, ← aeval_eq_eval, aeval_bind₁, ↓vac_realEquiv, flipPoly]
  congr; aesop (add simp [holCoord_eq, flipCoords, mul_comm])
```

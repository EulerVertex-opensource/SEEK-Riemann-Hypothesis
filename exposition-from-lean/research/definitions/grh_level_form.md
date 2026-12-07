---
type: definition
title: "Algebraic forms of weight $(\\kappa,e)$ with a prescribed level character"
status: draft
depends_on: [grh_level_places, grh_place_at, grh_weyl_index, grh_conj_weyl_rep, grh_conj_weyl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "74-75"
  statement_hash: "5055897a3293"
  proof_hash: "3471f00034cd"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding inducing each infinite place of $`E`$, and write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](grh_level_places.md): two finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ for chosen places and twist places, respectively, with a finite place of $`E`$ assigned to each index. Write $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ and $`w_i`$ ($`i\in I`$) for the [combined family](grh_place_at.md). This family is injective and satisfies $`\overline{w_i}\ne w_j`$ for all $`i,j\in I`$, including $`i=j`$.

For each $`i\in I`$, let $`k_{w_i}`$ be the residue field of the ring of integers of the completion $`E_{w_i}`$. Take a subgroup $`H\le\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$ and a monoid homomorphism $`\chi:H\to(\mathbb C,\cdot,1)`$. Take arbitrary weight data $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$.

Let $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, where $`*`$ denotes conjugate transpose for the CM involution. Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the stabilizer of the standard lattice. Write $`r_w:K_0\to\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$ for componentwise reduction at the places $`w_i`$. The level is $`K=\{k\in K_0:r_w(k)\in H\}`$, and $`r:K\to H`$ is the same reduction restricted to $`K`$ with codomain $`H`$.

For the standard definite Hermitian space $`I_n`$, with Gram matrix and adelic point both equal to the identity, let $`\Gamma=\{\gamma\in\mathrm{GL}_n(E):\gamma^*\gamma=1\}`$. Write $`\gamma_f\in G_f`$ and $`\gamma_\infty\in\prod_{\tau\in V_E^\infty}U_n(\mathbb C)`$ for the finite and archimedean components, using the chosen embeddings at infinity. Let $`W=\mathbb C^{I_{n,\kappa}}`$, the space of complex coordinate vectors indexed by the [Weyl index set](grh_weyl_index.md) $`I_{n,\kappa}`$ of families of chosen standard fillings, one at each infinite place, with row index set $`n`$, heights below $`|n|`$, and multiplicities given by $`\kappa`$. Let $`\rho^{I_n}_{\kappa,e}`$ be the representation of $`\Gamma`$ on $`W`$ obtained by evaluating the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$ of weight $`(\kappa,e)`$ at $`\gamma_\infty`$. Its action on the coordinates is given by the [matrices](grh_conj_weyl_matrix.md) of $`\overline\rho_{\kappa,e}`$ in the Weyl basis.

We write $`\mathcal A_{\kappa,e}`$, with $`\mathsf P`$, $`H`$ and $`\chi`$ left implicit, for the space of functions $`\varphi:G_f\to W`$ satisfying

```math
\begin{aligned}
\varphi(\gamma_f g)&=\rho^{I_n}_{\kappa,e}(\gamma)\varphi(g) &&\text{for all }\gamma\in\Gamma,\ g\in G_f,\\
\varphi(gk)&=\chi(r(k))\,\varphi(g) &&\text{for all }k\in K,\ g\in G_f,
\end{aligned}
```

whose right-translation stabilizer $`\{a\in G_f:\forall g\in G_f,\ \varphi(ga)=\varphi(g)\}`$ is open in $`G_f`$. It is a complex subspace of the smooth algebraic forms on $`I_n`$, with pointwise addition and scalar multiplication. Its scalar multiplication by rationals is the restriction of complex scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L74-L75)

```lean
/-- The space of algebraic forms of weight (κ, e) on I_n on which the level cut out by H at the
places of S acts through the character χ. -/
def LevelForm : Type := levelSpace (algFormRep κ e) _ (χ.comp (levelOf.reduction ..))
  deriving AddCommGroup, Module ℂ, Module ℚ
```

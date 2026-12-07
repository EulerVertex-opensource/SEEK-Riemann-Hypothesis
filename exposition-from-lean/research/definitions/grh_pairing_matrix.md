---
type: definition
title: "Class-sum Gram pairing matrix of coordinatewise conjugated level forms"
status: draft
depends_on: [grh_std_class_sum, grh_level_of_2, grh_gram_form, grh_level_places, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.pairingMatrix"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "201-202"
  statement_hash: "5729d816b048"
  proof_hash: "f096218ae7a0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite set indexing the rows and columns of the unitary matrices. Let $`\mathsf P`$ be a [level-places datum](grh_level_places.md), consisting of a finite set of chosen indices, a finite set of twist indices, and a family of finite places $`(w_a)_{a\in I}`$ indexed by their disjoint union $`I`$. The family is injective and satisfies $`\overline{w_a}\ne w_b`$ for all $`a,b\in I`$. Write $`k_{w_a}`$ for the residue field of the completion at $`w_a`$. Take a subgroup $`H\le\prod_{a\in I}\mathrm{GL}_n(k_{w_a})`$, a multiplicative monoid homomorphism $`\chi\colon H\to\mathbb C`$, and weight data $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

Let $`G_f`$ be the finite adelic unitary group of the standard definite Hermitian space $`I_n`$, and let $`\Gamma=\Gamma_{I_n,f}`$ be the image of its rational unitary group in $`G_f`$. Let $`K_0`$ be the stabilizer in $`G_f`$ of the standard lattice. The [level](grh_level_of_2.md) $`K`$ consists of the elements of $`K_0`$ whose tuple of reductions at the $`w_a`$ lies in $`H`$. Write $`r\colon K\to H`$ for this reduction map.

Set $`W=\mathbb C^{I_{n,\kappa}}`$, where the coordinate indices form the Weyl index set $`I_{n,\kappa}`$ of families of chosen standard fillings, one at each infinite place, with row set $`n`$, heights below $`|n|`$, and column multiplicities given by $`\kappa`$. Write $`\rho^{I_n}_{\kappa,e}`$ for the weight representation on $`W`$ of the rational unitary group of $`I_n`$, obtained from its components at the chosen complex embeddings using the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$. The level forms $`\mathcal A_{\kappa,e}`$ for $`(\mathsf P,H,\chi,\kappa,e)`$ are functions $`f\colon G_f\to W`$ with open right-translation stabilizer satisfying $`f(\gamma_f g)=\rho^{I_n}_{\kappa,e}(\gamma)f(g)`$ for every rational unitary element $`\gamma`$ with finite image $`\gamma_f`$ and every $`g\in G_f`$, and $`f(gk)=\chi(r(k))f(g)`$ for every $`g\in G_f`$ and $`k\in K`$.

Let $`J`$ be any index set. Given a family $`y=(y_i)_{i\in J}`$ of these level forms and a family $`\sigma=(\sigma_i)_{i\in J}`$ of field automorphisms of $`\mathbb C`$, define $`v_i(g)\in W`$ by $`v_i(g)(t)=\sigma_i(y_i(g)(t))`$ for each Weyl coordinate $`t`$. Let $`G_{n,\kappa}`$ be the integer Gram matrix of the Weyl lattice for $`n`$ and $`\kappa`$, viewed over $`\mathbb C`$. For each double coset $`c\in\Gamma\backslash G_f/K`$, let $`g_c`$ be the fixed representative of $`c`$ used in the [class sum](grh_std_class_sum.md), and let $`a_c`$ be the cardinality of $`\Gamma\cap g_cKg_c^{-1}`$ if this group is finite and $`0`$ if it is infinite. We write $`\mathsf M_\sigma(y)\in\mathbb C^{J\times J}`$ for the pairing matrix, defined entrywise for every $`i,\ell\in J`$ by

```math
\mathsf M_\sigma(y)_{i\ell}=\sum_{c\in\Gamma\backslash G_f/K}^{\mathrm{fin}} a_c^{-1}\,v_i(g_c)^*G_{n,\kappa} v_\ell(g_c).
```

Here $`v^*`$ is the conjugate transpose, so the [Gram pairing](grh_gram_form.md) $`\langle v_i(g_c),v_\ell(g_c)\rangle_{G_{n,\kappa}}`$ is conjugate linear in its first vector and linear in its second. The inverse of $`a_c`$ is taken in $`\mathbb Q`$, with $`0^{-1}=0`$, and acts by rational scalar multiplication on $`\mathbb C`$. The finite-support sum adds the nonzero terms when their support is finite and equals $`0`$ when the support is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L201-L202)

```lean
/-- For automorphisms σ_i of ℂ, the matrix whose (i, l) entry is the class sum over g of the
Gram pairing of σ_i(y_i(g)) with σ_l(y_l(g)), conjugate linear in the first. -/
def pairingMatrix (σ : J → ℂ ≃+* ℂ) :=
  of fun i l ↦ stdClassSum (levelOf _ H) fun g ↦ gramForm (σ i ∘ y i g) (σ l ∘ y l g)
```

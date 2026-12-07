---
type: definition
title: "Relation between prescribed multiplicities and Hodge–Tate jumps at a place"
status: draft
depends_on: [grh_jump, grh_induces_place, grh_is_completion_group, grh_hodge_tate_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "JumpsRelAt"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "46-48"
  statement_hash: "97bfe192faab"
  proof_hash: "b2e97f478fce"
uses_definitions: []
---

## Statement

Let $`\ell\in\mathbb N`$ be prime, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a field equipped with an algebra structure map $`a:E\hookrightarrow\Omega`$. Let $`m`$ be a finite index set. Put $`K=\overline{\mathbb Q}_\ell`$ and $`G_\ell=\mathrm{Gal}(K/\mathbb Q_\ell)`$, the absolute Galois group of $`\mathbb Q_\ell`$, and write $`\kappa:K\hookrightarrow\mathbb C_\ell`$ for the canonical inclusion into its completion. Let $`A`$ be a valuation subring of $`\Omega`$, allowing $`A=\Omega`$, and let $`D_A`$ be its stabilizer in $`\mathrm{Gal}(\Omega/E)`$. Fix a group homomorphism $`r:\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_m(K)`$, a ring isomorphism $`\iota_\ell:\mathbb C\xrightarrow{\sim}K`$, a binary relation $`R`$ on $`\mathbb N`$, and a map $`J`$ assigning a multiset of integers to each unital ring homomorphism $`E\to\mathbb C`$.

An element $`L`$ of the set $`\mathrm{Emb}_\ell(A)`$ of $`\ell`$-adic embeddings inducing $`A`$ consists of a ring embedding $`e_L:\Omega\hookrightarrow K`$ and a group homomorphism $`j_L:D_A\to G_\ell`$ with open image, such that $`(e_L,j_L)`$ [induces](grh_induces_place.md) $`A`$ and identifies $`D_A`$ with a decomposition group in $`G_\ell`$. This requires that $`e_L^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})=A`$, where $`\mathcal O_{\overline{\mathbb Q}_\ell}`$ is the valuation ring of $`K`$, that $`j_L(h)(e_L(x))=e_L(h(x))`$ for every $`h\in D_A`$ and $`x\in\Omega`$, and that $`j_L`$ [identifies](grh_is_completion_group.md) $`D_A`$ with the open subgroup of $`G_\ell`$ fixing $`e_L(a(E))`$.

We say that the multiplicities $`J`$ are $`R`$-related to the Hodge–Tate jumps of $`r`$ at $`A`$ exactly when, for every such $`L`$, every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma:K\to\mathbb C_\ell`$, and every $`g\in G_\ell`$, the condition $`\gamma(x)=\kappa(g(x))`$ for every $`x\in K`$ implies that for every $`u\in\mathbb Z`$,

```math
R\!\left(\mathrm{mult}_{J(\iota_\ell^{-1}\circ g^{-1}\circ e_L\circ a)}(u),\ \mathrm{jump}(\rho,\gamma,u)\right).
```

Here $`\mathrm{mult}_M(u)`$ counts occurrences of $`u`$ in the multiset $`M`$, and $`\rho=r|_{D_A}`$ is the restriction of $`r`$ to $`D_A`$, acting by matrix multiplication on column vectors in $`K^m`$. The [jump multiplicity](grh_jump.md) uses the map $`j_L`$ from the quantified $`L`$. It is the dimension over $`K`$ of the [space of Hodge–Tate maps](grh_hodge_tate_maps.md) $`\mathrm{HT}_u(\rho,\gamma)`$, with dimension recorded as $`0`$ if the space is infinite-dimensional. This space consists of the $`\gamma`$-semilinear maps $`f:K^m\to\mathbb C_\ell`$ such that, for each $`v\in K^m`$, the following equality holds eventually in $`h`$ along the pullback under $`j_L`$ of the neighborhood filter of $`1\in G_\ell`$:

```math
f(\rho(h)v)=\bigl(\chi(h)^{-u}\bigr)_1\,\bullet\,\bigl(j_L(h)\,\bullet\, f(v)\bigr).
```

Here $`\chi`$ is the character used in the definition of $`\mathrm{HT}_u(\rho,\gamma)`$, the subscript $`1`$ denotes the underlying element of the unit $`\chi(h)^{-u}`$, and $`\bullet`$ denotes the scalar and Galois actions in that definition. The eventual condition is taken separately for each $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L46-L48)

```lean
/-- For each embedding inducing A above ℓ, each compatible τ: E → Q̄_ℓ and each integer u, R
relates the multiplicity of u in J(τ) to that as Hodge–Tate jump of r. -/
def JumpsRelAt := ∀ ⦃L : PadicPlaceEmbedding E A ℓ⦄ ⦃γ⦄ ⦃g : Gp ℓ⦄, (∀ x, γ x = ↑(g x)) → ∀ u,
  R ((J (.comp ιℓ.symm
  (.comp ↑g⁻¹ (L.e.comp (algebraMap ..)) : E →+* PadicAlgCl ℓ))).count u) (jump (decompRep r A) γ u)
```

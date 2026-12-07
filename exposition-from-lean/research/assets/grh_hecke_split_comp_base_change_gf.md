---
type: lemma
title: "Compatibility of split Hecke operators with base change on fixed vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_spherical_hecke_operators_gln, grh_hecke_split, grh_uniformizer_2, grh_supported_on, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckeSplit_comp_baseChangeGf"
  module: "Lib.GaloisRep.BaseChange.BaseChangeWeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeWeight.lean"
  lines: "46-54"
  statement_hash: "e1560653bfbe"
  proof_hash: "b8419f8f6351"
---

## Statement

Let $`E`$ and $`E'`$ be CM number fields, each equipped with a CM type (a chosen complex embedding inducing each infinite place), and fix an $`E`$-algebra structure on $`E'`$ with structure map $`f\colon E\to E'`$. Let $`n`$ be a finite matrix index set, let $`W`$ be a complex vector space, and let $`\pi`$ be a representation of the finite adelic unitary group $`G_f(E',n)`$ on $`W`$. Write $`B\colon G_f(E,n)\to G_f(E',n)`$ for the base change, the homomorphism induced by the map on finite adeles.

Let $`u`$ be a finite place of $`E'`$ and let $`w=u|_E`$ be the place below it. Assume $`\bar u\ne u`$ and $`\bar w\ne w`$, where the bar denotes complex conjugation on places. Assume that the induced map of completions $`f_u\colon E_w\to E'_u`$ is surjective. Set $`S=\{v\text{ a finite place of }E':v|_E=w\}\setminus\{u\}`$.

For every $`j\in\mathbb N`$ and $`x\in W`$, assume $`x`$ is spherical at $`u`$, meaning that it is fixed by the image of $`\mathrm{GL}_n(\mathcal O_{E'_u})`$ under the split-place embedding. Assume also that $`\pi(k)x=x`$ for every $`k\in G_f(E',n)`$ whose component at each $`v\notin S\cup\bar S`$ is the identity. Then

```math
T_{w,j}^{\pi\circ B}x=T_{u,j}^{\pi}x.
```

Here $`T_{t,j}^{\rho}`$ is the [Hecke operator](../definitions/grh_hecke_split.md) for the local group acting through the split-place embedding at $`t`$. It uses the indicator of the set of matrices $`g`$ for which $`g`$ and $`\varpi_t g^{-1}`$ have integral entries and the normalized additive valuation of $`\det g`$ is $`j`$, with $`\varpi_t`$ a local uniformizer. The operator is the sum over chosen representatives of the cosets $`g\mathrm{GL}_n(\mathcal O_t)`$, weighted by that indicator. The indicator is supported on finitely many such cosets for every $`j`$.

## Proof

Write $`J=\mathrm{GL}_n(\mathcal O_{E_w})`$ and $`K=\mathrm{GL}_n(\mathcal O_{E'_u})`$, and denote the two split-place embeddings by $`\iota_w`$ and $`\iota_u`$. Applying $`f_u`$ entrywise gives a map $`a\colon\mathrm{GL}_n(E_w)\to\mathrm{GL}_n(E'_u)`$. The map $`f_u`$ is a unital homomorphism of fields, so it is injective and hence an isomorphism by surjectivity. Applying its inverse entrywise to matrices and their inverses shows that $`a`$ is surjective. Since local base change preserves and reflects integral general linear group membership, $`a(g)\in K`$ if and only if $`g\in J`$.

Let $`v_w`$ and $`v_u`$ be the normalized multiplicative valuations used in the definition of the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`K_t\varpi^{(j)}K_t`$. Choose $`z\in E_w`$ mapping to the chosen uniformizer at $`u`$. By the valuation of the chosen uniformizer, $`v_u(f_u(z))=\exp(-1)`$ in the multiplicative value group, so its logarithm is the integer $`-1`$, a unit. Thus the preservation of the local valuation under a unit logarithm hypothesis gives $`v_u(f_u(y))=v_w(y)`$ for all $`y\in E_w`$. The map $`a`$ commutes with matrix inversion, and the determinant commutes with entrywise application of $`f_u`$. Consequently, the entrywise bounds on $`g`$ and $`g^{-1}`$ and the determinant valuation condition defining the basic double coset hold for $`g`$ at $`w`$ exactly when they hold for $`a(g)`$ at $`u`$. If $`\chi_w`$ and $`\chi_u`$ are the indicators at $`w`$ and $`u`$, respectively, this proves $`\chi_w(g)=\chi_u(a(g))`$ for every $`g`$. By the bi-invariance and finite coset support of the basic double coset indicator, $`\chi_u`$ is invariant under right multiplication by $`K`$, and $`\chi_w`$ is supported on finitely many cosets $`gJ`$.

For $`g\in\mathrm{GL}_n(E_w)`$, put $`d=\iota_u(a(g))^{-1}B(\iota_w(g))`$. The component of $`B(\iota_w(g))`$ at a place $`v`$ of $`E'`$ is obtained by applying the local map $`f_v\colon E_{v|_E}\to E'_v`$ to the component of $`\iota_w(g)`$ at $`v|_E`$. This follows from the entrywise definition of $`B`$ and the componentwise definition of the map on finite adeles $`f_{\mathbb A_f}`$. In particular, at $`u`$ both factors being compared have component $`a(g)`$, because the split-place embedding recovers the original matrix at its defining place. Thus $`d`$ has identity component at $`u`$, and the identity component condition at conjugate finite places gives the identity component at $`\bar u`$ as well.

Now take $`v`$ outside $`S\cup\bar S`$ with $`v\ne u,\bar u`$. If $`v|_E=w`$, then $`v`$ lies in $`S`$. If $`v|_E=\bar w`$, then $`\bar v|_E=w`$ because contraction of finite places commutes with complex conjugation, and $`\bar v\ne u`$ implies $`\bar v\in S`$, so $`v\in\bar S`$. Both possibilities contradict the choice of $`v`$. Since $`v|_E`$ is therefore outside $`\{w,\bar w\}`$, the component of $`B(\iota_w(g))`$ at $`v`$ is the identity by the identity components away from a split place and its conjugate and the component formula for base change. The same split-place lemma gives the identity component for $`\iota_u(a(g))`$ at $`v`$. These component identities show, by the description of membership in $`G_{f,S}`$, that $`d`$ belongs to the [subgroup](../definitions/grh_supported_on.md) $`G_{f,S}`$ of $`G_f(E',n)`$. The hypothesis gives $`\pi(d)x=x`$. As $`B(\iota_w(g))=\iota_u(a(g))d`$, it follows that

```math
\pi(B(\iota_w(g)))x=\pi(\iota_u(a(g)))x.
```

Since spherical vectors at a split place are precisely the local integral fixed vectors, $`x`$ is fixed by $`K`$ under the local representation $`\pi\circ\iota_u`$. Apply the pullback of the Hecke action along a surjective group homomorphism with $`a`$, the subgroups $`J,K`$, the functions $`\chi_w,\chi_u`$, and the local representations $`\pi\circ B\circ\iota_w`$ and $`\pi\circ\iota_u`$. Surjectivity and $`a^{-1}(K)=J`$ identify the two sets of cosets. Right $`K`$-invariance of $`\chi_u`$ and $`K`$-invariance of $`x`$ let us replace any image of a chosen representative by the chosen target representative without changing its weighted action on $`x`$. The indicator equality and the action equality above then identify the terms of the finite sums. By the definitions of the [local Hecke operator](../definitions/grh_hecke_gl.md) $`\rho(T_j)`$ and of the [Hecke operator at a split place](../definitions/grh_hecke_split.md) $`T_{t,j}^{\rho}=(\rho\circ\iota_t)(T_j)`$, the resulting equality is the claimed one.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeWeight.lean#L46-L54)

```lean
lemma heckeSplit_comp_baseChangeGf hu hw (s : (⇑(locMap _ (.refl (u.below E)))).Surjective) {j x}
  (hx : x ∈ sphericalAt π u) (h : ∀ k ∈ supportedOn n (.below E ⁻¹' {u.below E} \ {u}), π k x = x) :
  heckeSplit (π.comp baseChangeGf) (w :=
  u.below E) hw j x = heckeSplit π (w := u) hu j x := heckeFun_comp _ (by simp)
  ((mem_sphericalAt_iff _).1 hx) (by simp) (GL_map_surjective _ s) (by apply locMap_mem_Kw) (fun _ ↦
  by erw [← π.inv_apply_eq_iff, ← End.mul_apply, ← map_mul, h _ (mem_supportedOn.2 fun v _ _ ↦ ?_)]
     by_cases star v = u <;> [rw [← atPlace_star_eq_one_iff]; by_cases v = u] <;> aesop)
  (by simp [basicDoubleCoset, indicator_apply, ← map_inv, -coe_units_inv, ← map_det,
  ← mapMatrix_apply, v_locMap_eq_of_isUnit_log _ rfl ((s (uniformizer u)).imp (by simp_all))])
```

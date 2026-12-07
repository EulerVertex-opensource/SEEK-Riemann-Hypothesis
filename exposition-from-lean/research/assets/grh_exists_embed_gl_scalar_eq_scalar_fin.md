---
type: lemma
title: "An integral scalar lift at split level"
status: draft
source:
  kind: note
depends_on: [grh_embed_gl_mem_supported_on]
uses_definitions: [grh_is_split_level_reduction, grh_is_split_level, grh_supported_on, grh_eval_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.exists_embedGL_scalar_eq_scalarFin"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "402-408"
  statement_hash: "fbbbbacbe47e"
  proof_hash: "df7b3854ea93"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite matrix index set, $`P`$ a finite set of finite places of $`E`$, and $`N`$ a prime natural number. Write $`\bar v`$ for the conjugate of a finite place $`v`$. Assume that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$: for every $`v\in P`$, one has $`\bar v\notin P`$, the absolute norm of $`v`$ is $`N`$, and $`N`$ is a uniformizer in $`E_v`$ (its normalized multiplicative valuation is $`\exp(-1)`$ in multiplicative notation for the value group). Assume also that, for every finite place $`v`$, the image of $`N`$ in the ring of integers of $`E`$ belongs to the prime ideal corresponding to $`v`$ if and only if $`v\in P`$ or $`\bar v\in P`$.

Put $`E_P=\prod_{v\in P}E_v`$ and $`\mathcal O_P=\prod_{v\in P}\mathcal O_{E_v}`$. For $`v\in P`$, let $`\rho_v\colon\mathcal O_P\to\mathbb Z/N\mathbb Z`$ be projection to $`\mathcal O_{E_v}`$ followed by residue reduction and the residue-field isomorphism $`k_v=\mathbb Z/N\mathbb Z`$; it is the $`v`$-component of the [componentwise residue reduction](../definitions/grh_is_split_level_reduction.md) $`\mathrm{red}_\Lambda`$. Regard $`\mathrm{GL}_n(\mathcal O_P)\subseteq\mathrm{GL}_n(E_P)`$ via the inclusion induced by $`\mathcal O_P\subseteq E_P`$, and let $`\iota_P\colon\mathrm{GL}_n(E_P)\to G_f(E,n)`$ be the split-level homomorphism that places a matrix's $`v`$-component at each $`v\in P`$ and has identity component outside $`P\cup\bar P`$. Here $`G_f(E,n)`$ is the group of invertible matrices over the finite adeles $`\mathbb A_{E,f}`$ satisfying $`g^*g=1_n`$, where $`g^*`$ is the conjugate transpose.

For every $`\nu\in\mathbb A_{E,f}`$ with $`\nu^*\nu=1`$ and every $`w\in P`$, suppose that $`\nu`$ is integral at every finite place and that $`\nu_v=1`$ at every finite place $`v`$ satisfying $`v\ne w`$ and $`\bar v\ne w`$. Then there exists $`x\in\mathcal O_P^\times`$ such that $`\rho_v(x)=1`$ for every $`v\in P`$ with $`v\ne w`$, and

```math
\iota_P\bigl(x\,1_n\bigr)=\nu\,1_n
\qquad\text{in }G_f(E,n),
```

where $`x\,1_n\in\mathrm{GL}_n(\mathcal O_P)\subseteq\mathrm{GL}_n(E_P)`$ and $`\nu\,1_n`$ is the scalar matrix in $`G_f(E,n)`$.

## Proof

Let $`a\mapsto a_P`$, $`\mathbb A_{E,f}\to E_P`$, be the ring homomorphism that restricts a finite adele to its components in $`P`$. The integrality of $`\nu`$ and the fact that complex conjugation preserves everywhere-integral finite adeles give integrality of both $`\nu`$ and $`\nu^*`$ at every finite place. By the restriction of integral finite adeles to $`P`$, their restrictions $`\nu_P`$ and $`(\nu^*)_P`$ belong to $`\mathcal O_P`$. Since $`a\mapsto a_P`$ is a ring homomorphism and $`\nu^*\nu=1`$, the product of the two restrictions is $`1`$ in $`E_P`$. The same identity holds in the subring $`\mathcal O_P`$, and commutativity gives it in both orders. Thus $`\nu_P`$ defines a unit $`x\in\mathcal O_P^\times`$ with inverse $`(\nu^*)_P`$. In particular, $`x_v=\nu_v`$ for all $`v\in P`$ by definition.

Fix $`v\in P`$ with $`v\ne w`$. Since $`w\in P`$ and the first split-level condition gives $`\bar v\notin P`$, we also have $`\bar v\ne w`$. The hypothesis on $`\nu`$ gives $`x_v=\nu_v=1`$. The local residue map and the residue-field isomorphism both preserve $`1`$, so $`\rho_v(x)=1`$.

Set $`g=\iota_P(x\,1_n)`$ and $`h=\nu\,1_n`$. By the [support property of the split-level homomorphism](grh_embed_gl_mem_supported_on.md), $`g`$ has identity component outside $`P\cup\bar P`$. To see the same for $`h`$, take a finite place $`v`$ with $`v\notin P`$ and $`\bar v\notin P`$. Since $`w\in P`$, these conditions imply $`v\ne w`$ and $`\bar v\ne w`$, so $`\nu_v=1`$. By the definition of the scalar matrix, the underlying matrix of the $`v`$-component of $`h`$ is $`\nu_v 1_n=1_n`$. An element of the general linear group is determined by its underlying matrix, so this component is the identity. Thus both $`g`$ and $`h`$ lie in the [subgroup](../definitions/grh_supported_on.md) $`G_{f,P}`$, by the membership criterion for this subgroup.

For each $`v\in P`$, the definition of $`\iota_P`$ and the recovery of a prescribed local component at a split place identify the $`v`$-component of $`g`$ with the evaluation at $`v`$ of $`x\,1_n\in\mathrm{GL}_n(E_P)`$. Inclusion and evaluation act entrywise, so its underlying matrix is $`x_v1_n=\nu_v1_n`$. This is the underlying matrix of the $`v`$-component of $`h`$ by the definition of the scalar matrix, hence the two components agree in $`\mathrm{GL}_n(E_v)`$. For $`v\in P`$, let $`c_v\colon E_v\to E_{\bar v}`$ be the map induced by CM conjugation, applied entrywise to matrices. For either $`u=g`$ or $`u=h`$, unitarity gives $`u=(u^{-1})^*`$. Evaluating at $`\bar v`$ gives $`u_{\bar v}=c_v(u_v^{-1})^{\mathsf T}`$. Since $`g_v=h_v`$, their components at $`\bar v`$ also agree. Outside $`P\cup\bar P`$ both components are the identity, so $`g`$ and $`h`$ agree at every finite place. Each finite adele is determined by its local components, hence the matrices agree entrywise and $`g=h`$. The unit $`x`$ therefore satisfies both required conditions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L402-L408)

```lean
/-- Assume `IsSplitLevel` P N, w ∈ P, and ν an integral norm-one finite adele equal to 1 off w, w̄.
Then the scalar matrix ν comes, by `IsSplitLevel.embedGL`, from an integral unit scalar x of ∏_{P}
E_v with x ≡ 1 at all v ≠ w. -/
lemma exists_embedGL_scalar_eq_scalarFin {ν} (w : P) (a : ↑ν ∈ Ô E ∧ ∀ v ≠ w.1, star v ≠ w →
  ν.1 v = 1) : ∃ x : Oˣ, (∀ v ≠ w, h.reduction x v = 1) ∧ h.embedGL (inclGL (scalar n x)) =
  scalarFin n ν := ⟨.mkOfMulEqOne ⟨_, evalPlaces_mem_O _ a.1⟩ ⟨_,
  evalPlaces_mem_O _ (star_mem_Ô a.1)⟩ congr(⟨evalPlaces P $(ν.2.2), _⟩), fun v e ↦
  (residueEquiv v).map_eq_one_iff.2 congr(.mk _ ⟨$(a.2 v (by grind) (by grind [star_notMem])), _⟩),
  eq_of_supportedOn (embedGL_mem_supportedOn _) (by simp +contextual (disch := grind)
  [Units.ext_iff, a.2]) (by simp [Subtype.forall', embedGL, Units.ext_iff])⟩
```

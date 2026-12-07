---
type: lemma
title: "An open embedding of the decomposition group into the local Galois group"
status: draft
source:
  kind: note
depends_on: [lib_decomposition_group_local_galois_group, lib_decomposition_inertia_algebraic_closure, lib_infinite_galois_theory]
uses_definitions: [grh_induces_place, grh_is_pro_galois, grh_int_qp_bar]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_inducesPlace"
  module: "Lib.ClassField.Places.PadicDecomposition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/PadicDecomposition.lean"
  lines: "125-141"
  statement_hash: "cd00ce9acb13"
  proof_hash: "1243013a55d1"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a specified algebra map $`a:K\to\Omega`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by ring automorphisms. Assume that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$, meaning that $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, $`\Gamma`$ is a compact totally disconnected topological group, and the stabilizer of each element of $`\Omega`$ is open.

Write $`\overline{\mathbb Q}_p`$ for the algebraic closure of $`\mathbb Q_p`$, $`\mathcal O_{\overline{\mathbb Q}_p}`$ for its valuation ring, and $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with its Krull topology. Let $`\iota:\Omega\to\overline{\mathbb Q}_p`$ be a unital ring homomorphism and let $`A`$ be a valuation subring of $`\Omega`$. Suppose $`A=\iota^{-1}(\mathcal O_{\overline{\mathbb Q}_p})`$. Then there is a group homomorphism $`j:D_A\to G_p`$, where $`D_A=\{g\in\Gamma:g(A)=A\}`$ has the subspace topology, such that $`j`$ is a homeomorphism onto an open subset of $`G_p`$ and

```math
j(g)(\iota(x))=\iota(g\cdot x)\qquad(g\in D_A,\ x\in\Omega).
```

For every $`\tau\in G_p`$,

```math
\tau\in\mathrm{im}j\quad\Longleftrightarrow\quad
\tau(\iota(a(k)))=\iota(a(k))\text{ for every }k\in K.
```

## Proof

We use item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$, with $`\overline K=\Omega`$, an algebraic closure of $`K`$ through $`a`$. Since $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, is compact, and has open point stabilizers, the action identifies $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ as a topological group with the Krull topology. The map $`\Gamma\to\mathrm{Gal}(\Omega/K)`$ is injective. It is continuous, because the preimage of $`\mathrm{Gal}(\Omega/K(x_1,\dots,x_r))`$ is the intersection of the stabilizers of $`x_1,\dots,x_r`$. Its image is compact, hence closed, and has fixed field $`K`$, so it is all of $`\mathrm{Gal}(\Omega/K)`$ by the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). A continuous bijection from a compact space onto a Hausdorff space is a homeomorphism. So $`\Gamma=G_K`$, and $`D_A`$ with the subspace topology is the decomposition group $`G_w`$ of $`\mathcal O_w=A`$.

The map $`\iota`$ is a field embedding $`\Omega\to\overline{\mathbb Q}_p`$ with $`\iota^{-1}(\mathcal O_{\overline{\mathbb Q}_p})=A`$. Since $`p`$ lies in the maximal ideal of $`\mathcal O_{\overline{\mathbb Q}_p}`$, it lies in the maximal ideal $`\mathfrak m_A`$. So $`\mathfrak p=\mathfrak m_A\cap\mathcal O_K`$ is a nonzero prime ideal of $`\mathcal O_K`$ above $`p`$, $`A`$ lies over $`\mathfrak p`$, and the residue characteristic is $`\ell=p`$. Item 1, with $`\tau=\iota`$, gives an injective continuous homomorphism $`j\colon D_A\to G_p`$ which is a homeomorphism onto its image and satisfies $`j(g)(\iota(x))=\iota(g\cdot x)`$. Its image is the open subgroup of the $`\tau\in G_p`$ that fix $`\iota(a(K))`$ pointwise. This is the displayed criterion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/PadicDecomposition.lean#L125-L141)

```lean
/-- An embedding ι : Ω → Q̄_p pulling the integers back to A induces an open embedding j of the
decomposition group of A in Gal(Q̄_p/ℚ_p), with j(g)(ιx) = ι(gx), whose image consists of
the automorphisms fixing ι(K) pointwise. -/
lemma exists_inducesPlace [NumberField K] {ι A} (h : (intQpBar p).comap ι = A) :
    ∃ j, InducesPlace (Γ := Γ) K A ι j := h ▸ let U := id (OpenSubgroup.mk _
         (adjoin ℚ_[p] (Set.range (ι.comp (algebraMap K Ω)))).fixingSubgroup_isOpen)
  have ⟨⟨f, c⟩, hf⟩ := exists_galois_restrict Γ U.1 ι
  let e := (f.ofInjective fun g h e ↦ Subtype.coe_injective (eq_of_smul_eq_smul
    ((denseRange_emb_padicAlgCl ι).eq (hf g · ▸ e ▸ hf ..)))).trans (.subgroupCongr
    (le_antisymm (fun _ ⟨o, k⟩ ↦ k ▸ decompGroup.map hf <| isLocalGalois_padic.4 o.1) fun σ s ↦
    fixingSubgroup_fixedFieldOf _ (h := (isCompact_range c).isClosed).le fun ⟨x, m⟩ ↦ ι.injective
    (dist_le_zero.1 (_root_.dist_self (ι x) ▸ le_on_closure (by simp [dist_eq_norm,
    ← valuation_intQpBar_le_iff, ← map_sub, ← Valuation.comap_apply, ← isEquiv_comap _,
    ← val_smul s (x - _), smul_sub]) (by fun_prop) (by fun_prop) (adjoin_le_subfield _ _ (fun _ ⟨o,
    k⟩ ↦ k ▸ padic_mem_topologicalClosure (RingHom.fieldRange _) o) subset_closure
    ((fixedFieldOf_fixingSubgroup _).le (hf · x ▸ congrArg ι (m ⟨_, _, rfl⟩))))))))
  ⟨U.1.subtype.comp e.symm, by simpa [↓e.surjective.forall, eq_comm] using! hf,
    U.2.isOpenEmbedding_subtypeVal.comp ((c.subtype_mk _).homeoOfEquivCompactToT2 (f :=
    e.1)).symm.isOpenEmbedding, by simp [U, MonoidHom.range_comp, ← AlgEquiv.smul_def,
    forall_mem_adjoin_smul_eq_self_iff]⟩
```

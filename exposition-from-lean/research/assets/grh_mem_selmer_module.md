---
type: lemma
title: "Selmer membership for cocycles obeying matrix relations"
status: draft
source:
  kind: note
depends_on: [grh_exists_graph_subrepresentation, grh_mem_selmer_module_iff, grh_mem_obeying_cocycle_rels]
uses_definitions: [grh_obeying_cocycles, grh_obeying, grh_selmer_module, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "obeyingCocycles.mem_selmerModule"
  module: "New.Selmer.RibetElement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetElement.lean"
  lines: "42-50"
  statement_hash: "86fd9c1ee783"
  proof_hash: "546c2dacca85"
---

## Statement

Let $`\ell`$ be a prime, let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$, with its chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$, and give $`G=\mathrm{Gal}(\Omega/E)`$ its Krull topology. Let $`Y,n,r`$ be finite index sets and let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed $`\overline{\mathbb Q}_\ell`$, with its $`\ell`$-adic topology. For each $`x\in Y`$, let $`u_x\colon G\to M_n(O)`$ be a continuous unital monoid homomorphism. Let $`S`$ be a set of finite places of $`E`$, and let $`\mathcal I`$ be the union of the inertia groups of all places of $`\Omega`$ lying above finite places of $`E`$ outside $`S`$. Assume that for every $`g\in\mathcal I`$ and every $`x\in Y`$, one has $`u_x(g)=I_n`$.

Let $`\rho\colon G\to M_r(O)`$ be a unital monoid homomorphism, let $`b\in O`$, put $`B=O/bO`$, and let $`c\colon G\to B^r`$. Let $`L`$ be a set of finitely supported functions $`G\to M_r(O)`$. Suppose that $`c`$ belongs to $`Z^1_u(\rho,O/b)`$, the module of [cocycles obeying the relations](../definitions/grh_obeying_cocycles.md) from $`u`$. This means that $`c(gh)=c(g)+\rho(g)c(h)`$ for all $`g,h\in G`$ and that every finitely supported function $`\theta\colon G\to O`$ satisfies the implication

```math
\left(\forall x\in Y,\ \sum_{g\in G}\theta(g)\bigl(u_x(g)-I_n\bigr)=0\right)
\quad\Longrightarrow\quad
\sum_{g\in G}\theta(g)c(g)=0.
```

Assume $`b\ne 0`$ and that $`c`$ obeys $`L`$, meaning that $`\sum_{g\in G}f(g)c(g)=0`$ for every $`f\in L`$. All sums are over the respective finite supports, and matrices over $`O`$ act on $`B^r`$ through reduction modulo $`bO`$. Then $`c\in\mathrm{Sel}`$, the [Selmer module](../definitions/grh_selmer_module.md) of $`\rho`$, $`S`$, $`L`$ and $`B`$. Equivalently, $`c`$ is a locally constant $`\rho`$-cocycle that vanishes on $`\mathcal I`$ and obeys $`L`$.

## Proof

Set $`A=(M_n(O))^Y`$ and $`F(g)=(u_x(g)-I_n)_{x\in Y}`$. The ring $`O`$ is a discrete valuation ring, hence Noetherian, and $`Y`$ is finite. Applying [the Artin–Rees graph subrepresentation for a cocycle](grh_exists_graph_subrepresentation.md) to the assumed membership gives an integer $`k\ge 0`$ and an $`O`$-submodule $`W\subseteq A\times B^r`$ whose first projection is injective and such that

```math
\bigl(F(g)+b^k v,c(g)\bigr)\in W
\qquad(g\in G,\ v\in A).
```

If $`g\in\mathcal I`$, the inertia hypothesis gives $`F(g)=0`$. Taking $`v=0`$ gives $`(0,c(g))\in W`$. Since $`(0,0)\in W`$, injectivity of the first projection gives $`c(g)=0`$.

To prove local constancy, let $`q_k\colon O\to O/b^kO`$ be the quotient map. Since $`b\ne 0`$, the ideal $`b^kO`$ is the ball $`\{a\in O:|a|_\ell\le |b|_\ell^k\}`$ of positive radius. This ball is open by the ultrametric inequality, and its translates are open as well. Thus $`q_k`$ is continuous with discrete target. Applying it to each matrix entry gives a continuous map

```math
R_k\colon G\longrightarrow (M_n(O/b^kO))^Y,
\qquad R_k(g)=\bigl(q_k(u_x(g))\bigr)_{x\in Y},
```

where the matrices and the family have their product topologies. The target is discrete because the index sets are finite. For any $`g\in G`$, the fiber of $`R_k`$ through $`g`$ is therefore an open neighborhood of $`g`$. If $`h`$ is in that fiber, every entry of $`u_x(h)-u_x(g)`$ belongs to $`b^kO`$ for every $`x`$, by the criterion for equality modulo a principal ideal. Choosing an entrywise multiple gives $`v\in A`$ with $`F(h)=F(g)+b^k v`$. The two elements $`(F(h),c(h))`$ and $`(F(g)+b^k v,c(g))`$ of $`W`$ have the same first coordinate, so $`c(h)=c(g)`$. Hence $`c`$ is constant on the fiber through each $`g`$.

The first component of the assumed membership in $`Z^1_u(\rho,O/b)`$ gives the cocycle identity by [the description of the cocycle identity as a system of matrix relations](grh_mem_obeying_cocycle_rels.md), and the hypothesis on $`L`$ gives the required relations. Together with vanishing on $`\mathcal I`$ and local constancy, these are exactly the four conditions of [the description of membership in the Selmer module](grh_mem_selmer_module_iff.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetElement.lean#L42-L50)

```lean
lemma obeyingCocycles.mem_selmerModule [Fintype Y] {u : Y → AbsGal D →* Matrix n n O} (hc : ∀ x,
  Continuous (u x)) {S} (hS : ∀ g ∈ inertiaAbove Sᶜ, ∀ x, u x g = 1) {ρ : _ →* Matrix r r O} {b c L}
  (h : c ∈ obeyingCocycles u ρ b) [NeZero b] (l : c ∈ obeying L _) : c ∈ selmerModule ρ S L _ := by
  choose k _ p H using exists_graph_subrepresentation u _ h
  refine mem_selmerModule_iff.2 ⟨mem_obeying_cocycleRels.1 h.1, fun g k ↦ congr($(@p ⟨_, H g 0⟩ 0
    (by ext; simp [*])).1.2), l, (IsLocallyConstant.iff_exists_open _).2 fun g ↦ ⟨_, (continuous_pi
    (hc · |>.matrix_map (Ideal.span {b ^ k}).continuous_mkQ)).1 {_} (by simp), rfl, fun h K ↦ ?_⟩⟩
  choose w hw using (Ideal.mk_span_eq_iff_dvd_sub.1 congr($K · · ·))
  exact congr($(@p ⟨_, H h 0⟩ ⟨_, H g (of ∘ w)⟩ (by ext; simp [← hw])).1.2)
```

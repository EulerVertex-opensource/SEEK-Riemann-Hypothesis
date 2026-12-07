---
type: lemma
title: "An Artin–Rees graph subrepresentation for a cocycle"
status: draft
source:
  kind: note
depends_on: [grh_mem_obeying_cocycle_rels]
uses_definitions: [grh_obeying_cocycles]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "obeyingCocycles.exists_graph_subrepresentation"
  module: "New.Selmer.BlocksAndCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/BlocksAndCocycles.lean"
  lines: "22-37"
  statement_hash: "bd376338730f"
  proof_hash: "5fb4cae05392"
---

## Statement

Let $`O`$ be a commutative Noetherian ring, let $`G`$ be a group, and let $`X`$, $`\sigma`$, and $`d`$ be finite sets. For each $`x\in X`$, let $`u_x\colon G\to\mathrm{Mat}_{\sigma\times\sigma}(O)`$ be a monoid homomorphism, and let $`\rho\colon G\to\mathrm{Mat}_{d\times d}(O)`$ be a monoid homomorphism. Set $`M=\prod_{x\in X}\mathrm{Mat}_{\sigma\times\sigma}(O)`$ and, for $`a\in O`$, set $`B=(O/aO)^d`$. The $`G`$-actions are $`(g\cdot v)_x=u_x(g)v_x`$ on $`M`$ and $`g\cdot b=\rho(g)b`$ on $`B`$, with the matrix entries acting through $`O/aO`$. Write $`w(g)=(u_x(g)-I_\sigma)_{x\in X}`$.

Suppose $`c\colon G\to B`$ satisfies $`c(gh)=c(g)+\rho(g)c(h)`$ for all $`g,h\in G`$. Suppose also that for every finitely supported $`\theta\colon G\to O`$, the relation $`\sum_{g\in G}\theta(g)w(g)=0`$ implies $`\sum_{g\in G}\theta(g)c(g)=0`$.

Then there exist $`k\in\mathbb N`$ and an $`O`$-linear subrepresentation $`Y\subseteq M\times B`$ for the diagonal action such that the first projection $`Y\to M`$ is injective and, for every $`g\in G`$ and every $`v\in M`$,

```math
\bigl(w(g)+a^k v,\ c(g)\bigr)\in Y.
```

## Proof

Let $`F=O^{(G)}`$ be the free $`O`$-module of finitely supported functions on $`G`$, with basis $`\delta_h`$ for $`h\in G`$. Define $`O`$-linear maps $`L\colon F\to M`$ and $`C\colon F\to B`$ by $`L(\delta_h)=w(h)`$ and $`C(\delta_h)=c(h)`$. The relation hypothesis gives $`\ker L\subseteq\ker C`$. Put $`R=L(F)`$.

Since $`X`$ and $`\sigma`$ are finite, $`M`$ is a finite free $`O`$-module. Apply the Artin–Rees lemma to $`R\subseteq M`$ and the ideal $`(a)`$. It gives $`r\in\mathbb N`$ such that for every $`n\ge r`$,

```math
R\cap a^nM=a^{n-r}(R\cap a^rM).
```

Here the action of the power of the principal ideal $`(a)`$ on a submodule is multiplication by the corresponding power of $`a`$. Set $`k=r+1`$. Then $`R\cap a^k M\subseteq aR`$.

Define $`N\colon F\times M\to M\times B`$ by $`N(\theta,v)=(L\theta+a^kv,C\theta)`$ and let $`Y=N(F\times M)`$. This is an $`O`$-submodule. For each $`g\in G`$, define the $`O`$-linear map $`T_g\colon F\to F`$ by $`T_g\delta_h=\delta_{gh}-\delta_g`$. On each basis vector, multiplicativity of $`u_x`$ gives

```math
(LT_g\delta_h)_x=u_x(gh)-u_x(g)=u_x(g)(u_x(h)-I_\sigma),
```

and the cocycle identity gives $`CT_g\delta_h=c(gh)-c(g)=\rho(g)c(h)`$. By linearity, $`LT_g\theta=g\cdot L\theta`$ and $`CT_g\theta=g\cdot C\theta`$ for every $`\theta\in F`$. The action on $`M`$ commutes with multiplication by $`a^k`$, so $`g\cdot N(\theta,v)=N(T_g\theta,g\cdot v)`$. Thus $`Y`$ is a subrepresentation.

If $`N(\theta,v)`$ has first coordinate zero, then $`L\theta=-a^kv\in R\cap a^kM\subseteq aR`$. Choose $`\eta\in F`$ with $`L\theta=aL\eta`$. Now $`\theta-a\eta\in\ker L\subseteq\ker C`$, so $`C\theta=aC\eta=0`$, since $`a`$ annihilates $`B`$. The first projection on $`Y`$ therefore has zero kernel and is injective. Finally, for every $`g\in G`$ and $`v\in M`$, the required pair is $`N(\delta_g,v)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/BlocksAndCocycles.lean#L22-L37)

```lean
/-- By Artin–Rees: a cocycle c mod a that obeys the relations among the u_x(g) − 1 is, for some k,
the value at (u(g) − 1) + a^k v (any v) of an equivariant map defined on a subrepresentation; Y is
its graph. -/
lemma obeyingCocycles.exists_graph_subrepresentation {a c} (h : c ∈ obeyingCocycles u ρ a) : ∃ k,
  ∃ Y : Subrepresentation (.prod (actionRep O _ (.pi u)) (actionRep O _ ρ)),
  (·.1.1 : Y.1 → _).Injective ∧ ∀ g v, ((u · g - 1) + a ^ k • v, c g) ∈ Y := by
  let L := linearCombination O fun g ↦ (u · g - 1)
  have ⟨k, hk⟩ := (span {a}).exists_pow_inf_eq_pow_smul L.range
  simp [span_singleton_pow, ideal_span_singleton_smul, obeyingCocycles,
    mem_obeying_cocycleRels] at *
  let N := (L.prod (linearCombination O c)).coprod (a ^ k.succ • inl ..)
  refine ⟨k.succ, ⟨N.range, fun g _ ⟨x, e⟩ ↦ e ▸ ⟨_, .trans (DFunLike.congr_fun (?_ : N ∘ₗ prodMap
    (lsum O fun h ↦ lsingle (g * h) - lsingle g) (mulLeft O (u · g)) = _) x) (comp_apply ..)⟩⟩,
    .of_ker (fst .. ∘ₗ N.range.subtype) fun ⟨_, ⟨θ, v⟩, rfl⟩ e ↦ Subtype.ext (Prod.ext e ?_),
    (⟨⟨.single · 1, ·⟩, by aesop⟩)⟩
  ext <;> simp [N, L, h, mul_sub]
  obtain ⟨_, ⟨-, η, rfl⟩, e⟩ := (hk _ k.le_succ).le
    ⟨⟨v, ⟨⟩, eq_neg_of_add_eq_zero_right e⟩, by simp⟩
  simpa [N, funext_iff, smul_quot_eq_zero_of_dvd] using h.2 (a • η + θ) (by aesop)
```

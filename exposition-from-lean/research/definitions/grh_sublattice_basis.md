---
type: definition
title: "Chosen adelic basis matrix of a subspace with primitive image"
status: draft
depends_on: []
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sublatticeBasis"
  module: "New.Filling.GramLiouville"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GramLiouville.lean"
  lines: "49-54"
  statement_hash: "4000632df447"
  proof_hash: "043f95b85969"
---

## Statement

**Setting.** $`E`$ is a CM number field that is stably unramified (it contains a primitive $`5040`$-th root of unity). $`P`$ and $`\sigma`$ are finite index sets. $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$, and $`\widehat{\mathcal O}_E\subset\mathbb A_{E,f}`$ is the subring of adeles integral at every finite place. Let $`L\in\mathbb A_{E,f}^{\sigma\times P}`$ and $`H\in\mathbb A_{E,f}^{P\times\sigma}`$ satisfy $`LH=I_\sigma`$, so $`H`$ has a left inverse. Let $`V`$ be an $`E`$-subspace of $`E^\sigma`$, and let $`s=\dim_E V`$.

**Definition.** We write $`B_H(V)`$ for a chosen element, fixed once and for all, of the set of matrices $`m\in\mathbb A_{E,f}^{\sigma\times\{0,\dots,s-1\}}`$ such that both conditions hold.
(1) $`Hm`$ is primitive relative to $`\widehat{\mathcal O}_E`$. That is, $`Hm`$, a $`P\times\{0,\dots,s-1\}`$ matrix over $`\mathbb A_{E,f}`$, has all entries in $`\widehat{\mathcal O}_E`$, and there is an $`\{0,\dots,s-1\}\times P`$ matrix $`L'`$ over $`\mathbb A_{E,f}`$ with all entries in $`\widehat{\mathcal O}_E`$ and $`L'(Hm)=I_s`$.
(2) There exist $`y\in E^{\sigma\times\{0,\dots,s-1\}}`$ and $`a\in\mathrm{GL}_s(\mathbb A_{E,f})`$ such that all three hold: $`y`$ has a left inverse over $`E`$, meaning some matrix $`l`$ over $`E`$ has $`ly=I_s`$; $`\mathrm{im}y=V`$, meaning the column span of $`y`$ in $`E^\sigma`$ is $`V`$; and $`m=\iota(y)\,a`$, where $`\iota(y)`$ is the entrywise embedding of $`y`$ into $`\mathbb A_{E,f}`$.

So the value is a matrix of the form (basis matrix $`y`$ of $`V`$ over $`E`$, embedded adelically) times an invertible adelic matrix $`a`$, with $`HB_H(V)`$ primitive over $`\widehat{\mathcal O}_E`$. The relation $`LH=I_\sigma`$ is not one of the defining conditions. It is used only to show that such a matrix exists, and the choice of $`m`$ is not specified further.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GramLiouville.lean#L49-L54)

```lean
/-- For left invertible H, a chosen matrix m = ya, with y a basis of V over E, a ∈ GL_s(𝔸_f) and
Hm primitive over Ô. -/
@[irreducible] noncomputable def sublatticeBasis (hs : finrank E V = s := by rfl) :
    {m // IsPrimitiveMatrix (Ô E) (H * m) ∧ ∃ᵉ (y : Matrix _ (Fin s) E) (a : GL (Fin s) (𝔸f E)),
  HasLeftInv y ∧ colSpan y = V ∧ m = finAdeleMat y * a.1} :=
  Nonempty.some ((hs ▸ exists_basis_matrix V).elim fun y ⟨i@⟨l, _⟩, e⟩ ↦
  (exists_preimageLattice_eq_colLattice ⟨finAdeleMat l * L, by simp [← L.mul_assoc, *,
  ← Matrix.map_mul]⟩).elim fun a ⟨_, h⟩ ↦ ⟨_, H.mul_assoc _ a.1 ▸ h, y, a, i, e, rfl⟩)
```

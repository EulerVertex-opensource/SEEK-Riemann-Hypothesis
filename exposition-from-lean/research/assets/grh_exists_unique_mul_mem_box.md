---
type: lemma
title: "Unique right multiplication into a coordinate box"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.existsUnique_mul_mem_box"
  module: "Lib.General.NumberTheory.FundamentalDomains"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/FundamentalDomains.lean"
  lines: "42-51"
  statement_hash: "491564060209"
  proof_hash: "c687f414db5e"
---

## Statement

Let $`G`$ be a group, $`I`$ a finite set, and $`V_i`$ an additive group for each $`i\in I`$. Let $`d:I\to\mathbb N`$ and let $`c:G\to\prod_{i\in I}V_i`$ be injective, with $`i`$th coordinate $`c_i`$. Let $`\Gamma\le G`$, and for each $`i\in I`$ let $`L_i\subseteq V_i`$ be an additive submonoid and $`F_i\subseteq V_i`$ a subset. Assume the following.

1. For every $`i\in I`$ and every $`v\in V_i`$, there is a unique $`\ell\in L_i`$ with $`\ell+v\in F_i`$.
2. For every $`i\in I`$ and every $`\ell\in L_i`$, there exists $`\delta\in\Gamma`$ such that $`c_i(\delta)=\ell`$ and $`c_j(\delta)=c_j(1)`$ for every $`j\ne i`$ with $`d(j)\le d(i)`$.
3. For every $`\delta\in\Gamma`$ and every $`i\in I`$, if $`c_j(\delta)=c_j(1)`$ for every $`j`$ with $`d(j)< d(i)`$, then $`c_i(\delta)\in L_i`$ and $`c_i(y\delta)=c_i(\delta)+c_i(y)`$ for every $`y\in G`$.

Then for every $`x\in G`$ there is a unique $`\gamma\in\Gamma`$ such that $`c(x\gamma)\in\prod_{i\in I}F_i`$.

## Proof

For each $`i\in I`$, the identity $`1\in\Gamma`$ satisfies the lower-degree hypothesis of assumption 3. Taking $`\delta=1`$ and $`y=1`$ there gives $`c_i(1)=c_i(1)+c_i(1)`$, so cancellation in $`V_i`$ gives $`c_i(1)=0`$.

Fix $`x\in G`$. Since $`I`$ is finite, list its elements as $`i_1,\ldots,i_m`$ in nondecreasing order of degree, with any order among equal degrees. Start with $`\gamma_0=1`$. Suppose $`\gamma_{k-1}\in\Gamma`$ satisfies $`c_{i_r}(x\gamma_{k-1})\in F_{i_r}`$ for each $`r< k`$. Write $`i=i_k`$ and $`y=x\gamma_{k-1}`$. By assumption 1 choose $`\ell\in L_i`$ with $`\ell+c_i(y)\in F_i`$, and use assumption 2 to choose its lift $`\delta\in\Gamma`$. At every index of degree strictly less than $`d(i)`$, the lift has coordinate equal to that of the identity. Assumption 3 at $`i`$ therefore gives $`c_i(y\delta)=\ell+c_i(y)\in F_i`$.

For any earlier index $`j=i_r`$ with $`r< k`$, we have $`j\ne i`$ and $`d(j)\le d(i)`$. Thus $`c_j(\delta)=c_j(1)=0`$ by assumption 2. Every index $`t`$ with $`d(t)< d(j)`$ also satisfies $`t\ne i`$ and $`d(t)\le d(i)`$, so $`c_t(\delta)=c_t(1)`$. Assumption 3 at $`j`$ gives $`c_j(y\delta)=0+c_j(y)=c_j(y)`$. Hence $`\gamma_k=\gamma_{k-1}\delta\in\Gamma`$ satisfies the membership conditions at all of the first $`k`$ indices, by associativity. After $`m`$ steps, $`\gamma_m`$ has the required property. If $`I`$ is empty, the construction returns $`\gamma_0`$ and the coordinate conditions are vacuous.

For uniqueness, suppose $`\gamma,\eta\in\Gamma`$ both satisfy the box condition. Put $`y=x\gamma`$ and $`\delta=\gamma^{-1}\eta\in\Gamma`$, so $`y\delta=x\eta`$. By strong induction on $`d(i)`$, we show that $`c_i(\delta)=c_i(1)`$ for every $`i\in I`$. Fix $`i`$ and assume the equality holds at every index of strictly smaller degree. By assumption 3, $`c_i(\delta)\in L_i`$ and $`c_i(y\delta)=c_i(\delta)+c_i(y)`$. Both $`c_i(y)`$ and $`c_i(y\delta)`$ belong to $`F_i`$, so $`0\in L_i`$ and $`c_i(\delta)\in L_i`$ are two admissible shifts of $`c_i(y)`$ in assumption 1. Uniqueness of the shift gives $`c_i(\delta)=0=c_i(1)`$. The induction proves $`c(\delta)=c(1)`$ by pointwise equality, which also holds vacuously when $`I`$ is empty. Injectivity gives $`\delta=1`$, and therefore $`\eta=\gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/FundamentalDomains.lean#L42-L51)

```lean
/-- Injective graded coordinates c on G: suppose each γ ∈ Γ vanishing below deg i shifts c_i by
c(γ)_i ∈ L_i, and all of L_i arises with the other coordinates of degree ≤ deg i zero. For
fundamental domains F_i of L_i, each x has a unique γ ∈ Γ with c(xγ) ∈ ∏F_i. -/
lemma Filling.existsUnique_mul_mem_box {G ι} [Group G] [Fintype ι] {V : ι → AddGrpCat} (deg : ι → ℕ)
    (c : G → ∀ i, V i) (inj : c.Injective) (Γ : Subgroup G) (L : ∀ _, AddSubmonoid _) F (hF : ∀ i
  v, ∃! l : L i, l.1 + v ∈ F i) (hL' : ∀ i, ∀ l ∈ L i, ∃ γ : Γ, c γ i = l ∧ ∀ j ≠ i, deg j ≤ deg i →
  c γ j = c 1 j) (hL : ∀ (γ : Γ) i, (∀ j, deg j < deg i → c γ j = c 1 j) → c γ i ∈ L i ∧ ∀ x, c
  (x * γ) i = c γ i + c x i) x : ∃! γ : Γ, c (x * γ) ∈ Set.univ.pi F := have := by simpa using hL 1
  .imp (fun γ h ↦ ⟨h, (mul_left_surjective γ).forall.2 fun δ _ ↦ by simpa using @inj δ 1 (funext
    ((measure deg).2.fix fun i ih ↦ have := @(hF _ (c (x * γ) _)).unique _ _ ⟨_, (hL _ _ ih).1⟩ 0
    by simp_all [← (hL _ _ ih).2, mul_assoc]))⟩) (@coe_univ .. ▸ univ.induction_on_max_value deg
    (by simp) fun a _ _ _ ⟨γ, h⟩ ↦ (hF a (c (x * γ) a)).rec fun l _ ↦ (hL' a _ l.2).imp' (γ * ·)
    fun δ o i _ ↦ by erw [← mul_assoc, (hL ..).2] <;> grind [eq_or_ne i a])
```

---
type: lemma
title: "Subspace membership of a Schwartz–Bruhat function via local coset indicators"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_coset_indicator_2, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSchwartzBruhat.mem_of_cosets"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "151-163"
  statement_hash: "c42e3d67cd40"
  proof_hash: "3b080749a745"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set, let $`S`$ be any set of finite places of $`E`$, and set $`X=\mathbb A_{E,f}^{n}`$ with its finite adelic topology. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`p_S(x)=e_Sx`$, where the idempotent finite adele $`e_S`$ has component $`1`$ at places in $`S`$ and $`0`$ elsewhere. Let $`\Lambda_S`$ be the integral box, the additive subgroup of vectors integral at every place in $`S`$. For $`t\in\mathbb A_{E,f}^{\times}`$ and $`z\in X`$, let $`\mathbf 1_{z+t\Lambda_S}`$ be the complex-valued indicator of $`z+t\Lambda_S`$, with scalar multiplication acting coordinatewise.

Let $`\Psi\colon X\to\mathbb C`$ be locally constant, satisfy $`\Psi(p_S(x))=\Psi(x)`$ for every $`x\in X`$, and admit a compact set $`C\subseteq X`$ containing $`p_S(x)`$ whenever $`\Psi(x)\ne 0`$. Let $`P`$ be a complex vector subspace of the space of all functions $`X\to\mathbb C`$. Suppose that for every $`y\in X`$ with $`\Psi(y)\ne 0`$, there is a neighborhood $`U`$ of $`y`$ in $`X`$ such that for every $`t\in\mathbb A_{E,f}^{\times}`$ and every $`z\in X`$ with $`t\in\widehat{\mathcal O}_E`$, the implication

```math
\bigl(\forall x\in X,\ t^{-1}(x-z)\in \Lambda_S\ \Longrightarrow\ p_S(x)\in U\bigr)
\quad\Longrightarrow\quad \mathbf 1_{z+t\Lambda_S}\in P
```

holds. Then $`\Psi\in P`$.

## Proof

For each $`y\in X`$ with $`\Psi(y)\ne 0`$, choose a neighborhood $`U_y`$ of $`y`$ as in the hypothesis. Define a neighborhood $`V_y`$ of $`y`$ for every $`y\in X`$ by setting $`V_y = U_y \cap \{x\in X \mid \Psi(x)=\Psi(y)\}`$ when $`\Psi(y)\ne 0`$ and $`V_y = \{x\in X \mid \Psi(x)=\Psi(y)\}`$ when $`\Psi(y)=0`$; each $`V_y`$ is indeed a neighborhood of $`y`$ because $`\Psi`$ is locally constant. Equipping the topological additive group $`X`$ with its uniformity, the Lebesgue number lemma applied to the compact set $`C`$ and the family $`\{V_y\}_{y\in C}`$ yields a neighborhood $`W`$ of $`0`$ in $`X`$ such that for every $`a\in C`$ there exists $`y_a\in C`$ with $`a + W \subseteq V_{y_a}`$.

Since $`\widehat{\mathcal O}_E`$ is compact and open in $`\mathbb A_{E,f}`$ and $`n`$ is finite, the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$ is compact and open in $`X`$. By continuity of scalar multiplication $`\mathbb A_{E,f}\times X \to X`$ and compactness of $`\widehat{\mathcal O}_E^{\,n}`$, there is a neighborhood $`W_0`$ of $`0`$ in $`\mathbb A_{E,f}`$ such that $`W_0\cdot \widehat{\mathcal O}_E^{\,n} \subseteq W`$. Choosing a nonzero natural number $`N\in W_0`$ (for example, a sufficiently high power of the product of the rational primes below the finitely many places defining a basic neighborhood inside $`W_0\cap \widehat{\mathcal O}_E`$) gives $`N\widehat{\mathcal O}_E^{\,n} \subseteq W`$. Because $`N\ne 0`$ in $`E`$, its diagonal image $`t = N`$ is a finite idele lying in $`\mathbb A_{E,f}^{\times} \cap \widehat{\mathcal O}_E`$.

Note that $`\Lambda_S = p_S^{-1}(\widehat{\mathcal O}_E^{\,n})`$, since $`e_S`$ has component $`1`$ on $`S`$ and $`0`$ off $`S`$. Now let $`q\in X`$ satisfy $`\Psi(q)\ne 0`$. Then $`p_S(q)\in C`$, so there is $`y = y_{p_S(q)}\in C`$ with $`p_S(q) + W \subseteq V_y`$. Since $`0\in W`$, we have $`p_S(q)\in V_y`$, which gives $`\Psi(y) = \Psi(p_S(q)) = \Psi(q)\ne 0`$; in particular $`V_y = U_y \cap \{x\in X \mid \Psi(x)=\Psi(y)\}`$. For any $`x\in X`$ with $`t^{-1}(x-q)\in \Lambda_S`$, we have $`p_S(t^{-1}(x-q))\in \widehat{\mathcal O}_E^{\,n}`$, and hence
```math
p_S(x) - p_S(q) = e_S(x-q) = N\,e_S\bigl(t^{-1}(x-q)\bigr) = N\,p_S\bigl(t^{-1}(x-q)\bigr) \in N\widehat{\mathcal O}_E^{\,n} \subseteq W.
```
Thus $`p_S(x)\in p_S(q) + W \subseteq V_y`$. From this we draw two conclusions for every $`q\in X`$ with $`\Psi(q)\ne 0`$: first, $`p_S(x)\in U_y`$ whenever $`t^{-1}(x-q)\in \Lambda_S`$, so $`\mathbf 1_{q+t\Lambda_S}\in P`$ by the hypothesis applied to $`y`$, $`t`$, and $`q`$; second, $`\Psi(x) = \Psi(p_S(x)) = \Psi(y) = \Psi(q)`$ whenever $`t^{-1}(x-q)\in \Lambda_S`$.

It remains to express $`\Psi`$ as a finite linear combination of such coset indicators. The integral box $`\Lambda_S = p_S^{-1}(\widehat{\mathcal O}_E^{\,n})`$ is an open additive subgroup of $`X`$ because $`\widehat{\mathcal O}_E^{\,n}`$ is open and $`p_S`$ is continuous. Consequently $`H = t\Lambda_S = \{x\in X \mid t^{-1}x\in \Lambda_S\}`$, being the preimage of $`\Lambda_S`$ under the continuous additive map $`x\mapsto t^{-1}x`$, is also an open additive subgroup of $`X`$. Therefore the quotient group $`X/H`$ with the quotient topology is discrete, and the quotient map $`\pi\colon X\to X/H`$ is continuous. Since $`C`$ is compact, $`\pi(C)`$ is a compact subset of the discrete space $`X/H`$, hence finite.

Choose a representative $`r(c)\in X`$ for each coset $`c\in X/H`$, so $`\pi(r(c))=c`$, and put
```math
B = \{c\in X/H \mid \Psi(r(c))\ne 0\}, \qquad A = \{r(c) \mid c\in B\}.
```
If $`c\in B`$ and $`q=r(c)`$, then $`\Psi(q)\ne 0`$, so $`p_S(q)\in C`$. Moreover, because $`e_S^2 = e_S`$,
```math
p_S\bigl(t^{-1}(p_S(q) - q)\bigr) = t^{-1}(e_S^2 q - e_S q) = 0 \in \widehat{\mathcal O}_E^{\,n},
```
so $`t^{-1}(p_S(q) - q)\in \Lambda_S`$, meaning $`p_S(q) - q \in H`$ and hence $`c = \pi(q) = \pi(p_S(q)) \in \pi(C)`$. Thus $`B\subseteq \pi(C)`$ is finite, so $`A`$ is finite and $`\Psi(q)\ne 0`$ for every $`q\in A`$.

We claim that
```math
\Psi = \sum_{q\in A} \Psi(q)\,\mathbf 1_{q+t\Lambda_S}.
```
Fix $`x\in X`$, set $`c=\pi(x)`$, and write $`q_0 = r(c)`$, so that $`x - q_0 \in H = t\Lambda_S`$ and thus $`t^{-1}(x - q_0)\in \Lambda_S`$ and $`t^{-1}(q_0 - x)\in \Lambda_S`$. Because the elements of $`A`$ represent distinct cosets in $`X/H`$, a point $`q\in A`$ satisfies $`x\in q+t\Lambda_S`$ if and only if $`q = q_0`$, which occurs precisely when $`c\in B`$. If $`\Psi(q_0)\ne 0`$, then $`q_0\in A`$, so the right-hand side evaluated at $`x`$ equals $`\Psi(q_0)`$, which agrees with $`\Psi(x)`$ by the constancy property established above for $`q_0`$. If $`\Psi(q_0)=0`$, then $`c\notin B`$, so the right-hand side at $`x`$ vanishes; we must also have $`\Psi(x)=0`$, for if $`\Psi(x)\ne 0`$, then the constancy property applied to $`x`$ would give $`\Psi(q_0) = \Psi(x) \ne 0`$, a contradiction.

Finally, each $`q\in A`$ satisfies $`\Psi(q)\ne 0`$ and hence $`\mathbf 1_{q+t\Lambda_S}\in P`$. Because $`A`$ is finite and $`P`$ is a complex vector subspace, $`\Psi = \sum_{q\in A} \Psi(q)\,\mathbf 1_{q+t\Lambda_S}`$ belongs to $`P`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L151-L163)

```lean
/-- A Schwartz–Bruhat function Ψ above S lies in a subspace P if each y with Ψ(y) ≠ 0 has a
neighbourhood U such that P contains every coset function for (t, z), t an integral idele,
whose coset has S-parts in U. -/
lemma mem_of_cosets (P : Submodule ℂ _) (h : ∀ y, Ψ y ≠ 0 → ∃ U ∈ nhds y, ∀ t z, t.1 ∈ Ô E → (∀ x,
  t⁻¹.1 • (x - z) ∈ integralBox n S → idem S • x ∈ U) → cosetIndicator S t z ∈ P) : Ψ ∈ P := by
  have ⟨_, c, o⟩ := hΨ.3
  choose _ hU h using h
  let := IsTopologicalAddGroup.rightUniformSpace
  choose! _ w y H using lebesgue_number_lemma_nhds c fun y _ ↦
    inter_mem (iInter_mem.2 (hU y)) (hΨ.2.eventually_eq y)
  have ⟨_, hN, L⟩ := exists_natCast_smul_mem_of_isCompact E isCompact_stdLattice (mem_comap'.1 w)
  have ⟨t, ht⟩ := isUnit_natCast_finAdele (E := E) hN
  have k q h x (b : t⁻¹.1 • (x - q) ∈ integralBox _ S) := @H _ (o q h)
    (idem S • x) (L _ b (by simp [← ht, mul_left_comm t.1, sub_eq_add_neg]))
  refine' (hΨ.eq_sum_cosetIndicator t _).elim fun _ e ↦ e.2 ▸ sum_smul_mem _ _ fun q _ ↦
    h (y (idem S • q)) .. <;> grind [natCast_mem, mem_iInter, UniformSpace.mem_ball_self]
```

---
type: lemma
title: "A trace identity yields a common eigenvector with prescribed eigenvalues"
status: draft
source:
  kind: note
depends_on: [grh_exists_eigenvector_of_commute]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eigenvector_of_trace_identity"
  module: "Lib.General.LinearAlgebra.SmoothMatrices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/SmoothMatrices.lean"
  lines: "24-62"
  statement_hash: "e64fd6706e10"
  proof_hash: "f3f5fbe497f5"
---

## Statement

Let $`V,V'`$ be complex vector spaces and $`I,I'`$ be index sets. Suppose $`V'`$ is finite-dimensional, and let $`p\subseteq V`$ be a finite-dimensional subspace. Let $`J`$ be an arbitrary index set and let $`(B_a)_{a\in J}`$ be endomorphisms of $`V`$ that preserve $`p`$. Write $`A_a=B_a|_p`$. Let $`(A'_a)_{a\in I'}`$ be endomorphisms of $`V'`$, and fix maps $`k\colon I\to J`$ and $`j\colon I\to I'`$, indices $`b\in J`$ and $`i\in I'`$, a function $`\theta\colon I\to\mathbb C`$, and $`s\in\mathrm{End}_{\mathbb C}(V')`$.

Suppose the $`A_a`$ commute pairwise and the $`A'_a`$ commute pairwise. For an endomorphism $`T`$, write $`G_\lambda(T)=\bigcup_{m\ge 1}\ker((T-\lambda\mathrm{id})^m)`$ for its generalized $`\lambda`$-eigenspace. Set

```math
E=p\cap\bigcap_{a\in I}G_{\theta(a)}(B_{k(a)}),
```

where an empty intersection of subspaces of $`V`$ is $`V`$. Assume that whenever $`B_b(E)\subseteq E`$, the restriction to $`E`$ satisfies $`\mathrm{tr}_E(B_b|_E)\ne 0`$.

Let $`c\in\mathbb C`$ be nonzero, and let $`Q\subseteq\mathrm{End}_{\mathbb C}(p)\times\mathrm{End}_{\mathbb C}(V')`$ contain $`(A_b,A'_i)`$. Suppose that for every $`(t_1,t_2)\in Q`$,

```math
\mathrm{tr}_{V'}(t_2s)=c\mathrm{tr}_p(t_1),
\qquad
(A_{k(a)}t_1,A'_{j(a)}t_2)\in Q\quad\text{for every }a\in I.
```

Then there exist $`\Theta\colon I'\to\mathbb C`$ and $`v,w\in V'`$ such that for all $`\alpha,\beta\in I'`$, the equality $`sA'_\alpha=A'_\beta s`$ implies $`\Theta(\alpha)=\Theta(\beta)`$, and such that $`\Theta\circ j=\theta`$, $`v=A'_iw`$, $`v\ne 0`$, and $`A'_av=\Theta(a)v`$ for every $`a\in I'`$.

## Proof

Every power of $`B_{k(a)}-\theta(a)\mathrm{id}_V`$ restricts on $`p`$ to the corresponding power of $`A_{k(a)}-\theta(a)\mathrm{id}_p`$. Thus, as a subspace of $`p`$, $`E`$ is the intersection of the $`G_{\theta(a)}(A_{k(a)})`$. Every endomorphism of $`p`$ commuting with all the $`A_a`$ preserves this intersection, since it preserves the kernel of every such power. In particular, $`A_b`$ preserves $`E`$, and the trace hypothesis gives $`\mathrm{tr}_E(A_b|_E)\ne 0`$.

In the product algebra $`\mathcal A=\mathrm{End}_{\mathbb C}(p)\times\mathrm{End}_{\mathbb C}(V')`$, let $`S`$ be the subspace of pairs $`(x,y)`$ with $`x`$ commuting with every $`A_a`$, $`y`$ commuting with every $`A'_a`$, and

```math
\mathrm{tr}_{V'}(yt_2s)=c\mathrm{tr}_p(xt_1)
```

for every $`(t_1,t_2)\in Q`$ for which $`t_2`$ commutes with every $`A'_a`$. The commutation and trace conditions are linear in $`(x,y)`$, so they define a subspace. The identity pair belongs to $`S`$ by the trace identity on $`Q`$. Define the linear functional $`F`$ on $`S`$ by $`F(x,y)=\mathrm{tr}_E((xA_b)|_E)`$. This restriction is defined because $`x`$ and $`A_b`$ preserve $`E`$. The functional takes the nonzero value $`\mathrm{tr}_E(A_b|_E)`$ on the identity pair, so its kernel is a proper subspace of $`S`$.

Consider the endomorphisms of $`\mathcal A`$ given by left multiplication by $`(A_{k(a)},A'_{j(a)})`$ for $`a\in I`$ and by $`(0,A'_\alpha-A'_\beta)`$ for ordered pairs $`(\alpha,\beta)`$ with $`sA'_\alpha=A'_\beta s`$. These multipliers commute pairwise by the commutativity assumptions in the two factors. Each takes $`S`$ into $`S`$. To see this for a multiplier of the first kind, take $`(x,y)\in S`$ and a pair $`(t_1,t_2)\in Q`$ with $`t_2`$ commuting with every $`A'_a`$. The pair $`(A_{k(a)}t_1,A'_{j(a)}t_2)`$ lies in $`Q`$ and its second component still commutes with every $`A'_a`$. Applying the defining trace identity of $`S`$ to that pair gives

```math
\mathrm{tr}_{V'}(A'_{j(a)}yt_2s)
=\mathrm{tr}_{V'}(yA'_{j(a)}t_2s)
=c\mathrm{tr}_p(xA_{k(a)}t_1)
=c\mathrm{tr}_p(A_{k(a)}xt_1).
```

For a multiplier of the second kind, cyclicity of trace, the intertwining equality, and commutation with $`y`$ and $`t_2`$ give

```math
\mathrm{tr}_{V'}(A'_\alpha yt_2s)
=\mathrm{tr}_{V'}(yt_2sA'_\alpha)
=\mathrm{tr}_{V'}(yt_2A'_\beta s)
=\mathrm{tr}_{V'}(A'_\beta yt_2s).
```

The trace condition therefore holds for $`\bigl(0,(A'_\alpha-A'_\beta)y\bigr)`$. The component commutation conditions are preserved in both cases because the multiplier components commute with their respective families.

The [existence of a common eigenvector with a joint generalized eigenspace outside a prescribed subspace](grh_exists_eigenvector_of_commute.md) gives, for a commuting family preserving a finite-dimensional subspace and for any proper subspace of that invariant subspace, a joint generalized eigenspace meeting its complement. It also gives a nonzero common eigenvector in the invariant subspace with the same eigenvalue function. Apply the generalized-eigenspace conclusion to these left multiplications on $`S`$ and the proper subspace $`\ker F`$. We obtain $`(x,y)\in S`$ with $`F(x,y)\ne 0`$. Write $`\chi_a`$ and $`\chi_{\alpha,\beta}`$ for the generalized eigenvalues corresponding to the two kinds of multipliers. For each index there is a positive exponent giving the generalized-eigenvector equation. In particular, for each $`a\in I`$ there is $`m_a\ge 1`$ with

```math
\begin{aligned}
(A_{k(a)}-\chi_a\mathrm{id}_p)^{m_a}x&=0,\\
(A'_{j(a)}-\chi_a\mathrm{id}_{V'})^{m_a}y&=0.
\end{aligned}
```

For each ordered pair satisfying the intertwining equality, there is $`m_{\alpha,\beta}\ge 1`$ with

```math
\begin{aligned}
(-\chi_{\alpha,\beta})^{m_{\alpha,\beta}}x&=0,\\
(A'_\alpha-A'_\beta-\chi_{\alpha,\beta}\mathrm{id}_{V'})^{m_{\alpha,\beta}}y&=0.
\end{aligned}
```

These formulas follow because subtracting a scalar times the identity from a left multiplication is left multiplication by the multiplier minus that scalar times the identity pair.

Since $`F(x,y)\ne 0`$, there is $`u\in E`$ with $`z=xA_bu\ne 0`$. Both factors preserve $`E`$, so $`z\in E`$. For each $`a`$, the first equation for $`m_a`$ puts $`z`$ in $`G_{\chi_a}(A_{k(a)})`$, while $`z\in E`$ puts it in $`G_{\theta(a)}(A_{k(a)})`$. If those eigenvalues differed, the powers of the two distinct linear factors annihilating $`z`$ would be relatively prime. Evaluating a Bézout identity for those powers at $`A_{k(a)}`$ would give $`z=0`$. Hence $`\chi_a=\theta(a)`$ for all $`a`$. Also $`x\ne 0`$, so the first equation for $`m_{\alpha,\beta}`$ gives $`\chi_{\alpha,\beta}=0`$ for every ordered pair in the second family.

The equations for $`x`$ with $`\chi_a=\theta(a)`$ now imply $`\mathrm{im}x\subseteq E`$. The map $`xA_b`$ has image in $`E`$, so $`\mathrm{tr}_p(xA_b)=F(x,y)`$. Indeed, in a basis of $`p`$ extending a basis of $`E`$, the diagonal block on $`E`$ represents the restriction and the remaining diagonal block is zero. Using $`(A_b,A'_i)\in Q`$ in the defining trace identity for $`(x,y)\in S`$ gives

```math
\mathrm{tr}_{V'}(yA'_is)=c\mathrm{tr}_p(xA_b)=cF(x,y)\ne 0.
```

Here the identity applies because $`A'_i`$ commutes with every $`A'_a`$. Consequently $`R=\mathrm{im}(yA'_i)`$ is nonzero. It is invariant under every $`A'_a`$ because both $`y`$ and $`A'_i`$ commute with every $`A'_a`$. Apply the common-eigenvector conclusion of [the same result](grh_exists_eigenvector_of_commute.md) on $`R`$, with the zero subspace as the proper subspace. It gives $`\Theta\colon I'\to\mathbb C`$ and $`v\in R`$ with $`v\ne 0`$ and $`A'_av=\Theta(a)v`$ for all $`a`$. Choose $`u'\in V'`$ with $`v=yA'_iu'`$. Commutation of $`y`$ and $`A'_i`$ gives $`v=A'_iw`$ for $`w=yu'`$.

Since $`v`$ is in the image of $`y`$, the second component equations above annihilate $`v`$ at the specified exponents. Its common eigenvector equations therefore give

```math
\begin{aligned}
(\Theta(j(a))-\theta(a))^{m_a}v&=0 &&(a\in I),\\
(\Theta(\alpha)-\Theta(\beta))^{m_{\alpha,\beta}}v&=0 &&(sA'_\alpha=A'_\beta s).
\end{aligned}
```

The exponents are positive and $`v\ne0`$, so the scalar differences vanish. This gives $`\Theta\circ j=\theta`$ and the required intertwining condition on $`\Theta`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/SmoothMatrices.lean#L24-L62)

```lean
/-- For commuting families A, A', b commuting with A of nonzero trace on the generalised
θ-eigenspace, and tr(A'_{j(w)} A'_i s) = c tr(A_w b) for all words w, c ≠ 0: A' has an
eigenvector in the image of A'_i with s-invariant eigenvalues extending θ. -/
lemma exists_eigenvector_of_trace_identity {J} {B : J → End ℂ V} (st : ∀ a, ∀ v ∈ p,
  B a v ∈ p) {A} (eA : (fun a ↦
  (B a).restrict (st a)) = A) {A' : I' → End ℂ V'} (k : I → J) j b i θ {s} (hA : ∀ a b, Commute (A
  a) (A b)) (hA' : ∀ a b, Commute (A' a) (A' b)) (pos : ∀ h, trace ℂ ↥(p ⊓ ⨅ a, maxGenEigenspace (B
  (k a)) (θ a)) (restrict (B b) h) ≠ 0) {c} (hc : c ≠ 0) (Q : Set _) (q₀ : (A b, A' i) ∈ Q) (q : ∀ t
  ∈ Q, trace ℂ _ (t.2 * s) = c * trace ℂ p t.1 ∧ ∀ a, (A (k a), A' (j a)) * t ∈ Q) : ∃ Θ v w, (∀ a
  b, s * A' a = A' b * s → Θ a = Θ b) ∧ Θ ∘ j = θ ∧ v = A' i w ∧ v ≠ 0 ∧ ∀ a, A' a v = Θ a • v := by
  have hU {g} (hg : ∀ b, Commute g (A b)) {v} (hv : v ∈ _) a :=
    mapsTo_maxGenEigenspace_of_comm ((hg _).mul_left (hA b (k a))).symm (θ a) ((mem_iInf _).1 hv a)
  let S : Submodule ℂ _ := by
    use! {(x, y) | (∀ a, Commute x (A a)) ∧ (∀ a, Commute y (A' a))
      ∧ ∀ t ∈ Q, (∀ a, Commute t.2 (A' a)) → trace ℂ _ (y * t.2 * s) = c * trace ℂ _ (x * t.1)}
      <;> simp_all [add_mul, mul_add, Commute.smul_left, mul_left_comm, -Prod.forall]
  obtain ⟨χ, ⟨⟨⟨x, y⟩, h1, h2, h4⟩, ⟨_, h5⟩, h6⟩, -⟩ := by simpa only [Classical.skolem, mem_iInf,
    genEigenspace_restrict, IsConcreteLE.not_le_iff_exists, mem_comap, mem_maxGenEigenspace,
    ← map_smul, ← map_sub, ← (map_one (Algebra.lmul ..)), ← map_pow] using
      (exists_eigenvector_of_commute
    (S := S) (Algebra.lmul ℂ _ <| Sum.elim (fun a ↦ (A (k a), A' (j a))) (fun b :
    Σ' a b, s * A' a = A' b * s ↦ (0, A' b.1 - A' b.2.1)) ·) (by
    rintro (a | a) x ⟨h1, h2, h4⟩ <;> simp [S, *, sub_mul] <;> intro _ _ e m
    simpa [*, ← mul_assoc, (h1 _).eq, (h2 _).eq] using h4 _ ((q _ e).2 a)
    simp [mul_assoc, (A' _).trace_mul_comm, (m _).left_comm, (h2 _).left_comm, a.2.2])
    (by simp [Commute.left_comm, *, Prod.ext_iff, sub_mul, mul_sub]) (U :=
    (trace .. ∘ₗ ⟨⟨(restrict _ fun _ ↦ (mem_iInf _).2 ∘ hU ·.2.1), by tauto⟩, by tauto⟩).ker)
    (by subst eA; exact ((inf_iInf_maxGenEigenspace_of_forall_mapsTo _ _ (st <| k ·) ▸ pos)
    (by simpa +contextual [*] using! @hU 1) <| (trace_conj' _ (equivSubtypeMap ..)).trans <|
    eq_top_iff'.1 · ⟨1, by simp_all [S, -Prod.forall]⟩)))
  have E a v := mem_genEigenspace_top.2 ⟨_, congr($(h5 a).1 v)⟩
  obtain rfl : χ = Sum.elim θ 0 := funext fun a ↦ by_contra fun m ↦ h6 (ker_le_ker_comp _ _ (ext
    fun v ↦ Subtype.ext ((disjoint_genEigenspace _ m ..).le_bot ⟨E a _,
      a.rec (hU h1 v.2) fun _ ↦ by simpa using ⟨1, rfl⟩⟩)))
  choose Θ _ v n hΘ using by simpa using (exists_eigenvector_of_commute A' (by simpa using fun a ↦
    (⟨_, congr($((h2 a).mul_left (hA' ..)) ·)⟩)) (fun _ _ _ _ ↦ congr($(hA' ..) _))
    (mt (comap_subtype_eq_top.trans (y * A' i).range_le_bot_iff).1 fun _ ↦ h6 (.trans
    (trace_restrict_eq_of_forall_mem _ _ (by aesop)) (by simpa [*] using h4 _ q₀))))
  have r a {z} h := @by_contra (z = _) (n <| disjoint_genEigenspace _ · 1 _ |>.le_bot
    ⟨h, mem_genEigenspace_nat.2 congr($(h5 a).2 _)⟩)
  refine ⟨Θ, _, _, fun a b e ↦ sub_eq_zero.1 (r (.inr ⟨a, b, e⟩) ?_), funext fun a ↦
    r (.inl a) ?_, congr($(h2 i) v), n, hΘ⟩ <;> simp [*, sub_smul]
```

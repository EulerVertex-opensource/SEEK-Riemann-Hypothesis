---
type: lemma
title: "Diagonal Gram form and sign normalization in an eigenbasis of an elliptic similitude"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_elliptic_similitude, grh_numbered_roots]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eigenbasis_diag_form"
  module: "Lib.LocalGL.TraceFormula.ChangingSigns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/ChangingSigns.lean"
  lines: "80-96"
  statement_hash: "a872e2907327"
  proof_hash: "7d85bd657b66"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`I`$ be a finite index set, $`y\in\mathrm{GL}_I(E)`$, $`\beta\in M_I(E)`$, and $`\nu\in\mathbb Q`$. Write $`P=\mathrm{charpoly}(y)`$ and let $`*`$ denote conjugate transpose, using CM conjugation over $`E`$ and complex conjugation over $`\mathbb C`$. Assume that $`P`$ is irreducible, that $`\nu\ne 0`$, and that $`y^*\beta y=\nu\beta`$. Assume also that for every infinite place $`v`$ and every root $`r\in\mathbb C`$ of the coefficientwise image $`\Phi_v(P)`$, one has $`r\overline r=\nu`$. Together these say that $`y`$ [is an elliptic similitude](../definitions/grh_is_elliptic_similitude.md) of $`\beta`$ with multiplier $`\nu`$.

For each infinite place $`w`$ and each permutation $`\sigma`$ of $`I`$, set $`x_i=\alpha_{\Phi_w,P}(\sigma(i))`$, using the [chosen numbering](../definitions/grh_numbered_roots.md) $`\alpha_{\Phi_w,P}`$ of the roots of $`\Phi_w(P)`$. Put $`g=\Phi_w(y)`$ and $`B=\Phi_w(\beta)`$, with the embedding applied entrywise. Then there exist $`k\in\mathrm{GL}_I(\mathbb C)`$ and $`d:I\to\mathbb C`$ such that

```math
k^*Bk=\mathrm{diag}(d).
```

For every $`q\in\mathbb C[X]`$, with $`q(g)`$ denoting matrix polynomial evaluation,

```math
Bq(g)\text{ is positive definite}\quad\Longleftrightarrow\quad 0< d_iq(x_i)\text{ for every }i\in I.
```

For every $`t:I\to\mathbb Z^\times=\{-1,1\}`$ satisfying $`0< d_it_i`$ for every $`i\in I`$, there exists $`k'\in\mathrm{GL}_I(\mathbb C)`$ such that

```math
k'^*Bk'=\mathrm{diag}(t),\qquad k'^{-1}gk'=\mathrm{diag}(x).
```

The signs in these formulas are viewed in $`\mathbb C`$. Each inequality $`0< z`$ for $`z\in\mathbb C`$ means that $`z`$ is real and strictly positive.

## Proof

Fix $`w`$ and $`\sigma`$. Since $`E`$ has characteristic zero, the irreducible polynomial $`P`$ is separable. Since the chosen numbering lists the complex roots of a separable polynomial, the $`x_i`$ enumerate the roots of $`\Phi_w(P)`$, and they are distinct because $`\alpha_{\Phi_w,P}`$ is injective and $`\sigma`$ is a permutation. By the numbered roots of the characteristic polynomial after base change, each $`x_i`$ is a root of the characteristic polynomial of $`g`$. Thus diagonalization from distinct roots of the characteristic polynomial provides $`k\in\mathrm{GL}_I(\mathbb C)`$ with $`gk=kD`$, where $`D=\mathrm{diag}(x)`$.

The embedding $`\Phi_w`$ intertwines CM conjugation and complex conjugation. Indeed, the fixed field of CM conjugation is totally real, so $`\Phi_w`$ and its complex conjugate agree on that fixed field. They are distinct because $`E`$ is totally imaginary. The extension over the fixed field is quadratic, so the other embedding extending that restriction is $`\Phi_w`$ composed with CM conjugation. Applying $`\Phi_w`$ to the similitude identity therefore gives $`g^*Bg=\nu B`$, since entrywise ring homomorphisms commute with the congruence $`z^*Bz`$.

Put $`H=k^*Bk`$. The relation $`gk=kD`$ gives

```math
D^*HD=(kD)^*B(kD)=(gk)^*B(gk)=\nu H.
```

The $`(i,j)`$ entry satisfies $`(\overline{x_i}x_j-\nu)H_{ij}=0`$. The root hypothesis gives $`\overline{x_i}x_i=\nu\ne0`$, so $`\overline{x_i}\ne0`$. If $`i\ne j`$, then $`x_j\ne x_i`$ and hence $`\overline{x_i}x_j-\nu=\overline{x_i}(x_j-x_i)\ne0`$. Thus $`H_{ij}=0`$ for every $`i\ne j`$. With $`d_i=H_{ii}`$, this gives $`H=\mathrm{diag}(d)`$.

Let $`q\in\mathbb C[X]`$. Since polynomial evaluation preserves matrix intertwining, the equality $`gk=kD`$ implies $`q(g)k=kq(D)`$. This follows by induction on powers and then by taking the linear combination specified by $`q`$. Since $`D`$ is diagonal, $`q(D)`$ has diagonal entries $`q(x_i)`$. Therefore

```math
k^*Bq(g)k=Hq(D)=\mathrm{diag}\bigl((d_iq(x_i))_{i\in I}\bigr).
```

Congruence by $`k`$ preserves positive definiteness in both directions. Hermiticity is preserved in both directions by taking conjugate transposes and using the inverse of $`k`$. The quadratic form of $`k^*Bq(g)k`$ at a vector $`v`$ is the quadratic form of $`Bq(g)`$ at $`kv`$, and $`k`$ bijects the nonzero vectors. For a positive definite diagonal matrix, evaluating its quadratic form at each coordinate vector shows that every diagonal entry is strictly positive. Conversely, if every diagonal entry $`a_i`$ is real and strictly positive, the matrix is Hermitian and its quadratic form $`\sum_{i\in I}a_i|v_i|^2`$ is strictly positive on every nonzero vector. This proves the stated equivalence.

Finally, let $`t`$ satisfy the sign condition. For each $`i`$, let $`c_i`$ be the positive real square root of $`d_it_i`$. Then $`s_i=t_i/c_i`$ is nonzero, and $`S=\mathrm{diag}(s)`$ is invertible. The identity $`t_i^2=1`$ gives

```math
\overline{s_i}d_is_i=\frac{d_i}{c_i^2}=\frac{d_i}{d_it_i}=t_i.
```

Consequently $`S^*HS=\mathrm{diag}(t)`$. Taking $`k'=kS`$ gives $`k'^*Bk'=\mathrm{diag}(t)`$. Since $`S`$ and $`D`$ are diagonal, they commute, so $`k'^{-1}gk'=S^{-1}DS=D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/ChangingSigns.lean#L80-L96)

```lean
/-- Under `IsEllipticSimilitude`, at w, with roots x_i in any order: kᴴβk = diag d for some k; βq(y)
is positive definite iff all d_i q(x_i) > 0; signs t with d_i t_i > 0 give k' with k'ᴴβk' =
diag t, k'⁻¹yk' = diag x. -/
lemma exists_eigenbasis_diag_form {ν β} (h : IsEllipticSimilitude ν y β) w (σ :
  Perm n) : let x i := numberedRoots (Φ w) y.1.charpoly (σ i)
  let g := y.1.map (Φ w); let B := β.map (Φ w); ∃ (k : GL n ℂ) (d : n → ℂ), k.1ᴴ * B * k
  = diagonal d ∧ (∀ q, (B * aeval g q).PosDef ↔ ∀ i, 0 < d i * q.eval (x i)) ∧ ∀ t : n → ℤˣ, (∀ i,
      0 < d i * t i) → ∃ k : GL n ℂ, k.1ᴴ * B * k = signMatrix t ∧ k⁻¹.1 * g * k = diagonal x := by
  intro x g B
  have ⟨k, (a : _ * diagonalAlgHom ℂ x = g * _)⟩ := isConj_diagonal_of_isRoot_charpoly (x :=
    σ.toEmbedding.trans _) (isRoot_numberedRoots h.1.separable _ <| σ ·)
  refine ⟨k, .imp (fun d b ↦ ⟨b, fun q ↦ ?_, fun t ht ↦ ?_⟩) ⟨_, .symm (IsDiag.diagonal_diag fun i
    j ↦ by grind [map_eq_zero, σ.injective, by simpa [roots_eq_map_numberedRoots h.1.separable]
    using h.2, by simpa [↓gram_mul, B, g, ← map_conjTranspose_mul_mul, h.2, -mul_assoc]
    using congr(($aᴴ * B * $a) i j)])⟩⟩
  erw [← k.isUnit.posDef_star_left_conjugate_iff, ← mul_assoc, mul_assoc, ← aeval_semiconj a,
    aeval_algHom_apply, ← mul_assoc, b]; simp
  choose c hc using (CStarAlgebra.nonneg_iff_eq_star_mul_self.1 <| ht · |>.le)
  use k * diagGL fun i ↦ .mk0 (t i / c i) ?_, gram_mul_of_gram_eq b ?_ <;>
    simp_all [signMatrix, ← mul_assoc g, ← a, ← map_inv] <;> grind
```

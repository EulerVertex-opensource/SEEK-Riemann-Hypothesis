---
type: lemma
title: "Weighted trace formula for right-invariant equivariant functions"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "trace_eq_weighted_sum"
  module: "Lib.Shimura.TraceFormula.TraceFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/TraceFormula/TraceFormula.lean"
  lines: "15-35"
  statement_hash: "b7874b3e6697"
  proof_hash: "cb67e24f6ecd"
---

## Statement

Let $`G`$ and $`\Gamma`$ be groups, let $`e\colon\Gamma\to G`$ be a group homomorphism, and let $`K\le G`$. Let $`A`$ be a field, let $`W`$ be a finite-dimensional $`A`$-vector space, let $`M`$ be an $`A`$-vector space, and let $`I`$ be a finite set. Fix a representation $`\rho\colon\Gamma\to\mathrm{GL}_A(W)`$, linear endomorphisms $`s`$ of $`W`$ and $`T`$ of $`M`$, a subset $`D\subseteq G`$, and an element $`a\in A[G]`$. Write $`a=\sum_{x\in G}a_x[x]`$ with finitely many nonzero coefficients. For $`y\in G`$, write $`\pi_{K*}(a)(yK)=\sum_{x\in yK}a_x`$, summing over the support of $`a`$, for the coset coefficient of $`a`$.

Let $`r\colon I\to G`$, $`w\colon I\to A`$, and $`\iota\colon M\to (G\to W)`$ be given, with $`\iota`$ linear. Assume its range is exactly the space of functions $`F\colon G\to W`$ satisfying $`F(e(\gamma)g)=\rho(\gamma)F(g)`$ for all $`\gamma\in\Gamma`$ and $`g\in G`$, $`F(g)=0`$ for all $`g\in D`$, and $`F(gk)=F(g)`$ for all $`g\in G`$ and $`k\in K`$.

Let $`\sigma\colon G\to G`$ be a group automorphism, and let $`S(i,g)`$ be a finite subset of $`\Gamma`$ for every $`i\in I`$ and $`g\in G`$. Assume that for every $`i,g,\gamma`$,

```math
\gamma\in S(i,g)\quad\Longleftrightarrow\quad g^{-1}e(\gamma)r(i)\in K.
```

Assume that for every $`g\notin D`$, $`\sum_{i\in I}w(i)|S(i,g)|=1`$ in $`A`$, with each cardinality mapped to $`A`$, and that for every $`g\in D`$ and $`i\in I`$, $`S(i,g)=\varnothing`$. Assume that for every $`\psi\in M`$ and $`g\in G`$,

```math
(\iota(T\psi))(g)=\sum_{x\in\mathrm{supp}(a)}a_x\,s\bigl((\iota\psi)(\sigma^{-1}(gx))\bigr).
```

Finally, assume $`\sigma^{-1}(K)=K`$ and that $`\iota`$ is injective. Then $`M`$ is finite-dimensional and

```math
\mathrm{tr}_M(T)=\sum_{i\in I}w(i)\sum_{\gamma\in\Gamma}^{\mathrm{fin}}\pi_{K*}(a)\bigl((r(i)^{-1}\sigma(e(\gamma))\sigma(r(i)))K\bigr)\,\mathrm{tr}_W(s\circ\rho(\gamma)).
```

The inner sum $`\sum^{\mathrm{fin}}`$ is the sum of a finitely supported family, with the convention that it is zero for an infinitely supported family. Here each inner family has finite support.

## Proof

For $`i\in I`$ and $`v\in W`$, define $`P_i(v)\colon G\to W`$ by

```math
P_i(v)(g)=\sum_{\gamma\in S(i,g)}\rho(\gamma)v.
```

For $`\delta\in\Gamma`$, the membership condition and the homomorphism law for $`e`$ give $`\gamma\in S(i,e(\delta)g)`$ if and only if $`\delta^{-1}\gamma\in S(i,g)`$. Reindexing by $`\gamma=\delta\eta`$ and using $`\rho(\delta\eta)=\rho(\delta)\rho(\eta)`$ gives $`P_i(v)(e(\delta)g)=\rho(\delta)P_i(v)(g)`$. For $`k\in K`$, membership of $`k^{-1}g^{-1}e(\gamma)r(i)`$ in $`K`$ is equivalent to membership of $`g^{-1}e(\gamma)r(i)`$ in $`K`$, so $`S(i,gk)=S(i,g)`$ and $`P_i(v)`$ is right $`K`$-invariant. For $`g\in D`$ the defining sum is empty and has value zero. Thus $`P_i(v)`$ belongs to the range of $`\iota`$. Injectivity gives a unique $`J_i(v)\in M`$ with $`\iota(J_i(v))=P_i(v)`$. Since $`P_i`$ is linear and $`\iota`$ is linear and injective, $`J_i\colon W\to M`$ is linear.

Define $`E_i\colon M\to W`$ by $`E_i(\psi)=(\iota\psi)(r(i))`$. For $`F=\iota\psi`$ and $`\gamma\in S(i,g)`$, there is $`k\in K`$ with $`e(\gamma)r(i)=gk`$. Hence

```math
\rho(\gamma)F(r(i))=F(e(\gamma)r(i))=F(gk)=F(g).
```

It follows that $`(\iota J_i E_i\psi)(g)=|S(i,g)|F(g)`$. For $`g\notin D`$, the weighted sum of these equalities gives $`F(g)`$ by the cardinality identity. For $`g\in D`$, all the sums are empty and $`F(g)=0`$. Equality at every $`g`$ and injectivity give $`\sum_{i\in I}w(i)J_iE_i=\mathrm{id}_M`$. In particular, the linear map $`W^I\to M`$ sending $`(v_i)_i`$ to $`\sum_iJ_i(v_i)`$ is surjective, with a preimage of $`\psi`$ given by $`(w(i)E_i\psi)_i`$. The source is finite-dimensional, so its surjective image $`M`$ is finite-dimensional.

By linearity of trace and cyclicity of trace for maps between finite-dimensional spaces,

```math
\mathrm{tr}_M(T)=\sum_{i\in I}w(i)\mathrm{tr}_M(TJ_iE_i)
=\sum_{i\in I}w(i)\mathrm{tr}_W(E_iTJ_i).
```

Fix $`i`$. Applying the formula for $`\iota(T\psi)`$ at $`r(i)`$ with $`\psi=J_i(v)`$ gives the following identity of endomorphisms of $`W`$.

```math
E_iTJ_i=\sum_{x\in\mathrm{supp}(a)}\ \sum_{\gamma\in S(i,\sigma^{-1}(r(i)x))}a_x\,(s\circ\rho(\gamma)).
```

The sum of traces can be grouped by $`\gamma`$ because the union of the displayed sets $`S(i,\sigma^{-1}(r(i)x))`$ over $`x\in\mathrm{supp}(a)`$ is finite. For each pair $`(x,\gamma)`$, applying $`\sigma`$ to the membership condition and using $`\sigma^{-1}(K)=K`$ gives

```math
\begin{aligned}
\gamma\in S(i,\sigma^{-1}(r(i)x))
&\iff (r(i)x)^{-1}\sigma(e(\gamma)r(i))\in K\\
&\iff xK=(r(i)^{-1}\sigma(e(\gamma))\sigma(r(i)))K.
\end{aligned}
```

Thus the coefficient of $`\mathrm{tr}_W(s\circ\rho(\gamma))`$ in the regrouped sum is the sum of $`a_x`$ over precisely that coset, which is its value under $`\pi_{K*}(a)`$ by definition. A nonzero coset coefficient requires at least one $`x`$ in the support of $`a`$ in that coset, so such a $`\gamma`$ belongs to the same finite union. The regrouped sum therefore equals the stated inner finitely supported sum. Substitution into the trace identity proves the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/TraceFormula/TraceFormula.lean#L15-L35)

```lean
/-- Trace formula. M: the F : G → W with F(e(γ)g) = ρ(γ)F(g), right K-invariant, zero on D. The
sets {γ : e(γ)r_iK = gK} are finite, empty for g ∈ D, with ∑_i w_i·cardinality = 1 for g ∉
D; σ⁻¹K = K; TF = a·(s∘F∘σ⁻¹), a ∈ A[G] acting by right translation. Then dim M < ∞, tr T =
∑_i w_i ∑_γ φ(r_i⁻¹σ(e(γ)r_i)) tr(sρ(γ)), φ the image of a in A[G/K]. -/
lemma trace_eq_weighted_sum {A G Γ W M I} [Group G] [Group Γ] {e : Γ →* G} {K} [Field A]
  [AddCommGroup W] [Module A W] [Module.Finite A W] [AddCommGroup M] [Module A M] [Fintype I] {ρ :
  Representation A Γ W} {s T D a} (r : I → G) (w : I → A) (ι : M →ₗ[A] G → W) (hM : ι.range =
  ρ.coindV e ⊓ .pi D ⊥ ⊓ levelSpace (rightRegular ..) K) (σ : G ≃* G) (S : I → G → _) (hS : ∀ i g γ,
  γ ∈ S i g ↔ g⁻¹ * (e γ * r i) ∈ K) (hw : ∀ g, if g ∉ D then ∑ i, w i * #(S i g) = 1 else ∀ i,
  S i g = ∅) (hT : ∀ ψ, ι (T ψ) = (rightRegular ..).asAlgebraHom a (s <| ι ψ <| σ.symm ·)) (hσ :
  K.comap ↑σ = K) (hι : Injective ι := by simp) : Module.Finite A M ∧ trace A M T = ∑ i, w i * ∑ᶠ γ,
  cosetFn K a ((r i)⁻¹ * σ (e γ) * σ (r i)) * (s * ρ γ).trace A W := by
  let J i := codRestrictOfInjective (pi (S i · |>.sum ρ)) ι hι fun v ↦ by
    simp [hM, funext_iff]; use ⟨fun γ g ↦ sum_equiv (.mulLeft γ⁻¹) ?_ ?_, by grind⟩,
      fun _ _ _ ↦ sum_equiv 1 ?_ ?_ <;> simp_all [mul_assoc, mul_mem_cancel_left]
  have hJ : ∑ i, w i • J i ∘ₗ proj (r i) ∘ₗ ι = 1 := ext fun ψ ↦ hι (by
    ext g; have ⟨c, d⟩ := hM.le ⟨ψ, rfl⟩; simp at c
    simp +contextual [J, smul_comm (w _), ← smul_assoc, ← sum_smul, ← c.1, ← hS,
      fun x h ↦ by simpa using congrFun (d ⟨g⁻¹ * x, h⟩) g]
    grind [one_smul, smul_zero])
  have := Module.Finite.of_surjective (lsum A _ A J) (⟨(w · • _), by simpa using congr($hJ ·)⟩)
  rw [← mul_one T, ← hJ]; simp [mul_sum, this]; congr!
  erw [← trace_comp_cycle, show _ ∘ₗ _ = ∑ g ∈ _, a.coeff g • s * (S ..).sum ρ by aesop]
  simp [mul_sum, sum_sigma']; rw [← finsum_sum_filter (·.2)]
  simp [sum_filter, sum_sigma, mul_assoc, ← QuotientGroup.eq, ↓K.mem_comap, hσ ▸ hS]
```

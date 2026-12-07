---
type: lemma
title: "A large finite subset of a cyclic coset avoiding bounded three-term relations"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "exists_three_term_free"
  module: "New.Data.DataExist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/DataExist.lean"
  lines: "20-36"
  statement_hash: "d903cd700b33"
  proof_hash: "4e4a4bdafa4a"
---

## Statement

Let $`G`$ and $`H`$ be commutative groups, let $`\varphi:G\to H`$ be a group homomorphism, let $`c,g\in G`$, and let $`n,M,L\in\mathbb N`$. Assume $`L>0`$ and

```math
(LM)^n\le \mathrm{ord}_{\mathrm{mult}}(\varphi(g)).
```

Here $`\mathrm{ord}_{\mathrm{mult}}(x)`$ is the order of $`x`$ when finite, and is $`0`$ when $`x`$ has infinite order. There exists a finite subset $`T\subseteq G`$ such that every $`\sigma\in T`$ has the form $`\sigma=cg^e`$ for some $`e\in\mathbb N`$, and

```math
\frac{M^n}{nM^2}\le |T|.
```

The quotient is taken in $`\mathbb R`$, with division by zero defined to be $`0`$. Moreover, for every $`i,j\in\mathbb N`$ with $`0<i<j\le L`$, and every $`\sigma\in T`$, every $`\tau\in T`$, and every $`\rho\in T`$,

```math
\varphi(\tau/\sigma)^j=\varphi(\rho/\sigma)^i
\quad\Longrightarrow\quad
\varphi(\tau/\sigma)=1.
```

## Proof

If $`n=0`$ or $`M=0`$, the denominator $`nM^2`$ is zero, so the stated real quotient is zero. Taking $`T=\varnothing`$ proves all conclusions. Hence assume $`n>0`$ and $`M>0`$, and put $`B=LM`$ and $`q=\varphi(g)`$.

Among the $`M^n`$ vectors in the box $`\{0,\ldots,M-1\}^n`$, the integer squared norm can take at most $`n(M-1)^2+1\le nM^2`$ values. By the pigeonhole principle there is $`k\in\mathbb N`$ for which the finite set

```math
S=\left\{u\in\mathbb N^{\{0,\ldots,n-1\}}: u_r<M\text{ for every }r,\quad \sum_{r=0}^{n-1}u_r^2=k\right\}
```

satisfies $`|S|\ge M^n/(nM^2)`$. Thus $`S`$ is the set of lattice points in the box with squared norm $`k`$.

For a natural-number vector $`u`$, define

```math
E(u)=\sum_{r=0}^{n-1}u_rB^r.
```

On vectors whose coordinates are less than $`B`$, this encoding is injective and satisfies $`E(u)<B^n`$. For completeness, if $`B=1`$, every such coordinate is zero, so both assertions follow immediately. If $`B\ge2`$, the bound follows by induction on the vector length: writing $`E(u)=u_0+B E(u_1,\ldots,u_{n-1})`$, the induction hypothesis bounds the right side by $`(B-1)+B(B^{n-1}-1)=B^n-1`$. Injectivity follows by reducing an equality of encodings modulo $`B`$ to recover the first coordinate, then subtracting it, dividing by $`B`$, and repeating.

Since $`B^n\le\mathrm{ord}_{\mathrm{mult}}(q)`$ and the powers $`q^e`$ with $`0\le e<\mathrm{ord}_{\mathrm{mult}}(q)`$ are distinct, the map $`u\mapsto q^{E(u)}`$ is injective on these vectors. Define

```math
T=\{cg^{E(u)}:u\in S\}.
```

Every coordinate of a vector in $`S`$ is less than $`M\le B`$. If $`cg^{E(u)}=cg^{E(v)}`$, cancellation and application of $`\varphi`$ give $`q^{E(u)}=q^{E(v)}`$, hence $`u=v`$. Consequently $`|T|=|S|`$, proving the cardinality bound, and the required representation uses the natural exponent $`E(u)`$.

Now fix $`0<i<j\le L`$ and write $`a=j-i>0`$, so $`j=i+a`$. Take $`u,v,w\in S`$ representing $`\sigma,\tau,\rho`$, respectively. Suppose the relation in the statement holds. Cancelling $`\varphi(c)`$, using preservation of powers by the homomorphism, and clearing the group denominators gives

```math
q^{jE(v)}=q^{iE(w)+aE(u)}.
```

The encoding is additive and respects multiplication by natural numbers, directly from its defining sum. Thus this equality is

```math
q^{E(jv)}=q^{E(iw+au)}.
```

For each coordinate $`r`$, both vectors have coordinates less than $`B`$: indeed,

```math
jv_r<jM\le LM=B,\qquad iw_r+au_r<(i+a)M=jM\le B.
```

Injectivity therefore yields $`jv=iw+au`$ coordinatewise.

Regard these vectors as real vectors. All three squared Euclidean norms equal $`k`$. Expanding squares coordinatewise gives

```math
i a\sum_r(w_r-u_r)^2
=(i+a)\left(i\sum_r w_r^2+a\sum_r u_r^2\right)
-\sum_r(iw_r+au_r)^2.
```

Using $`i+a=j`$ and $`iw+au=jv`$, the right side becomes $`j(ik+ak)-j^2k=0`$. Since $`i a>0`$ and every squared difference is nonnegative, $`w=u`$. The vector equality then gives $`jv=ju`$, and $`j>0`$ implies $`v=u`$. Hence $`\tau=\sigma`$, so $`\varphi(\tau/\sigma)=1`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/DataExist.lean#L20-L36)

```lean
lemma exists_three_term_free {G H} [CommGroup G] [CommGroup H] (φ : G →* H) c g (n M L : ℕ)
    (hL : 0 < L) (h : (L * M) ^ n ≤ orderOf (φ g)) : ∃ T, (∀ σ ∈ T, ∃ e, σ = c * g ^ e) ∧
    (M ^ n / (n * M ^ 2) : ℝ) ≤ #T ∧ ∀ i j, 0 < i → i < j → j ≤ L → ∀ σ ∈ T, ∀ τ ∈ T, ∀ ρ ∈ T, φ
    (τ / σ) ^ j = φ (ρ / σ) ^ i → φ (τ / σ) = 1 := (exists_large_sphere n M).elim fun k _ ↦ by
  have := pow_injOn_Iio_orderOf.comp map_injOn fun _ k ↦ h.trans' (finFunctionFinEquiv (⟨_, k ·⟩)).2
  use image (c * g ^ map (L * M) ·) (sphere n M k)
  rw [card_image_iff.2 fun _ a _ b _ ↦ this.mono (fun v k ↦ show ∀ i, _ from fun i ↦ ?_)
    a b ?_] <;> simp_all
    [← map_pow, sphere, Behrend.box, -map_apply, ↓forall_mem_image] <;> try nlinarith [k.1 i]
  intro i j _ o _ u hu _ v hv _ w hw _ H
  obtain ⟨a, ha, rfl⟩ := lt_iff_exists_add.1 o
  have e := @this ((i + a) • v) (by simp; nlinarith [hv ·]) (i • w + a • u)
    (by simp; nlinarith [hu ·, hw ‹_›]) (by simpa [pow_add, pow_mul', ↓div_pow,
    div_eq_iff_eq_mul, ← mul_assoc, -map_apply, -nsmul_eq_mul] using H)
  simp [by simpa [← mul_sum, *, ← add_mul, ha.ne', mul_left_comm i] using show
    ∑ l, (i + a) * (a * Int.natAbs (u l - v l) ^ 2 + i * v l ^ 2) =
    ∑ l, i * (i * w l ^ 2 + a * u l ^ 2) by simp [funext_iff] at e; zify at *; grind]
```

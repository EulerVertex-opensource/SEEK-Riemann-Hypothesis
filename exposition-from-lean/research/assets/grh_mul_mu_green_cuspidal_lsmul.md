---
type: lemma
title: "Möbius-weighted Green cuspidal value at a power-basis scalar"
status: draft
source:
  kind: note
depends_on: [grh_moebius_and_green_cuspidal_lsmul]
uses_definitions: [grh_hall_green_cuspidal, grh_moebius]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mulMu_greenCuspidal_lsmul"
  module: "Lib.LocalGL.Green.CuspidalAtScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalAtScalars.lean"
  lines: "55-63"
  statement_hash: "7f003ef15e50"
  proof_hash: "d18c5cbc9d26"
---

## Statement

Let $`k`$ and $`F`$ be finite fields and let $`K`$ be a field, with $`k`$-algebra structures on $`F`$ and $`K`$. Fix a power basis of $`F`$ over $`k`$ with generator $`a`$. Let $`V`$ be an abelian group with finite-dimensional $`k`$- and $`F`$-vector space structures satisfying $`(cf)x=c(fx)`$ for $`c\in k`$, $`f\in F`$, and $`x\in V`$, where $`cf`$ uses the given $`k`$-algebra structure on $`F`$. Let $`\eta\colon K\to\mathbb C`$ be any function, and assume $`V`$ has at least two elements.

Let $`g\colon V\to V`$ be the $`k`$-linear endomorphism $`x\mapsto ax`$, let $`[g]`$ be its similarity class, and let $`R`$ be the multiset of roots in $`K`$ of the image of the minimal polynomial of $`a`$ over $`k`$ under the coefficient map $`k\to K`$, counted with multiplicity. Write $`\mu`$ for the [Hall Möbius function](../definitions/grh_moebius.md) and $`C_\eta`$ for [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md). Here $`\mu`$ is the inverse of the constant class function $`\mathbf 1`$ for the Hall induction product $`*`$, and $`C_\eta=(\beta_\eta\cdot\mu)*\mathbf 1`$, where $`\cdot`$ denotes pointwise multiplication and $`\beta_\eta`$ sums $`\eta`$ over the roots in $`K`$ of the characteristic polynomial, with multiplicity. Then

```math
C_\eta([g])\,\mu([g])\,(|V|-1)
=\left(\sum_{r\in R}\eta(r)\right)
\left|\{e\in\mathrm{GL}_k(V)\mid \forall x\in V,\ e(ax)=a\,e(x)\}\right|.
```

The cardinalities are natural numbers, viewed in $`\mathbb C`$ for the displayed products. The subtraction $`|V|-1`$ is taken in $`\mathbb N`$ and agrees with ordinary subtraction because $`|V|\ge 2`$. The sum is zero if $`R`$ is empty.

## Proof

Put $`q=|F|`$, $`n=\dim_F V`$, and $`S=\sum_{r\in R}\eta(r)`$. Since $`V`$ has at least two elements, $`n\ge 1`$. An $`F`$-basis identifies $`V`$ with $`F^n`$, so $`|V|=q^n`$. The nodal polynomial on the nodes $`q^i`$ for $`0\le i< n`$, with coefficients in $`\mathbb C`$, is

```math
N(T)=\prod_{i=0}^{n-1}(T-q^i).
```

The two [Hall Möbius and Green cuspidal values for scalar multiplication](grh_moebius_and_green_cuspidal_lsmul.md) give $`\mu([g])=N(0)`$ and $`C_\eta([g])=-S N'(1)`$. Evaluating each factor at zero yields

```math
N(0)=(-1)^n\prod_{i=0}^{n-1}q^i.
```

The factor with $`i=0`$ is $`T-1`$. Write $`N(T)=(T-1)P(T)`$ with $`P(T)=\prod_{i=1}^{n-1}(T-q^i)`$. The product rule gives $`N'(1)=P(1)`$, hence

```math
N'(1)=\prod_{i=1}^{n-1}(1-q^i)=(-1)^{n-1}\prod_{i=1}^{n-1}(q^i-1).
```

These evaluations include $`n=1`$, when $`P=1`$. The sign in $`-S N'(1)N(0)`$ is $`-(-1)^{n-1}(-1)^n=1`$. Inserting $`|V|-1=q^n-1`$ supplies the factor with exponent $`n`$, giving

```math
C_\eta([g])\,\mu([g])\,(|V|-1)
=S\left(\prod_{i=0}^{n-1}q^i\right)\left(\prod_{j=1}^{n}(q^j-1)\right)
=S\prod_{i=0}^{n-1}q^i(q^{i+1}-1).
```

Every $`F`$-linear automorphism of $`V`$ restricts to a $`k`$-linear automorphism that commutes with multiplication by $`a`$. Conversely, suppose $`e`$ is a $`k`$-linear automorphism satisfying $`e(ax)=a e(x)`$ for all $`x`$. Induction on $`j`$ gives $`e(a^j x)=a^j e(x)`$ for all $`j\ge 0`$, starting with $`a^0=1`$ and applying commutation with $`a`$ to $`a^j x`$ in the induction step. If $`d`$ is the length of the power basis, each $`b\in F`$ is a $`k`$-linear combination of $`1,a,\ldots,a^{d-1}`$. By $`k`$-linearity and the compatibility of the scalar actions, $`e(bx)=b e(x)`$ for all $`b\in F`$ and $`x\in V`$. Thus $`e`$ is a bijective $`F`$-linear map. Its inverse is $`F`$-linear because applying $`e`$ to $`b e^{-1}(y)`$ gives $`by`$. This correspondence and restriction of scalars are inverse since both preserve the underlying map on $`V`$.

An $`F`$-basis identifies $`\mathrm{GL}_F(V)`$ with the group of invertible $`n\times n`$ matrices over $`F`$. The product formula for the order of a finite general linear group, applied over $`F`$ with the cardinality viewed in $`\mathbb C`$, gives its order as $`\prod_{i=0}^{n-1}q^i(q^{i+1}-1)`$. By the bijection, this is the cardinality of the set of commuting $`k`$-linear automorphisms in the statement. Substitution gives the claimed identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalAtScalars.lean#L55-L63)

```lean
lemma mulMu_greenCuspidal_lsmul η [Nontrivial V] : (greenCuspidal k η).mulMu (simClassOf
  (lsmul k k V z.gen)) * (.card V - 1 : ℕ) = (((minpoly k z.gen).aroots K).map η).sum * Nat.card
  {e : V ≃ₗ[k] V // ∀ x, e (z.gen • x) = z.gen • e x} := by
  simp_rw [mulMu, moebius_and_greenCuspidal_lsmul z η]; rw [@natCard_eq_pow_finrank F V, eq_comm,
    ← Nat.card_congr ((GeneralLinearGroup.toLin' (finBasis F V)).1.trans ?_), card_GL_eq_prod,
    ← Nat.sub_add_cancel finrank_pos, nodal, prod_range_succ']; simp [eval_prod, pow_succ,
    prod_range_succ, ← neg_sub (1 : ℂ), -neg_sub, -Nat.card_eq_fintype_card, prod_neg]; ring
  exact .mk (⟨·.toLinearEquiv.restrictScalars k, by simp⟩) fun ⟨f, _⟩ ↦ .ofLinearEquiv {f with
    map_smul' c := by induction eq_top_iff.1 z.adjoin_gen_eq_top c using adjoin_induction <;> aesop}
```

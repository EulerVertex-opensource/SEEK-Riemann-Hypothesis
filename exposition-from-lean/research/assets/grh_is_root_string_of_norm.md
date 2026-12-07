---
type: lemma
title: "A norm criterion for strings of roots of a spherical Hecke polynomial"
status: draft
source:
  kind: note
depends_on: [grh_hecke_gl_dual, grh_chain_lemma]
uses_definitions: [grh_uniformizer_2, grh_hecke_poly_2, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isRoot_string_of_norm"
  module: "Lib.LocalGL.Tadic.ChainLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Tadic/ChainLemma.lean"
  lines: "166-182"
  statement_hash: "5ab5ab5f80bc"
  proof_hash: "b81af298b67e"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and let $`N\in\mathbb N`$ be positive. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its ring of integers, and $`q=q_w`$ for the cardinality of its residue field. Set $`G=\mathrm{GL}_N(E_w)`$ and $`K=K_w=\mathrm{GL}_N(\mathcal O_w)`$. Let $`\rho`$ be a smooth complex representation of $`G`$ on a vector space $`V`$. Let $`B\colon V\times V\to\mathbb C`$ be conjugate-linear in its first variable and linear in its second, with $`B(v,v)>0`$ for every $`v\ne0`$ and $`B(\rho(g)u,\rho(g)v)=B(u,v)`$ for all $`g\in G`$ and $`u,v\in V`$.

For $`j\in\mathbb N`$, let $`T_j`$ be the [spherical Hecke operator](../definitions/grh_hecke_gl.md) for the indicator of the set of $`g\in G`$ such that $`g`$ and $`\varpi g^{-1}`$ have entries in $`\mathcal O_w`$ and $`\mathrm{ord}_w(\det g)=j`$, where $`\varpi`$ is a uniformizer and $`\mathrm{ord}_w(\varpi)=1`$. The operator sums the actions of representatives of the cosets $`gK`$ in this set. Suppose that $`x\in V`$ is a nonzero $`K`$-fixed vector, that $`t\colon\mathbb N\to\mathbb C`$ satisfies $`T_jx=t(j)x`$ for every $`j\in\mathbb N`$, and that $`P\in\mathbb C[X]`$ is the [Hecke polynomial](../definitions/grh_hecke_poly_2.md) $`P_{q,N,t}`$:

```math
P(X)=\sum_{j=0}^{N}(-1)^j q^{\binom j2}t(j)X^{N-j}.
```

For every $`c\in\mathbb C`$ and $`k\in\mathbb N`$ such that $`P(c)=0`$ and $`|c|^2q^k=q^N`$, one has $`P(cq^i)=0`$ for every $`i\in\mathbb N`$ with $`i< k`$. The norm identity is over $`\mathbb R`$, and $`q`$ is viewed as a complex scalar in the polynomial and its arguments.

## Proof

Fix $`c`$ and $`k`$ satisfying the hypotheses. Since the norm of a finite place exceeds $`1`$, $`q>1`$, so the norm identity implies $`c\ne0`$.

Let $`s=\varpi I_N`$, using the [chosen uniformizer](../definitions/grh_uniformizer_2.md) $`\varpi=\varpi_w`$, which has valuation one. For each $`d\in\{0,\ldots,N\}`$, write $`f_d`$ for the indicator defining $`T_d`$, and let $`T_d^\vee`$ be the Hecke operator for $`g\mapsto f_d(g^{-1})`$. The bi-invariance and finite coset support of the basic double coset indicator are what the adjoint identity for Hecke operators of bi-invariant functions requires. Since $`f_d`$ is real-valued, this adjoint identity gives $`B(T_dx,x)=B(x,T_d^\vee x)`$. For $`b=N-d`$, the [inversion and uniformizer translation for local Hecke operators](grh_hecke_gl_dual.md) gives $`\rho(s)T_d^\vee x=T_bx`$. Invariance of $`B`$ therefore gives

```math
\overline{t(d)}B(x,x)=B(T_dx,x)=B(x,T_d^\vee x)=B(\rho(s)x,T_bx)=t(b)B(\rho(s)x,x).
```

Because $`x\ne0`$, positive definiteness gives $`B(x,x)>0`$. Setting $`\lambda=B(\rho(s)x,x)/B(x,x)`$, we obtain $`\overline{t(d)}=\lambda t(N-d)`$ for $`0\le d\le N`$.

For every $`z\in\mathbb C`$ with $`z\ne0`$, this coefficient relation gives the identity

```math
\overline{P(z)}=\lambda\sum_{d=0}^{N}(-1)^d q^{\binom d2}t(N-d)\bar z^{N-d}=\frac{(-\bar z)^N\lambda}{q^{\binom N2}}P\!\left(\frac{q^{N-1}}{\bar z}\right).
```

To verify the second equality, expand the last polynomial and index its terms by $`b=N-d`$. The term with index $`b`$ has sign $`(-1)^{N+b}=(-1)^d`$ and power $`\bar z^{N-d}`$. Its exponent of $`q`$ is $`\binom b2-\binom N2+(N-1)d=\binom d2`$, since $`\binom N2=\binom b2+\binom d2+bd`$ and $`(N-1)d=bd+d(d-1)`$.

The first conclusion of the [root bounds for spherical Hecke root strings](grh_chain_lemma.md), applied with the same uniformizer and the given representation, form, and eigenvector, says that if $`P(r)=0`$ and $`P(qr)\ne0`$, then $`q^N/q^2\le |r|^2`$.

We prove the result by strong induction on $`i< k`$. At $`i=0`$ it is the hypothesis $`P(c)=0`$. Let $`1\le i< k`$, and assume the result at every smaller index. If $`2i< k`$, set $`r=cq^{i-1}`$. The induction hypothesis gives $`P(r)=0`$, and the norm identity gives

```math
|r|^2q^2=|c|^2q^{2i}=q^N\frac{q^{2i}}{q^k}< q^N.
```

Thus $`|r|^2< q^N/q^2`$. The bound from the [root bounds](grh_chain_lemma.md) forces $`P(qr)=0`$, as required.

If $`k\le 2i`$, let $`j=k-1-i`$. Since $`i< k`$ and $`k\le 2i`$, we have $`0\le j< i`$. For $`z=cq^i`$, the norm identity gives

```math
\bar z\,(cq^j)=|c|^2q^{i+j}=|c|^2q^{k-1}=q^{N-1}.
```

By induction $`P(cq^j)=0`$. Since $`z\ne0`$, the polynomial identity gives $`\overline{P(z)}=0`$, hence $`P(cq^i)=0`$. This completes the induction. For $`k=0`$ there is no index $`i< k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Tadic/ChainLemma.lean#L166-L182)

```lean
/-- Let x ≠ 0 be a spherical Hecke eigenvector in a smooth unitary representation of GL_N(E_w),
with Hecke polynomial P. If P(c) = 0 and |c|² q^k = q^N, then c, cq, …, cq^(k−1) are all
roots of P.

Known result: Satake parameters of unitary unramified representations of GL_n come in strings. -/
lemma isRoot_string_of_norm {c k} (hc : P.IsRoot c) (h : ‖c‖ ^ 2 * w.q ^ k = w.q ^ N) {i} (hi :
  i < k) : P.IsRoot (c * w.q ^ i) := by
  induction' i using Nat.strongRec with i ih
  obtain ⟨j, ⟨⟩⟩ := hi.dest
  by_contra; refine this (star_eq_zero.1 (.trans ?_ (mul_eq_zero_of_right ((-star c * w.q ^ i) ^ N *
    B (ρ (.scalar _ (uniformizer w)) x) x / B x x / w.q ^ N.choose 2) (ih j ?_ (by lia)))))
  simp [e, heckePoly, eval_finsetSum, mul_sum]; convert sum_flip _ with d
  cases' exists_add_of_le (mem_range_succ_iff.1 ‹_›) with b hd
  field [(hB.1 x h0).ne']
  linear_combination (norm := (simp [-sub_eq_zero, hd, ← mul_conj', ← heckeGL.eq_1, ht]; ring; simp
    [field])) -congr((star c * w.q ^ i) ^ b * w.q ^ $(show b.choose 2 + N * d = N.choose 2 +
    d.choose 2 + d by qify [*, Nat.cast_choose_two]; ring) * (-$h / w.q ^ N.succ) ^ d *
    $((heckeGL_dual hx (v_uniformizer w) (by simpa) ▸ hB.2 _ x _).trans (by simpa [Set.indicator]
    using ((isBiInvariant_basicDoubleCoset _).heckeFun_adjoint B hx hB.2 hx).2.symm)))
  cases i; lia; simpa +arith [eq_div_of_mul_eq _ h, field, ← pow_mul, ← pow_add,
    pow_le_pow_iff_right₀] using
    (chain_lemma hB hx h0 e ht (v_uniformizer w)).1 _ (ih _ .refl hi.le) (by grind)
```

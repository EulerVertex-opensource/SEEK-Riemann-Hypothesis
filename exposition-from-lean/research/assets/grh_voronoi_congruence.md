---
type: lemma
title: "Voronoi’s congruence for Dirichlet-character-twisted power sums"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "voronoi_congruence"
  module: "Lib.Cyclotomic.Voronoi.StickelbergerInteger"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Voronoi/StickelbergerInteger.lean"
  lines: "58-66"
  statement_hash: "613462adce62"
  proof_hash: "8efbd2912cc2"
---

## Statement

Let $`N,e\in\mathbb N`$, let $`O`$ be a commutative ring, and let $`\chi`$ be an $`O`$-valued Dirichlet character modulo $`N`$, evaluated on natural numbers by reduction to $`\mathbb Z/N\mathbb Z`$. For natural numbers $`f,m,c`$ with $`f\ne 0`$, suppose that $`f=Nm`$, $`\gcd(m,c)=1`$, and $`c\equiv1\pmod N`$. Then the following divisibility holds in $`O`$.

```math
f^2\mid\left((c^{e+1}-1)\sum_{t=0}^{f-1}\chi(t)t^{e+1}-(e+1)c^e f\sum_{t=0}^{f-1}\left\lfloor\frac{ct}{f}\right\rfloor\chi(t)t^e\right).
```

Natural numbers used in ring operations are mapped to $`O`$ by the canonical map $`\mathbb N\to O`$. The floor is computed in $`\mathbb N`$ before applying this map. Powers with exponent zero equal $`1`$.

## Proof

The congruence $`c\equiv1\pmod N`$ gives $`\gcd(N,c)=1`$. Any prime dividing both $`f=Nm`$ and $`c`$ would divide either $`N`$ or $`m`$, contrary to the two coprimality conditions. Thus $`\gcd(f,c)=1`$. Multiplication by $`c`$ on $`\mathbb Z/f\mathbb Z`$ is a bijection because Bézout’s identity gives a multiplicative inverse for the class of $`c`$. Sums over $`\mathbb Z/f\mathbb Z`$ are reindexed along this permutation.

For each $`0\le t< f`$, write $`ct=fq_t+r_t`$ with $`q_t=\lfloor ct/f\rfloor`$ and $`0\le r_t< f`$. The preceding bijection says that $`t\mapsto r_t`$ permutes the representatives $`0,\ldots,f-1`$. Since $`N\mid f`$ and $`c\equiv1\pmod N`$, reduction of $`r_t=ct-fq_t`$ modulo $`N`$ gives $`r_t\equiv t\pmod N`$. Hence $`\chi(r_t)=\chi(t)`$. Putting $`k=e+1`$ and $`S=\sum_{t=0}^{f-1}\chi(t)t^k`$, we obtain

```math
S=\sum_{t=0}^{f-1}\chi(r_t)r_t^k=\sum_{t=0}^{f-1}\chi(t)r_t^k.
```

In $`O`$, the binomial expansion of $`r_t^k=(ct-fq_t)^k`$ has constant term $`(ct)^k`$ and linear term $`-k(ct)^{k-1}fq_t`$ in $`fq_t`$. Every term of degree $`j\ge2`$ in $`fq_t`$ has a factor $`f^2`$, since $`(fq_t)^j=f^2 f^{j-2}q_t^j`$. For $`k=1`$ there are no such terms. Thus, for some $`A_t\in O`$,

```math
r_t^k=(ct)^k-k(ct)^{k-1}fq_t+f^2A_t.
```

Multiplying by $`\chi(t)`$ and summing gives

```math
S=c^k S-kc^{k-1}f\sum_{t=0}^{f-1}q_t\chi(t)t^{k-1}+f^2\sum_{t=0}^{f-1}\chi(t)A_t.
```

Rearranging shows that the claimed expression is $`f^2`$ times $`-\sum_{t=0}^{f-1}\chi(t)A_t`$. This proves divisibility even when the image of $`f`$ in $`O`$ is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Voronoi/StickelbergerInteger.lean#L58-L66)

```lean
/-- Voronoi's congruence, twisted by a Dirichlet character χ mod N: for f = Nm and c ≡ 1 mod N
prime to m, (c^{e+1} − 1)∑ χ(t)t^{e+1} ≡ (e+1)c^e f ∑ ⌊ct/f⌋t^e χ(t) mod f², both sums over
0 ≤ t < f.

Known result: Voronoi's congruence for twisted power sums; trivial zeros of Dirichlet
L-functions. -/
lemma voronoi_congruence {O} [CommRing O] (χ : DirichletCharacter O N) {f m c} [NeZero f] (h : f = N
  * m) (hc : m.Coprime c) (h₁ : c ≡ 1 [MOD N]) : (f : O) ^ 2 ∣ (c ^ (e + 1) - 1) * ∑ t, χ (@val f t)
  * t.val ^ (e + 1) - (e + 1) * c ^ e * f * ∑ t, ↑(c * @val f t / f) * (χ t.val * t.val ^ e) := by
  rw [sub_one_mul, mul_sum, sub_sub, dvd_sub_comm, ← Equiv.sum_comp (unitOfCoprime c (h ▸
    h₁.coprime_of_modEq_one.mul_right hc.symm)).mulLeft, mul_sum, ← sum_add_distrib,
    ← sum_sub_distrib]
  exact dvd_sum fun t _ ↦ .trans ⟨_, mul_pow _ (-↑(c * t.val / f)) 2⟩
    ((sq_dvd_add_pow_sub_sub _ ↑(c * t.val) (e + 1)).trans ⟨_, by
    simp [val_mul, (c * _).mod_def, mul_div_le, h, (natCast_eq_natCast_iff ..).2 h₁]; ring⟩)
```

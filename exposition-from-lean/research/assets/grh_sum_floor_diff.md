---
type: lemma
title: "Distribution of the Floor Difference over Residue Classes"
status: draft
source:
  kind: note
depends_on: [lib_bernoulli_distribution_relation]
uses_definitions: [grh_floor_diff, grh_frac_rep]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "sum_floorDiff"
  module: "Lib.Cyclotomic.Stickelberger.GaussSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Stickelberger/GaussSums.lean"
  lines: "29-37"
  statement_hash: "aa42ff8a48a9"
  proof_hash: "c4d457dade5e"
---

## Statement

Let $`r,m\in\mathbb N`$ with $`r\ne 0`$, and let $`v\in\mathbb Z/r\mathbb Z`$. For $`y\in\mathbb Q/\mathbb Z`$, write $`\{y\}`$ for its unique rational representative in $`[0,1)`$ and let $`D_m(y)`$ be the integer [difference of floors](../definitions/grh_floor_diff.md)
```math
D_m(y)=\lfloor m\{y\}\rfloor-\lfloor m\{-y\}\rfloor.
```
Let the embedding $`\iota_r\colon\mathbb Z/r\mathbb Z\to\mathbb Q/\mathbb Z`$ send the residue class of an integer $`k`$ to the class of $`k/r`$. If $`\gcd(m,r)=1`$, then for every $`x\in\mathbb Q/\mathbb Z`$,
```math
v\in(\mathbb Z/r\mathbb Z)^\times\quad\Longrightarrow\quad
\sum_{b\in\mathbb Z/r\mathbb Z} D_m\bigl(x+\iota_r(vb)\bigr)=D_m(rx),
```
where $`rx`$ denotes the sum of $`r`$ copies of $`x`$ in $`\mathbb Q/\mathbb Z`$.

## Proof

Let $`\beta\colon\mathbb R\to\mathbb R`$ be the sawtooth function normalized to vanish at the integers: $`\beta(y)=\overline B_1(y)=\{y\}-\tfrac12`$ for $`y\notin\mathbb Z`$ and $`\beta(y)=0`$ for $`y\in\mathbb Z`$. It is $`1`$-periodic, so it is defined on $`\mathbb Q/\mathbb Z`$. We first show that

```math
D_m(y)=2\bigl(m\beta(y)-\beta(my)\bigr)\qquad(y\in\mathbb Q/\mathbb Z).
```

Let $`u=\{y\}`$. If $`u=0`$, both sides are $`0`$. If $`0< u<1`$, then $`\{-y\}=1-u`$ and $`D_m(y)=\lfloor mu\rfloor+\lceil mu\rceil-m`$. When $`mu\notin\mathbb Z`$ this is $`2\lfloor mu\rfloor+1-m`$, and the right side is $`2\bigl(mu-\tfrac m2-\{mu\}+\tfrac12\bigr)`$, the same number; when $`mu\in\mathbb Z`$ both sides equal $`2mu-m`$.

Next, $`\beta`$ satisfies the distribution relation $`\sum_{j=0}^{N-1}\beta(x+j/N)=\beta(Nx)`$ for $`N\ge1`$ and real $`x`$. Indeed, $`\beta=\overline B_1+\tfrac12\mathbf 1_{\mathbb Z}`$; [the distribution relation for the periodic Bernoulli functions](../library/lang_cyclotomic_fields/assets/lib_bernoulli_distribution_relation.md) with $`k=1`$ handles $`\overline B_1`$, and exactly one of the numbers $`x+j/N`$ is an integer when $`Nx\in\mathbb Z`$, and none otherwise.

Now let $`x\in\mathbb Q/\mathbb Z`$ and let $`v`$ be a unit modulo $`r`$. As $`b`$ runs over $`\mathbb Z/r`$, so do $`vb`$ and $`mvb`$, since $`\gcd(m,r)=1`$. By periodicity of $`\beta`$ and the distribution relation with $`N=r`$,

```math
\sum_{b\in\mathbb Z/r}D_m\bigl(x+\iota_r(vb)\bigr)=2\Bigl(m\sum_{j=0}^{r-1}\beta\bigl(x+\tfrac jr\bigr)-\sum_{j=0}^{r-1}\beta\bigl(mx+\tfrac jr\bigr)\Bigr)=2\bigl(m\beta(rx)-\beta(mrx)\bigr)=D_m(rx).
```

The only change from the cited relation is the value of the sawtooth at integers, which is $`0`$ here instead of $`-\tfrac12`$; the indicator correction above shows that the distribution relation is unaffected.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Stickelberger/GaussSums.lean#L29-L37)

```lean
lemma sum_floorDiff : m.Coprime r → ∀ x, IsUnit v → ∑ b, floorDiff m (x + ofZMod r (v * b)) =
  floorDiff m (r • x) := by
  have (x) v (h : IsUnit v) := Fintype.sum_equiv (h.unit.mulLeft.trans (.addLeft ↑⌊r * QZ.fracRep
    x⌋)) (fun b ↦ (x + ofZMod r (v * b)).fracRep) (fun b ↦ (b.val + fract (r * x.fracRep)) / r)
    fun _ ↦ .trans (by simp [← ofZMod_apply, -natCast_val, ofZMod, ← map_zsmul, add_assoc,
    ← division_def, sub_div, ↓floor_div_natCast, ↓floor_natCast_add, ↓floor_fract,
    ediv_eq_zero_of_lt, val_lt]) (floor_add_fract _)
  qify; simp [floorDiff, map_nsmul, ← nsmul_eq_mul, ← isUnit_iff_coprime] at *
  simp_all [smul_comm r, ← map_neg, ← neg_mul, add_comm, mul_div_cancel₀]; grind
```

---
type: lemma
title: "Divisibility of the floor-difference sum modulo a prime power"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_diff, grh_is_stickelberger_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_floorDiff_dvd"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "337-360"
  statement_hash: "c612a97f187a"
  proof_hash: "fea68c6fd853"
---

## Statement

Let $`O`$ be a commutative ring and let $`N,\ell,e,X\in\mathbb N`$, with $`N\ne 0`$ and $`\ell`$ prime. Assume $`O`$ is an $`\ell`$-adic integer ring. Thus $`O`$ is a characteristic-zero discrete valuation ring with a $`\mathbb Z_\ell`$-algebra structure, finite and free over $`\mathbb Z_\ell`$, and with finite quotients by nonzero ideals. Let $`\psi`$ be an $`O`$-valued Dirichlet character modulo $`N`$, evaluated on integers by reduction modulo $`N`$ and extended by zero on nonunits.

Assume that $`X`$ is a [Stickelberger bound](../definitions/grh_is_stickelberger_bound.md) for $`(N,e)`$. This means that both of the following hold.

- For every prime $`p`$, there exists $`c\in\mathbb N`$ with $`c\equiv 1\pmod N`$ and $`\gcd(p,c)=1`$ such that $`(c^e-1)(c^{e+1}-1)\mid X`$ in $`\mathbb N`$, with subtraction truncated at zero.
- For every $`c\in\mathbb N`$ with $`c\equiv 1\pmod N`$, every characteristic-zero commutative domain $`D`$, and every $`D`$-valued Dirichlet character $`\eta`$ modulo $`N`$ satisfying $`\eta(-1)=-(-1)^e`$, there exists $`w\in D`$ such that for every positive integer $`m`$ with $`\gcd(m,c)=1`$ one has, in $`D`$,

```math
m\mid (c^{e+1}-1)X-2w\sum_{0\le t< Nm}\left\lfloor\frac{ct}{Nm}\right\rfloor t^e\eta(t).
```

Assume that the character $`\psi\chi_\ell^e=\chi_\ell^e(\psi^\times\circ\bar\chi_N)`$ takes the value $`-1`$ at the fixed complex conjugation in $`\mathrm{Gal}(\overline{\mathbb Q}/\mathbb Q)`$. Here $`\chi_\ell`$ is the $`\ell`$-adic cyclotomic character mapped into $`O^\times`$, $`\bar\chi_N`$ is the cyclotomic character modulo $`N`$, and $`\psi^\times`$ is the restriction of $`\psi`$ to units with values in $`O^\times`$. Assume also $`e\ne 0`$.

For every $`n\in\mathbb N`$ and every $`a\in\mathbb N`$ satisfying $`a\equiv 1\pmod N`$ and $`\gcd(\ell,a)=1`$, set $`M=N\ell^n`$. For $`z\in\mathbb Q/\mathbb Z`$, write $`\{z\}`$ for its unique rational representative in $`[0,1)`$ and write $`m_a(z)=\lfloor a\{z\}\rfloor-\lfloor a\{-z\}\rfloor`$ for the [difference of floors](../definitions/grh_floor_diff.md). Then in $`O/\ell^nO`$ the image of

```math
\sum_{\substack{0\le t< M\\\gcd(t,M)=1}}m_a(t/M+\mathbb Z)\,t^e\psi(t)
```

divides the image of $`(a^{e+1}-1)X`$. Both expressions are formed in $`O`$ using the canonical integer casts, and $`n=0`$ gives the zero quotient ring.

## Proof

The $`\ell`$-adic cyclotomic character takes the value $`-1`$ at the fixed complex conjugation, and so does the cyclotomic character modulo $`N`$, since the cyclotomic character sends complex conjugation to minus one. The assumed value of their twist therefore gives $`(-1)^e\psi(-1)=-1`$. Since $`((-1)^e)^2=1`$, this yields $`\psi(-1)=-(-1)^e`$. In particular, multiplicativity gives $`\psi(-t)=-(-1)^e\psi(t)`$ for every integer $`t`$.

For $`n=0`$ the quotient is the zero ring, where the claimed divisibility holds with multiplier zero. Suppose $`n\ge 1`$, write $`R=O/\ell^nO`$, and use an overline for reduction to $`R`$. Put $`A=(a^{e+1}-1)X`$ in $`O`$ and, for each positive integer $`m`$, put

```math
S_m=\sum_{0\le t< Nm}\left\lfloor\frac{at}{Nm}\right\rfloor t^e\psi(t)\in O.
```

The second clause of the Stickelberger bound applies with $`c=a`$, $`D=O`$, and $`\eta=\psi`$. It gives a single $`w\in O`$ that works for both $`m=\ell^n`$ and $`m=\ell^{n-1}`$, since both powers are coprime to $`a`$. In particular,

```math
A-2wS_{\ell^n}\in\ell^nO,\qquad A-2wS_{\ell^{n-1}}\in\ell^{n-1}O.
```

Let $`U`$ be the sum defining $`S_{\ell^n}`$ restricted to $`\gcd(t,M)=1`$, and put $`b=\ell^e\psi(\ell)\in O`$. Every index $`t`$ with $`\ell\nmid t`$ and $`\gcd(t,M)\ne 1`$ has $`\gcd(t,N)\ne 1`$, so its term vanishes by the zero extension of $`\psi`$. The indices divisible by $`\ell`$ are exactly $`t=\ell y`$ for $`0\le y< N\ell^{n-1}`$. At such an index the floor is $`\lfloor ay/(N\ell^{n-1})\rfloor`$, and $`t^e\psi(t)=b\,y^e\psi(y)`$ by multiplicativity, including when the character value is zero. Hence

```math
S_{\ell^n}=U+bS_{\ell^{n-1}}.
```

Because $`e\ge 1`$, we have $`b\in\ell O`$. Multiplying the congruence at $`\ell^{n-1}`$ by $`b`$ thus gives $`\overline{bA}=2\overline{wbS_{\ell^{n-1}}}`$. Subtract this from the congruence at $`\ell^n`$ and use the decomposition of $`S_{\ell^n}`$ to obtain

```math
(1-\bar b)\bar A=2\bar w\bar U.
```

We have $`\bar b^n=0`$ since $`b\in\ell O`$. The element $`G=\sum_{j=0}^{n-1}\bar b^j`$ therefore satisfies $`(1-\bar b)G=1-\bar b^n=1`$, so $`\bar A=\bar wG\,(2\bar U)`$.

It remains to identify $`2\bar U`$ with the image of the floor-difference sum. For each unit representative $`t`$ let $`t^*`$ be the representative in $`0,M)`$ of $`-t`$ modulo $`M`$. The map $`t\mapsto t^*`$ is an involution of the unit representatives. By the evaluation of the canonical map from $`\mathbb Z/M\mathbb Z`$ to $`\mathbb Q/\mathbb Z`$ and the definition of the fractional representative, the two representatives used in $`m_a(t/M+\mathbb Z)`$ are $`t/M`$ and $`t^*/M`$. Since $`N\mid M`$ and $`\ell^n\mid M`$, we have $`\psi(t^*)=\psi(-t)`$ in $`O`$ and $`\overline{t^*}=-\bar t`$ in $`R`$. The parity identity then gives

```math
\overline{(t^*)^e\psi(t^*)}=-\overline{t^e\psi(t)}.
```

Reindex the sum of $`\lfloor at^*/M\rfloor\,t^e\psi(t)`$ by this involution. Its image in $`R`$ is $`-\bar U`$ by the displayed identity. The image of the floor-difference sum is consequently $`\bar U-(-\bar U)=2\bar U`$. The equality for $`\bar A`$ gives the required divisibility with multiplier $`\bar wG`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L337-L360)

```lean
/-- Assume `PadicIntegerRing` O l, e > 0, cyc^e·ψ odd and `IsStickelbergerBound` N e X. For a ≡ 1
mod N prime to l, ∑ m_a(x/M)x^eψ(x) over the units 0 ≤ x < M = Nlⁿ divides (a^{e+1} − 1)X in O/lⁿ
(m_a = `floorDiff` a). -/
lemma sum_floorDiff_dvd (t : a ≡ 1 [MOD N]) (r : l.Coprime a) :
  ((∑ x : (ZMod (N * l ^ n))ˣ, floorDiff a (ofZMod _
  x.1) * (x.1.val ^ e * ψ x.1.val) : O) : QuotSpan (l ^ n : O)) ∣ ((a ^ (e + 1) - 1) * X : O) := by
  have o y := by simpa [cycPowDirichlet, isComplexConj_cmConj.cycChar_eq_neg_one,
    isComplexConj_cmConj.cycCharMod_eq_neg_one, mul_assoc, ← map_mul] using congr($hc * -ψ (-y))
  obtain ⟨⟨w, W⟩, H, G, _⟩ := h.2 a t O ψ (by simp [← o]), show (l : QuotSpan (l ^ n : O)) ^ n = 0
    from mk_singleton_self _, one_sub_dvd_one_sub_pow (l ^ e * ψ l : QuotSpan (l ^ n : O)) n
  cases' n with n; use 0; grind
  obtain ⟨⟨x, E⟩, ⟨y, F⟩, v, e, rfl⟩ := W _ (r.pow_left n.succ), W _ (r.pow_left n),
    pow_succ' l n ▸ mul_left_comm N l _, he.pos.dest
  rw [← sum_of_injOn (s := univ.disjSum (Finset.range (N * l ^ n))) _ (((ZMod.val_injective _).comp
    Units.val_injective).sumElim (mul_right_injective₀ (ne l)) fun u y k ↦ L.1.ne_one
    (Nat.eq_one_of_dvd_coprimes (val_coe_unit_coprime u) ⟨y, k⟩ ⟨_, v⟩)).injOn (by
    simp [Set.MapsTo, val_lt]; simp [v, pos]) (fun t d k ↦ by simp [ψ.map_nonunit fun i ↦ k ⟨.inl
    (unitOfCoprime t (.mul_right ((isUnit_iff_coprime ..).1 i) (L.1.coprime_pow_of_not_dvd fun ⟨y,
    e⟩ ↦ k ⟨.inr y, by simp_all [pos]⟩))), by simpa [Nat.mod_eq_iff_lt, ne] using d⟩])
    (by tauto)] at E
  have := congr(G * ↑($E - l ^ (1 + e) * ψ l * $F))
  use w * G; simp only [floorDiff, ↓← _root_.map_neg, ofZMod_apply, fracRep_mk, mul_div,
    Nat.mod_eq_of_lt, val_lt, Int.fract_div_natCast_eq_div_natCast_mod]; norm_cast
  simp [-natCast_val, mul_left_comm a, v, Nat.mul_div_mul_left, pos, two_mul, add_mul, sub_mul] at *
  nth_rw 2 [← neg_bijective.sum_comp]
  simp [← o, ← mul_assoc, ← mul_pow, @ringChar.dvd (QuotSpan (l ^ n.succ : O)) _ (N * l ^ n.succ)
    (by simp [H]), mul_sum, mul_sub, sum_mul, mul_add] at *; ring_nf at *; grind
```

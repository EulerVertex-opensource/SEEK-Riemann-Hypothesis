---
type: lemma
title: "Pólya–Vinogradov bound for Jacobi sums with negative numerators"
status: draft
source:
  kind: note
depends_on: [lib_polya_vinogradov]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "norm_sum_jacobiSym_le"
  module: "Lib.Analytic.QuadraticTwist.ZeroFreeTwist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean"
  lines: "73-87"
  statement_hash: "0b1b70d279ce"
  proof_hash: "a6c4c1c8819f"
---

## Statement

Let $`m\in\mathbb N`$ satisfy $`m\ne 0`$, and suppose that neither $`m`$ nor $`2m`$ is a square in $`\mathbb N`$. Then for every $`X\in\mathbb N`$,

```math
\left|\sum_{v=1}^{X} \left(\frac{-v}{m}\right)\right| \le 2\sqrt m\,(1+\log m).
```

Here the Jacobi symbol is viewed in $`\mathbb C`$, the absolute value is the complex norm, and $`\log`$ is the real natural logarithm. The factor at $`2`$ in the Jacobi symbol is the principal character modulo $`2`$, which is $`1`$ on odd integers and $`0`$ on even integers. For $`X=0`$ the sum is empty.

## Proof

Write $`m=\prod_pp^{e_p}`$. With the stated convention at $`2`$, the Jacobi symbol is $`\left(\frac am\right)=\prod_{p\mid m}\left(\frac ap\right)^{e_p}`$, where $`\left(\frac{\cdot}{p}\right)`$ is the Legendre symbol for odd $`p`$ and the principal character modulo $`2`$ for $`p=2`$. For each $`p\mid m`$, pull the character $`\left(\frac{\cdot}{p}\right)`$ on $`(\mathbb Z/p\mathbb Z)^\times`$ back to $`(\mathbb Z/m\mathbb Z)^\times`$ along reduction modulo $`p`$. The product of the $`e_p`$-th powers of these pullbacks is a character on the units, where its value at $`a`$ is $`\left(\frac am\right)`$. If $`\gcd(a,m)>1`$, some $`p\mid m`$ divides $`a`$, so $`\left(\frac ap\right)=0`$ and $`e_p>0`$. Thus the Jacobi symbol also vanishes on every nonunit, and the zero extension of the product gives a complex Dirichlet character $`\chi`$ modulo $`m`$ with $`\chi(a)=\left(\frac am\right)`$ for every integer $`a`$. The symbol is completely multiplicative in the numerator and $`\chi(-1)=\pm1`$, so

```math
\left|\sum_{v=1}^{X}\left(\frac{-v}{m}\right)\right|=|\chi(-1)|\left|\sum_{v=1}^{X}\chi(v)\right|=\left|\sum_{v=1}^{X}\chi(v)\right|.
```

The [Pólya–Vinogradov inequality with an explicit constant](../library/montgomery_vaughan_2007/assets/lib_polya_vinogradov.md), with $`q=m`$, bounds the last sum by $`2\sqrt m(1+\log m)`$ for every nonprincipal character modulo $`m`$, primitive or not. So it remains to check $`\chi\ne1`$, which is where the two non-square hypotheses enter. Write $`m=c^2b`$ with $`b`$ squarefree. If $`b=1`$, then $`m`$ is a square, and if $`b=2`$, then $`2m=(2c)^2`$ is a square; both are excluded. Hence $`b`$ has an odd prime factor $`p`$, and $`e_p=2v_p(c)+1`$ is odd. By the Chinese remainder theorem choose $`a`$ that is a quadratic nonresidue modulo $`p`$ and satisfies $`a\equiv1\pmod{q^{e_q}}`$ for every prime $`q\ne p`$ dividing $`m`$. Then $`a`$ is prime to $`m`$, every factor at $`q\ne p`$ equals $`1`$ (at $`q=2`$ because $`a`$ is odd), and $`\chi(a)=(-1)^{e_p}=-1`$. So $`\chi`$ is not principal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean#L73-L87)

```lean
/-- If m ≥ 1 and neither m nor 2m is a square, then |∑_{1 ≤ v ≤ X} (−v/m)| ≤ 2√m (1 + log m) for
all X; the factor at 2 of the Jacobi symbol is the principal character. -/
lemma norm_sum_jacobiSym_le {m} (hm : m ≠ 0) (h : ¬IsSquare m) (h' : ¬IsSquare (2 * m)) (X : ℕ) :
    ‖∑ v ∈ Ioc 0 X, (J(-v | m) : ℂ)‖ ≤ 2 * √m * (1 + .log m) := by
  choose ψ E using @induction_on_primes (fun b ↦ ∃ ψ : DirichletCharacter ℂ b, b ≠ 0 → ∀ v : ℤ,
    ψ v = J(v | b)) (by simp) ⟨1, by simp [@Subsingleton.eq_one (ZMod 1)]⟩ fun p _ hp ⟨ψ, _⟩ ↦
    mul_comm _ p ▸ ⟨@quadTwist _ ψ _ ⟨hp⟩, by simp_all [quadTwist_apply, mul_right', to_jacobiSym]⟩
  grw [← @polya_vinogradov m ⟨hm⟩ (ψ m) (fun e ↦ ?_) X]
  · obtain k | k := (ψ m).even_or_odd <;> simp [← E, hm, k.eval_neg]
  obtain ⟨a, c, rfl, ha⟩ := m.sq_mul_squarefree
  obtain ⟨_ | _ | k, rfl⟩ | ⟨p, hp, ⟨b, rfl⟩, o⟩ := a.eq_two_pow_or_exists_odd_prime_and_dvd
  exacts [h ⟨c, by ring⟩, h' ⟨2 * c, by ring⟩, by grind [squarefree_pow_iff],
    @quadTwist_ne_one b (ψ b) p ⟨hp⟩ (by grind) (by grind [Nat.squarefree_mul_iff])
    ((@changeLevel_eq_one_iff _ _ _ _ ⟨hm⟩ _ (by simp [mul_comm])).1 (MulChar.ext fun u ↦ by
    have := congr($e (u.1.cast : ℤ))
    rw [changeLevel_eq_cast_of_dvd, ← intCast_cast, quadTwist_apply]
    simp_all [to_jacobiSym, ↓E, mul_right', sq, ← Int.cast_mul]; grind [trichotomy]))]
```

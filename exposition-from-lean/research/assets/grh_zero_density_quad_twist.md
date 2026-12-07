---
type: lemma
title: "Zero-density bound for quadratic twists by primes d ≡ 7 (mod 8)"
status: draft
source:
  kind: note
depends_on: [grh_three_lines_bound_of_l_function_eq_zero, grh_sum_theta_tail_integral_le, grh_entire_l_ne_zero, grh_exists_is_primitive_change_level_eq]
uses_definitions: [grh_entire_l, grh_theta_tail_integral, grh_gaussian_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zero_density_quadTwist"
  module: "Lib.Analytic.QuadraticTwist.ZeroFreeTwist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean"
  lines: "147-187"
  statement_hash: "deb866a50af9"
  proof_hash: "457240f312ff"
---

## Statement

Notation. For $`q\ge1`$ and a Dirichlet character $`\chi`$ modulo $`q`$, $`L(\chi,s)`$ is the Dirichlet $`L`$-function of $`\chi`$. This is the meromorphic continuation of $`\sum_{n\ge1}\chi(n)n^{-s}`$, with $`\chi(n)=0`$ when $`\gcd(n,q)>1`$, so it is the $`L`$-function at level $`q`$ and not necessarily the primitive one. The [pole-removed](../definitions/grh_entire_l.md) $`L`$-function $`L^{\mathrm{ent}}(\chi,\cdot)`$ equals $`L(\chi,\cdot)`$ if $`\chi\ne1`$. If $`\chi=1`$ it equals $`L_1^{(q)}`$, the entire continuation of $`(s-1)L(\mathbf 1_q,s)`$. For a prime $`d`$ and a character $`\xi`$ modulo $`N`$, the quadratic twist $`\xi\chi_K`$ is the character modulo $`Nd`$ given by $`n\mapsto\xi(n)\left(\frac{n}{d}\right)`$: the product of the characters modulo $`Nd`$ induced by $`\xi`$ and by the Legendre symbol $`\chi_K=\left(\frac{\cdot}{d}\right)`$.

Theorem. Fix $`N\ge1`$, a complex Dirichlet character $`\xi`$ modulo $`N`$, a real $`\eta>0`$ and a real $`y`$. For $`x\in\mathbb N`$ let $`S(x)`$ be the set of $`d\in\mathbb N`$ with $`0< d\le x`$, $`d`$ prime, $`d\equiv7\pmod 8`$, $`\gcd(N,d)=1`$, and such that there is $`s\in\mathbb C`$ with $`\mathrm{Re}s\ge\tfrac12+9\eta`$, $`|\mathrm{Im}s|\le y`$ and $`L^{\mathrm{ent}}(\xi\chi_K,s)=0`$, where $`\chi_K`$ is the Legendre symbol modulo this $`d`$. Then $`\#S(x)=O(x^{1-\eta/2})`$ as $`x\to\infty`$ through $`\mathbb N`$. That is, there are $`A`$ and $`x_0`$ with $`\#S(x)\le A\,x^{1-\eta/2}`$ for every natural $`x\ge x_0`$. Here $`A`$ and $`x_0`$ may depend on $`N`$, $`\xi`$, $`\eta`$ and $`y`$.

## Proof

Named inputs, used exactly as their statements give them. Write

```math
I_{j,c}(r)=\int_{t>r}\Bigl|\sum_{n\ge1}c(n)(nt)^je^{-\pi(nt)^2}\Bigr|\,\frac{dt}{\sqrt t}
```

for the [weighted tail integral](../definitions/grh_theta_tail_integral.md), and $`\mathcal M g_j`$ for the Mellin transform of $`t^je^{-\pi t^2}`$. Write $`\left(\frac{a}{n}\right)`$ for the Jacobi symbol; $`\left(\frac{a}{2}\right)=1`$ for odd $`a`$.

(A) The [three-lines bound](grh_three_lines_bound_of_l_function_eq_zero.md) at an $`L`$-function zero. For each $`j\in\{0,1\}`$ there is $`D_j`$ such that: for every $`\eta>0`$, $`T>0`$, $`q\ge1`$, primitive $`\chi\ne1`$ modulo $`q`$ with $`\chi(-1)=(-1)^j`$ and $`q\le T^2`$, and every $`s`$, if $`I_{j,\chi}(1/T)+I_{j,\chi\mu}(1/T)\le T^{2\eta}`$, $`L(\chi,s)=0`$ and $`\tfrac12+9\eta\le\mathrm{Re}s\le1`$, then $`|\mathcal M g_j(s)|^2\le D_j/T^{2\eta}`$.

(B) The [sum of Jacobi-twisted tail integrals](grh_sum_theta_tail_integral_le.md). For each $`j`$ and $`\eta>0`$ there is $`C`$ such that for every $`T>0`$, every $`X\in\mathbb N`$ with $`X\le T^2`$ and every $`c\colon\mathbb N\to\mathbb C`$ with $`|c(n)|\le1`$:

```math
\sum_{v=1}^{X}I_{j,c_v}(1/T)\le C\,T^{2+\eta},\qquad c_v(n)=c(n)\left(\frac{-v}{n}\right).
```

(C) The positive lower bound for the Gaussian Mellin transform on compact sets. On any compact set $`K\subset\{\mathrm{Re}s>0\}`$, there is $`c>0`$ with $`|\mathcal M g_j(s)|\ge c`$ for all $`s\in K`$. Indeed, for $`\mathrm{Re}s>0`$ and $`j\in\{0,1\}`$, substituting $`u=\pi t^2`$ (so $`t=(u/\pi)^{1/2}`$ and $`dt=\tfrac12\pi^{-1/2}u^{-1/2}\,du`$) into $`\mathcal M g_j(s)=\int_0^\infty t^j e^{-\pi t^2}t^{s-1}\,dt`$ gives

```math
\mathcal M g_j(s)=\int_0^\infty t^{s+j-1}e^{-\pi t^2}\,dt=\frac{1}{2}\pi^{-(s+j)/2}\Gamma\!\left(\frac{s+j}{2}\right).
```

Since $`\mathrm{Re}((s+j)/2)>0`$ on $`\{\mathrm{Re}s>0\}`$, the gamma factor $`\Gamma((s+j)/2)`$ and the exponential factor $`\pi^{-(s+j)/2}`$ are both holomorphic and nowhere zero there. Hence $`|\mathcal M g_j|`$ is continuous and strictly positive on $`\{\mathrm{Re}s>0\}`$. If $`K`$ is nonempty, $`|\mathcal M g_j|`$ attains a positive minimum $`c>0`$ on $`K`$; if $`K`$ is empty, any $`c>0`$ works vacuously.

Other inputs: every Dirichlet character is induced by a primitive one, the [nonvanishing of the pole-removed](grh_entire_l_ne_zero.md) $`L`$-function on $`\mathrm{Re}s\ge1`$, the value of the quadratic twist at an integer, the non-principality of the quadratic twist (which needs $`d\ne2`$ and coprimality), the nonvanishing of a finite product of Euler factors, the norm bound for a character times the Möbius function, and the formula for the $`L`$-function of an induced character together with the facts on conductors.

Step 0 (reduce to a primitive character). Write $`\xi=\psi^{(N)}`$, the character modulo $`N`$ induced by $`\psi`$, where $`\psi`$ is a primitive character modulo $`M`$, $`M\mid N`$ and $`M\ge1`$. Since $`\psi(-1)=\pm1`$, choose $`j\in\{0,1\}`$ with $`\psi(-1)=-(-1)^j`$: take $`j=1`$ if $`\psi`$ is even and $`j=0`$ if $`\psi`$ is odd. Let $`D=D_j`$ from (A) and $`C`$ from (B) for this $`j`$ and $`\eta`$. Let $`c>0`$ come from (C) with the compact set $`R=[\tfrac12,1]\times[-y,y]`$, which lies in $`\{\mathrm{Re}s>0\}`$. If $`y<0`$, $`R`$ is empty and any $`c>0`$ works.

Step 1 (choice of $`x`$ and $`T`$). Since $`\eta>0`$, $`x^\eta\to\infty`$, so for all large $`x\in\mathbb N`$ we have $`x^\eta>D/c^2`$ and $`x>0`$. Fix such an $`x`$ and put $`T=\sqrt{Mx}>0`$, so $`T^2=Mx\ge x`$. We show $`\#S(x)\le 2C\,M^{1-\eta/2}x^{1-\eta/2}`$, which gives the $`O`$-bound. Multiplying by $`T^{2\eta}>0`$, it suffices to show

```math
\sum_{0< d\le x}\mathbf 1_{S(x)}(d)\,T^{2\eta}\le 2C\,(Mx)^{1-\eta/2}\,T^{2\eta}=2C\,T^{2+\eta}.
```

The equality holds because $`T^{2-\eta}=(T^2)^{1-\eta/2}=(Mx)^{1-\eta/2}`$.

Step 2 (termwise bound). For each $`0< d\le x`$ we claim

```math
\mathbf 1_{S(x)}(d)\,T^{2\eta}\le I_{j,a_d}(1/T)+I_{j,b_d}(1/T),\qquad a_d(n)=\psi(n)\left(\frac{-d}{n}\right),\quad b_d(n)=\psi(n)\mu(n)\left(\frac{-d}{n}\right).\qquad(*)
```

If $`d\notin S(x)`$, the left side is $`0`$ and the right side is a sum of integrals of nonnegative functions. Now sum $`(*)`$ over $`d`$. Apply (B) twice with $`X=x\le T^2`$, once with $`c=\psi`$ ($`|\psi(n)|\le1`$) and once with $`c=\psi\mu`$ ($`|\psi(n)\mu(n)|\le1`$). The right side totals at most $`2C\,T^{2+\eta}`$, which is Step 1.

Step 3 (proof of $`(*)`$ when $`d\in S(x)`$). Let $`d`$ be prime with $`d\equiv7\pmod 8`$, $`\gcd(N,d)=1`$, and let $`s`$ satisfy $`\mathrm{Re}s\ge\tfrac12+9\eta`$, $`|\mathrm{Im}s|\le y`$ and $`L^{\mathrm{ent}}(\xi\chi_K,s)=0`$. Argue by contradiction: assume the right side of $`(*)`$ is $`< T^{2\eta}`$. We will derive $`x^\eta\le D/c^2`$, which contradicts Step 1.

(a) Since $`M\mid N`$, $`\gcd(M,d)=1`$. Since $`d\ne2`$, the non-principality of the quadratic twist gives $`\varphi\chi_K\ne1`$ for every character $`\varphi`$ modulo $`M`$; in particular for $`\varphi=\psi`$ and $`\varphi=1`$. By the nonvanishing of the pole-removed $`L`$-function, $`\mathrm{Re}s\le1`$.

(b) Unfolding the definition of the twist and using transitivity of induction of characters, $`\xi\chi_K`$ is the character $`\chi^{(Nd)}`$ modulo $`Nd`$ induced by $`\chi:=\psi\chi_K`$, a character modulo $`Md`$. This induced character is $`\ne1`$ because $`\chi\ne1`$, so $`L^{\mathrm{ent}}(\xi\chi_K,\cdot)=L(\chi^{(Nd)},\cdot)`$. The formula for the $`L`$-function of an induced character gives $`L(\chi^{(Nd)},s)=L(\chi,s)\prod_{p\mid Nd}(1-\chi(p)p^{-s})`$. The product is nonzero because $`\mathrm{Re}s\ge\tfrac12\ne0`$ (nonvanishing of the Euler factors). Hence $`L(\chi,s)=0`$.

(c) Parity. By the value of the quadratic twist at an integer, $`\chi(-1)=\psi(-1)\left(\frac{-1}{d}\right)`$. Since $`d\equiv3\pmod 4`$, $`\left(\frac{-1}{d}\right)=-1`$. So $`\chi(-1)=-\psi(-1)=(-1)^j`$.

(d) Coefficients. For $`n\ge1`$ we show $`\chi(n)=\psi(n)\left(\frac{-d}{n}\right)`$. By the value of the quadratic twist at an integer, $`\chi(n)=\psi(n)\left(\frac{n}{d}\right)`$. Write $`n=2^km`$ with $`m`$ odd. Since $`d\equiv7\pmod 8`$, $`\left(\frac{2}{d}\right)=1`$, so $`\left(\frac{n}{d}\right)=\left(\frac{m}{d}\right)`$. Jacobi reciprocity with $`d\equiv3\pmod 4`$ gives $`\left(\frac{m}{d}\right)=(-1)^{(m-1)/2}\left(\frac{d}{m}\right)=\left(\frac{-1}{m}\right)\left(\frac{d}{m}\right)=\left(\frac{-d}{m}\right)`$. Since $`-d`$ is odd, $`\left(\frac{-d}{2}\right)=1`$, so $`\left(\frac{-d}{n}\right)=\left(\frac{-d}{m}\right)`$. Hence $`\chi(n)=\psi(n)\left(\frac{-d}{n}\right)`$, and also $`\chi(n)\mu(n)=\psi(n)\mu(n)\left(\frac{-d}{n}\right)`$. Theta series only involve $`n\ge1`$, so the assumption becomes $`I_{j,\chi}(1/T)+I_{j,\chi\mu}(1/T)< T^{2\eta}`$.

(e) Primitivity of $`\chi`$ (level $`q=Md`$). Let $`\psi'`$ and $`\lambda'`$ be the characters modulo $`Md`$ induced by $`\psi`$ and by $`\left(\frac{\cdot}{d}\right)`$, so $`\chi=\psi'\lambda'`$. For characters at the same level, $`\mathrm{cond}(\alpha\beta)\mid\mathrm{lcm}(\mathrm{cond}\alpha,\mathrm{cond}\beta)\mid\mathrm{cond}\alpha\cdot\mathrm{cond}\beta`$. Take $`\beta=\mathbf 1_M\chi_K=\lambda'`$, the twist of the trivial character $`\mathbf 1_M`$ modulo $`M`$. Then $`\chi\beta^{-1}=\psi'`$, so $`M=\mathrm{cond}\psi=\mathrm{cond}\psi'`$ divides $`\mathrm{cond}\chi\cdot\mathrm{cond}\lambda'`$, and $`\mathrm{cond}\lambda'\mid d`$. Take $`\beta=\psi'`$. Then $`\chi\psi'^{-1}=\lambda'`$, so $`\mathrm{cond}\lambda'`$ divides $`\mathrm{cond}\chi\cdot M`$. Since $`\lambda'\ne1`$ (part (a)), $`\mathrm{cond}\lambda'\ne1`$, and $`\mathrm{cond}\lambda'\mid d`$ with $`d`$ prime, so $`\mathrm{cond}\lambda'=d`$. Because $`\gcd(M,d)=1`$, we get $`M\mid\mathrm{cond}\chi`$ and $`d\mid\mathrm{cond}\chi`$, hence $`Md\mid\mathrm{cond}\chi`$. Also $`\mathrm{cond}\chi\mid Md`$, so $`\mathrm{cond}\chi=Md`$ and $`\chi`$ is primitive.

(f) Conclusion. We have $`T>0`$ and $`q=Md\le Mx=T^2`$ ($`d\le x`$). Together with (a)–(e), all hypotheses of (A) hold, so $`|\mathcal M g_j(s)|^2\le D/T^{2\eta}`$. Now $`s\in R`$: $`\tfrac12\le\tfrac12+9\eta\le\mathrm{Re}s\le1`$ and $`|\mathrm{Im}s|\le y`$. By (C), $`c^2\le|\mathcal M g_j(s)|^2\le D/T^{2\eta}`$, so $`T^{2\eta}\le D/c^2`$. Since $`x\le T^2`$ and $`\eta>0`$, $`x^\eta\le(T^2)^\eta=T^{2\eta}\le D/c^2`$. This contradicts $`x^\eta>D/c^2`$, which proves $`(*)`$.

Steps 1–3 give $`\#S(x)\le 2C\,M^{1-\eta/2}x^{1-\eta/2}`$ for all large $`x\in\mathbb N`$, which is the claimed bound. ∎

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean#L147-L187)

```lean
/-- Zero-density bound for quadratic twists: for ξ mod N, η > 0 and real y, only O(x^{1−η/2})
primes d ≤ x, d ≡ 7 mod 8, d ∤ N, have a zero of L(s, ξ·(·/d)) with Re s ≥ 1/2 + 9η, |Im s|
≤ y.

Known result: Zero density for quadratic twists by mean values over real characters. -/
lemma zero_density_quadTwist (hη : 0 < η) (y : ℝ) : (fun x : ℕ ↦ (#{d ∈ Ioc 0 x |
    ∃ _ : Fact d.Prime, d % 8 = 7 ∧ N.Coprime d ∧ ∃ s, 1 / 2 + 9 * η ≤ re s ∧ |im s| ≤ y ∧
    entireL (quadTwist ξ d) s = 0} : ℝ)) =O[atTop] fun x ↦ (x : ℝ) ^ (1 - η / 2) := by
  obtain ⟨M, f, ψ, _, e, rfl⟩ := exists_isPrimitive_changeLevel_eq ξ
  obtain ⟨j, hp⟩ : ∃ j : Fin 2, ψ (-1) = -(-1) ^ j.1 := by simpa using! ψ.even_or_odd.symm
  obtain ⟨⟨K, hK⟩, ⟨C, hC⟩, c, c0, hc⟩ := three_lines_bound_of_LFunction_eq_zero j,
    sum_thetaTailIntegral_le j hη, @exists_pos_le_norm_gaussianMellin j
    (.Icc 2⁻¹ 1 ×ℂ .Icc (-y) y) (isCompact_Icc.reProdIm isCompact_Icc) (by grind [mem_reProdIm])
  refine .of_bound (2 * C * M ^ (1 - η / 2)) ((((tendsto_rpow_atTop hη).eventually_gt_atTop
    (K / c ^ 2)).natCast_atTop.and (Ioi_mem_atTop 0)).mono fun x ⟨hx, x0⟩ ↦ ?_)
  obtain ⟨T, T0, hT⟩ : ∃ T > 0, T ^ 2 = (M * x : ℝ) := ⟨√_, by simpa, sq_sqrt (by simp)⟩
  have hX : x ≤ T ^ 2 := by simp [succ_le_iff, *]
  rw [Real.norm_natCast, ← mul_le_mul_iff_left₀ (rpow_pos_of_pos T0 (2 * η)), ← nsmul_eq_mul,
    ← sum_const, sum_filter]
  refine .trans (sum_le_sum fun d hd ↦ ?_) ((sum_add_distrib.trans_le (add_le_add (hC T T0 x hX
    (ψ ·) (by simp)) (hC T T0 x hX _ (norm_mul_moebius_le_one ψ)))).trans_eq (by simp (disch :=
    bound) [mul_assoc, abs_of_nonneg, ← mul_rpow, ← hT, ← rpow_natCast_mul, ← rpow_add]; ring_nf))
  split <;> [obtain ⟨_, h8, co, s, s₀, s₁, z⟩ := ‹_›; positivity]
  contrapose! hx
  obtain ⟨h, r⟩ := co.of_dvd_left f, le_of_not_ge (entireL_ne_zero _ · z)
  have h1 ξ := quadTwist_ne_one ξ d (by omega) h
  simp [entireL, h1, show quadTwist (ψ.changeLevel f) d = (quadTwist ψ d).changeLevel (by gcongr) by
    simp [quadTwist, ← changeLevel_trans], LFunction_changeLevel,
    prod_euler_factor_ne_zero _ (by bound : s.re ≠ 0)] at z
  grw [hX, ← rpow_natCast_mul, le_div_comm₀, hc s ⟨⟨by bound, r⟩, abs_le.1 s₁⟩, hK hη _ (h1 ψ) (by
    simpa (disch := omega) [hp, legendreSym.at_neg_one, ↓χ₄_nat_three_mod_four] using
    quadTwist_apply ψ d (-1)) T0 (by simp [hT, mem_Ioc.1 hd])] <;> try bound
  -- reciprocity and `(2/d) = 1` give `(n/d) = (-d/n)`
  · have E {n : ℕ} (h : n ≠ 0) : quadTwist ψ d n = ψ n * J(-d | n) := by
      let ⟨k, m, hm, e⟩ := exists_eq_two_pow_mul_odd h
      simpa [hm.pos.ne', mul_left, pow_left, at_two, qrSign, mul_right', pow_right, mod_left (-d) 2,
        *, Int.odd_iff.1, jacobiSym.neg, to_jacobiSym, quadratic_reciprocity' hm, ← natCast_mod,
        odd_iff, (by omega : d % 2 = 1 ∧ d % 4 = 3)] using quadTwist_apply ψ d n
    simpa [thetaTailIntegral, gaussianTheta, E, mul_right_comm] using hx.le
  -- the twist of a primitive character by the Legendre symbol of a new prime is primitive
  clear * - e h h1
  have H B := (conductor_mul_dvd_lcm_conductor (quadTwist ψ d) B⁻¹).trans (Nat.lcm_dvd_mul ..)
  obtain := H (quadTwist 1 d), H (ψ.changeLevel ⟨d, rfl⟩), h1 1,
    (@quadTwist 1 1 d _).conductor_dvd_level, (quadTwist ψ d).conductor_dvd_level.antisymm
  simp_all [quadTwist, dvd_prime Fact.out, mul_comm, h.dvd_mul_left, eq_one_iff_conductor_eq_one,
    h.symm.dvd_mul_left, conductor_inv, h.mul_dvd_of_dvd_of_dvd, conductor_changeLevel, IsPrimitive]
```

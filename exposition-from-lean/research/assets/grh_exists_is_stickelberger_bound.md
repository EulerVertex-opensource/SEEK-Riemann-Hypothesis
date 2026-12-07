---
type: lemma
title: "Existence of an explicit Stickelberger bound"
status: draft
source:
  kind: note
depends_on: [lib_dirichlet_l_trivial_zeros_imprimitive, grh_voronoi_congruence]
uses_definitions: [grh_is_stickelberger_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isStickelbergerBound"
  module: "Lib.Cyclotomic.Voronoi.StickelbergerInteger"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Voronoi/StickelbergerInteger.lean"
  lines: "70-117"
  statement_hash: "82000c204a92"
  proof_hash: "f506b31a8dc1"
---

## Statement

Let $`N,e\in\mathbb N`$ with $`N\ne0`$ and $`e\ne0`$. There exists $`X\in\mathbb N`$ with $`X\ne0`$ and $`X\le 2^{(N+e+3)^6}`$ satisfying both of the following conditions.

For every prime $`\ell\in\mathbb N`$, there exists $`c\in\mathbb N`$ such that $`c\equiv1\pmod N`$, $`\gcd(\ell,c)=1`$, and

```math
(c^e-1)(c^{e+1}-1)\mid X
```

in $`\mathbb N`$, where subtraction is truncated at zero.

For every $`c\in\mathbb N`$ with $`c\equiv1\pmod N`$, every characteristic-zero integral domain $`O`$ (in the base universe of sets), and every $`O`$-valued Dirichlet character $`\psi`$ modulo $`N`$ with $`\psi(-1)=-(-1)^e`$, there exists $`w\in O`$ such that for every $`m\in\mathbb N`$ with $`m\ne0`$ and $`\gcd(m,c)=1`$,

```math
m\mid (c^{e+1}-1)X-2w\sum_{a=0}^{Nm-1}\left\lfloor\frac{ca}{Nm}\right\rfloor a^e\psi(a)
```

in $`O`$. Here $`\psi(a)`$ means evaluation on the residue class of $`a`$ modulo $`N`$, and the integer scalars in the last display are mapped into $`O`$.

## Proof

Write $`r=e+1`$ and $`D=(e+3)!(e+2)N`$. Let $`B_j`$ denote the $`j`$th Bernoulli polynomial. The integrality of Bernoulli polynomials after scaling, with index $`e+2`$, gives $`P\in\mathbb Z[x]`$ whose image in $`\mathbb Q[x]`$ is $`(e+3)!N^{e+2}B_{e+2}(x/N)`$. Put $`b=P'`$. The Bernoulli derivative and translation identities give

```math
b(x)=DN^e B_r(x/N),\qquad P(x+N)-P(x)=Dx^r.
```

The first identity can be evaluated over $`\mathbb R`$ or $`\mathbb C`$. The second is an identity of integral polynomials, since it holds after the injective map to $`\mathbb Q[x]`$.

Let $`G=(\mathbb Z/N\mathbb Z)^\times`$ and write $`\bar t`$ for the representative of a residue $`t`$ in $`\{0,\ldots,N-1\}`$. Define the integer-valued function and the integer matrix

```math
g(t)=2b(\bar t)+(-1)^e\mathbf 1_{t=1}+\mathbf 1_{t=-1},\qquad T_{s,t}=g(t/s)\quad(s,t\in G).
```

For any commutative ring $`R`$ and $`R`$-valued Dirichlet character $`\chi`$ modulo $`N`$, let $`T_R`$ be the image of $`T`$ over $`R`$ and let $`v_\chi(s)=\chi(s)`$. Substituting $`t=su`$ in the matrix-vector product and using multiplicativity gives

```math
T_Rv_\chi=\lambda_\chi v_\chi,\qquad \lambda_\chi=\sum_{u\in G}\chi(u)g(u).
```

A Dirichlet character vanishes on nonunits, so the sum defining $`\lambda_\chi`$ can also run over all residues modulo $`N`$.

For $`R=\mathbb C`$, the Hurwitz-zeta expression for the Dirichlet $`L`$-function and the values of the Hurwitz zeta function at nonpositive integers give

```math
L(\chi,-e)=-\frac{N^e}{r}\sum_{a=0}^{N-1}\chi(a) B_r(a/N).
```

Here the prefactor in the Hurwitz-zeta expression at $`-e`$ is $`N^e`$, and each Hurwitz value contributes $`-B_r(a/N)/r`$. The representative $`a=0`$ can equally be represented by $`a=N`$ in this expression, since $`B_r(1)-B_r(0)=r0^{r-1}=0`$ for $`r\ge2`$. Consequently

```math
\lambda_\chi=-2DrL(\chi,-e)+(-1)^e+\chi(-1).
```

If $`\chi(-1)=(-1)^e`$, then the [trivial zeros of Dirichlet](../library/washington_cyclotomic_fields/assets/lib_dirichlet_l_trivial_zeros_imprimitive.md) $`L`$-functions at negative integers give $`L(\chi,-e)=0`$, and $`\lambda_\chi=2(-1)^e`$ is nonzero. Otherwise $`\chi(-1)=-(-1)^e`$, since $`\chi(-1)^2=1`$. The last two terms cancel, and the same $`L`$-value criterion gives $`L(\chi,-e)\ne0`$. Hence $`\lambda_\chi\ne0`$ in both cases. Every complex character of $`G`$ extends by zero on nonunits to a Dirichlet character. Their vectors span $`\mathbb C^G`$: for each $`a\in G`$, character orthogonality gives $`\sum_\chi \chi(a^{-1})v_\chi=|G|\mathbf 1_{\{a\}}`$. Thus $`T_{\mathbb C}`$ is surjective, since each spanning vector is an eigenvector with nonzero eigenvalue. It follows that $`\delta=\det T`$ is a nonzero integer.

Set $`c_1=1+N`$, $`c_2=1+2N`$, $`A_i=(c_i^e-1)(c_i^{e+1}-1)`$ for $`i=1,2`$, and $`X=A_1A_2|\delta|`$. Both $`A_i`$ are positive. For a prime $`\ell`$, choose $`c_1`$ if $`\ell\nmid c_1`$. If $`\ell\mid c_1`$, choose $`c_2=2c_1-1`$, which is congruent to $`-1`$ modulo $`\ell`$. In either case the chosen $`c_i`$ is congruent to $`1`$ modulo $`N`$, is coprime to $`\ell`$, and has $`A_i\mid X`$.

Now fix $`c,O,\psi`$ as in the second condition. With the eigenvalue formula over $`O`$, the assumed parity gives

```math
\lambda_\psi=2\sum_{t=0}^{N-1}\psi(t)b(t).
```

Applying the adjugate of $`T_O`$ to $`T_Ov_\psi=\lambda_\psi v_\psi`$ and taking the coordinate at $`1\in G`$ gives $`\delta=\lambda_\psi(\mathrm{adj}(T_O)v_\psi)(1)`$ in $`O`$, because $`v_\psi(1)=1`$ and the determinant commutes with the map from $`\mathbb Z`$ to $`O`$. Define

```math
u=A_1A_2\mathrm{sgn}(\delta)(\mathrm{adj}(T_O)v_\psi)(1),\qquad w=uDrc^e.
```

Then $`u\lambda_\psi=X`$ in $`O`$, and $`w`$ is independent of $`m`$.

For any allowed $`m`$, put $`f=Nm`$, and define in $`O`$

```math
S=\sum_{a=0}^{f-1}\psi(a)a^r,\qquad F=\sum_{a=0}^{f-1}\left\lfloor\frac{ca}{f}\right\rfloor a^e\psi(a).
```

Expand $`P(t+f)=P(t)+fb(t)+f^2Q_t`$ with $`Q_t\in\mathbb Z`$. Indeed, in the binomial expansion of each monomial, the term linear in $`f`$ contributes to $`fP'(t)`$ and all terms of higher order contain $`f^2`$. Set $`E=\sum_{t=0}^{N-1}\psi(t)Q_t`$. The sum of $`\psi(a)P(a)`$ over $`0\le a< N+f`$ can be split after its first $`N`$ terms or after its first $`f`$ terms. Because $`N`$ and $`f`$ are periods of $`\psi`$, these splits give respectively

```math
\begin{aligned}
&\sum_{t=0}^{N-1}\psi(t)P(t)+\sum_{a=0}^{f-1}\psi(a)P(a+N),\\
&\sum_{a=0}^{f-1}\psi(a)P(a)+\sum_{t=0}^{N-1}\psi(t)P(t+f).
\end{aligned}
```

Equating them and using the polynomial identities yields

```math
DS=f\sum_{t=0}^{N-1}\psi(t)b(t)+f^2E,\qquad 2uDS=fX+2uf^2E.
```

The hypotheses $`f=Nm\ne0`$, $`\gcd(m,c)=1`$, and $`c\equiv1\pmod N`$ allow [Voronoi's congruence for Dirichlet-character-twisted power sums](grh_voronoi_congruence.md). Upon indexing residues modulo $`f`$ by their representatives, it gives some $`v\in O`$ with $`(c^r-1)S-rc^e f F=f^2v`$. Multiplying by $`2uD`$ and substituting the expression for $`2uDS`$ gives

```math
f\bigl((c^r-1)X-2wF\bigr)=2uf^2\bigl(Dv-(c^r-1)E\bigr).
```

Since $`O`$ has characteristic zero, $`f`$ has nonzero image in $`O`$. Cancel $`f`$ in the domain $`O`$. The right-hand side after cancellation is a multiple of $`f=Nm`$, proving the required divisibility by $`m`$.

To bound $`X`$, put $`M=DN^e r!`$. The Fourier expansion of the Bernoulli polynomials gives, for $`0\le x\le1`$ and $`r\ge2`$,

```math
|B_r(x)|\le\frac{2r!}{(2\pi)^r}\sum_{k=1}^{\infty}k^{-r}\le\frac{4r!}{(2\pi)^r}<17r!.
```

The first inequality uses the unit modulus of the exponential at each positive and negative frequency. The second uses $`k^{-r}\le k^{-2}`$ and $`\sum_{k\ge1}k^{-2}\le2`$, which follows by comparison with the telescoping sum of $`1/(k(k-1))`$ for $`k\ge2`$. Thus $`|b(t)|<17M`$ for $`0\le t\le N`$. Each matrix entry has absolute value at most $`34M+2\le64M`$, since $`M\ge1`$. If $`h=|G|=\varphi(N)`$, the determinant expansion therefore gives $`|\delta|\le h!(64M)^h`$.

Finally, put $`H=N+e+3\ge5`$. We have $`h\le N\le H`$ and $`c_1,c_2\le2H`$, so $`A_1A_2\le(2H)^{4e+2}`$. Also

```math
M=(e+3)!(e+2)N^{e+1}(e+1)!\le H^{3e+6},\qquad h!\le H^h.
```

Combining these estimates yields

```math
X\le 2^{4e+2+6h}H^{4e+2+(3e+7)h}\le 2^{10H+4H^2+3H^3}.
```

For the second inequality use $`H\le2^H`$, $`4e+2\le4H`$, $`3e+7\le3H`$, and $`h\le H`$. For $`H\ge5`$ the resulting exponent is at most $`5H^3\le H^6`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Voronoi/StickelbergerInteger.lean#L70-L117)

```lean
/-- For N, e ≥ 1 there is an integer 1 ≤ X ≤ 2^{(N+e+3)^6} with the property `IsStickelbergerBound`
N e X. -/
lemma exists_isStickelbergerBound (he : e ≠ 0) : ∃ X ≠ 0, X ≤ 2 ^ (N + e + 3) ^ 6 ∧
  IsStickelbergerBound N e X := by
  obtain ⟨⟨p, hp⟩, _⟩ := smul_bernoulli_mem_lifts N (e + 2), ne N
  let D := (e + 3)! * (e + 2) * N; let b := p.derivative.eval
  let M := D * N ^ e * (e + 1)!
  have (K) [RCLike.{0} K] t : b t = D * N ^ e * aeval (t / N : K) (bernoulli (e + 1)) := by
    have := congr((derivative $hp).aeval (t : K))
    simp [aeval_def, eval₂_comp, derivative_comp, derivative_bernoulli, derivative_pow] at *; grind
  replace hp t : p.eval (N.cast + t) = p.eval t + t ^ (e + 1) * D := by
    qify; replace hp (t : ℤ) := congr(eval ↑t $hp)
    simp_all [D, mul_add, bernoulli_eval_one_add, mul_pow]; field
  let g t := 2 * b (@val N t) + ite (t = 1) ((-1) ^ e) 0 + ite (t = -1) 1 0
  let T := of fun s t : _ˣ ↦ g (t / s).1
  have key O [CommRing O] (ψ : MulChar _ O) : T.map (↑) *ᵥ (ψ ·.1) = (∑ t, ψ t * g t) • (ψ ·.1) :=
    by
    ext s; apply (Equiv.sum_comp (.mulLeft s) _).symm.trans; simp [sum_mul]
    apply sum_of_injOn (↑) <;> simp_all [T, ψ.map_nonunit, IsUnit, Units.val_injective]; grind
  have := (Int.cast_det T).trans_ne (separatingLeft_iff_det_ne_zero.1 (separatingLeft_def.2 fun w h
    ↦ have k χ := (by simpa using (key ℂ χ ▸ h _ :) :).resolve_left (by
    have := (LFunction_neg_nat_eq_zero_iff N e χ he).symm.trans mul_eq_zero
    simp_all [g, mul_add, -natCast_val, toAddCircle_apply, ← mul_sum, val_le,
      mul_left_comm, HurwitzZeta.hurwitzZeta_neg_nat, cast_add_one_ne_zero, ↓unitInterval.div_mem]
    grind [even_or_odd χ, @ne ℂ _ M ⟨by norm_cast; positivity⟩])
    by ext a; simpa [dotProduct, sum_mul, sum_comm, ← mul_sum, mul_assoc, ← map_mul, ne,
      sum_characters_eq, -map_units_inv, Units.val_inj] using congr(∑ χ, $(k χ) * χ a⁻¹)))
  refine ⟨_, by simp_all [tsub_eq_zero_iff_le, add_assoc], ?_, fun l h ↦ (coprime_or_dvd_of_prime
    h _).elim (⟨_, add_modEq_right, ·, _, rfl⟩) (⟨1 + N + N, by simp, .of_dvd_left · (by simp),
    .mul_left ⟨T.det.natAbs, rfl⟩ _⟩), fun c h₃ O _ _ _ χ _ ↦ Dvd.elim (.trans ⟨_, by simpa
    [adjugate_mul, ← Int.cast_det] using (congr(toLin' (T.map (↑)).adjugate $(key O
    χ) 1))⟩ (by simp [← mul_assoc, ← sign_mul_self])) fun u U ↦ ⟨u * D * c ^ e * (e + 1), fun m _ hv
    ↦ (voronoi_congruence N e χ rfl hv h₃).elim fun v _ ↦
    ⟨2 * N * u * (D * v - (c ^ (e + 1) - 1) * ∑ t, χ t *
    p.binomExpansion t.val (N * m)), congr(_ * $U - _).trans (mul_left_cancel₀ (ne ↑(N * m)) ?_)⟩⟩⟩
  have (t) (_ : t ≤ N) : |b t| < M * 17 := by
    have := (@hasSum_one_div_nat_pow_mul_fourier (e + 1) (by lia) (t / N) ·
      |>.norm_le_of_bounded (hasSum_zeta_two.mul_right 6) fun n ↦ by
      grw [norm_mul, norm_add_le]; cases n <;> simp [-Nat.cast_add]; bound [he.pos])
    rify; simp [M, *, field, bernoulliFun] at *
    grw [← one_le_pow₀, pi_lt_four] at this <;> grind [two_le_pi]
  grw [show Int.natAbs _ ≤ _ * (M * 64) ^ _ by
    zify; simpa using T.det_le (abv := .abs) (by simp [T]; grind)]
  trans; apply_rules [tsub_le_self.trans, (factorial_le_pow _).trans,
    pow_le_pow_left', mul_le_mul', Nat.lt_two_pow_self.le]
  simp only [← pow_mul, ← pow_add]; gcongr; grw [totient_le]; lia
  have : ∀ f [NeZero f] F, (range f).sum F = ∑ a, (F (@val f a) : O) | _ + 1, _ => sum_range
  replace U := congr(∑ t ∈ range $(add_comm N (N * m)), χ t * p.eval ↑t)
  simp_all [add_comm (N * _), (p.binomExpansion _ (_ * _)).2, mul_add, g,
    ← mul_assoc, ← sum_mul, ↓sum_range_add, two_mul]; grind
```

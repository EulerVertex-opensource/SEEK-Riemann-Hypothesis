---
type: lemma
title: "Tate’s height bound for torsion translates under pullback"
status: draft
source:
  kind: note
depends_on: [grh_norm_monomial_section_le, grh_sections_le_span_monomial_section, grh_comp_mul_mem_sections, grh_monomial_section_mem, grh_naive_height_spec]
uses_definitions: [grh_naive_height, grh_cm_lattice, grh_cm_lattice_sections, grh_is_appell_humbert, grh_sigma_sign, grh_riemann_form, grh_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.norm_translate_le_naiveHeight_pow"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "190-214"
  statement_hash: "d9126bad94d1"
  proof_hash: "14a2cde7b15a"
---

## Statement

Let $`d\in\mathbb N`$ be prime with $`d\equiv7\pmod 8`$, and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$. Let $`p\in\mathbb N`$ be prime and fix a $`p`$-adic place, meaning a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`C'`$ be another CM lattice for $`d`$. For $`D=C,C'`$, write $`\Lambda_D`$ for its period lattice, $`A_D`$ for its fundamental area, $`\sigma_D`$ for the sigma function of its period pair, and $`\theta_D=(\mathrm{sh}^{(1)}_{D,t_D}\sigma_D)/(\mathrm{sh}^{(1)}_{D,t_D}\sigma_D)(0)`$, where $`t_D`$ is the specified two-torsion representative. Here the twisted translation relative to $`D`$ and the [naive height](../definitions/grh_naive_height.md) are given by
```math
(\mathrm{sh}^{(k)}_{D,y}f)(w)=\exp\!\left(-\frac{k\pi}{A_D}\left(w\overline y+\frac{|y|^2}{2}\right)\right)f(w+y),\qquad
h_{D,\iota_p}(w)=\max\bigl(|\iota_p(\sigma_D(w))|_p,|\iota_p(\theta_D(w))|_p\bigr).
```

Let $`a\in\mathbb C`$, $`g\colon\mathbb C\to\mathbb C`$, and $`N,m\in\mathbb N`$. Assume $`a\Lambda_C\subseteq\Lambda_{C'}`$ and $`a\overline a\,A_C=N A_{C'}`$. For every $`y\in\mathbb C`$ and $`n\in\mathbb N`$ with $`n\ne0`$ and $`ny\in\Lambda_{C'}`$, if $`|\iota_p(g(w))|_p\le h_{C',\iota_p}(w)^m`$ for every $`w\in\mathbb C`$, then for every $`z\in\mathbb C`$,
```math
\bigl|\iota_p\bigl((\mathrm{sh}^{(m)}_{C',y}g)(az)\bigr)\bigr|_p\le h_{C,\iota_p}(z)^{mN}.
```
The lattice and area conditions permit $`a=0`$ and $`N=0`$ together, and the conclusion includes $`m=0`$.

## Proof

Write $`[u]=|\iota_p(u)|_p`$ for $`u\in\mathbb C`$. This is multiplicative and satisfies the triangle inequality. For each CM lattice $`D`$ for $`d`$, the [positivity and exact doubling of the naive height](grh_naive_height_spec.md) gives $`h_{D,\iota_p}(w)>0`$ and $`h_{D,\iota_p}(2w)=h_{D,\iota_p}(w)^4`$ for all $`w\in\mathbb C`$.

First, if $`F\in\Theta_D(k)`$, the space of [theta sections of degree](../definitions/grh_cm_lattice_sections.md) $`k`$, there is a constant $`B\ge1`$ such that $`[F(w)]\le B h_{D,\iota_p}(w)^k`$ for all $`w`$. Indeed, by [monomial spanning of theta sections](grh_sections_le_span_monomial_section.md), $`F`$ is a finite complex linear combination of the monomial sections of degree $`k`$. By the $`p`$-adic [norm bound for a monomial section](grh_norm_monomial_section_le.md), each such monomial section $`M_j`$ satisfies $`[M_j(w)]\le h_{D,\iota_p}(w)^k`$. If the coefficients are $`c_j`$, the triangle inequality gives the desired estimate with $`B=\max(1,\sum_j[c_j])`$.

Fix $`y,n`$ as in the statement and put $`k=2n>0`$. We obtain a uniform bound for each of the two functions $`f=\sigma_{C'}`$ and $`f=\theta_{C'}`$ after twisted translation and pullback. In fact, since [the theta monomial is a section of degree](grh_monomial_section_mem.md) $`a+2b+3c`$, we have $`f^k\in\Theta_{C'}(k)`$, using the triple $`(0,n,0)`$ for $`\sigma_{C'}`$ and $`(k,0,0)`$ for $`\theta_{C'}`$. Let $`(\omega_1,\omega_2)`$ be the period pair of $`C'`$, let $`H'(u,v)=(\pi/A_{C'})\overline u\,v`$ be its Hermitian form, let $`E_{H'}`$ be the associated [Riemann form](../definitions/grh_riemann_form.md), let $`\varepsilon_{C'}`$ be its [sigma sign](../definitions/grh_sigma_sign.md), and let $`\chi_{C'}`$ be its [multiplier](../definitions/grh_multiplier.md). Since $`\overline{\overline u\,v}=\overline v\,u`$ and $`\pi/A_{C'}\in\mathbb R`$, we have $`\mathrm{Re} H'(u,v)=\mathrm{Re} H'(v,u)`$ and $`H'(u,v)-H'(v,u)=(2\pi i/A_{C'})\mathrm{Im}(\overline u\,v)`$, whence $`E_{H'}(u,v)=\mathrm{Im}(\overline u\,v)/A_{C'}`$ for all $`u,v\in\mathbb C`$. On the periods, $`A_{C'}=|\mathrm{Im}(\overline{\omega_1}\omega_2)|>0`$, so $`\epsilon=E_{H'}(\omega_1,\omega_2)\in\{1,-1\}`$. Because $`E_{H'}`$ is $`\mathbb R`$-bilinear and alternating, for any $`\ell=u_1\omega_1+u_2\omega_2`$ and $`\ell'=v_1\omega_1+v_2\omega_2`$ in $`\Lambda_{C'}`$ with $`u_1,u_2,v_1,v_2\in\mathbb Z`$ we obtain $`E_{H'}(\ell',\ell)=(v_1u_2-v_2u_1)\epsilon\in\mathbb Z`$, so $`\exp(\pi i E_{H'}(\ell',\ell))=(-1)^{(v_1u_2-v_2u_1)\epsilon}=(-1)^{v_1u_2-v_2u_1}`$. Moreover, $`|\varepsilon_{C'}(\ell)|=1`$, and by $`\mathbb R`$-linear independence of $`\omega_1,\omega_2`$ we have $`\ell/2\in\Lambda_{C'}`$ if and only if $`u_1`$ and $`u_2`$ are both even. Comparing parities modulo $`2`$ verifies $`\varepsilon_{C'}(\ell+\ell')=\varepsilon_{C'}(\ell)\varepsilon_{C'}(\ell')\exp(\pi i E_{H'}(\ell',\ell))`$: if $`(u_1,u_2)`$ or $`(v_1,v_2)`$ is zero modulo $`2`$, both sides equal the other sigma sign; if both are nonzero and equal modulo $`2`$, both sides equal $`1`$ since $`v_1u_2-v_2u_1`$ is even; if they are distinct nonzero vectors in $`(\mathbb Z/2\mathbb Z)^2`$, then $`u_1+v_1,u_2+v_2`$ are not both even while $`v_1u_2-v_2u_1`$ is odd, so both sides equal $`-1`$. Thus $`(H',\varepsilon_{C'})`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`\Lambda_{C'}`$.

Since $`E_{H'}(\ell',\ell)\in\mathbb Z`$ for all $`\ell',\ell\in\Lambda_{C'}`$ (which also follows from applying the semicharacter identity to $`\ell'+\ell=\ell+\ell'`$), $`\Lambda_{C'}`$ is contained in the dual lattice for $`H'`$. Because $`ky=2(ny)\in\Lambda_{C'}`$, the point $`ky`$ lies in the dual lattice for $`H'`$, and since $`E_{kH'}(y,\ell)=kE_{H'}(y,\ell)=E_{H'}(ky,\ell)\in\mathbb Z`$ for every $`\ell\in\Lambda_{C'}`$, the point $`y`$ lies in the dual lattice for $`kH'`$. Next, $`\chi_{C'}(\ell)=\varepsilon_{C'}(\ell)\exp(2\pi i E_{H'}(\ell,t_{C'}))`$, where the phase $`\ell\mapsto\exp(2\pi i E_{H'}(\ell,t_{C'}))`$ has modulus $`1`$ and is multiplicative in $`\ell`$ by real-linearity of $`E_{H'}`$. Multiplying $`\varepsilon_{C'}`$ by this unitary homomorphism preserves all three Appell–Humbert conditions, so $`(H',\chi_{C'})`$ is Appell–Humbert data for $`\Lambda_{C'}`$; scaling the form by $`k`$ and raising $`\chi_{C'}`$ to the $`k`$th power then preserves symmetry of the real part, unit modulus on $`\Lambda_{C'}`$, and the semicharacter identity (since $`E_{kH'}=kE_{H'}`$), so $`(kH',\chi_{C'}^k)`$ is Appell–Humbert data for $`\Lambda_{C'}`$.

Now put $`F=f^k\in\Theta_{C'}(k)`$ and $`U=\mathrm{sh}^{(k)}_{C',y}F`$, so that $`U(w)=\exp(-kH'(y,w)-kH'(y,y)/2)F(w+y)`$. Because $`F`$ is entire and $`w\mapsto -kH'(y,w)-kH'(y,y)/2`$ is complex-affine, $`U`$ is entire. For every $`\ell\in\Lambda_{C'}`$ and $`w\in\mathbb C`$, applying the transformation law of $`F\in\Theta_{C'}(k)`$ at $`w+y`$ and using the complex-linearity of $`H'`$ in its second argument gives
```math
\begin{aligned}
U(w+\ell)
&=\exp\!\left(-kH'(y,w)-kH'(y,\ell)-\frac{kH'(y,y)}{2}\right)\chi_{C'}(\ell)^k\exp\!\left(kH'(\ell,w)+kH'(\ell,y)+\frac{kH'(\ell,\ell)}{2}\right)F(w+y)\\
&=\chi_{C'}(\ell)^k\exp\!\bigl(kH'(\ell,y)-kH'(y,\ell)\bigr)\exp\!\left(kH'(\ell,w)+\frac{kH'(\ell,\ell)}{2}\right)U(w).
\end{aligned}
```
By the symmetry of $`\mathrm{Re}(kH')`$, we have $`kH'(\ell,y)-kH'(y,\ell)=2\pi i\,E_{kH'}(\ell,y)=-2\pi i\,E_{kH'}(y,\ell)`$. Since $`y`$ lies in the dual lattice for $`kH'`$, $`E_{kH'}(y,\ell)`$ is an integer, so $`\exp(kH'(\ell,y)-kH'(y,\ell))=1`$. Therefore $`\mathrm{sh}^{(k)}_{C',y}(f^k)=U\in\Theta_{C'}(k)`$.

Let $`D`$ be any CM lattice for $`d`$ and suppose that $`(b,J)\in\mathbb C\times\mathbb N`$ satisfies the lattice and area conditions from $`D`$ to $`C'`$. By the [pullback of CM theta sections under multiplication](grh_comp_mul_mem_sections.md), the function $`z\mapsto(\mathrm{sh}^{(k)}_{C',y}(f^k))(bz)`$ belongs to $`\Theta_D(kJ)`$. By twisted translation of pointwise powers, $`\mathrm{sh}^{(k)}_{C',y}(f^k)=(\mathrm{sh}^{(1)}_{C',y}f)^k`$. Applying the section estimate and taking the positive $`k`$th root yields a constant $`B_f`$ such that
```math
[(\mathrm{sh}^{(1)}_{C',y}f)(bz)]\le B_f h_{D,\iota_p}(z)^J\qquad(z\in\mathbb C).
```

Set $`q(w)=(\mathrm{sh}^{(1)}_{C',y}1)(w)`$ and define
```math
r_{D,b,J}(z)=\frac{[q(bz)]\,h_{C',\iota_p}(bz+y)}{h_{D,\iota_p}(z)^J},\qquad r_*(w)=r_{C',1,1}(w).
```
The numerator of $`r_{D,b,J}`$ is the maximum of the two twisted norms just estimated, because $`(\mathrm{sh}^{(1)}_{C',y}f)(w)=q(w)f(w+y)`$. The positive denominator then shows that $`r_{D,b,J}`$ is nonnegative and bounded above. In particular, $`r_*`$ is bounded, since $`(1,1)`$ satisfies the lattice and area conditions from $`C'`$ to itself.

For every $`w\in\mathbb C`$, the exponent in $`q(2w)q(2w+y)`$ is
```math
-\frac{\pi}{A_{C'}}\left(2w\overline y+(2w+y)\overline y+|y|^2\right)
=-\frac{4\pi}{A_{C'}}\left(w\overline y+\frac{|y|^2}{2}\right).
```
Consequently $`q(w)^4=q(2w)q(2w+y)`$. Writing $`r=r_{D,b,J}`$, we have
```math
\begin{aligned}
r(2z)\,r_*(2bz+y)
&=\frac{[q(2bz)][q(2bz+y)]\,h_{C',\iota_p}(2bz+2y)}{h_{D,\iota_p}(2z)^J}\\
&=\frac{[q(bz)]^4\,h_{C',\iota_p}(bz+y)^4}{h_{D,\iota_p}(z)^{4J}}
=r(z)^4.
\end{aligned}
```
The first equality cancels the positive height $`h_{C',\iota_p}(2bz+y)`$, and the second uses the doubling law for both heights.

Suppose $`r_*(w)\le\max(1,r(w))`$ for every $`w`$. Let $`S=\sup_{z\in\mathbb C}r(z)`$, which is finite by the uniform bound. If $`S>1`$, then $`r_*(w)\le S`$ for all $`w`$, and the last identity gives $`r(z)^4\le S^2`$ for every $`z`$. Taking suprema gives $`S^4\le S^2`$, since the fourth power is increasing and continuous on the nonnegative reals. This contradicts $`S>1`$. Hence $`r\le1`$ everywhere. Apply this argument first with $`r=r_*`$, where the assumed comparison holds automatically. Then apply it to $`r=r_{C,a,N}`$, where the comparison follows from $`r_*\le1`$. We obtain
```math
[q(az)]\,h_{C',\iota_p}(az+y)\le h_{C,\iota_p}(z)^N.
```

Finally, the translation factor in degree $`m`$ is $`q(az)^m`$. Multiplicativity, the hypothesis on $`g`$ at $`az+y`$, and the last bound give
```math
\begin{aligned}
[(\mathrm{sh}^{(m)}_{C',y}g)(az)]
&=[q(az)]^m[g(az+y)]\\
&\le\bigl([q(az)]h_{C',\iota_p}(az+y)\bigr)^m\\
&\le h_{C,\iota_p}(z)^{Nm}=h_{C,\iota_p}(z)^{mN}.
\end{aligned}
```
All height divisions used positive denominators, and the only root taken had degree $`2n>0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IntegralParameter.lean#L190-L214)

```lean
/-- Tate's trick. Let d ≡ 7 mod 8 be prime, a: C → C′ an isogeny of degree N, y torsion modulo
Λ′, h, h′ the heights `CMLattice.naiveHeight` at a p-adic place ι. If |ιg| ≤ h′^m on ℂ, then
|ι((U′^m_y g)(az))| ≤ h(z)^{mN} for all z.

Known result: Local heights and Tate's trick; integrality of CM theta functions and torsion
translates. -/
lemma CMLattice.norm_translate_le_naiveHeight_pow {C' a g N m} (h : C.IsIsogeny (@periodPair d C') a
  N) y n (hn : n ≠ 0) (hl : n • y ∈ C'.Λ) (hg : ∀ w, ‖ιₚ (g w)‖ ≤ C'.naiveHeight w ^ m) z : ‖ιₚ
  (C'.twistedTranslate m y g (a * z))‖ ≤ C.naiveHeight z ^ (m * N) := by
  let r (C : CMLattice d) a N z := ‖ιₚ (C'.twistedTranslate 1 y 1 (a * z))‖ * C'.naiveHeight
    (a * z + y) / C.naiveHeight z ^ N
  have K {C a N} (H : r C' 1 1 ≤ 1 ⊔ r C a N) (h : C.IsIsogeny _ a N) : r C a N ≤ 1 :=
    have A {m g} : g ∈ C.sections m → (ιₚ <| g ·) =O[⊤] (C.naiveHeight ^ m) :=
      (span_induction (fun _ ⟨x, k, e⟩ ↦ e ▸ k.2 ▸ .of_norm_le (C.norm_monomialSection_le x))
      (by simp) (by simp_all) (by simp_all) <| sections_le_span_monomialSection _ _ ·)
    have B {f} k : (ιₚ <| C'.twistedTranslate 1 y f <| a * ·) =O[⊤] (C.naiveHeight ^ N) := .of_pow
      (by omega : n * 2 ≠ 0) ((A (C.comp_mul_mem_sections h (IsAppellHumbert.thetaShift_mem_of_dual
      (f := f ^ (n * 2)) (mem_dualLattice_nsmul.2 (isAppellHumbert_hermitianForm.le_dualLattice
      (mul_nsmul y .. ▸ nsmul_mem hl 2))) k))).congr (by simp [↓thetaShift_pow])
      (by simp [pow_mul']))
    le_ciSup (((B (by simpa [← pow_mul'] using monomialSection_mem _ (0, n, 0))).prod_left (B
    (by simpa using monomialSection_mem _ (_, 0)))).bound.imp (by simp [upperBounds, r,
      div_le_iff₀, ↓naiveHeight_spec,
      mul_max_of_nonneg])) |> fun b z ↦ (b z).trans (not_lt.1 fun h ↦ (pow_lt_pow_right₀ h
    (by decide : 2 < 4)).not_ge ((Real.iSup_pow (by bound) 4).trans_le (ciSup_le fun z ↦ by
    grw [sq, ← b (2 * z), ← (H _).trans (max_le h.le (b (a * (2 * z) + y)))]
    simp [(naiveHeight_spec ..).1.ne', field, ← (naiveHeight_spec ..).2.1, pow_right_comm _ N,
      ← norm_pow, ← norm_mul, ← map_pow, ← map_mul, ← Complex.exp_nsmul, ← Complex.exp_add]
    ring; rfl)))
  grw [pow_mul', ← (div_le_one _).1 (K (le_sup_of_le_left (K _ _)) h z), mul_pow, ← hg] <;> simp
    [↓naiveHeight_spec, ← norm_pow, ← map_pow, ← Complex.exp_nsmul, ← mul_div]
```

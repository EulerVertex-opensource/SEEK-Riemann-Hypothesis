---
type: lemma
title: "Uniform integrality and conjugate bounds for homogeneous theta kernels modulo a modulus"
status: draft
source:
  kind: note
depends_on: [grh_smul_vacuum_datum_mem_standard_data, grh_pair_weil_mem_standard_data, grh_norm_jet_jet_series_le_one, grh_is_admissible_comb_vacuum_datum, grh_norm_jet_le_of_is_admissible_comb, grh_jet_jet_series_eq_theta, grh_pair_weil_integrated_fin, grh_jet_scale_ne_zero, grh_big_omega_pos, grh_exists_is_jet_conjugate_generator, grh_card_infinite_place_e, grh_cyclo_conductor_mem_different, grh_le_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_g_prod, grh_data_k, grh_data_x1, grh_has_weight, grh_aut_char, grh_modulus_2, grh_integral_away, grh_std_space_2, grh_mod_kernel, grh_vacuum_scale, grh_vacuum_datum, grh_jet_scale, grh_jet_series, grh_pair_weil, grh_standard_data, grh_is_admissible_comb, grh_parameters_c, grh_parameters_n1, grh_big_omega, grh_parameters_e, grh_parameters_k, grh_parameters_phi, grh_space_theta, grh_integrated, grh_poly_vector, lib_fischer_pairing, grh_chowla_selberg_const, grh_mod_kernel_i, grh_data_e]
tags: [lean, native-proof]
formal:
  system: lean4
  decl: "exists_modKernel_integral_bound"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "143-167"
---

## Statement

Let $`L`$ and $`N`$ be finite index sets, let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$ and set $`\Phi`$ of infinite places, and let $`d\in\mathbb N`$. Write $`g=g_0g_1`$ for the [product of the two primes](../definitions/grh_g_prod.md) of $`D`$, $`k`$ for the [rank](../definitions/grh_data_k.md) of $`D`$, and $`x_1`$ for the [scale](../definitions/grh_data_x1.md) of $`D`$. Write $`I_L,I_N`$ for the [standard definite spaces](../definitions/grh_std_space_2.md) on $`L`$ and $`N`$, and $`G_f(E,L)`$, $`G_f(E,N)`$ for their finite adelic unitary groups. For a rational prime $`p`$, say that $`x\in G_f(E,L)`$ is integral above $`p`$ if its component at every finite place $`w`$ above $`p`$ lies in $`\mathrm{GL}_L(\mathcal O_w)`$ (likewise for $`N`$).

There is a complex number $`c\ne0`$ with the following property. Let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md) such that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e_a`$ with some tame part $`\psi`$ and $`b`$ has weight $`e_b`$ with some tame part $`\psi'`$. Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, let $`q\in\mathbb N`$ with $`q\,g^2\in\mathfrak m`$ (as an element of $`\mathcal O_E`$), and let $`\Psi\colon\mathrm{Mat}_{N\times L}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ take all its values in the ring $`\mathbb C^{\mathrm{int},q}`$ [↗](../definitions/grh_integral_away.md). Let $`Q\in\mathbb C[X_{\tau,i,j}:\tau\in\Phi,\ i\in N,\ j\in L]`$ be homogeneous of degree $`d`$ in the sense that substituting $`X\mapsto\lambda X`$ multiplies $`Q`$ by $`\lambda^d`$ for every $`\lambda\in\mathbb C^\times`$, and let $`x\in G_f(E,L)`$ and $`h\in G_f(E,N)`$. Put

```math
v=c\cdot\theta^{I_L,I_N}_{a,b}[\Psi,Q]\bigl((1,x),(1,h)\bigr),
```

the [theta kernel modulo](../definitions/grh_mod_kernel.md) $`\mathfrak m`$ at the adelic points with identity infinite components and finite components $`x`$ and $`h`$. Then:

1. For every rational prime $`p`$ coprime to $`q`$ and every ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_p`$: if $`x`$ and $`h`$ are integral above $`p`$ and every coefficient $`\beta`$ of $`Q`$ satisfies $`\|\iota(\beta)\|\le1`$, then $`\|\iota(v)\|\le1`$.
2. If $`|L|\le40k`$, $`|N|\le40k`$, $`d\le g`$ and $`q=1`$, then for every field automorphism $`\sigma`$ of $`\mathbb C`$, every $`M\in\mathbb N`$ and every real $`B`$: if $`|\tau(\Psi(y))|\le M`$ for every field automorphism $`\tau`$ of $`\mathbb C`$ and every $`y`$, and $`|\sigma(Q(z))|\le B`$ for every $`z\in\mathbb C^{\Phi\times N\times L}`$ with $`|\sigma(z_i)|\le g^4`$ for all coordinates $`i`$, then

   $`\displaystyle |\sigma(v)|\le e^{x_1}\,M\,B.`$

## Proof

Write $`d_P`$ for the prime in the parameter pair, so $`d`$ continues to denote the polynomial degree from the target. Put $`r=|N\times L|`$, $`f=|\Phi|`$, $`\kappa=c_{\rm vac}(P,s)`$, $`\mathrm{per}=\mathrm{per}_P(s)`$, and $`\zeta=g^2d_P`$. In particular $`g>0`$ because both factors are prime, $`d_P>0`$, and $`\zeta`$ is a positive rational integer. Let $`V=\mathrm{Hom}(I_L,I_N)`$ and let $`D_\Psi`$ be the underlying [vacuum datum](../definitions/grh_vacuum_datum.md). Define

```math
A_0=g^{4fr},\qquad F_0=\kappa^r D_\Psi,\qquad \lambda=\zeta\mathrm{per},\qquad c=A_0\kappa^r\lambda^d.
```

The definition of [vacuum scaling](../definitions/grh_vacuum_scale.md) chooses a nonzero scalar; the [jet scale](../definitions/grh_jet_scale.md) is nonzero by [nonvanishing of the theta derivative scale](grh_jet_scale_ne_zero.md). Thus $`c\ne0`$, including $`r=0`$ and $`d=0`$. It depends only on the frozen $`P,D,L,N,d`$.

For fixed $`a,b,x,h`$, write $`\omega=\omega_{a,b}((1,x),(1,h))`$ and $`J_Q`$ for the [factorial-weighted polynomial jet](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md). Here $`\omega`$ is the [pair Weil action](../definitions/grh_pair_weil.md), and $`T_{V,\lambda}`$ denotes the [scaled theta series](../definitions/grh_jet_series.md). [Jet pairing of the scaled theta series](grh_jet_jet_series_eq_theta.md) gives $`J_Q(T_{V,\lambda}(\omega D_\Psi))=\theta_V(I_V(v_{Q(\lambda X)})\omega D_\Psi)`$. Homogeneity gives $`Q(\lambda X)=\lambda^dQ(X)`$ since $`\lambda\ne0`$. Complex linearity of the [polynomial vector map](../definitions/grh_poly_vector.md), [integrated action](../definitions/grh_integrated.md), and [theta functional](../definitions/grh_space_theta.md), and [finite Weil commutation](grh_pair_weil_integrated_fin.md) therefore give the identity

```math
J_Q\!\left(T_{V,\lambda}(\omega(A_0F_0))\right)
=A_0\kappa^r\lambda^d\theta^{I_L,I_N}_{a,b}[\Psi,Q]((1,x),(1,h))=v.
\qquad\text{(1)}
```

For integrality, fix a prime $`p`$ coprime to $`q`$ and the homomorphism $`\iota`$ from assertion 1. Apply [denominator clearing](grh_smul_vacuum_datum_mem_standard_data.md) with its natural number $`N=g^2`$. Its scalar is $`(g^2)^{2fr}=A_0`$, and its ideal condition is precisely $`qg^2\in\mathfrak m`$. It gives $`A_0F_0\in\mathcal S^{\rm std}_{g^2}(V)`$, the [standard data](../definitions/grh_standard_data.md). The standard Hom space has positive signs and identity adelic frame. The assumed weights of both characters, and the integrality of $`x`$ and $`h`$ above $`p`$, give $`\omega(A_0F_0)\in\mathcal S^{\rm std}_{g^2}(V)`$ by [preservation of standard data](grh_pair_weil_mem_standard_data.md). In [integrality of polynomial jets](grh_norm_jet_jet_series_le_one.md) take the nonzero element $`\delta=g^2\in\mathcal O_K`$. Its complex conjugate is itself, so its theta scale $`\overline\delta d_P\mathrm{per}`$ is $`\lambda`$. Coefficient integrality of $`Q`$ says exactly that it is the image of a polynomial over $`\{z:|\iota(z)|\le1\}`$. That theorem and (1) give $`|\iota(v)|\le1`$.

For the conjugate bound, assume $`|L|,|N|\le40k`$, $`d\le g`$, and $`q=1`$. Put $`R_{\mathfrak m}=\mathcal O_E/\mathfrak m`$, $`n_1=N_1(P,s)`$, $`C_P=c(P)`$, $`\Omega=\Omega_{\rm arch}(P,s)>0`$ by [positivity of the period factor](grh_big_omega_pos.md), and $`u=\log(\zeta^2/\Omega)`$. [The coefficient bound for vacuum combinations](grh_is_admissible_comb_vacuum_datum.md) gives $`F_0`$ as an [admissible combination](../definitions/grh_is_admissible_comb.md) with both natural parameters zero and bound $`|R_{\mathfrak m}|^rM`$. This is precisely the hypothesis of part 1 of [bounds for conjugates of theta jets](grh_norm_jet_le_of_is_admissible_comb.md); take its natural number $`L=d`$ (which is permitted even when $`d=0`$), its $`w=0`$, its scalar $`\zeta`$, and its $`A=B`$. The target hypothesis at $`z=0`$ implies $`B\ge0`$.

We will prove the radius inequality

```math
\frac{(g^2d_P)^2}{\Omega}(2d+2)\le g^8.
\qquad\text{(A)}
```

Assuming (A) temporarily, the required polynomial growth hypothesis of the jet theorem holds. Indeed, suppose $`z`$ and $`R\in\mathbb R`$ satisfy $`\sum_i|\sigma(z_i)|^2\le e^u(2d+2)R`$. Its coefficient on $`R`$ is positive, so $`R\ge0`$. Choose $`t=\sigma^{-1}(e^{-R})\ne0`$ and $`z'=tz`$. Each coordinate then satisfies

```math
|\sigma(z'_i)|^2\le e^{-2R}\frac{\zeta^2}{\Omega}(2d+2)R\le g^8,
```

because $`R\le e^{2R}`$ for $`R\ge0`$ (indeed $`1+2R\le e^{2R}`$). Thus $`|\sigma(z'_i)|\le g^4`$. The target polynomial bound gives $`|\sigma(Q(z'))|\le B`$. Homogeneity and $`\sigma(t)=e^{-R}`$ imply

```math
|\sigma(Q(z))|=e^{dR}|\sigma(Q(z'))|\le Be^{dR}.
```

All these arguments still apply for an empty variable set; the sum is then zero and the same positive coefficient forces $`R\ge0`$.

The jet conjugate theorem consequently gives

```math
\left|\sigma\left(J_Q(T_{V,\lambda}(\omega F_0))\right)\right|
\le |R_{\mathfrak m}|^r M B\exp\left(C_P(n_1r+1)^2+fr\log(2d+2)\right).
```

The integer $`A_0`$ is fixed by every automorphism of $`\mathbb C`$. Therefore (1) reduces assertion 2 to the loss estimate

```math
4fr\log g+r\log|R_{\mathfrak m}|+C_P(n_1r+1)^2+fr\log(2d+2)\le x_1.
\qquad\text{(B)}
```

The residue ring is a finite ring with a zero element, so its cardinality is at least one and the displayed logarithm is legitimate. Once (B) is established, multiplication of the preceding bound by $`A_0`$ yields the target bound. No estimate on any conjugate of $`\kappa`$ or $`\mathrm{per}`$ is needed: both have already been included inside the jet to which the existing conjugate theorem applies.


We now prove (A) and (B) from the admissible data. Write the three logarithmic scales stored in the [admissible datum](../definitions/grh_data_2.md) $`D`$ as follows.

```math
X=\log x,\qquad H=\log b,\qquad Y=\log x_1.
```

The constant $`C_P`$ here means the full [parameter constant](../definitions/grh_parameters_c.md) $`c(P)`$, not just its generator-theorem summand. That summand is a natural number by [the generator theorem](grh_exists_is_jet_conjugate_generator.md), and every other summand in the definition is nonnegative. Hence

```math
C_P\ge N_0,\qquad C_P\ge 2d_P+6,\qquad C_P\ge |C_{\rm CS}|.
```

The integer $`N_0`$ is positive, since it divides $`2(d_P+1)>0`$; as a positive multiple of $`18480`$, it is at least $`18480`$. The five [scale inequalities](../definitions/grh_data_2.md) therefore imply, in order,

```math
\log H\ge10^{12}C_P>0,\qquad X\ge100\log H\ge10^{14}C_P\ge10^{14}\cdot18480,
\qquad Y\ge10^6X,\qquad H\ge10^6Y\ge10^{12}X>0.
\qquad\text{(2)}
```

The last inequality also justifies treating $`\log H`$ as the ordinary logarithm of a positive number, despite the general real-logarithm convention in the definition. In particular $`X\ge100`$, $`C_P\le X/10^{14}`$, and $`\log H\le X/100`$. The auxiliary-prime intervals give

```math
20H\le\log g\le22H\le e^X.
\qquad\text{(3)}
```

For the last inequality, $`\log(22H)=\log22+\log H\le4+X/100\le X`$ for $`X\ge100`$. In particular $`g\ge1`$.

Put $`n_1=N_1(P,s)`$. In its [explicit formula](../definitions/grh_parameters_n1.md), $`3^{\lfloor\log_3s\rfloor}\le s`$ for $`s\ge1`$, whereas that factor is $`1`$ at $`s=0`$. Thus it is always at most $`s+1`$, and

```math
\begin{aligned}
\log n_1
&\le\log N_0+\log243+\log(s+1)+s\log2\\
&\le C_P+6+2s\le C_P+6+64X\le65X.
\end{aligned}
\qquad\text{(4)}
```

Here $`\log N_0\le N_0\le C_P`$, $`\log(s+1)\le s`$, $`\log243<6`$, $`\log2<1`$, $`s\le32X`$, and $`C_P+6\le X`$ because $`C_P\le X/10^{14}`$ and $`X\ge100`$. By [the number of infinite places](grh_card_infinite_place_e.md), $`f=t_s\varphi(N_0)\le t_sN_0=n_1`$, where $`t_s`$ is the [tower degree](../definitions/grh_tower_deg.md) of $`s`$. If $`r_D`$ denotes the row rank of the datum, its defining interval gives $`r_D\le3e^{5X}`$. Truncated subtraction in [the definition](../definitions/grh_data_k.md) of $`k`$ gives $`k\le r_D+1\le4e^{5X}`$. Consequently

```math
n_1\le e^{65X},\qquad f\le e^{65X},\qquad
r=|N||L|\le1600k^2\le25600e^{10X}\le e^{11X},
\qquad\text{(5)}
```

where $`25600< e^{100}\le e^X`$.

We next bound the root discriminant of the [cyclotomic field](../definitions/grh_parameters_e.md) in the definition of $`\Omega`$. Here $`C_{\rm CS}`$ is the [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md). Let $`a=n_1d_P>0`$ and $`n=[E:\mathbb Q]`$. By [conductor membership in the different](grh_cyclo_conductor_mem_different.md), $`a\in\mathfrak D_{E/\mathbb Q}`$. Choose an integral basis $`e_1,\ldots,e_n`$ of $`\mathcal O_E`$ and let $`T=(\mathrm{Tr}_{E/\mathbb Q}(e_ie_j))_{ij}`$. This nonsingular integral matrix has determinant $`\mathrm{disc}E`$. Under this basis the trace-dual lattice is $`T^{-1}\mathbb Z^n`$: indeed a rational coordinate vector $`v`$ is in it exactly when its traces paired with all basis vectors are integers, which is the condition $`Tv\in\mathbb Z^n`$. The codifferent is precisely this trace-dual lattice. Membership of $`a`$ in the different says that multiplication by $`a`$ sends the codifferent into $`\mathcal O_E`$, so $`aT^{-1}`$ has integral entries. Its determinant $`a^n/\det T`$ is a nonzero integer. Taking absolute values yields

```math
|\mathrm{disc}E|\le a^n,\qquad \mathrm{rd}(E)\le n_1d_P,
\qquad
\log\Omega^{-1}
=-C_{\rm CS}+\log\mathrm{rd}(E)-\log(2\pi)
\le C_P+\log n_1+\log d_P.
\qquad\text{(6)}
```

This uses only the definition of [the positive constant](../definitions/grh_big_omega.md) $`\Omega`$ and $`2\pi>1`$. Since $`d\le g`$ and $`g\ge1`$, $`2d+2\le4g`$. Also $`\log d_P\le d_P\le C_P`$ and $`\log4\le C_P`$. Equations (2) and (4) now give

```math
C_P+\log n_1+3\log d_P+\log4
\le5C_P+65X\le66X\le H\le3\log g.
```

It follows from (6) that

```math
\log\!\left(\frac{d_P^2(2d+2)}{\Omega}\right)
\le C_P+\log n_1+3\log d_P+\log4+\log g
\le4\log g.
```

All quantities inside these logarithms are positive. Exponentiating and multiplying by $`g^4`$ proves (A).

Finally, $`q=1`$ gives $`g^2\in\mathfrak m`$, hence $`g^2\mathcal O_E\subseteq\mathfrak m`$. There is therefore a surjection $`\mathcal O_E/g^2\mathcal O_E\twoheadrightarrow R_{\mathfrak m}`$. The field $`E`$ contains the [imaginary quadratic field](../definitions/grh_parameters_k.md) $`K`$, so it has no real embeddings and $`[E:\mathbb Q]=2f`$. Its ring of integers is free of that rank over $`\mathbb Z`$. Reducing an integral basis modulo $`g^2`$ thus gives

```math
1\le|R_{\mathfrak m}|\le(g^2)^{2f}=g^{4f},
\qquad \log|R_{\mathfrak m}|\le4f\log g.
\qquad\text{(7)}
```

Using (3)--(5), $`C_P\le X\le e^X`$, and $`X\ge100`$, the three parts of the loss in (B) satisfy

```math
\begin{aligned}
4fr\log g+r\log|R_{\mathfrak m}|
&\le8fr\log g\le8e^{77X}\le e^{78X},\\
C_P(n_1r+1)^2
&\le e^X(2e^{76X})^2=4e^{153X}\le e^{154X},\\
fr\log(2d+2)
&\le fr(\log4+\log g)\le2e^{77X}\le e^{78X}.
\end{aligned}
\qquad\text{(8)}
```

In the last line $`\log4\le e^X`$; the factors $`8,4,2`$ are at most $`e^X`$. Their sum is at most $`3e^{154X}\le e^{155X}\le e^Y=x_1`$, using $`3\le e^X`$, $`Y\ge10^6X`$ and [the definition](../definitions/grh_data_x1.md) of $`x_1`$. This proves (B). The preceding application of the jet conjugate bound now gives $`|\sigma(v)|\le e^{x_1}MB`$, completing assertion 2 with the same scalar as assertion 1.

## Formalization

```lean
lemma exists_modKernel_integral_bound {P} (D : Data P) d : ∃ c ≠ 0, ∀ {a b ea eb ψ ψ'} 𝔪 q Ψ,
  a.HasWeight ea ψ → b.HasWeight eb ψ' → ↑(q * D.gProd ^ 2) ∈ 𝔪.ideal →
  (∀ x, Ψ x ∈ integralAway q) → ∀ Q g h, (∀ c ≠ (0 : ℂ), Q.aeval (c • X ·) = c ^ d • Q) →
  let v := c * modKernelI (stdSpace D.E L) a b 𝔪 Ψ Q (1, g) h; (∀ p [Fact p.Prime] [PadicPlace p],
  p.Coprime q → g ∈ integralAbove L p → h ∈ integralAbove N p → Q ∈ (MvPolynomial.map
  embValRing.subtype).range → ‖ιₚ v‖ ≤ 1) ∧ (card L ≤ 40 * D.k → card N ≤ 40 * D.k → d ≤ D.gProd →
  q = 1 → ∀ (σ : ℂ ≃+* ℂ) (M : ℕ) B, (∀ (σ : ℂ ≃+* ℂ) x, ‖σ (Ψ x)‖ ≤ M) → (∀ z, (∀ i, ‖σ (z i)‖ ≤
  D.gProd ^ 4) → ‖σ (Q.eval z)‖ ≤ B) → ‖σ v‖ ≤ exp D.x₁ * M * B)
```

Here `L N` are explicit finite index types, `PadicPlace p` supplies the ring homomorphism `ιₚ : ℂ →+* ℂ_[p]`, `embValRing` is `{z | ‖ιₚ z‖ ≤ 1}`, and `modKernelI S a b 𝔪 Ψ Q g h = modKernel S (stdSpace E N) a b 𝔪 Ψ Q g (1, h)`.

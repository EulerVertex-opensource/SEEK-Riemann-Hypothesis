---
type: lemma
title: "Fourier inversion over the scaled codifferent"
status: draft
source:
  kind: note
depends_on: [grh_forall_psi0_mul_eq_one_iff, lib_fubini_tonelli]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_std_lattice_psi0, lib_standard_additive_character_adeles]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "enorm_integral_codifferent"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "309-325"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), and let $`\kappa`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the finite adeles, $`\widehat{\mathcal O}_E`$ for the integral finite adeles and $`\psi_f`$ for the standard additive character of $`\mathbb A_{E,f}`$, $`\psi_f(x)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}a)`$ for any $`a\in E`$ with $`x-a\in\widehat{\mathcal O}_E`$. Let $`\mathbb A^+=\{z\in\mathbb A_{E,f}:\bar z=z\}`$ carry the Haar measure for which $`\{z\in\mathbb A^+:\psi_f(zx)=1\ \forall x\in\widehat{\mathcal O}_E\}`$ has measure $`1`$, and for $`M\in\mathbb N`$ put

```math
C_M=\{z\in\mathbb A^+:\psi_f(Mzx)=1\text{ for all }x\in\widehat{\mathcal O}_E\}.
```

Let $`M\in\mathbb N`$ and $`m,\beta\in\mathbb A_{E,f}`$ with $`Mm=1`$ and $`\bar\beta=\beta`$, assume $`\mathrm{vol}(C_M)<\infty`$, and let $`\mu`$ be a finite measure on $`\mathbb A_{E,f}^\kappa`$. Then, in $`[0,\infty]`$,

```math
\Bigl|\int_{C_M}\int_{\mathbb A_{E,f}^\kappa}\psi_f\bigl(\tfrac12 z\,(x^{\mathrm H}x-\beta)\bigr)\,d\mu(x)\,dz\Bigr|
=\mathrm{vol}(C_M)\;\mu\bigl\{x:\ m\,(x^{\mathrm H}x-\beta)\in\widehat{\mathcal O}_E\bigr\}.
```

## Proof

**Notation.** Write $`\mathbb A=\mathbb A_{E,f}`$, $`\iota\colon E\to\mathbb A`$ for the diagonal embedding, $`x\mapsto\bar x`$ for the CM involution, and $`\lambda`$ for the normalized Haar measure on $`\mathbb A^+`$. Put $`q(x)=x^{\mathrm H}x-\beta=\sum_{i\in\kappa}\bar x_ix_i-\beta`$ for $`x\in\mathbb A^\kappa`$, $`F(z,x)=\psi_f(\tfrac12 z\,q(x))`$ for $`z\in\mathbb A^+`$, $`x\in\mathbb A^\kappa`$, and $`S=\{x\in\mathbb A^\kappa:m\,q(x)\in\widehat{\mathcal O}_E\}`$. Here $`\tfrac12`$ means $`\iota(2^{-1})`$. The character $`\psi_f`$ of the statement is the finite part of the [standard additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md): that definition gives exactly the description $`\psi_f(a+u)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}a)`$ for $`a\in E`$, $`u\in\widehat{\mathcal O}_E`$, and records that $`\mathbb A=\iota(E)+\widehat{\mathcal O}_E`$ and that $`\psi_f`$ is a continuous character $`\mathbb A\to\mathbb T`$ trivial on $`\widehat{\mathcal O}_E`$. From the [Weil datum](../definitions/grh_weil_data.md) we use $`j\in E`$ with $`\bar j=-j`$, the finite idele $`\alpha`$, and the integrality of $`c_0=(1-j^{-1})/2`$ over $`\mathbb Z`$. Put $`t_0=\iota(j)\alpha\bar\alpha`$, so that the [Weil character](../definitions/grh_std_lattice_psi0.md) is $`\psi_0(u)=\psi_f(t_0u)`$.

**Claim 1 (the involution).** (a) The involution is a ring automorphism of $`\mathbb A`$ with $`\overline{\iota(a)}=\iota(\bar a)`$ for $`a\in E`$, and it maps $`\widehat{\mathcal O}_E`$ onto itself. (b) For every $`x\in\mathbb A^\kappa`$, $`\overline{q(x)}=q(x)`$. (c) $`\bar m=m`$.

*Proof.* (a) Complex conjugation $`c`$ is a field automorphism of $`E`$ of order $`2`$. It carries the valuation of a finite place $`v`$ to the valuation of the place $`c(v)`$, so it extends to an isometric isomorphism $`E_v\to E_{c(v)}`$ that maps $`\mathcal O_v`$ onto $`\mathcal O_{c(v)}`$. The induced map on the restricted product permutes the components accordingly. Hence it is a ring automorphism of $`\mathbb A`$, compatible with $`\iota`$, and it maps $`\widehat{\mathcal O}_E=\prod_v\mathcal O_v`$ onto itself. This is the involution $`x\mapsto\bar x`$. (b) $`\mathbb A`$ is commutative, so $`\overline{\bar x_ix_i}=x_i\bar x_i=\bar x_ix_i`$; also $`\bar\beta=\beta`$ by hypothesis. (c) $`M\in\mathbb N`$, so $`\overline{\iota(M)}=\iota(M)`$. Applying the involution to $`Mm=1`$ gives $`M\bar m=1`$, hence $`m=m(M\bar m)=(Mm)\bar m=\bar m`$. $`\square`$

**Claim 2 (half-trace identity).** For every $`x\in\mathbb A`$: (a) $`\psi_f(\bar x)=\psi_f(x)`$; (b) $`\psi_f(\tfrac12(x+\bar x))=\psi_f(x)`$.

*Proof.* (a) Write $`x=\iota(a)+u`$ with $`a\in E`$ and $`u\in\widehat{\mathcal O}_E`$. By Claim 1(a), $`\bar x=\iota(\bar a)+\bar u`$ with $`\bar u\in\widehat{\mathcal O}_E`$. Hence $`\psi_f(\bar x)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}\bar a)`$. The trace is the sum of the images under all embeddings $`E\to\mathbb C`$, and precomposition with the automorphism $`c`$ permutes these embeddings, so $`\mathrm{Tr}_{E/\mathbb Q}\bar a=\mathrm{Tr}_{E/\mathbb Q}a`$. Thus $`\psi_f(\bar x)=\psi_f(x)`$. (b) $`\tfrac12`$ is fixed by the involution, so $`\overline{\tfrac12x}=\tfrac12\bar x`$. By additivity and (a), $`\psi_f(\tfrac12(x+\bar x))=\psi_f(\tfrac12x)\,\psi_f(\overline{\tfrac12x})=\psi_f(\tfrac12x)^2=\psi_f(x)`$. $`\square`$

**Claim 3 (openness).** $`\widehat{\mathcal O}_E`$ is open in $`\mathbb A`$; $`C_M`$ is an open subgroup of $`\mathbb A^+`$; $`S`$ is open in $`\mathbb A^\kappa`$. In particular $`C_M`$ and $`S`$ are Borel sets.

*Proof.* $`\widehat{\mathcal O}_E=\prod_v\mathcal O_v`$ is open by definition of the restricted product topology. $`C_M`$ is a subgroup: $`\psi_f(M\cdot0\cdot x)=1`$, and for $`z,z'\in C_M`$ and $`x\in\widehat{\mathcal O}_E`$, $`\psi_f(M(z-z')x)=\psi_f(Mzx)\,\psi_f(Mz'x)^{-1}=1`$. The set $`V=\{z\in\mathbb A^+:Mz\in\widehat{\mathcal O}_E\}`$ is open, as the preimage of an open set under a continuous map, and it contains $`0`$. Moreover $`V\subseteq C_M`$: if $`Mz\in\widehat{\mathcal O}_E`$ and $`x\in\widehat{\mathcal O}_E`$, then $`Mzx\in\widehat{\mathcal O}_E`$ and $`\psi_f(Mzx)=1`$. Hence $`C_M=\bigcup_{c\in C_M}(c+V)`$ is open. Finally, $`S`$ is the preimage of $`\widehat{\mathcal O}_E`$ under the continuous map $`x\mapsto m\,q(x)`$, so it is open. $`\square`$

**Claim 4 (orthogonality on $`C_M`$).** Let $`y\in\mathbb A`$ with $`\bar y=y`$ and put $`\chi_y(z)=\psi_f(\tfrac12zy)`$ for $`z\in\mathbb A^+`$. Then $`\chi_y`$ is continuous, $`|\chi_y|=1`$, $`\chi_y(z+z')=\chi_y(z)\chi_y(z')`$, and

```math
\int_{C_M}\chi_y\,d\lambda=\begin{cases}\lambda(C_M)&\text{if }\chi_y(z)=1\text{ for all }z\in C_M,\\0&\text{otherwise.}\end{cases}
```

*Proof.* Continuity, modulus $`1`$ and multiplicativity follow from the same properties of $`\psi_f`$. The integral exists because $`|\chi_y|=1`$ and $`\lambda(C_M)<\infty`$, with $`C_M`$ Borel by Claim 3. If $`\chi_y\equiv1`$ on $`C_M`$, the integral is $`\lambda(C_M)`$. Otherwise pick $`z_0\in C_M`$ with $`\chi_y(z_0)\ne1`$. Translation $`z\mapsto z_0+z`$ preserves $`\lambda`$, because $`\lambda`$ is a Haar measure, and it maps $`C_M`$ onto $`C_M`$, because $`C_M`$ is a subgroup. Hence $`I=\int_{C_M}\chi_y\,d\lambda`$ satisfies $`I=\int_{C_M}\chi_y(z_0+z)\,d\lambda(z)=\chi_y(z_0)\,I`$. So $`(1-\chi_y(z_0))I=0`$, and $`I=0`$. $`\square`$

**Claim 5 (triviality on $`C_M`$).** For $`y\in\mathbb A`$ with $`\bar y=y`$:

```math
\bigl(\psi_f(\tfrac12zy)=1\text{ for all }z\in C_M\bigr)\iff my\in\widehat{\mathcal O}_E.
```

*Proof.* ($`\Leftarrow`$) Assume $`my\in\widehat{\mathcal O}_E`$ and let $`z\in C_M`$. Since $`c_0\in E`$ is integral over $`\mathbb Z`$, it lies in $`\mathcal O_E`$, so $`\iota(c_0)\in\widehat{\mathcal O}_E`$. Since $`\bar j=-j`$, also $`\overline{j^{-1}}=-j^{-1}`$, so $`c_0+\bar c_0=\tfrac12(1-j^{-1})+\tfrac12(1+j^{-1})=1`$. Then $`x=\iota(c_0)\,my\in\widehat{\mathcal O}_E`$, and $`z\in C_M`$ gives $`1=\psi_f(Mz\,\iota(c_0)my)=\psi_f(w)`$ with $`w=\iota(c_0)zy`$, using $`Mm=1`$. As $`\bar z=z`$ and $`\bar y=y`$, Claim 1(a) gives $`\bar w=\iota(\bar c_0)zy`$, so $`w+\bar w=\iota(c_0+\bar c_0)zy=zy`$. By Claim 2(b), $`\psi_f(\tfrac12zy)=\psi_f(\tfrac12(w+\bar w))=\psi_f(w)=1`$.

($`\Rightarrow`$) Assume $`\psi_f(\tfrac12zy)=1`$ for all $`z\in C_M`$. Fix $`r\in\widehat{\mathcal O}_E`$. Put $`w=t_0rm`$ and $`z=w+\bar w`$; then $`\bar z=z`$, so $`z\in\mathbb A^+`$. By Claim 1, $`\bar t_0=\iota(\bar j)\bar\alpha\alpha=-t_0`$ and $`\bar m=m`$, so $`\bar w=-t_0\bar rm`$ and $`z=t_0(r-\bar r)m`$. We first check $`z\in C_M`$. For $`x\in\widehat{\mathcal O}_E`$, $`Mzx=t_0(r-\bar r)x`$ because $`Mm=1`$, so $`\psi_f(Mzx)=\psi_0((r-\bar r)x)`$. Now $`r-\bar r\in\widehat{\mathcal O}_E`$ by Claim 1(a). The direction "$`\Leftarrow`$" of [self-duality](grh_forall_psi0_mul_eq_one_iff.md) of $`\widehat{\mathcal O}_E`$ under $`\psi_0`$, applied to $`r-\bar r`$, gives $`\psi_0((r-\bar r)x)=1`$. Hence $`z\in C_M`$. Next, $`\bar y=y`$ gives $`\overline{wy}=\bar wy`$, so $`zy=wy+\overline{wy}`$. By the hypothesis and Claim 2(b),

```math
1=\psi_f(\tfrac12zy)=\psi_f\bigl(\tfrac12(wy+\overline{wy})\bigr)=\psi_f(wy)=\psi_f(t_0\,(my)\,r)=\psi_0\bigl((my)r\bigr).
```

This holds for every $`r\in\widehat{\mathcal O}_E`$. The direction "$`\Rightarrow`$" of [self-duality](grh_forall_psi0_mul_eq_one_iff.md), applied to $`my`$, gives $`my\in\widehat{\mathcal O}_E`$. $`\square`$

**Claim 6 (joint measurability).** $`F`$ is continuous on $`\mathbb A^+\times\mathbb A^\kappa`$ and measurable for the product of the Borel $`\sigma`$-algebras of $`\mathbb A^+`$ and $`\mathbb A^\kappa`$. Also the Borel $`\sigma`$-algebra of $`\mathbb A^\kappa`$ is the product of $`|\kappa|`$ copies of that of $`\mathbb A`$.

*Proof.* Continuity: $`(z,x)\mapsto\tfrac12z\,q(x)`$ is built from the continuous ring operations of $`\mathbb A`$, the continuous involution and the inclusion $`\mathbb A^+\subseteq\mathbb A`$; and $`\psi_f`$ is continuous. Second countability: each $`E_v`$ is a finite-dimensional normed $`\mathbb Q_p`$-vector space, $`p`$ the residue characteristic, hence second countable since $`\mathbb Q`$ is dense in $`\mathbb Q_p`$. For a finite set $`T`$ of finite places, $`U_T=\prod_{v\in T}E_v\times\prod_{v\notin T}\mathcal O_v`$ is open in $`\mathbb A`$ and carries the product topology. It is a countable product of second countable spaces, hence second countable. There are countably many finite places, so countably many $`T`$, and $`\mathbb A=\bigcup_TU_T`$. The union of countable bases of the open subspaces $`U_T`$ is a countable base of $`\mathbb A`$. Hence $`\mathbb A`$, its subspace $`\mathbb A^+`$ and the finite product $`\mathbb A^\kappa`$ are second countable. For second countable spaces $`X,Y`$ with countable bases $`\mathcal B_X,\mathcal B_Y`$, every open $`W\subseteq X\times Y`$ is the union of the countably many $`U\times V\subseteq W`$ with $`U\in\mathcal B_X`$, $`V\in\mathcal B_Y`$. So $`W`$ lies in the product $`\sigma`$-algebra, and the Borel $`\sigma`$-algebra of $`X\times Y`$ equals the product of the Borel $`\sigma`$-algebras (the reverse inclusion holds because the projections are continuous). Applied to $`\mathbb A^+\times\mathbb A^\kappa`$ and to $`\mathbb A^\kappa`$, this gives both assertions, and the continuous $`F`$ is measurable for the product $`\sigma`$-algebra. $`\square`$

**Assembly.** Let $`\lambda_M`$ be the restriction of $`\lambda`$ to $`C_M`$, a finite measure since $`\lambda(C_M)<\infty`$; $`\mu`$ is finite by hypothesis. By Claim 6, $`F`$ is measurable on $`C_M\times\mathbb A^\kappa`$ for the product $`\sigma`$-algebra. It has $`|F|=1`$, so $`\int|F|\,d(\lambda_M\otimes\mu)=\lambda(C_M)\,\mu(\mathbb A^\kappa)<\infty`$. The [Fubini theorem](../library/folland_real_analysis/assets/lib_fubini_tonelli.md) therefore applies and gives

```math
\int_{C_M}\int_{\mathbb A^\kappa}F(z,x)\,d\mu(x)\,d\lambda(z)=\int_{\mathbb A^\kappa}\int_{C_M}F(z,x)\,d\lambda(z)\,d\mu(x).
```

Fix $`x`$ and put $`y=q(x)`$. By Claim 1(b), $`\bar y=y`$, and $`F(z,x)=\chi_y(z)`$. Claims 4 and 5 give $`\int_{C_M}F(z,x)\,d\lambda(z)=\lambda(C_M)\,\mathbf 1_S(x)`$ for every $`x`$. Here $`S`$ is Borel by Claim 3, and $`\mu(S)\le\mu(\mathbb A^\kappa)<\infty`$. Hence the left-hand side equals

```math
\int_{\mathbb A^\kappa}\lambda(C_M)\,\mathbf 1_S\,d\mu=\lambda(C_M)\,\mu(S),
```

a nonnegative real number, both factors being finite. Its extended norm in $`[0,\infty]`$ is itself, viewed in $`[0,\infty]`$, which is the product $`\mathrm{vol}(C_M)\,\mu\{x:m(x^{\mathrm H}x-\beta)\in\widehat{\mathcal O}_E\}`$ computed in $`[0,\infty]`$. This is the claimed identity. $`\blacksquare`$

## Formalization

```lean
lemma enorm_integral_codifferent {M : ℕ} {E} [Field E] [CMType E] [WeilData E] {m β : 𝔸f E} [n :
  Fact (volume (SetLike.coe (codifferent E M)) < ∞)] (u : M * m = 1) (hβ : star β = β) {μ :
  Measure (κ → _)} (_ : IsFiniteMeasure μ) : ‖∫ z in SetLike.coe (codifferent E M), ∫ x,
  (ψf E ((2⁻¹ : E) * (z * (star x ⬝ᵥ x - β))) : ℂ) ∂μ‖ₑ =
  volume (SetLike.coe (codifferent E M)) * μ {x | m * (star x ⬝ᵥ x - β) ∈ Ô E}
```

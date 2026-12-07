---
type: lemma
title: "Central Fourier coefficients of a right translate minus a scalar multiple"
status: draft
source:
  kind: note
depends_on: [grh_gap_is_dual_family_rat_matrices, lib_adele_fundamental_domain_volume]
uses_definitions: [grh_splitting, grh_is_dual_family_2, grh_std_add_char, grh_to_adele_2, grh_weil_data, grh_space_2, grh_std_form_2, grh_g_of_mat, grh_space_gamma, grh_quot_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.centreCoeff_sub"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "117-122"
  statement_hash: "54ecacdcab88"
  proof_hash: "aa61c44bdc17"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,p,n_0`$ be finite index sets. Fix $`s:n\to\mathbb Z^\times`$ and a Hermitian space $`W`$ with adelic frame for $`(E,n,s)`$, and let $`G=G(E,s)`$ be the corresponding adelic unitary group. Let $`D:G\to\mathbb C`$, and fix $`s_0:n_0\to\mathbb Z^\times`$ and a Hermitian space $`W_0`$ with adelic frame for $`(E,n_0,s_0)`$. Assume that $`D`$ is automorphic for $`W`$, that is, continuous and invariant under left multiplication by the rational subgroup $`\Gamma_W`$. Let $`D':G\to\mathbb C`$ have the same two properties. For any $`c\in\mathbb C`$ and $`Y\in G`$, set $`F(x)=D(xY)-cD'(x)`$.

Then $`F`$ is continuous and invariant under left multiplication by $`\Gamma_W`$. Moreover, for every [splitting](../definitions/grh_splitting.md) $`H\in\mathrm{Spl}_p(W,W_0)`$, every $`T\in\mathrm{Mat}_{p\times p}(E)`$, and every $`g\in G`$, the [central Fourier coefficients](grh_centre_coeff_rat_mul.md) $`U^H_T`$ (with $`f=U`$ in the defining integral) satisfy

```math
F^H_T(g)=D^H_T(gY)-c\,D'^H_T(g).
```

## Proof

First, $`F(x)=D(xY)-cD'(x)`$ is continuous on $`G`$ because $`D`$ and $`D'`$ are continuous and right multiplication $`x\mapsto xY`$ is continuous on the topological group $`G`$. For $`\gamma\in\Gamma_W`$ and $`x\in G`$, associativity gives $`(\gamma x)Y=\gamma(xY)`$, so left $`\Gamma_W`$-invariance of $`D`$ and $`D'`$ yields

```math
F(\gamma x)=D\bigl(\gamma(xY)\bigr)-cD'(\gamma x)=D(xY)-cD'(x)=F(x).
```

We now define the central Fourier coefficients $`U^H_T`$ for a [splitting](../definitions/grh_splitting.md) $`H=(k,l,i)\in\mathrm{Spl}_p(W,W_0)`$ and a matrix $`T\in\mathrm{Mat}_{p\times p}(E)`$. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md), applied entrywise to matrices, and write $`(\cdot)^{\mathrm H}`$ for the conjugate transpose with respect to the CM involution on $`E`$ and the induced involution on $`\mathbb A_E`$ (complex conjugation at the infinite places and the CM-induced involution on $`\mathbb A_{E,f}`$, so that $`\iota(A)^{\mathrm H}=\iota(A^{\mathrm H})`$). Put $`B=\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ with the product topology and let $`\Lambda=\iota(\mathrm{Mat}_{p\times p}(E))\subseteq B`$ be the additive subgroup of diagonally embedded rational $`p\times p`$ matrices. Because $`E`$ is a CM field, it is totally complex, so $`\mathbb A_E`$ is its adele ring; by [the fundamental domain theorem](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md), $`\iota(E)`$ is discrete in $`\mathbb A_E`$ and $`\mathbb A_E/\iota(E)`$ is compact. Since $`p`$ is finite, the componentwise projection $`B=\mathbb A_E^{p\times p}\to(\mathbb A_E/\iota(E))^{p\times p}`$ is a continuous open surjective homomorphism with kernel $`\Lambda`$, so $`B/\Lambda\cong(\mathbb A_E/\iota(E))^{p\times p}`$ is compact and Hausdorff, and hence carries a unique Borel Haar probability measure $`\mu`$.

For $`M\in B`$, define the trace character $`\chi_T(M)=\psi_E(\mathrm{tr}(\iota(T)M))`$, where $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$. Since $`E`$ is totally complex and $`p`$ is finite, [trace characters form a dual family for the rational matrix lattice](grh_gap_is_dual_family_rat_matrices.md), so $`(\chi_T)_{T\in\mathrm{Mat}_{p\times p}(E)}`$ is a [dual family](../definitions/grh_is_dual_family_2.md) for $`\Lambda`$; by condition 1 of a dual family, $`\chi_T`$ is continuous and $`\Lambda`$-periodic: $`\chi_T(A+M)=\chi_T(M)`$ for all $`A\in\Lambda`$ and $`M\in B`$.

Next, write $`W=(J_W,x_W)`$ for the Gram matrix and adelic frame of the [Hermitian space](../definitions/grh_space_2.md) $`W`$, so that $`x_W^{\mathrm H}\iota(J_W)x_W=J_{s,\mathbb A}`$, where $`J_{s,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md) (Hermitian since $`s`$ takes values in $`\{\pm 1\}`$). Set $`K=x_W^{-1}\iota(k)\in\mathrm{Mat}_{n\times p}(\mathbb A_E)`$. From $`x_W^{-\mathrm H}J_{s,\mathbb A}=\iota(J_W)x_W`$ we obtain $`K^{\mathrm H}J_{s,\mathbb A}=\iota(k^{\mathrm H}J_W)x_W`$, and hence

```math
K^{\mathrm H}J_{s,\mathbb A}K=\iota(k^{\mathrm H}J_Wk)=0
```

by the isotropy condition $`k^{\mathrm H}J_Wk=0`$ of $`H`$. For $`M\in B`$, set

```math
m(M)=I_n+K(M-M^{\mathrm H})K^{\mathrm H}J_{s,\mathbb A}\in\mathrm{Mat}_{n\times n}(\mathbb A_E).
```

Since $`M-M^{\mathrm H}`$ is skew-Hermitian, $`J_{s,\mathbb A}^{\mathrm H}=J_{s,\mathbb A}`$, and $`K^{\mathrm H}J_{s,\mathbb A}K=0`$, expanding shows both $`m(M)^{\mathrm H}J_{s,\mathbb A}m(M)=J_{s,\mathbb A}`$ and $`m(M)m(N)=m(M+N)`$ for all $`M,N\in B`$, with $`m(0)=I_n`$. Thus $`m(M)`$ defines an [element of the adelic unitary group](../definitions/grh_g_of_mat.md) $`\mathsf z_H(M)\in G`$, and $`\mathsf z_H\colon B\to G`$ is a group homomorphism from the additive group $`B`$ to $`G`$. Since $`M\mapsto m(M)`$ and $`M\mapsto m(M)^{-1}=m(-M)`$ are continuous into $`\mathrm{Mat}_{n\times n}(\mathbb A_E)`$, their infinite and finite components are continuous, so $`\mathsf z_H`$ is continuous. Moreover, for $`A=\iota(A_0)\in\Lambda`$ with $`A_0\in\mathrm{Mat}_{p\times p}(E)`$, substituting $`K=x_W^{-1}\iota(k)`$ and $`K^{\mathrm H}J_{s,\mathbb A}=\iota(k^{\mathrm H}J_W)x_W`$ gives $`m(\iota(A_0))=x_W^{-1}\iota(u)x_W`$, where

```math
u=I_n+k(A_0-A_0^{\mathrm H})k^{\mathrm H}J_W\in\mathrm{Mat}_{n\times n}(E).
```

Because $`k^{\mathrm H}J_Wk=0`$, the matrix $`u`$ is invertible in $`\mathrm{Mat}_{n\times n}(E)`$ with inverse $`I_n-k(A_0-A_0^{\mathrm H})k^{\mathrm H}J_W`$. Furthermore,

```math
\iota(u^{\mathrm H}J_Wu)=x_W^{-\mathrm H}m(\iota(A_0))^{\mathrm H}\bigl(x_W^{\mathrm H}\iota(J_W)x_W\bigr)m(\iota(A_0))x_W^{-1}=x_W^{-\mathrm H}J_{s,\mathbb A}x_W^{-1}=\iota(J_W),
```

so $`u^{\mathrm H}J_Wu=J_W`$ by injectivity of $`\iota`$. Hence $`u\in U(J_W)(E)`$ and $`\mathsf z_H(\iota(A_0))\in\Gamma_W`$ by the definition of the [rational subgroup](../definitions/grh_space_gamma.md).

For any function $`U\colon G\to\mathbb C`$ and $`g\in G`$, the central Fourier coefficient $`U^H_T(g)`$ is defined as the [Haar mean](../definitions/grh_quot_mean.md) over chosen coset representatives $`\tilde q\in B`$ of $`q\in B/\Lambda`$:

```math
U^H_T(g)=\int_{B/\Lambda}\chi_T(\tilde q)\,U\bigl(\mathsf z_H(\tilde q)g\bigr)\,d\mu(q).
```

Whenever $`U\colon G\to\mathbb C`$ is continuous and left $`\Gamma_W`$-invariant, the map $`M\mapsto U(\mathsf z_H(M)g)`$ is continuous on $`B`$ (by continuity of $`\mathsf z_H`$, right multiplication by $`g`$, and $`U`$) and $`\Lambda`$-periodic: for $`A\in\Lambda`$, $`\mathsf z_H(A+M)g=\mathsf z_H(A)\mathsf z_H(M)g`$ with $`\mathsf z_H(A)\in\Gamma_W`$, so $`U(\mathsf z_H(A+M)g)=U(\mathsf z_H(M)g)`$. Together with continuity and $`\Lambda`$-periodicity of $`\chi_T`$, the integrand $`f_{U,T,g}(M)=\chi_T(M)U(\mathsf z_H(M)g)`$ is continuous and $`\Lambda`$-periodic on $`B`$. Consequently, $`q\mapsto f_{U,T,g}(\tilde q)`$ is independent of the choice of representatives $`\tilde q`$ and descends to a continuous function on the compact space $`B/\Lambda`$ (by the universal property of the quotient topology), so it is bounded and Borel measurable, hence $`\mu`$-integrable.

Finally, for every $`M\in B`$ and $`g\in G`$, associativity gives $`(\mathsf z_H(M)g)Y=\mathsf z_H(M)(gY)`$, so

```math
\chi_T(M)\,F\bigl(\mathsf z_H(M)g\bigr)=\chi_T(M)\,D\bigl(\mathsf z_H(M)(gY)\bigr)-c\,\chi_T(M)\,D'\bigl(\mathsf z_H(M)g\bigr).
```

Since $`D`$ and $`D'`$ are both continuous and left $`\Gamma_W`$-invariant, the functions $`q\mapsto\chi_T(\tilde q)D(\mathsf z_H(\tilde q)(gY))`$ and $`q\mapsto\chi_T(\tilde q)D'(\mathsf z_H(\tilde q)g)`$ are $`\mu`$-integrable on $`B/\Lambda`$. Linearity of the Bochner integral therefore gives

```math
F^H_T(g)=\int_{B/\Lambda}\chi_T(\tilde q)\,D\bigl(\mathsf z_H(\tilde q)(gY)\bigr)\,d\mu(q)-c\int_{B/\Lambda}\chi_T(\tilde q)\,D'\bigl(\mathsf z_H(\tilde q)g\bigr)\,d\mu(q)=D^H_T(gY)-c\,D'^H_T(g).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L117-L122)

```lean
/-- For automorphic D, D' on the group of W, F(g) = D(gY) − c·D'(g) is automorphic, and along
every splitting H its Fourier coefficient at T and g is that of D at gY minus c times that
of D' at g. -/
lemma centreCoeff_sub {D'} (h' : IsAutFunction W D') c Y : let F := (D <| · * Y) - c •
    D'; IsAutFunction W F ∧ ∀ (H : W.Splitting W₀ p) T g, H.centreCoeff T F g = H.centreCoeff T D
    (g * Y) - c * H.centreCoeff T D' g := ⟨⟨hD.rec (h'.rec (by fun_prop)), by simp_all [hD.2,
  h'.2]⟩, by simp_intro .. [mul_sub, ← quotMean_const_mul, mul_left_comm _ c]; refine
  integral_sub ?_ (.const_mul ?_ _) <;> exact (isDualFamily_ratMatrices.isContPeriodic_mul
  (isContPeriodic_radicalCentre _ ‹_› _) _).integrable_out⟩
```

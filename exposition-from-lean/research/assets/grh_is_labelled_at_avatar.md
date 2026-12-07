---
type: lemma
title: "Tame inertia label of the rank-one avatar at a split place"
status: draft
source:
  kind: note
depends_on: [grh_avatar_compat_at_of_stably_unram, grh_base_change_fin_part_loc_idele, grh_char_unramified_at_upsilon, grh_local_artin_tame_symbol]
uses_definitions: [grh_faithful_char, grh_is_labelled_at_2, grh_poly_kills_at, grh_char_name, grh_has_weight_to_algebraic, grh_parameters_2, grh_data_2, grh_has_weight, grh_is_tame_exponent, grh_is_killed_by, grh_linear_frob, grh_avatar_compat_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isLabelledAt_avatar"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "78-84"
  statement_hash: "f506c3d4d2f8"
  proof_hash: "0eba9dd9786c"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Let $`E=K(\zeta_{N_1})`$ be the CM field of $`D`$, where $`K=\mathbb Q(i\sqrt d)`$ is the imaginary quadratic field of $`P`$ and $`N_1=N_1(s)`$ is the cyclotomic order at the exponent $`s`$ of $`D`$. Use the chosen CM type $`\Phi`$, the splitting character $`\upsilon`$ from the chosen Weil data, and the embedding of $`E`$ into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$ through $`\mathbb Q(\zeta_{N_1d})`$. Let $`\ell`$ be a natural prime with a chosen ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$.

Let $`a`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on their principal points. Let $`e`$ assign an integer to each infinite place and let $`\psi=(\psi_v)_v`$ be a family of complex multiplicative characters of the finite residue fields $`\kappa_v`$, with the characters extended by zero at zero. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e`$ and tame part $`\psi`$. Thus all but finitely many $`\psi_v`$ are trivial, and on norm-one adeles $`u`$ with integral finite part, $`a(u)`$ is the product of the archimedean factors $`u_v^{e(v)}`$ and the residue factors $`\psi_v(u\bmod v)`$, with the latter taken as a finite product over the nontrivial factors.

For integers $`k,j`$, let $`\theta=a^{\mathrm{alg}}_{k,j}`$ be the [associated algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md) with finite-idele component

```math
\theta_f=\mathrm{BC}(a)_f\,\upsilon_f^{-k}|\cdot|_f^{j-k/2},\qquad \mathrm{BC}(a)(x)=a(x/\overline{x}).
```

Here $`|\cdot|_f`$ is the finite-idele modulus, and the infinity-type exponents at $`\Phi_v`$ and $`\overline{\Phi_v}`$ are $`j+e(v)-k`$ and $`j-e(v)`$, respectively. Write $`r`$ for the one-dimensional scalar representation of $`G_E=\mathrm{Gal}(\Omega/E)`$ given by the $`\ell`$-adic avatar of $`\theta`$.

Let $`w`$ be a finite place of $`E`$, $`A`$ a valuation subring of $`\Omega`$, and $`f\in\mathbb N`$. Assume $`\psi_{\overline w}=1`$ and $`\overline w\ne w`$, where the bar denotes CM conjugation. Set $`T=\omega_{\kappa_w}`$, the [chosen injective multiplicative character](../definitions/grh_faithful_char.md) on $`\overline{\kappa_w}`$, and put $`\lambda=\mathrm{name}_T(\psi_w)\in\kappa_w^\times`$, the [name](../definitions/grh_char_name.md) of $`\psi_w`$. The label convention is that if $`q_w=|\kappa_w|`$ and $`T(\lambda)=\exp(2\pi i/(q_w-1))^b`$, then $`\psi_w`$ is the restriction of $`T^b`$ to $`\kappa_w`$.

For every $`s\in G_E`$ and $`n\in\mathbb N`$ such that $`n`$ is a [tame exponent](../definitions/grh_is_tame_exponent.md) of $`s`$ at $`A`$ (for $`w`$, $`T`$ and $`f`$), the polynomial $`P_n`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r`$ at $`(A,s)`$, where

```math
P_n(X)=X-\iota_\ell\bigl((T^n)(\lambda)\bigr),
```

and $`\lambda`$ is viewed in $`\overline{\kappa_w}`$. The tame-exponent premise requires that $`A`$ lie over $`w`$, that $`f\ne0`$, and that $`s`$ belong to the inertia group at $`A`$. Lying over $`w`$ means that for each $`x\in\mathcal O_E`$, its image has $`A`$-valuation less than $`1`$ exactly when $`x\in w`$. Inertia consists of the elements stabilizing $`A`$ and acting trivially on its residue field. The premise further requires witnesses $`\varphi\colon\mathcal O_\Omega\to\overline{\kappa_w}`$, a ring homomorphism, $`\varpi\in E`$, $`z\in\Omega`$, and $`t\in\mathcal O_\Omega`$. The kernel of $`\varphi`$ contains the preimage in $`\mathcal O_\Omega`$ of the maximal ideal of $`A`$, and $`\varphi`$ restricts to reduction at $`w`$ on $`\mathcal O_E`$. The element $`\varpi`$ is a uniformizer in the sense that $`v_A(x)<1`$ if and only if $`v_A(x)\le v_A(\varpi)`$ for every $`x\in E`$. With $`Q=q_w^f`$, the witnesses satisfy

```math
z^{Q-1}=\varpi,\qquad t=s(z)/z,\qquad T(\varphi(t))=\exp(2\pi i/(Q-1))^n.
```

The annihilation of $`r`$ at $`(A,s)`$ by $`P_n`$ asserts that $`P_n(r(s))=0`$ whenever $`v_A(\ell)=1`$. It also asserts that for every compatible $`\ell`$-adic place embedding $`L`$ inducing $`A`$, with group map $`j_L`$, and every $`m\in\mathbb N`$ such that $`(j_L(s),m)`$ is a Weil pair, $`P_n`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,m}`$ on the restriction of $`r`$ to the decomposition group at $`A`$. Here a Weil pair $`(g,m)`$ means that $`g^{-1}`$ induces the $`\ell^m`$-power map on the residue field of the integers of $`\overline{\mathbb Q}_\ell`$. This killing condition requires potential crystallinity and vanishing of the polynomial evaluated on the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,m}`$ for the pair, with coefficients acting through the representation factor on the crystalline period tensor product.

## Proof

Fix $`s`$ and $`n`$ satisfying the tame-exponent premise. This gives $`A`$ over $`w`$ and $`s`$ in inertia. The inverse $`s^{-1}`$ is also in inertia, so $`s^{-1}`$ is a $`q_w^0`$-Frobenius at $`A`$, since $`q_w^0=1`$ and inertia is defined by the arithmetic Frobenius condition with exponent $`1`$.

Apply [the local compatibility of avatars over stably unramified CM fields](grh_avatar_compat_at_of_stably_unram.md) to $`\theta`$, using that $`E`$ is stably unramified. In the definition of [local compatibility of the avatar](../definitions/grh_avatar_compat_at.md), take the given $`A`$ and $`s`$ and choose degree $`0\le1`$. Its local compatibility clause gives $`x\in E_w^\times`$ of multiplicative valuation $`1`$ whose image under the local Artin map is the class of $`s`$ in the topological abelianization of the decomposition group at $`A`$. It gives, at the same time,

```math
X-\iota_\ell\bigl(\theta_f([x]_w)\bigr)\ \text{annihilates}\ r\ \text{at}\ (A,s).
```

Write $`\widetilde{x}\in\kappa_w^\times`$ for the reduction of the local unit $`x`$, and $`[x]_w`$ for the finite idele with component $`x`$ at $`w`$ and $`1`$ elsewhere. By the formula for the associated algebraic Hecke character at a local idele, the modulus factor in $`\theta_f([x]_w)`$ is $`(\sqrt{q_w})^{(2j-k)\log(v_w(x))}`$, where the logarithm is in the multiplicative valuation group. Since $`v_w(x)=1`$, the exponent is zero and the factor is $`1`$. Since [the splitting character is unramified at every finite place](grh_char_unramified_at_upsilon.md), by the definition of unramifiedness the value of $`\upsilon_f`$ on this local idele is $`1`$, so its $`(-k)`$-th power is also $`1`$. Finally, [base change on local units at a split finite place](grh_base_change_fin_part_loc_idele.md) uses the weight hypothesis, $`\overline w\ne w`$, and $`\psi_{\overline w}=1`$ to give $`\mathrm{BC}(a)_f([x]_w)=\psi_w(\widetilde{x})`$. Consequently,

```math
\theta_f([x]_w)=\psi_w(\widetilde{x}).
```

Since $`\kappa_w`$ is finite (being the residue field of a finite place of a number field), an injective multiplicative character $`\overline{\kappa_w}\to\mathbb C`$ exists, so $`T=\omega_{\kappa_w}`$ is injective and $`\lambda=\mathrm{name}_T(\psi_w)\in\kappa_w^\times`$ is defined. Because $`q_w\ge 2`$ and $`f\ne 0`$, we have $`Q=q_w^f>1`$, and $`q_w-1`$ divides $`Q-1`$. Set $`k=(Q-1)/(q_w-1)\in\mathbb N`$ (so $`k\ge 1`$) and $`y=z^k\in\Omega`$, giving $`y^{q_w-1}=z^{(q_w-1)k}=z^{Q-1}=\varpi`$. Since the reduction map $`\mathcal O_E\to\kappa_w`$ is surjective, choose $`x_0\in\mathcal O_E`$ whose residue in $`\kappa_w`$ is $`\widetilde{x}`$. As $`v_w(x)=1`$ and $`x_0`$ has the same residue $`\widetilde{x}`$, the image of $`x_0`$ in $`E_w`$ satisfies $`v_w(x-x_0)<1`$. Here $`\mathrm{Gal}(\Omega/E)`$ is the absolute Galois group of the number field $`E\subset\Omega`$ (compact, totally disconnected, with continuous operations and open point stabilizers), $`A`$ lies over $`w`$, $`\varpi`$ is a uniformizer for $`A`$, $`s\in I_A\subseteq D_A`$, and $`\mathrm{Art}_{E_w,A}(x)=[s]`$. Applying [the tame symbol formula for the local Artin map](grh_local_artin_tame_symbol.md) to $`y`$ and $`x_0`$ yields $`v_A(s(y)/y-x_0)<1`$.

Note that $`s(y)/y=s(z^k)/z^k=(s(z)/z)^k=t^k`$ (here $`\varpi\ne 0`$, since $`w`$ is a nonzero prime ideal and $`\varpi`$ is a uniformizer, so $`z\ne 0`$). Because $`t\in\mathcal O_\Omega`$ and $`x_0\in\mathcal O_E\subseteq\mathcal O_\Omega`$, the difference $`t^k-x_0`$ lies in $`\mathfrak m_A\cap\mathcal O_\Omega\subseteq\ker\varphi`$, whence $`\varphi(t)^k=\varphi(t^k)=\varphi(x_0)=\widetilde{x}`$ in $`\overline{\kappa_w}`$. By the label convention, there is $`b\in\mathbb N`$ with $`T(\lambda)=\exp(2\pi i/(q_w-1))^b`$ such that $`\psi_w`$ is the restriction of $`T^b`$ to $`\kappa_w`$. Since $`\lambda,\widetilde{x}\in\kappa_w^\times`$ are nonzero in $`\overline{\kappa_w}`$ and $`Q-1=(q_w-1)k\ne 0`$, the witness equation $`T(\varphi(t))=\exp(2\pi i/(Q-1))^n`$ gives

```math
(T^n)(\lambda)=T(\lambda)^n=\exp\!\left(\frac{2\pi i\,bn}{q_w-1}\right)=\exp\!\left(\frac{2\pi i\,kbn}{(q_w-1)k}\right)=T(\varphi(t))^{kb}=T(\varphi(t)^k)^b=T(\widetilde{x})^b=(T^b)(\widetilde{x})=\psi_w(\widetilde{x}).
```

Thus the polynomial in the local compatibility conclusion equals $`P_n`$. In the definition of being [tamely labelled](../definitions/grh_is_labelled_at_2.md), the residue polynomial $`X-\lambda`$ has the sole root $`\lambda`$ in $`\overline{\kappa_w}`$, with multiplicity one. Its product of corresponding lifted factors is therefore exactly $`P_n`$. Substituting the polynomial equality into the compatibility conclusion proves the required annihilation for every tame-exponent witness, hence the stated labelling. When $`f=0`$, the tame-exponent premise is false, so the universal implication holds in that case as well.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L78-L84)

```lean
/-- Let w be split, A a place over w, and the tame part ψ of a trivial at w̄. Then inertia at A
acts on the avatar of bc(a)·υ^{−k}·|·|^{j−k/2} through the tame character given by the label
of ψ_w. -/
lemma isLabelledAt_avatar {w A f} (b : ψ (star w) = 1) (c :
  w.IsSplit) : let T := faithfulChar (ResField w); IsLabelledAt A T f (PolyKillsAt ((scalar
    (Fin 1)).comp (h.toAlgebraic k j).avatar) A) (X - C (charName T (ψ w)).1) := fun s y hy ↦ by
  choose x a b H using
    (avatarCompatAt_of_stablyUnram (h.toAlgebraic k j) hy.1).2.2 s 0 bot_le (inv_mem hy.2.2.1)
  simpa [*, hy.pow_apply_charName _ a b, toAlgebraic, baseChange_finPart_locIdele,
    charUnramifiedAt_upsilon ..] using H
```

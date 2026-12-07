---
type: lemma
title: "Composing paired split-level lift maps gives a multiple of the Fourier operator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_is_split_level, grh_is_split_level_lift_fn, grh_last_row_datum, grh_last_col_datum, grh_char_datum, grh_diag_n_inv, grh_ramified, grh_fourier_op]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsSplitLevel.compUpTo_pairs_eq_smul"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "233-255"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md). Let $`P`$ be a finite set of finite places of $`E`$ and $`N`$ a prime such that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$, and put $`R=\prod_{w\in P}E_w`$, the product of the completions, with integral subring $`\mathcal O_P`$. Write $`\mathrm{infl}_\Lambda`$ for the [inflation of residue functions](../definitions/grh_is_split_level_lift_fn.md), $`\mathrm{red}_\Lambda`$ for the entrywise reduction of integral invertible matrices to $`(\mathbb Z/N)^P`$, $`\mathbf 1^{\mathrm{row}}`$ for the [indicator of the last row](../definitions/grh_last_row_datum.md) $`e_*`$, $`\mathbf 1^{\mathrm{col}}_y`$ for the [indicator of the last column](../definitions/grh_last_col_datum.md) $`y`$, $`e_*`$ for the last standard basis vector, $`\psi^{\mathrm{row}}_y`$ for the [last-row character function](../definitions/grh_char_datum.md), and $`u_0=\mathrm{diag}(1,N_P)^{-1}`$ for the [inverse diagonal matrix at the split level](../definitions/grh_diag_n_inv.md).

For each $`j\in\mathbb N`$ let $`X_j`$ be a finite set and $`\pi_j`$ a complex representation of $`\mathrm{GL}_{X_j\sqcup\{*\}}(R)`$ on a space $`V_j`$. For each $`j`$ let $`\gamma_j\in\mathbb C`$ and let $`L_j`$ be a complex-linear map from the functions $`\mathrm{Mat}_{(X_{j+1}\sqcup\{*\})\times(X_j\sqcup\{*\})}(R)\to\mathbb C`$ to the linear maps $`V_j\to V_{j+1}`$, satisfying the following lift law with constant $`\gamma_j`$:

1. $`\pi_{j+1}(b)\,L_j\bigl[\mathrm{infl}_\Lambda\bigl(t\mapsto f(\mathrm{red}_\Lambda(b)\,t\,\mathrm{red}_\Lambda(a))\bigr)\bigr]\,\pi_j(a)\varphi=L_j[\mathrm{infl}_\Lambda f]\varphi`$ for all integral invertible $`a`$, $`b`$ (viewed over $`R`$), all functions $`f`$ of residue matrices and all $`\varphi\in V_j`$;
2. $`\pi_{j+1}(u_0)\,L_j[\mathbf 1^{\mathrm{row}}]\varphi=\gamma_j\,L_j[\mathbf 1^{\mathrm{col}}_{e_*}]\,\pi_j(u_0)\varphi`$ for all $`\varphi\in V_j`$.

Let $`\varphi\in V_0^{\mathrm{ram}}`$ be a [ramified vector](../definitions/grh_ramified.md) for $`\pi_0`$, let $`d\colon\mathbb N\to\mathbb C`$, and let $`p\in\mathbb N`$. For $`i\in\mathbb N`$ let $`M_i\colon V_{2i}\to V_{2i+2}`$ be

```math
M_i=d_i\,\pi_{2i+2}(u_0)\circ\sum_{y}L_{2i+1}[\psi^{\mathrm{row}}_y]\circ L_{2i}[\mathbf 1^{\mathrm{col}}_y],
```

the sum running over all $`y\colon X_{2i+1}\sqcup\{*\}\to(\mathbb Z/N)^P`$, and let $`o_i`$ be the number of such $`y`$ for which, at every $`w\in P`$, some entry $`y(c)(w)`$ is a unit of $`\mathbb Z/N`$. Then, with $`\mathsf F_{\pi_0}`$ the [Fourier operator](../definitions/grh_fourier_op.md) and $`C_j`$ the [initial composite](../definitions/grh_comp_up_to.md) of the first $`j`$ maps $`L_i[\mathbf 1^{\mathrm{col}}_{e_*}]\colon V_i\to V_{i+1}`$ (with $`C_0=\mathrm{id}_{V_0}`$),

```math
M_{p-1}\circ\cdots\circ M_0(\varphi)=\Bigl(\prod_{i< p}d_i\,o_i\prod_{l<2i+2}\gamma_l\Bigr)\,\bigl(L_{2p-1}[\mathbf 1^{\mathrm{col}}_{e_*}]\circ\cdots\circ L_0[\mathbf 1^{\mathrm{col}}_{e_*}]\bigr)\bigl(\mathsf F_{\pi_0}^{\,p}\varphi\bigr).
```

## Proof

Write $`B=(\mathbb Z/N)^P`$, $`I_j=X_j\sqcup\{*\}`$, $`\rho_j`$ for the action of $`\pi_j`$, and $`\bar k=\mathrm{red}_\Lambda(k)`$ for an integral invertible matrix $`k`$. For $`r\in B^{I_j}`$ and $`y\in B^{I_{j+1}}`$ write $`\mathbf 1^{\mathrm{row}}_r`$ and $`\mathbf 1^{\mathrm{col}}_y`$ for the inflations of the indicators of $`\{T:T_{*,\cdot}=r\}`$ and of $`\{T:T_{\cdot,*}=y\}`$ on $`\mathrm{Mat}_{I_{j+1}\times I_j}(B)`$; thus $`\mathbf 1^{\mathrm{row}}=\mathbf 1^{\mathrm{row}}_{e_*}`$. For $`y\in B^{I}`$ with $`y_*\in B^\times`$, the matrix $`\kappa_y`$ of the [Fourier operator](../definitions/grh_fourier_op.md) is integral and $`\bar\kappa_y`$ has last column $`y`$ and last row $`y`$. For $`x\in\mathcal O_P^\times`$ let $`g_x`$ be the scalar matrix $`x\cdot 1`$. Put $`C_j=L_{j-1}[\mathbf 1^{\mathrm{col}}_{e_*}]\circ\cdots\circ L_0[\mathbf 1^{\mathrm{col}}_{e_*}]`$, a map $`V_0\to V_j`$.

**Claim 1 (vanishing).** Let $`w\in P`$, $`\varphi\in V_j^{\mathrm{ram}}`$, and let $`f`$ be a function on $`\mathrm{Mat}_{I_{j+1}\times I_j}(B)`$ with $`f(cT)=f(T)`$ for every $`c\in B`$ with $`c(w)\ne0`$ and $`c(v)=1`$ for $`v\ne w`$. Then $`L_j[\mathrm{infl}_\Lambda f]\varphi=0`$.

*Proof.* By definition of a [ramified vector](../definitions/grh_ramified.md), $`\varphi=u-\rho_j(g_x)u`$ with $`x\in\mathcal O_P^\times`$ and $`\mathrm{red}_v(x)=1`$ for $`v\ne w`$; then $`c=\mathrm{red}_\Lambda(x)`$ is as in the claim. The lift law with $`b=1`$, $`a=g_x`$ gives $`L_j[\mathrm{infl}_\Lambda(T\mapsto f(cT))]\rho_j(g_x)u=L_j[\mathrm{infl}_\Lambda f]u`$, and the left side is $`L_j[\mathrm{infl}_\Lambda f]\rho_j(g_x)u`$ by the invariance of $`f`$. Subtracting gives the claim. $`\square`$

The claim applies to $`f(T)=[T_{*,*}=t]`$ when $`t(w)=0`$, and to $`f(T)=[T_{\cdot,*}=y]`$ when $`y(a)(w)=0`$ for every $`a`$: multiplying by such a $`c`$ changes no entry at the places $`v\ne w`$ and does not change whether an entry vanishes at $`w`$.

**Claim 2 (ramified vectors are preserved).** The lift law with $`b=g_x`$, $`a=g_x^{-1}`$ (for which $`\bar b\,T\,\bar a=T`$) gives $`\rho_{j+1}(g_x)L_j[F]=L_j[F]\rho_j(g_x)`$ for every inflated $`F`$; and $`\rho_j(g_x)`$ is central in the image of $`\rho_j`$, so it commutes with $`\mathsf F_{\pi_j}`$. Hence $`L_j[F]`$ maps $`\mathrm{im}(1-\rho_j(g_x))`$ into $`\mathrm{im}(1-\rho_{j+1}(g_x))`$, $`\mathsf F_{\pi_j}`$ preserves $`\mathrm{im}(1-\rho_j(g_x))`$, and both preserve ramified vectors. In particular $`C_j(\mathsf F_{\pi_0}^{\,q}\varphi)\in V_j^{\mathrm{ram}}`$ for all $`j,q`$.

**Claim 3 (transport).** Let $`k`$ be an integral invertible matrix of the appropriate size and $`v\in V_j`$. Then

```math
\rho_{j+1}(k)L_j[\mathbf 1^{\mathrm{col}}_y]v=L_j[\mathbf 1^{\mathrm{col}}_{\bar ky}]v,\qquad L_j[\mathbf 1^{\mathrm{row}}]\rho_j(k)v=L_j[\mathbf 1^{\mathrm{row}}_{r}]v\ \ (r=\text{last row of }\bar k),\qquad L_j[\psi^{\mathrm{row}}_{\bar ke_*}]\rho_j(k)v=L_j[\psi^{\mathrm{row}}_{e_*}]v .
```

*Proof.* Apply the lift law with $`(b,a)=(k,1)`$ to $`f(T)=[T_{\cdot,*}=\bar ky]`$, noting $`(\bar kT)_{\cdot,*}=\bar ky\iff T_{\cdot,*}=y`$; with $`(b,a)=(1,k)`$ to $`f(T)=[T_{*,\cdot}=r]`$, noting $`(T\bar k)_{*,\cdot}=r\iff T_{*,\cdot}=r\bar k^{-1}=e_*`$; and with $`(b,a)=(1,k)`$ to $`f(T)=\psi_N(T_{*,\cdot}\cdot e_*)`$, noting $`f(T\bar k)=\psi_N(T_{*,\cdot}\cdot\bar ke_*)`$, which is the [last-row character function](../definitions/grh_char_datum.md) at $`\bar ke_*`$. $`\square`$

**Claim 4.** For $`\varphi\in V_j^{\mathrm{ram}}`$,

```math
\rho_{j+1}(u_0)\,L_j[\psi^{\mathrm{row}}_{e_*}]\varphi=\mathsf F_{\pi_{j+1}}\bigl(L_j[\mathbf 1^{\mathrm{col}}_{e_*}]\varphi\bigr)=\gamma_j\,L_j[\mathbf 1^{\mathrm{col}}_{e_*}]\bigl(\mathsf F_{\pi_j}\varphi\bigr).
```

*Proof.* By linearity of $`L_j`$ and $`\mathrm{infl}_\Lambda`$, $`L_j[\psi^{\mathrm{row}}_{e_*}]\varphi=\sum_{t\in B}\psi_N(t)L_j[\mathrm{infl}_\Lambda[T_{*,*}=t]]\varphi`$, and by Claim 1 only the units $`t\in B^\times`$ contribute. Splitting $`[T_{*,*}=t]`$ according to the last column, respectively the last row, gives

```math
L_j[\psi^{\mathrm{row}}_{e_*}]\varphi=\sum_{\substack{y\in B^{I_{j+1}}\\y_*\in B^\times}}\psi_N(y_*)\,L_j[\mathbf 1^{\mathrm{col}}_y]\varphi=\sum_{\substack{r\in B^{I_j}\\r_*\in B^\times}}\psi_N(r_*)\,L_j[\mathbf 1^{\mathrm{row}}_r]\varphi .
```

In the first sum, Claim 3 with $`k=\kappa_y`$ (so $`\bar ke_*=y`$) gives $`L_j[\mathbf 1^{\mathrm{col}}_y]\varphi=\rho_{j+1}(\kappa_y)L_j[\mathbf 1^{\mathrm{col}}_{e_*}]\varphi`$; applying $`\rho_{j+1}(u_0)`$ yields the first equality. In the second sum, Claim 3 with $`k=\kappa_r`$ gives $`L_j[\mathbf 1^{\mathrm{row}}_r]\varphi=L_j[\mathbf 1^{\mathrm{row}}]\rho_j(\kappa_r)\varphi`$, and the second lift law gives $`\rho_{j+1}(u_0)L_j[\mathbf 1^{\mathrm{row}}]\rho_j(\kappa_r)\varphi=\gamma_jL_j[\mathbf 1^{\mathrm{col}}_{e_*}]\rho_j(u_0)\rho_j(\kappa_r)\varphi`$; summing over $`r`$ yields the second equality. $`\square`$

**Claim 5.** For all $`j,q`$: $`\mathsf F_{\pi_j}\bigl(C_j(\mathsf F_{\pi_0}^{\,q}\varphi)\bigr)=\bigl(\prod_{l< j}\gamma_l\bigr)C_j(\mathsf F_{\pi_0}^{\,q+1}\varphi)`$.

*Proof.* Induction on $`j`$; the case $`j=0`$ is trivial. For the step, $`C_{j+1}=L_j[\mathbf 1^{\mathrm{col}}_{e_*}]\circ C_j`$ and $`C_j(\mathsf F_{\pi_0}^{\,q}\varphi)`$ is ramified by Claim 2, so the two equalities of Claim 4 and the induction hypothesis give

```math
\mathsf F_{\pi_{j+1}}C_{j+1}(\mathsf F_{\pi_0}^{\,q}\varphi)=\gamma_jL_j[\mathbf 1^{\mathrm{col}}_{e_*}]\,\mathsf F_{\pi_j}C_j(\mathsf F_{\pi_0}^{\,q}\varphi)=\Bigl(\prod_{l< j+1}\gamma_l\Bigr)C_{j+1}(\mathsf F_{\pi_0}^{\,q+1}\varphi). \qquad\square
```

**Main induction.** We show $`M_{p-1}\circ\cdots\circ M_0(\varphi)=c_p\,C_{2p}(\mathsf F_{\pi_0}^{\,p}\varphi)`$ with $`c_p=\prod_{i< p}d_io_i\prod_{l<2i+2}\gamma_l`$, which is the assertion. For $`p=0`$ both sides are $`\varphi`$. Assume it for $`p`$ and put $`v_0=C_{2p}(\mathsf F_{\pi_0}^{\,p}\varphi)\in V_{2p}^{\mathrm{ram}}`$. Consider $`y\colon X_{2p+1}\sqcup\{*\}\to B`$. If for some $`w\in P`$ all entries $`y(a)(w)`$ vanish, then $`L_{2p}[\mathbf 1^{\mathrm{col}}_y]v_0=0`$ by Claim 1. Otherwise, at every $`w`$ the vector $`y(\cdot)(w)`$ is nonzero over the field $`\mathbb Z/N`$, so it extends to a basis and there is $`\bar k\in\mathrm{GL}_{I_{2p+1}}(B)`$ with $`\bar ke_*=y`$; let $`k`$ be an integral lift (any lift of an invertible residue matrix is invertible over the local rings $`\mathcal O_{E_w}`$). By Claim 3,

```math
L_{2p+1}[\psi^{\mathrm{row}}_y]\,L_{2p}[\mathbf 1^{\mathrm{col}}_y]v_0=L_{2p+1}[\psi^{\mathrm{row}}_y]\,\rho_{2p+1}(k)\,L_{2p}[\mathbf 1^{\mathrm{col}}_{e_*}]v_0=L_{2p+1}[\psi^{\mathrm{row}}_{e_*}]\,L_{2p}[\mathbf 1^{\mathrm{col}}_{e_*}]v_0 .
```

There are exactly $`o_p`$ such $`y`$, so $`M_pv_0=d_po_p\,\rho_{2p+2}(u_0)L_{2p+1}[\psi^{\mathrm{row}}_{e_*}]\,C_{2p+1}(\mathsf F_{\pi_0}^{\,p}\varphi)`$. The vector $`C_{2p+1}(\mathsf F_{\pi_0}^{\,p}\varphi)`$ is ramified, so Claim 4 at $`j=2p+1`$ and then Claim 5 give

```math
M_pv_0=d_po_p\gamma_{2p+1}L_{2p+1}[\mathbf 1^{\mathrm{col}}_{e_*}]\,\mathsf F_{\pi_{2p+1}}C_{2p+1}(\mathsf F_{\pi_0}^{\,p}\varphi)=d_po_p\Bigl(\prod_{l<2p+2}\gamma_l\Bigr)C_{2p+2}(\mathsf F_{\pi_0}^{\,p+1}\varphi).
```

Multiplying by $`c_p`$ and using linearity of $`M_p`$ gives the assertion for $`p+1`$.

## Formalization

```lean
lemma compUpTo_pairs_eq_smul {X : ℕ → _} [∀ j, Fintype (X j)] (π : ∀ j, Rep ℂ (GL (X j ⊕ _)
  (LocProd P))) {L γ : ∀ j, _} (R : ∀ j, LiftLaw _ (π (j + 1)) (L j) (γ j)) {φ} {d : ℕ → ℂ} (h :
  φ ∈ ramified (π 0)) p : compUpTo (M := (π <| 2 * ·)) (d · • (π _).ρ diagNInv ∘ₗ ∑ y, L _
  (charDatum y) ∘ₗ L _ (lastColDatum y)) p φ = (∏ i ∈ range p, d i * #{y : X (2 * i + 1) ⊕ Unit →
  P → ZMod N | ∀ w, ∃ a, IsUnit (y a w)} • ∏ l ∈ range (2 * i + 2), γ l) • compUpTo
  (L · (lastColDatum lastBasisVector)) _ ((fourierOp _ ^ p) φ) :=
```

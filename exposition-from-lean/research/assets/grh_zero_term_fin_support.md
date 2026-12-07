---
type: lemma
title: "Support of the finite zero term under Heisenberg lattice invariance"
status: draft
source:
  kind: note
depends_on: [grh_is_valuation_pair_ohat, grh_mem_std_lattice_iff_psi0, grh_zero_term_fin_fin_heis_op_fin_frame_vector, grh_fin_heis_op_comm, grh_gap_exists_is_primitive_matrix_mul]
uses_definitions: [grh_zero_term_fin, grh_fin_heis_op, grh_weil_data, grh_splitting, grh_k_adelic, grh_splitting_zero_term, grh_integrated, grh_real_weil, grh_vac_vector, grh_fin_frame_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTermFin_support"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "46-54"
  statement_hash: "c0c9f34a48ec"
  proof_hash: "3707bf62b1a0"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions, and let $`V`$ and $`V_0`$ be the corresponding framed hermitian spaces. Fix a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$. Write $`A_f=\mathbb A_{E,f}`$, let $`R=\widehat{\mathcal O}_E\subset A_f`$ be the subring of adeles integral at every finite place, and put $`K=\tilde k_f\in\mathrm{Mat}_{n\times p}(A_f)`$, the finite component of the [isotropic frame](../definitions/grh_k_adelic.md) $`k`$ in standard adelic coordinates. Use $`^*`$ for conjugate transpose with respect to the CM involution.

Write $`H_V(u)=\varrho_f(u)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) on $`\mathcal S(V)`$. Thus $`H_V(u)=\psi_0(\tfrac12c_0u^*u)\,\varrho_V((0,\alpha u))`$, where $`\psi_0(a)=\psi_f(j\alpha\bar\alpha a)`$ and $`c_0=(1-j^{-1})/2`$. Write $`Z^{\mathrm{fin}}_D:\mathcal S(V)\to\mathcal S(V_0)`$ for the [finite zero-term map](../definitions/grh_zero_term_fin.md). This is the continuous complex-linear map obtained by applying the [zero term](../definitions/grh_splitting_zero_term.md) $`Z_D`$ after the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) $`I_V`$ with the Fock vector $`\omega^\infty_{\varepsilon}\bigl(\bigoplus_\tau g_{\infty,\tau}\bigr)\varphi^\circ_\varepsilon`$, where $`\omega^\infty_\varepsilon`$ is the [Fock-model Weil representation](../definitions/grh_real_weil.md), $`\bigoplus_\tau`$ is the block-diagonal sum, $`\varphi^\circ_\varepsilon`$ is the [Gaussian vacuum vector](../definitions/grh_vac_vector.md), and $`g`$ is the adapted element for $`t=1`$ fixed in the definition of $`Z^{\mathrm{fin}}_D`$.

For $`M,M'\in\mathrm{Mat}_{n\times n}(A_f)`$, $`f\in\mathcal S(V)`$ and $`y\in A_f^n`$, suppose that

```math
Z^{\mathrm{fin}}_D(H_V(y)f)\ne 0,\qquad MM'^*=I_n,\qquad H_V(Mx)f=f\quad\text{for every }x\in R^n.
```

Then there exists $`\ell\in R^n`$ such that

```math
K^*(y-M'\ell)=0\quad\text{in }A_f^p.
```

## Proof

Set $`C=\tilde k^{\vee}_f`$, the finite component of the $`k`$-coordinate of the adelic splitting. The $`k`$-coordinate identity of the splitting gives $`CK=I_p`$ after projecting to the finite adeles. Therefore $`X=M'^*K`$ has left inverse $`CM`$, since $`(CM)X=C(MM'^*)K=I_p`$. By [the valuation-pair property of the everywhere-integral finite adeles](grh_is_valuation_pair_ohat.md), $`R\subseteq A_f`$ is a valuation pair. Since $`CM`$ is a left inverse for $`X`$ over $`A_f`$, the [primitive-matrix theorem](grh_gap_exists_is_primitive_matrix_mul.md) applies with the constant zero weight. It gives $`t\in\mathrm{GL}_p(A_f)`$ for which $`P=Xt`$ has entries in $`R`$ and admits a left inverse $`L\in\mathrm{Mat}_{p\times n}(R)`$. In particular, $`LP=I_p`$.

For any $`b\in A_f^p`$, the definition of the [finite frame vector](../definitions/grh_fin_frame_vector.md) $`\mathrm{fr}_{D,f}(1,1)(0,0,b)`$, with the other two vector blocks zero, gives $`Kb`$. Since [the finite zero term intertwines Heisenberg operators along the splitting](grh_zero_term_fin_fin_heis_op_fin_frame_vector.md), $`Z^{\mathrm{fin}}_D(H_V(Kb)v)=H_{V_0}(0)Z^{\mathrm{fin}}_D(v)=Z^{\mathrm{fin}}_D(v)`$ for every $`v\in\mathcal S(V)`$. Indeed, at zero the semicharacter is $`\psi_0(0)=1`$, the finite adelic embedding sends zero to zero, and a Heisenberg representation acts as the identity at zero.

Now take any $`x\in R^p`$. Since $`P`$ has entries in $`R`$, we have $`Px\in R^n`$. Put $`z=MPx`$. The identity $`MM'^*=I_n`$ gives $`z=Ktx`$, and the assumed lattice invariance gives $`H_V(z)f=f`$. By the [commutation relation for finite adelic Heisenberg operators](grh_fin_heis_op_comm.md) in the order $`y,z`$,

```math
H_V(y)f=H_V(y)H_V(z)f=\psi_0(z^*y)\,H_V(z)H_V(y)f.
```

Apply $`Z^{\mathrm{fin}}_D`$. Its complex linearity and its invariance under $`H_V(Ktx)`$ give

```math
Z^{\mathrm{fin}}_D(H_V(y)f)=\psi_0(z^*y)\,Z^{\mathrm{fin}}_D(H_V(y)f).
```

The vector on the left is nonzero, so $`\psi_0(z^*y)=1`$. Also $`(Ktx)^*y=x^*t^*K^*y`$. Since this holds for every $`x\in R^p`$, the [self-duality of the standard finite adelic lattice](grh_mem_std_lattice_iff_psi0.md) gives $`q:=t^*K^*y\in R^p`$.

Take $`\ell=L^*q`$. The subring $`R`$ is stable under the CM involution, so $`L^*`$ has integral entries and $`\ell\in R^n`$. Taking adjoints in $`LP=I_p`$ gives $`P^*L^*=I_p`$. Since $`P^*=t^*K^*M'`$, we obtain

```math
t^*K^*(y-M'\ell)=q-P^*L^*q=0.
```

Multiplying by $`(t^{-1})^*`$ yields $`K^*(y-M'\ell)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L46-L54)

```lean
/-- Let MM'ᴴ = 1 and let f be fixed by ϱ_f(Mx) for all x ∈ Ô^n. If the constant term
`zeroTermFin` of ϱ_f(y)f is nonzero, then y ∈ M'Ô^n + k^⊥, k the finite part of the
isotropic frame of the splitting. -/
lemma zeroTermFin_support M M' {f y} (h : zeroTermFin D (V.finHeisOp y f) ≠ 0) (m : M * M'ᴴ = 1)
  (hf : ∀ x ∈ stdLattice E n, V.finHeisOp (M *ᵥ x) f = f) : ∃ l ∈ stdLattice E n, (D.kAdelic.map
  snd)ᴴ *ᵥ (y - M' *ᵥ l) = 0 := (isValuationPair_Ohat.exists_isPrimitiveMatrix_mul (X := M'ᴴ *
  D.kAdelic.map snd) ⟨D.kCoord.map snd * M, by simp [← M.mul_assoc, m]⟩).elim fun t ⟨_, hK, L, hL,
  eL⟩ ↦ ⟨_, hL.isInt_conjTranspose.mulVec (mem_stdLattice_iff_psi₀.2 fun x hx ↦ smul_left_injective
  ℂ h (by simpa [by simpa using zeroTermFin_finHeisOp_finFrameVector D (t *ᵥ x) (w := 0) rfl,
  star_mulVec_dotProduct, m, finHeisOp.eq_1 V₀, ← M.mul_assoc] using congrArg (zeroTermFin D) (hf _
  (hK.mulVec hx) ▸ V.finHeisOp_comm y .. :).symm)), mulVec_injective_of_isUnit t.isUnit.star (by
    simpa [mulVec_sub, ← mulVec_mulVec] using! congr($eLᴴ *ᵥ _).symm)⟩
```

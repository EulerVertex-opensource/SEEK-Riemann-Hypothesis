---
type: lemma
title: "Local Gauss sum formula for the line term of a standard row datum"
status: draft
source:
  kind: note
depends_on: [grh_tsum_line_term, grh_exists_local_gauss_sum, grh_has_integral_conductor_psi, grh_mixed_term_local_datum, grh_std_row_datum_mem, grh_blocks_spec]
uses_definitions: [grh_is_base_adapted, grh_reads_at_2, grh_scale_idele, grh_line_term, grh_local_datum, grh_std_row_datum, grh_adapted_frame, grh_line_term_real, grh_vacuum_factor, grh_std_col_datum, grh_vec_to_mat, grh_reads_at_psi, grh_weil_data, grh_semilocal_field, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_lineTerm_localDatum"
  module: "Lib.SiegelWeil.Tower.LineGaussSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LineGaussSum.lean"
  lines: "20-59"
  statement_hash: "b4780c40252e"
  proof_hash: "0549de50ecda"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r,r',b`$ be finite index sets, and let $`W,W',V,V'`$ be pointed Hermitian spaces indexed respectively by $`n,n',r,r'`$, with sign functions $`s,s',t,t'`$ valued in $`\mathbb Z^\times`$. Fix a splitting $`A`$ of $`W'`$ over $`W`$ with singleton isotropic index, bijections $`\sigma':b\sqcup r'\to n'`$ and $`\sigma:b\sqcup r\to n`$, and a splitting $`X`$ of $`V'`$ over $`V`$ with singleton isotropic index. Assume $`A`$ and $`X`$ are [base-adapted](../definitions/grh_is_base_adapted.md). Thus the adelic frame of each splitting has orthonormal columns at every infinite place and integral entries at every finite place.

There is a function $`\ell:\{\mathrm{false},\mathrm{true}\}\to\mathbb C^\times`$ with the following property. Take any [semilocal field](../definitions/grh_semilocal_field.md) $`F`$, with integral subring $`O`$, distinguished element $`\varpi\in F^\times`$, and additive Haar measure normalized by $`\mathrm{vol}(O)=1`$. Take any set $`S`$ of finite places of $`E`$, ring homomorphism $`\pi:\mathbb A_{E,f}\to F`$, multiplicative character $`\chi:F\to\mathbb C`$, a datum $`\rho`$ witnessing that $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`S`$, and a datum $`h`$ witnessing that $`\chi`$ is tame. The reading datum requires that $`S`$ be disjoint from its conjugate, that $`\pi(u)\in O`$ exactly when $`u`$ is integral at $`S`$, and that $`\pi`$ be continuous with a continuous additive section whose composite with $`\pi`$ on $`\mathbb A_{E,f}`$ is projection onto the components in $`S`$. Write $`R_h`$ for the finite residue ring supplied by $`h`$ and $`u_\chi=\chi^{-1}\mathbf 1_{O^\times}`$ for the inverse character on integral units, the function that is $`\chi(z)^{-1}`$ at $`z\in O^\times`$ and zero elsewhere. The tameness datum gives a surjection $`O\to R_h`$ with kernel $`\varpi O`$ and a primitive multiplicative character of $`R_h`$ whose pullback is $`u_\chi|_O`$.

There exists $`\gamma\in\mathbb C`$ with $`|\gamma|^2=(\#R_h)^{-1}`$, the inverse taken in $`\mathbb R`$, such that the following holds for every $`B\in\mathrm{Mat}_{b,n}(F)`$, every Boolean $`\beta`$, every $`v`$ in the archimedean Fock model with sign $`s'(j)t'(i)`$ at $`(w,i,j)\in V_E^\infty\times r'\times n'`$, where $`V_E^\infty`$ is the set of infinite places, and every $`x\in\mathbb A_E`$. Set $`a=x\,\xi_{\mathcal W}^{-1}=(a_\infty,a_f)`$, where $`\xi_{\mathcal W}`$ is the [scaling idele](../definitions/grh_scale_idele.md), and let $`I'_A`$ be the middle row block of the inverse of the [integral frame](../definitions/grh_adapted_frame.md) $`\mathrm{fr}^\pi_A`$. Define

```math
C(a_f)=\begin{cases}
\displaystyle\frac{u_\chi(\pi(a_f))}{u_\chi(\pi(\overline{a_f})\varpi)},& a_f\text{ is integral at every finite place outside }S\cup\overline S,\\
0,&\text{otherwise}.
\end{cases}
```

Here the bar denotes CM conjugation and complex division by zero is zero. In particular, the first branch is zero if either character argument fails to belong to $`O^\times`$. In $`\mathcal S(\mathrm{Hom}(W,V))`$ one has

```math
\begin{aligned}
&L^\beta_{A,X}(x)\bigl(\varphi_{v,\,\phi^{\mathrm{row}}_{\chi,BI'_A}}\bigr)\\
&\quad=\ell(\beta)\gamma C(a_f)\,\cdot\,\varphi_{L^\beta_{A,X,\infty}(a_\infty)v,\,\phi^{\mathrm{row}}_{\chi,B}}.
\end{aligned}
```

Here $`L^\beta_{A,X}`$ is the [line-term operator](../definitions/grh_line_term.md), $`L^\beta_{A,X,\infty}`$ the [archimedean line-term operator](../definitions/grh_line_term_real.md), $`\varphi_{v,\Psi}`$ the [local datum](../definitions/grh_local_datum.md) for the reading datum $`\rho`$ (on $`\mathrm{Hom}(W',V')`$ on the left and on $`\mathrm{Hom}(W,V)`$ on the right), and $`\phi^{\mathrm{row}}_{\chi,B_0}`$ (for a fixed-row matrix $`B_0`$) the [standard row datum](../definitions/grh_std_row_datum.md) for $`\sigma'`$ on the left and for $`\sigma`$ on the right. The dot is complex scalar multiplication. The [standard row datum](../definitions/grh_std_row_datum.md) on an input matrix stacks the fixed rows above the input rows and reindexes the rows by the indicated bijection. Its value is $`u_\chi`$ of the determinant when the square matrix has entries in $`O`$, and is zero otherwise.

## Proof

For each $`\beta`$, use the splitting $`D_\beta`$, change of basis $`u_\beta`$, and adaptedness witness $`d_\beta`$ selected from the second part of [Poisson summation for the two line terms](grh_tsum_line_term.md). That part identifies the line term with the mixed term for $`D_\beta`$ at $`(u_\beta^{-1})^H q_x`$, where $`q_x`$ has last coordinate $`x`$ and all other coordinates zero. Put $`\ell(\beta)=c_{D_\beta}`$, the [vacuum factor](../definitions/grh_vacuum_factor.md) of the witness $`d_\beta`$. This is a complex unit and is defined before the local data are chosen. The definition of the archimedean line term uses the same $`d_\beta`$ and takes the archimedean slice at the vector with last coordinate $`a_\infty`$ and all other coordinates zero.

Fix $`F,S,\pi,\chi,\rho,h`$. For the integral frame of $`A`$, write

```math
P_A=[K_A\ I_A\ L_A],\qquad R=\begin{bmatrix}K'_A\\I'_A\\L'_A\end{bmatrix}.
```

By the defining property of the integral frame, $`P_A`$ and $`R`$ are integral and mutually inverse. Use the analogous block notation for the integral frame of $`X`$. The columns $`K_D,I_D,L_D`$ for $`D=A,X`$ are obtained by applying $`\pi`$ to the finite parts of the corresponding adelic frame columns, and the primed rows are obtained from the corresponding coordinate maps. Let $`J=\{*\}\sqcup(n\sqcup\{*\})`$, with the block order $`K_A,I_A,L_A`$. Define a matrix $`G`$ with rows in $`n'`$ and columns in $`J`$ as follows. On a vector $`(k,m,l)`$, first use $`\sigma`$ to write $`m`$ as $`(m_b,m_r)`$. Form the output $`(m_b,K_Xk+I_Xm_r+L_Xl)`$ and place its coordinates in $`n'`$ using $`\sigma'`$. Thus $`G`$ adjoins the identity on $`b`$ to the blocks of the frame of $`X`$.

The matrix $`G`$ is integral. An integral left inverse takes an output, reads its $`b`$-coordinates unchanged, and applies $`K'_X,I'_X,L'_X`$ to its $`r'`$-coordinates, using $`\sigma`$ to assemble the middle block. The [block identities for an integral frame](grh_blocks_spec.md) give the left inverse identity. Thus $`GTR`$ is integral if and only if $`T`$ is integral for every square matrix $`T`$ on $`J`$. Indeed, multiplication by integral matrices proves one implication, and multiplying by the integral left inverse of $`G`$ on the left and by $`P_A`$ on the right proves the other. Set $`\varepsilon=u_\chi(\det(RG))`$. The integral matrix $`RG`$ has an integral left inverse obtained by composing the left inverse of $`G`$ with $`P_A`$. Taking determinants shows that $`\det(RG)`$ is a unit in $`O`$, so $`|\varepsilon|=1`$ because tame local characters have absolute value one on integral units, together with the definition of $`u_\chi`$.

Write $`C_0(M)=\phi^{\mathrm{col}}_{\chi,1}(M)`$ for a square matrix $`M`$, with $`\phi^{\mathrm{col}}_{\chi,1}`$ the [standard column datum](../definitions/grh_std_col_datum.md). Since $`GTR=P_A((RG)T)R`$, invariance of determinant under change of basis gives $`\det(GTR)=\det(RG)\det T`$. For integral $`T`$, its determinant lies in $`O`$, so multiplicativity of the inverse character on the integral subring applies. For nonintegral $`T`$, the integrality equivalence makes both column data zero. Consequently, for every $`T`$,

```math
C_0(GTR)=\varepsilon C_0(T).
```

The additive character $`\psi`$ attached to the reading datum $`\rho`$ has [integral conductor](grh_has_integral_conductor_psi.md). Apply [the local Gauss sum for a tamely ramified character](grh_exists_local_gauss_sum.md) to choose $`\gamma_0`$ with $`|\gamma_0|^2=(\#R_h)^{-1}`$ and

```math
\int_O u_\chi(w)\psi(dw)\,dw=\frac{\gamma_0}{u_\chi(\varpi d)}\qquad(d\in F).
```

Take $`\gamma=\varepsilon\gamma_0`$. This has the required squared modulus and is fixed before $`B,\beta,v,x`$ are chosen.

Now fix $`B,\beta,v,x`$ and put $`c=\pi(a_f)`$. To apply the [mixed-model slice of a local datum with separated finite coordinates](grh_mixed_term_local_datum.md), use the vector $`q_a`$ with last coordinate $`a`$ and all preceding coordinates zero. Multiplying coordinatewise by $`\xi_{\mathcal W}`$ gives $`q_x`$. The input finite function is $`\Phi=\phi^{\mathrm{row}}_{\chi,BI'_A}`$, which has the required Schwartz–Bruhat membership by [Schwartz–Bruhat membership of the standard row datum](grh_std_row_datum_mem.md). The output finite function will be $`\Psi=\phi^{\mathrm{row}}_{\chi,B}`$.

To verify the finite factorization required by that slice formula, take any $`y\in\mathrm{Mat}_{r,n}(F)`$ and any integration vector $`z`$ in the mixed coordinates. Write $`w`$ for its last coordinate. The first group of coordinates of $`z`$ forms a single row $`[U_i\ U_l]`$ indexed by $`n\sqcup\{*\}`$. The second group forms a column $`Z`$ indexed by $`r`$. Let $`Z_0`$ be the column formed from zero on $`b`$ and $`Z`$ on $`r`$, in the order given by $`\sigma`$. Let $`Y`$ be the square matrix formed by stacking $`B`$ above $`y`$ and reindexing its rows by $`\sigma`$. Define $`(\lambda,\mu)=(c,w)`$ if $`\beta=\mathrm{true}`$ and $`(\lambda,\mu)=(w,c)`$ if $`\beta=\mathrm{false}`$. The matrix to which $`C_0`$ is applied in the evaluation of $`\Phi`$ is $`GTR`$, with

```math
T=\begin{pmatrix}
\lambda & U_i & U_l\\
0 & Y & Z_0\\
0 & 0 & \mu
\end{pmatrix}.
```

Indeed, the frame formula in Poisson summation for the line terms, after taking finite parts and applying $`\pi`$, sends the mixed coordinates to

```math
\lambda K_XK'_A+K_XU_i I'_A+K_XU_l L'_A+I_X ZL'_A+\mu L_XL'_A+I_Xy I'_A.
```

The first two groups of integration coordinates contribute the terms with $`U_i,U_l,Z`$. In the first group, the finite part of $`i_A^H`$ times the [standard form](../definitions/grh_std_form_2.md) reads as $`I'_A`$ because the finite standard forms are identities. For the same reason the finite part of $`i_X`$ times the standard form reads as $`I_X`$ in the second group. The Boolean interchanges the two singleton coordinates attached to $`K_XK'_A`$ and $`L_XL'_A`$. The other slice coordinates are zero, and the output coordinate contributes $`I_X y I'_A`$. In $`GTR`$, the rows indexed through $`b`$ are $`BI'_A`$, since the corresponding rows of $`GT`$ are $`[0\ B\ 0]`$. The rows indexed through $`r'`$ are exactly the displayed sum. Reindexing by $`\sigma'`$ therefore gives the square matrix defining the input row datum.

Integrality of $`T`$ is equivalent to integrality of $`Y`$, of every entry of $`z`$, and of $`c`$. Its block triangular form gives $`\det T=cw\det Y`$. When these entries are integral, the determinant lies in $`O`$ and multiplicativity of $`u_\chi`$ gives $`u_\chi(\det T)=u_\chi(c)u_\chi(w)u_\chi(\det Y)`$. If $`Y`$ is nonintegral, $`\Psi(y)=0`$. If any entry of $`z`$ is nonintegral, the corresponding indicator of $`O`$ is zero. If $`c`$ is nonintegral, $`u_\chi(c)=0`$. Thus in every case the finite function evaluated in mixed coordinates equals

```math
\varepsilon\,u_\chi(c)u_\chi(w)\left(\prod_i\mathbf 1_O(z_i)\right)\Psi(y).
```

This is the product required by the slice formula, with coordinate function $`1`$ at the preceding indices and $`w\mapsto\varepsilon u_\chi(c)u_\chi(w)`$ at the last index.

Apply the slice formula with $`d_\beta`$ and $`q_a`$. Its real output is the slice used in the archimedean line term. Its support indicator requires integrality off $`S\cup\overline S`$ in each finite slice coordinate. Only the last coordinate contributes a condition, because every preceding coordinate is zero and multiplication by the idempotent of the indicated set retains precisely the components in the indicated set. Each preceding integral is $`\int_O 1\,dw=1`$, since its additive-character argument is zero. In the last integral, take out the constant $`\varepsilon u_\chi(c)`$ and apply the Gauss sum formula with $`d=\pi(\overline{a_f})`$. The result is

```math
\varepsilon u_\chi(c)\frac{\gamma_0}{u_\chi(\varpi\pi(\overline{a_f}))}
=\gamma\frac{u_\chi(\pi(a_f))}{u_\chi(\pi(\overline{a_f})\varpi)}.
```

The Gauss sum identity uses totalized division, so this calculation also covers a zero denominator. On the support indicated by the slice formula, the remaining vacuum factor is $`\ell(\beta)`$. Off that support the scalar is zero. Substituting these factors yields the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LineGaussSum.lean#L20-L59)

```lean
/-- For adapted A, X there are units κ_β such that, for tame χ, some γ with |γ|² = vol(ϖO) has:
the term `lineTerm` at x = αa, α = `scaleIdele` E, of the standard datum of s·I′ with
I′ = (`adaptedFrame` r A).I', is κ_β γ χ⁻¹(a)χ(ϖā) times that
of s, and 0 unless a is integral off S̄ and a, ϖā are units at S. -/
lemma exists_lineTerm_localDatum X [IsBaseAdapted A] [IsBaseAdapted X] : ∃ l : _ → ℂˣ,
  ∀ {F} [SemilocalField F] {S π} {χ : MulChar F _} (r : ReadsAt S π) (h : TameLocalChar χ),
  ∃ γ, ‖γ‖ ^ 2 = (Nat.card h.ResidueRing : ℝ)⁻¹ ∧ ∀ s β v x, let a := x * (scaleIdele
    E)⁻¹.1; lineTerm A X β x (localDatum _ V' v (stdRowDatum σ' χ (s * (adaptedFrame r A).I')) r) =
  (l β * γ * ite (idem S.conjClosureᶜ * a.2 ∈ Ô E) (invOnUnits χ (π a.2) / invOnUnits χ
    (π (star a.2) * ϖ.1)) 0) • localDatum W V (lineTermReal A X β a.1 v) (stdRowDatum σ χ s) r := by
  choose e d l using (tsum_lineTerm A X · |>.2.choose_spec.choose_spec)
  use (vacuumFactor <| d ·)
  introv
  let Q := adaptedFrame r X
  let H (K L : type_of% Q.K) I := ((fromRows 0 K).fromCols (((fromBlocks 1 0 0 I).submatrix id
    σ.symm).fromCols (fromRows 0 L))).submatrix σ'.symm id
  let G := H Q.K Q.L Q.I
  have j := (adaptedFrame r A).spec
  extract_lets P R at j
  obtain ⟨⟨j, j', p, q⟩, ⟨γ, _, Γ⟩, u, H', u', _⟩ := j, exists_local_gauss_sum h
    r.hasIntegralConductor_psi, (by use ?_, (H Q.K'ᵀ Q.L'ᵀ Q.I'ᵀ)ᵀ <;> simp [← ext_iff, G, H,
    eq_comm, ite_mem, IsIntMatrix, reindex_equiv σ, reindex_equiv σ', by simpa [← ext_iff,
    IsIntMatrix] using Q.blocks_spec] : IsPrimitiveMatrix O G)
  let ε := invOnUnits χ (R * G).det
  have K (T : type_of% (R * G)) : stdColDatum χ 1 (G * T * R) = ε * stdColDatum χ 1 T := by
    simpa [← det_comm' q p, ← Matrix.mul_assoc] using if_ctx_congr
      ⟨(by simpa [← H'.mul_assoc, *] using u'.mul <| ·.mul j),
      (u.mul · |>.mul j')⟩ (invOnUnits_mul (j'.mul u).det_mem ·.det_mem) (by simp)
  use ε * γ, by simpa [ε, invOnUnits, h.norm_eq_one, isPrimitiveMatrix_iff_isIntegralUnit_det.1
                  ((IsPrimitiveMatrix.mul_iff ⟨j', _, j, p⟩).2 ⟨u, by tauto⟩)]
  introv a
  rw [lineTermReal, e, (by simp [funext_iff, a, Units.smul_def, mul_comm x] : _ ⊕ᵥ _ =
    scaleIdele E • (a * ·.isRight.toNat)), mixedTerm_localDatum r (d β) (stdRowDatum_mem _ _) _ _
    (1 ⊕ᵥ fun _ ↦ ε • invOnUnits χ (π a.2) • invOnUnits χ) fun y
    z ↦ let Y := (s.fromRows y).submatrix σ.symm id; ((congrArg _ ?_).trans (K (fromBlocks (cond β
      (π a.2) (z (.inr 0)) • 1) (vecToMat (z ∘ .inl ∘ .inl)) 0 (Y.fromBlocks ((fromRows 0 (vecToMat
      (z ∘ .inl ∘ .inr))).submatrix σ.symm id) 0 (cond β (z (.inr 0)) (π a.2) • 1))))).trans ?_]
  simp [volume_O, Measure.real, Γ, mul_comm (r.ψ _)]; ring_nf; rfl
  simp +zetaDelta [↓l]
  cases β <;> congr with ⟨⟩ <;> simp [Finset.mul_sum, diagonal, mul_add] <;> ac_nf
  have q (h : IsIntMatrix O Y) := h.det_mem
  simp [Y, stdRowDatum, IsIntMatrix, reindex_equiv σ, Unique.forall_iff, prod_ite_zero,
    prod_prod_type, -ite_smul] at q ⊢
  grind [invOnUnits_mul, mul_mem, invOnUnits]
```

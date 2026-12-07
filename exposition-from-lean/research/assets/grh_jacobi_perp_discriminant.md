---
type: lemma
title: "Jacobi discriminant identity for an orthogonal complement"
status: draft
source:
  kind: note
depends_on: [grh_exists_preimage_lattice_eq_col_lattice, grh_submodule_index_col_lattice_div, grh_gen_index_det_conj_of_is_int_matrix]
uses_definitions: [grh_gen_index_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.jacobi_perp_discriminant"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "76-102"
  statement_hash: "5455ee566986"
  proof_hash: "dcdd25674990"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$ and a locally compact Polish ring topology. Let $`R`$ be a compact open subring of $`A`$ stable under the involution. Assume that for all $`x,y\in A`$ there is an idempotent $`e\in R`$ with $`Rx+Ry\subseteq R(x-e(x-y))`$. Assume also that there are $`j,t\in R`$ with $`-j^2=1`$, $`\bar j=-j`$, and $`t+\bar t=1`$, and that there is $`d\in R`$ with $`\bar d d=-1`$. For $`s\in A`$, write $`\mathrm{ind}_A(s)`$ for its [generalized index](../definitions/grh_gen_index_2.md), which is the reciprocal of the factor by which multiplication by $`s`$ scales additive Haar measure when $`s\in A^\times`$, and is $`0`$ when $`s`$ is a nonunit. Write $`M^*`$ for conjugate transpose.

Let $`\pi,\sigma,\tau,\rho`$ be finite index sets, and take matrices $`J\in A^{\pi\times\pi}`$, $`F\in A^{\pi\times\sigma}`$, $`n\in A^{\pi\times\tau}`$, and $`N\in A^{(\sigma\sqcup\rho)\times(\sigma\sqcup\rho)}`$. Assume that $`J`$ is Hermitian and invertible, with both $`J`$ and $`J^{-1}`$ having entries in $`R`$. Assume that $`F`$ has entries in $`R`$ and that $`n`$ has entries in $`R`$ and a left inverse with entries in $`R`$. Suppose $`F^*Jn=0`$ and $`|\pi|=|\sigma|+|\tau|`$.

For every $`p\in A^{\pi\times\rho}`$ and $`c\in A^\times`$, suppose that

```math
N=[F\ \ p]^*J[F\ \ p]+\begin{pmatrix}0&0\\0&cI_\rho\end{pmatrix}
```

and that either $`F`$ has a left inverse over $`A`$ or $`\mathrm{ind}_A(\det N)\ne 0`$. Then for every $`u\in A^\pi`$ with $`n^*Ju=0`$ there is a $`v\in A^\sigma`$ with $`Fv=u`$. Moreover, if $`L=\{y\in A^\sigma:Fy\in R^\pi\}`$ and $`i=[L:R^\sigma]`$ is the additive subgroup index, with value $`0`$ if the index is infinite, then

```math
\mathrm{ind}_A\!\left(\det\!\left(n^*(J+c^{-1}Jpp^*J)n\right)\right)i^2 \mathrm{ind}_A(c)^{|\rho|}=\mathrm{ind}_A(\det N),
```

where $`i`$ is viewed as a real number in the identity.

## Proof

Put $`Y=[F\ \ p]`$ and let $`E_\sigma`$ be the block column with blocks $`I_\sigma`$ and $`0`$. Then $`NE_\sigma=Y^*JF`$. If $`\mathrm{ind}_A(\det N)\ne 0`$, the definition of $`\mathrm{ind}_A`$ implies that $`\det N`$ is a unit, so the adjugate formula gives an inverse of $`N`$. The matrix $`[I_\sigma\ \ 0]N^{-1}Y^*J`$ is a left inverse of $`F`$, since its product with $`F`$ is $`[I_\sigma\ \ 0]E_\sigma=I_\sigma`$. Thus $`F`$ has a left inverse in either case.

Apply [the existence of an invertible matrix whose columns span the preimage lattice](grh_exists_preimage_lattice_eq_col_lattice.md) to $`F`$. It gives $`a\in\mathrm{GL}_\sigma(A)`$ with $`L=aR^\sigma`$ such that $`X=Fa`$ has entries in $`R`$ and admits a left inverse $`r\in R^{\sigma\times\pi}`$. Since $`F`$ has entries in $`R`$, we have $`R^\sigma\subseteq L`$. Consequently the relative index of $`L`$ in $`R^\sigma`$, computed using their intersection, is $`1`$. The reverse relative index is $`i`$. The [determinant formula for the relative index of a column lattice](grh_submodule_index_col_lattice_div.md) therefore gives $`1/i=\mathrm{ind}_A(\det a)`$, with the convention $`1/0=0`$ for real division. The determinant of $`a`$ is a unit, so positivity of the generalized index on units gives $`\mathrm{ind}_A(\det a)>0`$. This proves $`i\ne 0`$ and gives $`\mathrm{ind}_A(\det a)=i^{-1}`$ in ordinary real arithmetic.

Choose a left inverse $`\ell\in R^{\tau\times\pi}`$ of $`n`$ and put $`P=X^*J`$ and $`Q=J^{-1}r^*`$. These matrices have entries in $`R`$ by the stability of $`R`$ under the involution and the integrality of $`J`$ and $`J^{-1}`$. We have $`PQ=(rX)^*=I_\sigma`$ and $`Pn=a^*F^*Jn=0`$. Set

```math
B=[Q\ \ n],\qquad W=\begin{pmatrix}P\\\ell-\ell QP\end{pmatrix}.
```

The top block row of $`WB`$ is $`[I_\sigma\ \ 0]`$. The lower left block is $`\ell Q-\ell QPQ=0`$, and the lower right block is $`\ell n-\ell QPn=I_\tau`$. Thus $`WB=I_{\sigma\sqcup\tau}`$. A bijection between $`\pi`$ and $`\sigma\sqcup\tau`$ makes the matrices square. The determinant of their product is $`1`$, so both determinants are units and the adjugate formula gives $`BW=I_\pi`$ in the original indexing. Taking conjugate transposes gives $`W^*B^*=I_\pi`$. If $`n^*Ju=0`$, then $`B^*Ju`$ has blocks $`Q^*Ju`$ and $`0`$. Hence $`Ju=P^*Q^*Ju`$. Since $`J=J^*`$, we have $`P^*=JX`$, so $`u=XQ^*Ju=F(aQ^*Ju)`$. This gives the required vector $`v`$.

For the determinant identity put $`T=I_\pi-QP`$ and define

```math
D=[X-Q\ \ c^{-1}p],\qquad V=\begin{pmatrix}P\\p^*JT\end{pmatrix},\qquad H=J(I_\pi+DV).
```

Expanding gives $`H=J(T+XP+c^{-1}pp^*JT)`$. As $`TQ=0`$, $`Tn=n`$, $`PQ=I_\sigma`$, and $`Pn=0`$, this yields

```math
HQ=JX,\qquad Hn=(J+c^{-1}Jpp^*J)n.
```

Now $`Q^*JX=(X^*JQ)^*=I_\sigma`$ and $`n^*JX=(Pn)^*=0`$. Thus $`B^*HB`$ is upper block triangular with diagonal blocks $`I_\sigma`$ and $`n^*(J+c^{-1}Jpp^*J)n`$. Both $`B`$ and $`W`$ have entries in $`R`$ and they are two-sided inverses. Applying [invariance of the generalized determinant index under integral congruence](grh_gen_index_det_conj_of_is_int_matrix.md) and taking the determinant of the triangular matrix gives

```math
\mathrm{ind}_A(\det H)=\mathrm{ind}_A\!\left(\det\!\left(n^*(J+c^{-1}Jpp^*J)n\right)\right).
```

On the other hand, since both $`J`$ and $`J^{-1}`$ have entries in $`R`$, multiplication by $`J`$ maps $`R^\pi`$ onto $`R^\pi`$ (with inverse $`J^{-1}`$), so the column lattice $`JR^\pi`$ equals $`R^\pi`$. Applying the [determinant formula for the relative index of a column lattice](grh_submodule_index_col_lattice_div.md) to $`J\in\mathrm{GL}_\pi(A)`$ therefore gives $`\mathrm{ind}_A(\det J)=[R^\pi:R^\pi]/[R^\pi:R^\pi]=1`$. By multiplicativity of the determinant and of $`\mathrm{ind}_A`$, it follows that $`\mathrm{ind}_A(\det H)=\mathrm{ind}_A(\det(I_\pi+DV))`$. The identity $`\det(I_\pi+DV)=\det(I_{\sigma\sqcup\rho}+VD)`$ is Sylvester's determinant identity. Indeed, left multiplication of $`\begin{pmatrix}I&D\\-V&I\end{pmatrix}`$ by $`\begin{pmatrix}I&0\\V&I\end{pmatrix}`$ or by $`\begin{pmatrix}I&-D\\0&I\end{pmatrix}`$ gives triangular matrices whose determinants are $`\det(I+VD)`$ and $`\det(I+DV)`$, respectively. Both multipliers have determinant $`1`$.

Using $`PQ=I_\sigma`$ and $`TQ=0`$, the four blocks of $`I_{\sigma\sqcup\rho}+VD`$ give the factorization

```math
\begin{aligned}
I_{\sigma\sqcup\rho}+VD
&=\begin{pmatrix}
PX&c^{-1}Pp\\
p^*JX-p^*JQPX&I_\rho+c^{-1}p^*Jp-c^{-1}p^*JQPp
\end{pmatrix}\\
&=\begin{pmatrix}a^*&0\\-p^*JQa^*&I_\rho\end{pmatrix}
N\begin{pmatrix}a&0\\0&c^{-1}I_\rho\end{pmatrix}.
\end{aligned}
```

For the second equality, multiplying $`N`$ on the right by the last factor and on the left by $`\mathrm{diag}(a^*,I_\rho)`$ gives blocks $`PX`$, $`c^{-1}Pp`$, $`p^*JX`$, and $`I_\rho+c^{-1}p^*Jp`$. Subtracting $`p^*JQ`$ times the top block row from the bottom one gives the displayed blocks. The two triangular factors in the factorization have determinants $`\overline{\det a}`$ and $`(\det a)c^{-|\rho|}`$.

To compare $`\mathrm{ind}_A(\overline{\det a})`$ with $`\mathrm{ind}_A(\det a)`$, set $`s=\det a`$. Since $`a\in\mathrm{GL}_\sigma(A)`$, $`s`$ is a unit of $`A`$, and because the involution $`x\mapsto\bar x`$ is a ring automorphism of $`A`$, $`\bar s`$ is also a unit. Applying the [determinant formula for the relative index of a column lattice](grh_submodule_index_col_lattice_div.md) to the $`1\times 1`$ invertible matrices $`(s)`$ and $`(\bar s)`$ over a singleton index set (identifying $`A^1`$ with $`A`$ and $`R^1`$ with $`R`$) gives

```math
\mathrm{ind}_A(s)=\frac{[R:R\cap sR]}{[sR:R\cap sR]},\qquad \mathrm{ind}_A(\bar s)=\frac{[R:R\cap \bar s R]}{[\bar s R:R\cap \bar s R]}.
```

Because $`x\mapsto\bar x`$ is an additive automorphism of $`A`$ satisfying $`\overline{\bar x}=x`$ and $`R`$ is stable under it, it maps $`R`$ bijectively onto $`R`$, maps $`sR`$ bijectively onto $`\bar s R`$ (as $`\overline{sz}=\bar s\bar z`$ for every $`z\in R`$), and hence maps $`R\cap sR`$ bijectively onto $`R\cap\bar s R`$. It therefore induces bijections of the additive coset spaces $`R/(R\cap sR)\to R/(R\cap\bar s R)`$ and $`sR/(R\cap sR)\to\bar s R/(R\cap\bar s R)`$, so the corresponding relative indices are equal and $`\mathrm{ind}_A(\overline{\det a})=\mathrm{ind}_A(\det a)`$. By multiplicativity of the determinant and of $`\mathrm{ind}_A`$ (which in particular gives $`\mathrm{ind}_A(c^{-1})=\mathrm{ind}_A(c)^{-1}`$ since $`c\in A^\times`$), it follows that

```math
\mathrm{ind}_A(\det H)=\mathrm{ind}_A(\det N)\,\mathrm{ind}_A(\det a)^2\,\mathrm{ind}_A(c)^{-|\rho|}.
```

Substitute $`\mathrm{ind}_A(\det a)=i^{-1}`$ and use $`\mathrm{ind}_A(c)>0`$ to multiply through by $`i^2\mathrm{ind}_A(c)^{|\rho|}`$. The expression for $`\mathrm{ind}_A(\det H)`$ from $`B^*HB`$ gives the asserted identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L76-L102)

```lean
/-- Let J be unimodular, F integral, n primitive, FᴴJn = 0 with complementary sizes, N =
Gram(F|p) plus c on the p-block, and F left invertible or [det N] ≠ 0. Then n^⊥ ⊆ span F and
[det nᴴ(J + c⁻¹JppᴴJ)n]·i²·[c]^|ρ| = [det N], i = [{y | Fy integral} : R^σ]. -/
lemma Filling.jacobi_perp_discriminant [IsTopologicalRing A] [LocallyCompactSpace A] [PolishSpace A]
    {N} (hJ : IsUnimodular R J) (hF : IsIntMatrix R F) (hn :
  IsPrimitiveMatrix R n) (hFn : Fᴴ * J * n = 0) (hπ : card π = card σ + card τ) (p : Matrix π ρ A)
  (c : Aˣ) (hN : N = (fromCols F p)ᴴ * J * fromCols F p + fromBlocks 0 0 0 (c • 1)) (q :
  HasLeftInv F ∨ genIndex N.det ≠ 0) : (∀ u, nᴴ *ᵥ J *ᵥ u = 0 → ∃ v, F *ᵥ v = u) ∧
  genIndex (nᴴ * (J + c⁻¹ • (J * p * pᴴ * J)) * n).det * submoduleIndex
  (intVectors ..) (preimageLattice R F) ^ 2 * genIndex c.1 ^ card ρ = genIndex N.det := by
  obtain ⟨⟨a, h₁, h₀, r, h₂, h₃⟩, ⟨_, l, hl, e⟩, _, u, hu, ⟨⟩⟩ :=
    exists_preimageLattice_eq_colLattice (q.elim id
    fun h ↦ ⟨_, by simpa [← Matrix.mul_assoc, *, -fromRows_mul] using! (congrArg toRows₁
    (N.nonsing_inv_mul_cancel_left (m := σ) (fromRows 1 0) (genIndex.apply_ne_zero_iff.1 h)))⟩),
    hn, hJ
  obtain hP := h₀.isInt_conjTranspose.mul hu.isIntMatrix,
    hu.isIntMatrix_inv.mul h₂.isInt_conjTranspose, submoduleIndex_colLattice_div.symm.trans
    congr($(relIndex_eq_one.2 (h₁.le.trans' fun _ ↦ hF.mulVec)) / _), genIndex_pos a.det
  let P := (F * a.1)ᴴ * u.1; let Q := u.2 * rᴴ
  have k : fromRows P (l - l * Q * P) * fromCols Q n = 1 := by apply_fun (·ᴴ) at h₃; aesop
  have k₁ := (mul_eq_one_comm_of_card_eq _ _ _ (by simpa)).2 k
  have := genIndex_det_conj_of_isIntMatrix (by aesop) (Sum.rec hP (hl.sub ((hl.mul ‹_›).mul hP))) k
    k₁ (H := u.1 * (1 + fromCols (u.2 * Pᴴ - Q) (c⁻¹ • p) * fromRows P (pᴴ * u.1 * (1 - Q * P))))
  simp [← fromBlocks_one'] at k
  use fun v _ ↦ ⟨_, by simpa [← mulVec_mulVec, P, *] using congr((u.2 * $k₁ᴴ * u.1) *ᵥ v)⟩
  rw [conjTranspose_fromCols_eq_fromRows_conjTranspose, fromRows_mul, det_mul, det_one_add_mul_comm,
    (_ : 1 + _ = fromBlocks aᴴ 0 (-pᴴ * rᴴ * a.1ᴴ) 1 * N * fromBlocks a 0 0 (c⁻¹ • 1))] at *
  simp [k, ← conjTranspose_mul, c⁻¹.smul_def] at *; grind [genIndex_det_eq_one, ad.exists_topology,
    pow_pos, genIndex_pos]
  simp_all [↓fromRows_mul_fromCols, ← fromBlocks_one', P, Q]; grind
```

---
type: lemma
title: "Uniform exponential expansion of principal minors near the identity"
status: draft
source:
  kind: note
depends_on: [grh_principal_minor_of_forall, grh_trace_star_mul_self_eq_norm_sq, grh_ds_coeff_eq_flensted_jensen]
uses_definitions: [grh_hc_param_has_gap, grh_u_sign, grh_ds_coeff, grh_max_compact_u, grh_principal_minor, grh_log_one_add, grh_flensted_jensen, grh_lower_mask, grh_entry_mask, grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "exists_principalMinor_eq_exp"
  module: "New.DiscreteSeries.MinorExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/MinorExpansion.lean"
  lines: "49-109"
  statement_hash: "12b03ac422dd"
  proof_hash: "740548f2b452"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times=\{\pm1\}`$, let $`h\in\mathbb R`$, and let $`l`$ be a [Harish–Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, with integer coordinates $`l_i`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, so its coordinate function is injective, $`l_i+|n|-1`$ is even for every $`i`$, and
```math
\varepsilon_i\ne\varepsilon_j\quad\Longrightarrow\quad 2h\le |l_i-l_j|
```
for every $`i,j`$, with the integer absolute value viewed in $`\mathbb R`$. The gap parameter $`h`$ may have any sign.

Put $`S=\mathrm{diag}(\varepsilon_i)`$. Let $`g\in U(S)`$, the [group of invertible complex matrices preserving](../definitions/grh_u_sign.md) $`S`$, and write $`X=g-I`$. All matrix norms below are Frobenius norms, $`M^*`$ denotes conjugate transpose, and $`[A,B]=AB-BA`$. Define the [matrix logarithm integral](../definitions/grh_log_one_add.md) by
```math
L(X)=\int_0^1(I+sX)^{-1}X\,ds.
```
Put $`\lambda=l/2`$. Write $`F_\lambda(a,z)`$ for the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) at $`(a,z)`$ and $`\psi_\lambda(g)`$ for the corresponding [normalized coefficient](../definitions/grh_ds_coeff.md) at $`g`$. In particular, if $`\Pi_\varepsilon`$ retains exactly the entries whose indices have equal signs, then
```math
\psi_\lambda(g)=F_\lambda\bigl(\Pi_\varepsilon(g),\Pi_\varepsilon(g)^{-1}g\bigr).
```
If $`\|X\|<10^{-3}`$, there exists $`y\in\mathrm{Mat}_{n\times n}(\mathbb C)`$ such that $`\psi_\lambda(g)=F_\lambda(I,y)`$ and the following holds simultaneously for every subset $`p\subseteq n`$ satisfying
```math
\forall i\in p\;\forall j\notin p,\qquad l_i< l_j.
```
For every $`k`$ in the [maximal compact subgroup](../definitions/grh_max_compact_u.md) $`K_\varepsilon`$ of $`U(S)`$, viewed as a unitary matrix commuting with $`S`$, there exists $`r\in\mathbb C`$ such that
```math
\det\bigl((k^*yk)_{p\times p}\bigr)
=\exp\left(\mathrm{tr}(P L(X))+\frac{\|[P,X]\|^2}{4}+r\right)
```
and
```math
|r|\le 200000\,\|X\|\left(\|[P,X]\|^2+\|[P,k]\|^2\right),
```
where $`P=\mathrm{diag}(\mathbf1_p)`$ and the real quadratic term is embedded in $`\mathbb C`$. The empty [principal minor](../definitions/grh_principal_minor.md) is $`1`$. The matrix $`y`$ is chosen before $`p`$ and $`k`$. The remainder may depend on both.

## Proof

Put $`\delta=\|X\|<10^{-3}`$. In particular, $`0\le\delta\le1/8`$ and $`4\delta\le1/2`$. Define the two strictly triangular masks
```math
u_{ij}=\begin{cases}X_{ij},&l_i< l_j\text{ and }\varepsilon_i=\varepsilon_j,\\0,&\text{otherwise},\end{cases}
\qquad
v_{ij}=\begin{cases}X_{ij},&l_j< l_i\text{ and }\varepsilon_i=\varepsilon_j,\\0,&\text{otherwise}\end{cases}.
```
Thus $`u`$ and $`v`$ are the [lower entry masks with matching signs](../definitions/grh_lower_mask.md) of $`X`$, ordered by $`-l`$ and $`l`$, respectively. Set
```math
y=(I-u)(I+X)(I-v),\qquad m=X-u-uX,\qquad W=y-I=m-v-mv.
```
[Entry masking](../definitions/grh_entry_mask.md) contracts the Frobenius norm. Consequently,
```math
\|u\|,\|v\|\le\delta,\qquad
\|m\|\le2\delta+\delta^2,
```
and
```math
\|W\|\le3\delta+3\delta^2+\delta^3\le4\delta.
```
The last inequality follows from $`\delta\le1/8`$. Hence $`g`$, $`(I-u)g`$, and $`y`$ all have distance less than $`1`$ from $`I`$. Every matrix at Frobenius distance less than $`1`$ from $`I`$ has positive definite Hermitian part, so all three matrices are accretive. Their adjoints are accretive as well.

For brevity write $`F(z)=F_\lambda(I,z)`$. The nonzero entries of $`u`$ have $`l_i< l_j`$ and $`\varepsilon_i=\varepsilon_j`$, as required by the conjugation identity for the Flensted–Jensen integral after a triangular shift. Applying that lemma to $`g`$ gives
```math
F\bigl(((I-u)g)^*\bigr)=\overline{F(g)}.
```
The matrix $`v^*`$ satisfies the same support hypothesis. Applying the lemma to $`((I-u)g)^*`$ with shift $`v^*`$ gives
```math
F(y)=\overline{F\bigl(((I-u)g)^*\bigr)}=F(g).
```
Here the two accretivity hypotheses are those of $`((I-u)g)^*`$ and $`y^*`$. Finally, [independence of the accretive splitting in the Flensted–Jensen formula](grh_ds_coeff_eq_flensted_jensen.md), with its block-diagonal argument equal to $`I`$, gives $`\psi_\lambda(g)=F(g)=F(y)`$.

We next record a principal-minor identity. Suppose $`q\subseteq n`$ satisfies $`l_j< l_i`$ whenever $`i\in q`$ and $`j\notin q`$. Then $`u_{ij}=0`$ for $`i\in q,j\notin q`$, and $`v_{ji}=0`$ for these same indices. Thus restriction of the product defining $`y`$ to $`q\times q`$ gives
```math
y_{q\times q}=(I-u)_{q\times q}\,g_{q\times q}\,(I-v)_{q\times q}.
```
Because $`l`$ is injective, ordering the indices by $`l`$ makes the two outer factors triangular with diagonal entries $`1`$. By the determinant formula for block triangular matrices with injective integer labels, both determinants are $`1`$. Multiplicativity of principal minors under the vanishing cross terms above then gives
```math
\Delta_q(y)=\Delta_q(g),\qquad
\Delta_q(z):=\det(z_{q\times q}).
```
This also holds for the full index set, where [the principal minor is the determinant](grh_principal_minor_of_forall.md), so $`\det y=\det g`$.

Fix an admissible $`p`$ and a matrix $`k\in K_\varepsilon`$. Put
```math
P=\mathrm{diag}(\mathbf1_p),\quad E=I-P,\quad Q=kPk^*,\quad
A=[P,X],\quad B=[P,u],\quad C=[P,v],\quad D=B+C,\quad T=A-D,
```
and write $`a=\|A\|`$, $`b=\|[P,k]\|`$. For $`g\in U(S)`$, membership in $`K_\varepsilon`$ is equivalent to commuting with $`S`$. Thus $`kS=Sk`$ and, since $`k\in K_\varepsilon`$ is unitary, $`k^*k=kk^*=I`$. It follows that $`P,E,Q`$ are orthogonal projections, and $`P,Q`$ commute with $`S`$.

Commuting a diagonal coordinate projection with an entry mask amounts to applying the same mask to the commutator. Therefore $`B`$ and $`C`$ are the corresponding masks of $`A`$, so $`\|B\|,\|C\|\le a`$. The diagonal of $`A`$ vanishes. Injectivity of $`l`$ then shows that its same-sign entries are partitioned by the two masks. Hence
```math
D=\Pi_\varepsilon(A)=\frac{A+SAS}{2},\qquad
T=\frac{A-SAS}{2}.
```
In particular, $`T`$ is the mask retaining the opposite-sign entries of $`A`$, and $`\|T\|\le a`$.

Moreover,
```math
k[P,k]^*=P-Q.
```
The Frobenius norm is invariant under left multiplication by a unitary matrix and under conjugate transpose, so $`\|P-Q\|=b`$.

To estimate the commutator of $`W`$, define
```math
G=BX+uA,\qquad H=G+mC-(G+B-A)v.
```
The product rule for commutators gives $`[P,m]=A-B-G`$, and substituting $`W=m-v-mv`$ yields the exact identity
```math
[P,W]=T-H.
```
The preceding norm bounds imply
```math
\|G\|\le2\delta a,
```
and therefore
```math
\|H\|\le2\delta a+(2\delta+\delta^2)a+(2\delta a+2a)\delta
=(6+3\delta)\delta a\le8\delta a.
```
It follows that
```math
\|[E,W]+T\|\le8\delta a
```
and
```math
\|[Q,W]-T\|
\le\|[Q-P,W]\|+\|H\|
\le8\delta b+8\delta a.
```
The following trace vanishes.
```math
\mathrm{tr}([Q,P]T)=0.
```
Indeed, $`[Q,P]`$ commutes with $`S`$, whereas $`STS=-T`$. Conjugation by $`S`$, using $`S^2=I`$ and cyclicity of trace, therefore changes the sign of this trace without changing its value.

Apply the lemma giving the determinant expansion for an orthogonal compression three times. Its arguments, listed as compression projection, trace projection, matrix increment, commutator approximation, size bound, and commutator bound, are respectively
```math
(E,E,X,-A,\delta,a),\qquad
(E,E,W,-T,4\delta,4a),\qquad
(Q,P,W,T,4\delta,4(a+b)).
```
For the first application, $`[E,X]=-A`$ and the projection difference is zero. For the second, the error bound just proved is at most $`(4\delta)(4a)`$, and again the projection difference is zero. For the third, the error is at most $`(4\delta)\,4(a+b)`$, the projection difference has norm $`b\le4(a+b)`$, and the required trace cancellation was proved above. The approximation norms are bounded by $`a`$ in all three applications, and the increment bounds and $`4\delta\le1/2`$ were established earlier. Thus all hypotheses of the lemma hold, including when $`a`$ or $`b`$ is zero.

We obtain $`e_0,e_1,e_2\in\mathbb C`$ with
```math
\Delta_{p^c}(g)
=\exp\left(\mathrm{tr}(E L(X))-\frac14\mathrm{tr}(A^2)+e_0\right),
\qquad |e_0|\le100\delta a^2,
```
```math
\Delta_{p^c}(y)
=\exp\left(\mathrm{tr}(E L(W))-\frac14\mathrm{tr}(T^2)+e_1\right),
\qquad |e_1|\le6400\delta a^2,
```
and
```math
\Delta_p(k^*yk)
=\exp\left(\mathrm{tr}(P L(W))-\frac14\mathrm{tr}(T^2)+e_2\right),
\qquad |e_2|\le6400\delta(a+b)^2.
```
The first two determinant identifications use $`\Delta_q(z)=\det(I+R(z-I))`$, where $`R`$ is the coordinate projection onto $`q`$. For the third, conjugation by $`k`$ identifies $`I+P(k^*yk-I)`$ with $`I+QW`$, so their determinants agree.

The admissibility of $`p`$ makes $`p^c`$ an upper set of the kind considered above. Hence $`\Delta_{p^c}(y)=\Delta_{p^c}(g)`$. For $`\|Z\|\le1/2`$, the determinant–trace identity gives $`\det(I+Z)=\exp(\mathrm{tr}L(Z))`$. The bounds on $`X`$ and $`W`$ allow us to apply this identity to both matrices. Since $`\det y=\det g`$, we obtain
```math
\exp(\mathrm{tr}L(W))=\exp(\mathrm{tr}L(X)).
```
Multiply the formulas for $`\Delta_p(k^*yk)`$ and $`\Delta_{p^c}(y)`$, use these two identities, and cancel the nonzero exponential representing $`\Delta_{p^c}(g)`$. The result is
```math
\Delta_p(k^*yk)
=\exp\left(\mathrm{tr}(P L(X))+
\frac14\mathrm{tr}(A^2)-\frac12\mathrm{tr}(T^2)+e_2+e_1-e_0\right).
```
This cancellation uses equality of the exponentials.

It remains to identify the quadratic term and bound its correction. Put
```math
V=(I+X)^{-1}-I,\qquad N=VAV+VA+AV,\qquad J=SAS.
```
By the inverse bound for the identity plus a matrix of small Frobenius norm, $`\|V\|\le2\delta`$. For $`g\in U(S)`$, the inverse formula $`g^{-1}=Sg^*S`$ gives $`X^*=SVS`$. Since $`P`$ commutes with $`S`$, the inverse commutator identity yields
```math
[P,V]=-(I+V)A(I+V)=-(A+N),
```
and hence
```math
A^*=-[P,X^*]=S(A+N)S.
```
Taking traces after multiplication by $`A`$ and using the [trace formula for the squared Frobenius norm](grh_trace_star_mul_self_eq_norm_sq.md) gives
```math
a^2=\mathrm{tr}(AJ)+\mathrm{tr}(NJ).
```
On the other hand, $`T=(A-J)/2`$ and $`\mathrm{tr}(J^2)=\mathrm{tr}(A^2)`$, so expansion and cyclicity of trace give
```math
\mathrm{tr}(A^2)-2\mathrm{tr}(T^2)=\mathrm{tr}(AJ).
```
Combining these identities proves
```math
\frac14\mathrm{tr}(A^2)-\frac12\mathrm{tr}(T^2)
=\frac{a^2}{4}+\eta,
\qquad
\eta=-\frac14\mathrm{tr}(NJ)
=\frac14\mathrm{tr}\bigl(N(A-2D)\bigr).
```
Thus the required exponential identity holds with $`r=e_2+e_1-e_0+\eta`$.

Finally, multiplication on either side by the sign matrix preserves the Frobenius norm, so $`\|J\|=a`$. Submultiplicativity and $`\delta\le1/2`$ give
```math
\|N\|\le(4\delta^2+4\delta)a\le6\delta a.
```
Using the Frobenius norm bound for the trace of a matrix product, we obtain $`|\eta|\le\tfrac32\delta a^2`$. Therefore
```math
\begin{aligned}
|r|&\le6400\delta(a+b)^2+6500\delta a^2+\tfrac32\delta a^2\\
&\le\delta\left(19301.5\,a^2+12800\,b^2\right)\\
&\le200000\delta(a^2+b^2),
\end{aligned}
```
where the second inequality uses $`(a+b)^2\le2(a^2+b^2)`$. The matrix $`y`$ was defined using only $`g`$, $`l`$, and $`\varepsilon`$, so this construction has precisely the asserted quantifier order.

### Auxiliary results and definitions

- Accretivity at Frobenius distance less than $`1`$ from the identity
- Conjugation of the Flensted–Jensen integral after a triangular shift
- [Independence of the accretive splitting in the Flensted–Jensen formula](grh_ds_coeff_eq_flensted_jensen.md)
- Multiplicativity of a principal minor under vanishing cross terms
- Coordinate projection formula $`\Delta_q(z)=\det(I+R(z-I))`$ for $`R`$ the projection onto $`q`$
- Determinant of a block triangular matrix with injective integer labels
- Matrices preserving the identity form are unitary
- For $`g\in U(S)`$, membership in the [maximal compact subgroup](../definitions/grh_max_compact_u.md) $`K_\varepsilon`$ is equivalent to commuting with $`S`$.
- A coordinate projection is self-adjoint and idempotent.
- If $`\|Z\|\le \sigma\le 1/2`$, then $`I+Z`$ is invertible and $`\|(I+Z)^{-1}-I\|\le2\sigma`$.
- [Entry masking](../definitions/grh_entry_mask.md) contracts the Frobenius norm.
- Inverse formula for a matrix preserving a diagonal sign form
- A diagonal sign matrix squares to the identity
- Left multiplication by a unitary matrix preserves the Frobenius norm
- Determinant expansion for an orthogonal compression
- If $`\|Z\|\le1/2`$, then $`\det(I+Z)=\exp(\mathrm{tr}L(Z))`$.
- If $`0\le t\le1`$, then $`\|tZ\|\le\|Z\|`$.
- Frobenius norm bound for the trace of a matrix product
- Block-diagonal projection by averaging over a sign matrix
- Membership in the block-diagonal algebra is equivalent to commuting with the sign matrix
- Closure of the sign-matrix centralizer under inversion
- [Normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md)
- [Lower entry mask with matching signs](../definitions/grh_lower_mask.md)
- Accretivity of a complex matrix
- Diagonal matrix of signs
- Block-diagonal part of a complex matrix determined by signs


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/MinorExpansion.lean#L49-L109)

```lean
lemma exists_principalMinor_eq_exp (hg : l.HasGap h) (g : USign ε) : let X :=
    g.1.1 - 1; ‖X‖ < 1000⁻¹ → ∃ y, l.dsCoeff g = l.flenstedJensen 1 y ∧ ∀ p [DecidablePred p],
    (∀ i j, p i → ¬p j → l i < l j) → ∀ k : maxCompactU ε, let k := k.1.1.1; ∃ r, principalMinor
      (kᴴ * y * k) p = cexp ((coordProj p * logOneAdd X).trace + ‖⁅coordProj p, X⁆‖ ^ 2 / 4 + r)
    ∧ ‖r‖ ≤ 200000 * ‖X‖ * (‖⁅coordProj p, X⁆‖ ^ 2 + ‖⁅coordProj p, k⁆‖ ^ 2) := by
  intro X _; let r l := lowerMask ε l X; let u := r (-l)
  obtain ⟨⟨i, j⟩ : ‖X‖ ≤ 2⁻¹ ∧ 4 * ‖X‖ ≤ 2⁻¹, δ0, hX⟩ := by grind, norm_nonneg X, le_refl ‖X‖
  let y c := (1 - u) * g * (1 - r c); let m := X - u - u * X; have T c : ‖y c - 1‖ ≤ 4 * ‖X‖
  rw [(by grind : _ - 1 = m - r c - m * r c)]; swap
  use y l, ?_, ?_
  · have A c := isAccretive_of_norm_sub_one_lt ((T c).trans_lt (by bound))
    obtain ⟨a, b⟩ :=
      isAccretive_of_norm_sub_one_lt (by bound), by simpa [y, show r 0 = 0 from rfl] using A 0
    have := (flenstedJensen_shift_eq_conj hg (u := (r l)ᴴ) (by simp [r]; grind) (by
      simpa [IsAccretive, add_comm] using b) (by simpa [y, IsAccretive, add_comm] using A l)).trans
      (congrArg _ (flenstedJensen_shift_eq_conj hg (by simp_all [u, r]) a b))
    simp_all [dsCoeff_eq_flenstedJensen hg (one_mem _), y]
  have I p [DecidablePred p] (hp : ∀ i j, p i → ¬p j → l j < l i) : principalMinor (y l) p =
    principalMinor g p := by
    clear * - hp hg; rw [principalMinor_mul, principalMinor_mul, principalMinor_eq_det,
      det_eq_prod_diag_of_blockTriangular hg.1, mul_comm, principalMinor_eq_det,
      det_eq_prod_diag_of_blockTriangular hg.neg.1] <;> simp [u, r, BlockTriangular] <;> grind
  intro p _ hp κ k; let s := signMatrix ε
  obtain ⟨w : kᴴ * k = 1, o : k ∈ _, hP, d : Commute s (coordProj p)⟩ := (U_one_mem_unitaryGroup ⟨_,
    κ.2⟩).1, mem_maxCompactU.1 κ.2, isStarProjection_coordProj p, commute_diagonal ..
  set P := coordProj p; set A := ⁅P, X⁆; set B := ⁅P, u⁆; set C := ⁅P, r l⁆; set G := B * X + u * A
  let Q := k * P * kᴴ; let V := (1 + X)⁻¹ - 1; let H := G + m * C - (G + B - A) * r l
  have ⟨N, E⟩ : (∀ c, ⁅P, r c⁆ = lowerMask ε c A) ∧ B = blockDiagPart ε A - C := by
    simp +zetaDelta [← ext_iff, blockDiagPart]; grind
  have M x : (1 + (1 - P) * (x - 1)).det =
    principalMinor x (¬p ·) := by simp [P, det_apply, sub_mul]; grind
  obtain ⟨R, a, b, W, _ : Pᴴ = P, _, _, _ : gᴴ = s * g.1.1⁻¹ * s⟩ := hP.one_sub, norm_nonneg A,
    norm_nonneg ⁅P, k⁆, mul_eq_one_symm w, hP.2, (inv_one_add_bounds hX i).2,
    (N · ▸ norm_entryMask_le), by grind [U.inv_mat, signMatrix_mul_self]
  have := ((by simp [Q, mul_sub, ← mul_assoc, *] : k * ⁅P, k⁆ᴴ =
    P - Q) ▸ frobenius_norm_mul_of_unitary w _).trans_le (norm_star _).le
  have ⟨x, e, _⟩ := exists_det_compress_eq_exp_logOneAdd R R i hX ?_ (by simp [A, mul_sub, sub_mul,
    mul_nonneg]) (norm_neg A).le (by simp)
  have ⟨z, f, _⟩ := exists_det_compress_eq_exp_logOneAdd (Y :=
    B + C - A) (c := 4 * ‖A‖) R R j (T l) ?_ ?_ ?_ (by simp)
  have ⟨t, q, _⟩ := exists_det_compress_eq_exp_logOneAdd (P := Q) (Y := A - B - C) (c := 4 * (‖A‖ +
    ‖⁅P, k⁆‖)) (hP.map (Unitary.conjStarAlgAut ℂ _ ⟨k, w, W⟩)) hP j (T l) ?_ ?_ ?_ (by linarith)
  rw [M, I _ (by tauto), ← M, e] at f
  use t + z - x + ((4⁻¹ : ℝ) • (V * (A * V + A) + A * V) * (A - B - C - B - C)).trace, .trans (by
    simp [det_one_add_mul_comm k, Q, P]; noncomm_ring [w]) (q.trans (mul_right_cancel₀ (by simp)
    (congr(_ * ($f * $((det_one_add_eq_exp_trace_logOneAdd ((T l).trans j)).symm.trans
    (.trans (by simpa [principalMinor_of_forall, X] using I ⊤)
    (det_one_add_eq_exp_trace_logOneAdd i))))).trans ?_))), ?_
  on_goal 7 => rw [(by simp +zetaDelta; noncomm_ring : _ - _ = H)]
  on_goal 4 => rw [(by simp +zetaDelta; noncomm_ring :
    _ - _ = (y l - 1) * (P - Q) - (P - Q) * (y l - 1) - H)]
  any_goals (apply le_trans; apply_rules (transparency := .reducible) [norm_entryMask_le.trans,
    @norm_smul_le_of_le_one,
    @norm_trace_mul_le, norm_sub_le_of_le, norm_add_le_of_le, norm_mul_le_of_le, le_rfl]; on_goal
    -1 => first | nlinarith only [δ0, j, b, mul_nonneg δ0 a, mul_nonneg δ0 (sq_nonneg ‖A‖),
                mul_nonneg δ0 (sq_nonneg (‖A‖ - ‖⁅P, k⁆‖))] | nlinarith)
  all_goals simp [Q, V, s, *, blockDiagPart_eq, d.eq, trace_mul_comm P,
    (mem_blockDiagAlg_iff_commute.1 o).left_comm, ← ofReal_pow,
    A, X, inv_eq_left_inv w ▸ blockDiagAlg.inv_mem o _ rfl, trace_mul_comm k, trace_mul_comm kᴴ,
    trace_mul_comm s, signMatrix_mul_self, ← mul_assoc s s, ← exp_add, mul_sub, sub_mul,
    ← trace_star_mul_self_eq_norm_sq, inv_le_one₀] <;> ring_nf
```

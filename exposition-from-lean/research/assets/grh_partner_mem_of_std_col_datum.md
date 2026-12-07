---
type: lemma
title: "A stable space containing a weighted standard column datum contains every locally constant right partner"
status: draft
source:
  kind: note
depends_on: [grh_mem_matching_pairs, grh_is_partner_right_mul, grh_gap_hermite, grh_exists_first_cols_eq_mul]
uses_definitions: [grh_std_col_datum, grh_semilocal_field, grh_is_valuation_pair, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partner_mem_of_stdColDatum"
  module: "New.Exchange.StableSpaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/StableSpaces.lean"
  lines: "29-51"
  statement_hash: "957428dbd6fc"
  proof_hash: "e26e854bf310"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with compact open subring $`O`$ and uniformizer $`\varpi`$. Thus $`F`$ is a locally compact Polish topological commutative ring with a Borel additive Haar measure, a compact open subring $`O`$ of measure one, and an element $`\varpi\in O`$ that is a unit in $`F`$ and satisfies $`\varpi^c\to0`$. The inclusion $`O\subseteq F`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md): for every $`u,v\in F`$ there is an idempotent $`\epsilon\in O`$ such that $`Ou+Ov\subseteq O(u-\epsilon(u-v))`$.

Let $`a,b,n`$ be finite index sets and write $`M_{i,j}(R)`$ for matrices over $`R`$ with rows indexed by $`i`$ and columns indexed by $`j`$. Let $`\chi`$ be a complex-valued multiplicative character of $`F`$, let $`P`$ be a complex linear subspace of the functions $`M_{n,b}(F)\to\mathbb C`$, and let $`\Phi\colon M_{a,n}(F)\to\mathbb C`$ and $`\Psi\colon M_{n,b}(F)\to\mathbb C`$. Assume $`\chi`$ is tame. This means there is a surjective ring homomorphism $`\pi\colon O\to R`$ to a finite commutative ring with kernel $`\varpi O`$, and a multiplicative character $`\eta`$ of $`R`$ such that for every nonzero $`q\in R`$ some $`c\in R`$ satisfies $`\eta(1+cq)\notin\{0,1\}`$. For every $`u\in O`$, $`\eta(\pi(u))`$ equals $`\chi(u)^{-1}`$ if $`u\in O^\times`$ and equals zero otherwise.

Fix a bijection $`e\colon b\sqcup a\to n`$ and a subset $`U\subseteq M_{n,b}(F)`$. Assume that for every $`g\in\mathrm{GL}_n(F)`$ and every $`f\in P`$, the function $`y\mapsto f(gy)`$ belongs to $`P`$. Assume every function in $`P`$ is locally constant, compactly supported, and vanishes outside $`U`$. Assume also that $`\Psi`$ is locally constant and that $`(\Phi,\Psi)`$ satisfies the partner relation. Explicitly, for $`k\in\mathrm{GL}_n(O)`$, let $`C_e(k)`$ be the columns of $`k`$ indexed by the image of $`b`$ under $`e`$, and let $`R_e(k)`$ be the rows of $`k^{-1}`$ indexed by the image of $`a`$ under $`e`$, indexed by $`b`$ and $`a`$, respectively. Then $`\Phi`$ vanishes outside the set of $`R_e(k)`$, $`\Psi`$ vanishes outside the set of $`C_e(k)`$, and $`\Phi(R_e(k))=\chi(\det k)\Psi(C_e(k))`$ for every $`k\in\mathrm{GL}_n(O)`$.

Let $`p\colon M_{n,b}(F)\to\mathbb C`$, $`x\in M_{n,b}(F)`$, and $`s\in M_{b,n}(F)`$. Suppose $`p\in P`$, both $`x`$ and $`s`$ have entries in $`O`$, and $`sx=I_b`$. For any function $`r\colon M_{n,b}(F)\to\mathbb N`$, suppose $`p(y)=r(y)D_{\chi,s}(y)`$ for every $`y\in M_{n,b}(F)`$ and $`r(x)\ne0`$, where the natural number acts on $`\mathbb C`$ by scalar multiplication and
```math
D_{\chi,s}(y)=
\begin{cases}
\chi(\det(sy))^{-1} & \text{if }y\in M_{n,b}(O)\text{ and }\det(sy)\in O^\times,\\
0 & \text{otherwise}.
\end{cases}
```
Then $`\Psi\in P`$.

## Proof

Put $`B=M_{n,b}(O)`$ and $`K=\mathrm{GL}_n(O)\subseteq\mathrm{GL}_n(F)`$. The set $`B`$ is compact because it is a finite product of copies of $`O`$. The group $`K`$ is compact by compactness of the general linear group over a compact subring. Let $`\mu`$ be Haar measure on $`K`$. It is finite and right invariant, the latter because $`K`$ is compact.

There is a nonnegative integer $`c`$ such that, with $`t=\varpi^c`$,
```math
\Psi(w+tu)=\Psi(w)\qquad(w,u\in B).
```
Indeed, the set of $`(\lambda,w,u)\in F\times B\times B`$ where $`\Psi(w+\lambda u)=\Psi(w)`$ is open. Both sides are locally constant as functions of the triple, by continuity of the matrix operations and local constancy of $`\Psi`$. This open set contains $`\{0\}\times B\times B`$. Compactness of $`B\times B`$ gives a neighborhood $`W`$ of zero with $`W\times B\times B`$ contained in that set. Some power $`\varpi^c`$ lies in $`W`$ by topological nilpotence.

Set $`E=xs`$. The identity $`sx=I_b`$ gives $`E^2=E`$, $`Ex=x`$, and $`sE=s`$. As $`t`$ is a unit in $`F`$, the matrix
```math
d=E+t^{-1}(I_n-E)
```
is invertible with inverse $`E+t(I_n-E)`$. This follows from idempotence and the zero products between $`E`$ and $`I_n-E`$. In particular, $`d^{-1}`$ has entries in $`O`$, $`dx=x`$, and $`sd=s`$.

For each $`k\in K`$, the function $`y\mapsto\Psi(k^{-1}x)p(dky)`$ belongs to $`P`$ by stability under $`dk`$ and closure under scalar multiplication. Let $`S`$ be the compact support of $`p`$. The image $`T`$ of $`K\times S`$ under the continuous map $`(k,z)\mapsto k^{-1}d^{-1}z`$ is compact. If $`p(dky)\ne0`$, then $`dky\in S`$ and hence $`y\in T`$. Fix $`k_0\in K`$. The functions $`(k,y)\mapsto p(dky)`$ and $`(k,y)\mapsto p(dk_0y)`$ are locally constant by continuity of matrix multiplication, so their equality set in $`K\times T`$ is open. It contains $`\{k_0\}\times T`$. By the tube lemma it contains $`V\times T`$ for some neighborhood $`V`$ of $`k_0`$. For $`k\in V`$ the two pullbacks thus agree on $`T`$, and both vanish off $`T`$. This proves local constancy of the function-valued map $`k\mapsto (y\mapsto p(dky))`$. The weight $`k\mapsto\Psi(k^{-1}x)`$ is locally constant as well. The weighted family therefore has open fibers, which cover the compact group $`K`$. Finitely many fibers suffice, and the pointwise integral is the sum of their function values in $`P`$ multiplied by their respective Haar measures. Thus
```math
A(y)=\int_K \Psi(k^{-1}x)p(dky)\,d\mu(k)
```
defines a function in $`P`$. Define the real scalar
```math
C=\int_K |p(dkx)|\,d\mu(k).
```
The integrand is locally constant by evaluation of the family above, and at the identity it is $`|p(x)|=r(x)>0`$, since $`dx=x`$ and $`sx=I_b`$. It is nonnegative everywhere and equals this positive value on an open neighborhood of the identity, which has positive Haar measure. Thus $`C>0`$.

Call $`y`$ primitive over $`O`$ if it is integral and has an integral left inverse. Let $`y`$ be primitive and choose an integral $`L`$ with $`Ly=I_b`$. Apply [Hermite normal form](grh_gap_hermite.md) for the [valuation pair](../definitions/grh_is_valuation_pair.md) to the injection of the $`b`$-summand into $`n`$ given by $`e`$. It gives $`k_0\in K`$ and a square matrix $`D`$ with $`y=C_e(k_0)D`$. If $`T`$ consists of the corresponding $`b`$ rows of $`k_0^{-1}`$, then $`TC_e(k_0)=I_b`$, so $`D=Ty`$ is integral. Also $`(LC_e(k_0))D=I_b`$, so taking determinants gives an inverse to $`\det D`$ in $`O`$. Thus $`D\in\mathrm{GL}_b(O)`$. By the [block change of columns](grh_exists_first_cols_eq_mul.md) with $`k_0`$, $`D`$, and $`I_a\in\mathrm{GL}_a(O)`$, multiplying $`k_0`$ on the right by $`\mathrm{diag}(D,I_a)`$ in the coordinates given by $`e`$ yields $`k\in K`$ with $`C_e(k)=C_e(k_0)D=y`$. Conversely, for each $`k\in K`$, the block $`C_e(k)`$ is integral and the corresponding rows of $`k^{-1}`$ give an integral left inverse. The matrix $`x`$ is primitive, and first-block column selection commutes with left multiplication, so $`gC_e(k)=C_e(gk)`$. Consequently the primitive matrices are exactly the matrices $`jx`$ with $`j\in K`$.

If $`p(dky)\ne0`$, then $`z=dky`$ is integral and $`sz`$ has determinant in $`O^\times`$. Since $`sz`$ is an integral $`b\times b`$ matrix with unit determinant, it lies in $`\mathrm{GL}_b(O)`$. Also $`ky=d^{-1}z`$ is integral and $`s(ky)=sz`$. Thus $`(sz)^{-1}sk`$ is an integral left inverse of $`y`$, and $`y=k^{-1}d^{-1}z`$ is integral. Therefore if $`y`$ is outside the $`K`$-orbit of $`x`$, the integrand defining $`A(y)`$ vanishes for every $`k`$. The partner support condition also gives $`\Psi(y)=0`$ there.

For $`y=jx`$ with $`j\in K`$, use right invariance to substitute $`k\mapsto kj`$ in the integral. After renaming the integration variable, this gives
```math
A(jx)=\int_K\Psi(jk^{-1}x)p(dkx)\,d\mu(k).
```
Fix $`k\in K`$ and put $`z=dkx`$. If $`z`$ is outside the defining support condition for $`D_{\chi,s}`$, then $`p(z)=0`$ and $`\Psi(jk^{-1}x)p(z)=\Psi(jx)|p(z)|=0`$. Otherwise $`z`$ is integral and $`m=sz`$ lies in $`\mathrm{GL}_b(O)`$ by the same determinant criterion. The formula for $`d^{-1}`$ gives
```math
kx=d^{-1}z=xm+t(z-xm),\qquad
jx=jk^{-1}xm+t\,jk^{-1}(z-xm).
```
Both $`jk^{-1}xm`$ and $`jk^{-1}(z-xm)`$ are in $`B`$. The choice of $`t`$ therefore gives $`\Psi(jx)=\Psi(jk^{-1}xm)`$. Apply the [right multiplication law for the second partner function](grh_is_partner_right_mul.md) to get
```math
\Psi(jk^{-1}x)=\chi(\det m)\Psi(jk^{-1}xm)=\chi(\det m)\Psi(jx).
```
On this branch, $`p(z)=r(z)\chi(\det m)^{-1}`$. Since tame local characters have absolute value one on integral units, $`|p(z)|=r(z)`$, since $`r(z)`$ is a natural number. Multiplying the character identity by $`p(z)`$ now gives $`\Psi(jk^{-1}x)p(z)=\Psi(jx)|p(z)|`$. Integrating yields $`A(jx)=C\Psi(jx)`$.

Thus $`A=C\Psi`$ on the entire matrix space. Since $`A\in P`$ and $`C`$ is nonzero as a complex scalar, multiplying by $`C^{-1}`$ gives $`\Psi\in P`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/StableSpaces.lean#L29-L51)

```lean
/-- Let χ be tame and P a GL_n(F)-stable space of Schwartz–Bruhat functions containing rΨ_s, Ψ_s
the standard datum of an integral s, r ℕ-valued, r(x) ≠ 0 at an integral x with sx = 1. Then
P contains every locally constant function having a partner. -/
lemma partner_mem_of_stdColDatum {p x s} (hp : p ∈ P) (hx : IsIntMatrix O x) (hs : IsIntMatrix O s)
  (e₁ : s * x = 1) (r : _ → ℕ) (H : ∀ y, p y = r y • stdColDatum χ s y) (h₁ : r x ≠ 0) : Ψ ∈ P := by
  obtain ⟨⟨c, hc⟩, _⟩ := ((V.unif_nilpotent.smul_const (.id _)).eventually
    (ContinuousMap.eventually_mapsTo isCompact_O.matrix
    ((isLocallyConstant_curry (Q.mem_matchingPairs hχ hΨ).1.2 (· + ·) (-· + ·)).isOpen_fiber Ψ)
    (by simp_intro _))).exists, (isCompact_intGL (n := n) V.isCompact_O).compactSpace
  let d : GL n F := V.ϖ⁻¹ ^ c • .mk'' (1 - x * (s - V.ϖ ^ c • s))
    (by simp [↓det_one_sub_mul_comm x, *])
  have L := isLocallyConstant_curry (Γ := intGL n O) (hS hp) (d.1 * ·.1.1 * ·) (·.1.2 * d.2 * ·)
  rw [← P.smul_mem_iff ((L.comp (‖· x‖)).continuous.integral_pos_of_hasCompactSupport_nonneg_nonzero
    (μ := .haar) (x := 1) (.of_compactSpace _) (by simp_intro _) (by simp [d, invOnUnits, *])).ne']
  convert ← integral_mem_of_isLocallyConstant .haar (L.comp (norm ∘ · • Ψ)) fun k ↦
    (funext fun y ↦ ?_).subst (P.smul_mem (Ψ (k.1.2 * x)) (hP (d * k) _ hp))
  obtain ⟨_ | ⟨l, c, ⟨⟩⟩, j, a, ⟨⟩⟩ := not_or_of_imp (Q.2 ‹_›),
    (valPair.exists_firstCols_iff e).2 ⟨hx, by tauto⟩
  simp_all; rw [← integral_mul_right_eq_self _ ⟨_, div_mem a c⟩]
  simp [mul_firstCols, ← integral_smul_const]
  simp [H, invOnUnits]; split_ifs with i v <;> simp [hχ.norm_eq_one, *]
  have ⟨g, m, _⟩ :=
    isPrimitiveMatrix_iff.1 (isPrimitiveMatrix_iff_isIntegralUnit_det.2 ⟨hs.mul i, v⟩)
  erw [← Q.right_mul _ m, ← congrFun (hc (k.2.isIntMatrix_inv.mul (i.sub (hx.mul m.isIntMatrix)))),
    (_ : V.ϖ ^ c • _ + _ = y)]; grind [hχ.norm_eq_one v, norm_zero]
  simp [d, *, smul_sub, ← Matrix.mul_assoc, sub_sub]
```

---
type: lemma
title: "Norm-root criterion from local divisibility at one side of a conjugation-stable set"
status: draft
source:
  kind: note
depends_on: [grh_is_clopen_norm_ker]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_step, grh_places_above, grh_twisted_norm, grh_is_norm_root, grh_norm_ker, grh_is_root_quotient, grh_cut_gl, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsStep.isNormRoot_of_one_side"
  module: "Lib.GaloisRep.BaseChange.BaseChangeWeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeWeight.lean"
  lines: "23-44"
  statement_hash: "3648de9a5e11"
  proof_hash: "007dc10cf14e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`E'/E`$ be a field extension, let $`n`$ be a finite matrix index set, and fix $`\sigma\in\mathrm{Gal}(E'/E)`$ and a multiplicative homomorphism $`\mu:(\mathbb A_{E,f})^\times\to\mathbb C^\times`$. Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Explicitly, $`E`$ contains a primitive $`5040`$th root of unity, $`E'`$ is a CM number field, $`E'/E`$ is Galois of prime degree, and some $`c\in\mathcal O_{E'}`$ has trace $`1`$ over $`E`$. The kernel of $`\mu`$ is open, $`\mu`$ is trivial on principal ideles, and for every finite idele $`y`$ of $`E`$, the equality $`\mu(y\bar y)=1`$ holds exactly when $`y`$ is a product of a principal idele and the norm of a finite idele of $`E'`$.

Let $`B`$ and $`T`$ be sets of finite places of $`E'`$ and $`E`$, respectively. Write $`b(u)=u|_E`$ for the place of $`E`$ below $`u`$, and suppose $`B=b^{-1}(T\cup\bar T)`$, that is, $`B=(T\cup\overline T)_{E'}`$ is the set of [places above](../definitions/grh_places_above.md) $`T`$ and its conjugates. Assume that for every $`w\in T`$ and every $`x\in E_w^\times`$ one has $`\mu([x]_w)=1`$, where the finite idele $`[x]_w`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere. Assume also that $`\bar w\notin T`$ for every $`w\in T`$.

Let $`p`$ be a nonzero natural number, set $`R=\mathbb A_{E',f}`$, and let $`P,z\in R[X]`$. Write $`f_u`$ for coefficientwise specialization of a polynomial $`f\in R[X]`$ to $`E'_u`$, and $`M_u`$ for entrywise specialization of an adelic matrix $`M`$. Put $`\tau=\sigma_{\mathbb A_f}`$, the map on finite adeles induced by $`\sigma`$, and define the [twisted norm](../definitions/grh_twisted_norm.md) $`Q=\mathrm{N}_{\tau,p}(z)=\prod_{i=0}^{p-1}\tau^i(z)`$, with each $`\tau^i`$ acting on coefficients. Assume $`z_u=1`$ for every $`u`$ with $`b(u)\notin T`$, and $`P_u\mid Q_u-X`$ in $`E'_u[X]`$ for every $`u`$ with $`b(u)\in T`$.

Let $`e_B\in R`$ be the idempotent with component $`1`$ on $`B`$ and $`0`$ elsewhere, let $`D=\ker(\mu\circ N_{E'/E})`$ be the [kernel of the norm composed](../definitions/grh_norm_ker.md) with $`\mu`$ in the finite idele group of $`E'`$, and let $`G_f=\{g\in\mathrm{GL}_n(R):g^Hg=I\}`$ be the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`H`$ denotes conjugate transpose. In polynomial evaluation $`f(M)`$, coefficients act by scalar matrices. Then $`(1-e_B)z=(1-e_B)\cdot1`$ in $`R[X]`$. For every $`\gamma\in G_f`$ with characteristic polynomial $`P`$, the following two assertions hold. For every $`m\in\mathbb N`$ and every $`m\times m`$ matrix $`A`$ over $`R`$ with $`P(A)=0`$, the scalar $`\det z(A)`$ is the underlying value of an element of $`D`$. Also,

```math
\bigl(I+e_B(\gamma-I)\bigr)Q(\gamma)^H=Q(\gamma).
```

Moreover, for every $`\gamma,a\in G_f`$ satisfying $`a\bigl((e_Bz)(\gamma)\bigr)^H=(e_Bz)(\gamma)`$, and every finite place $`u`$ of $`E'`$ with $`b(u)\in T`$, one has $`a_u=z_u(\gamma_u)`$ as matrices over $`E'_u`$.

## Proof

Set $`S=b^{-1}(T)`$. Since contraction of finite places commutes with complex conjugation, $`b(\bar u)=\overline{b(u)}`$. Thus $`B=S\cup\bar S`$, with $`S\cap\bar S=\varnothing`$ by the hypothesis on $`T`$. By the coordinates of the idempotent, the two polynomials $`(1-e_B)z`$ and $`(1-e_B)\cdot1`$ both specialize to zero on $`B`$. Off $`B`$ they both specialize to $`1`$, since such places lie off $`S`$. Specialization at all finite places detects equality of adeles, so comparing each coefficient gives the first identity.

Fix $`\gamma\in G_f`$ with characteristic polynomial $`P`$. For $`u\in S`$, since forming the characteristic polynomial commutes with ring homomorphisms, $`P_u`$ is the characteristic polynomial of $`\gamma_u`$. Evaluate the divisibility identity $`Q_u-X=P_u H_u`$ for some $`H_u\in E'_u[X]`$ at $`\gamma_u`$. The Cayley–Hamilton theorem gives $`P_u(\gamma_u)=0`$, so $`Q_u(\gamma_u)=\gamma_u`$. For $`u\notin S`$, every factor of $`Q`$ specializes to $`1`$. Indeed, since the induced map on finite adeles preserves powers of field automorphisms, $`\tau^i`$ is the adelic map $`(\sigma^i)_{\mathbb A_f}`$ induced by $`\sigma^i`$. By the definition of the map on finite adeles, the component of $`\tau^i(z)`$ at $`u`$ is obtained from $`z_v`$ by the induced map of completions, where $`v=u|_{\sigma^i}`$ is the contraction of $`u`$ along $`\sigma^i`$. Since contraction of a finite place is invariant under base-field automorphisms, $`b(v)=b(u)`$, so $`z_v=1`$. Let $`e_S\in R`$ be the idempotent with component $`1`$ on $`S`$ and $`0`$ elsewhere. Using the product formula for the twisted norm of a polynomial, the fact that polynomial evaluation at a matrix commutes with a change of coefficients, and the fact that matrices over the finite adeles are determined by their local components, we therefore get

```math
Q(\gamma)=e_S\gamma+(1-e_S)I.
```

This matrix is invertible: its inverse is $`e_S\gamma^{-1}+(1-e_S)I`$, since $`e_S^2=e_S`$. This is the invertibility of the [cut by an idempotent](../definitions/grh_cut_gl.md) $`g\mapsto e_Sg+(1-e_S)`$.

We deduce from the invertibility of $`Q(\gamma)`$ that $`P`$ and $`Q`$ are coprime in $`R[X]`$. Consider the polynomial ring $`(R[X])[U]`$ in a second indeterminate $`U`$ over $`R[X]`$. For every $`k\ge 1`$, one has $`X^k-U^k=(X-U)\sum_{j=0}^{k-1}X^jU^{k-1-j}`$ in $`(R[X])[U]`$, and the constant terms cancel, so $`Q(X)-Q(U)=(X-U)W(X,U)`$ for some $`W\in(R[X])[U]`$. Since $`R[X]`$ is commutative, evaluation in $`U`$ at $`\gamma`$ (viewed as an $`n\times n`$ matrix over $`R[X]`$) is an $`R[X]`$-algebra homomorphism $`(R[X])[U]\to\mathrm{Mat}_{n\times n}(R[X])`$ sending scalars in $`R[X]`$ to scalar matrices; in particular, $`X-U`$ maps to $`XI-\gamma`$, $`Q(X)`$ maps to $`Q(X)I`$, and $`Q(U)`$ maps to $`Q(\gamma)`$. Evaluating the factorization above therefore yields

```math
Q(X)I-Q(\gamma)=(XI-\gamma)\,W(X,\gamma)
```

in $`\mathrm{Mat}_{n\times n}(R[X])`$. Taking determinants gives $`\det(Q(X)I-Q(\gamma))=PK`$ in $`R[X]`$, where $`K=\det W(X,\gamma)\in R[X]`$ and $`\det(XI-\gamma)=P`$. Let $`r(U)=\det(UI-Q(\gamma))\in R[U]`$ be the characteristic polynomial of $`Q(\gamma)`$. Applying the $`R`$-algebra homomorphism $`R[U]\to R[X]`$ sending $`U\mapsto Q`$ entrywise to $`UI-Q(\gamma)`$ gives $`Q(X)I-Q(\gamma)`$, and the determinant commutes with ring homomorphisms, so $`r(Q)=\det(Q(X)I-Q(\gamma))=PK`$. Separating the constant term of $`r`$ gives $`r(U)=U\,s(U)+r(0)`$ for some $`s\in R[U]`$, with $`r(0)=\det(-Q(\gamma))=(-1)^{|n|}\det Q(\gamma)\in R`$. Because $`Q(\gamma)`$ is invertible, $`\det Q(\gamma)`$ is a unit in $`R`$, hence so is $`r(0)`$. Applying $`U\mapsto Q`$ yields $`PK=r(Q)=Q\,s(Q)+r(0)`$ in $`R[X]`$, and multiplying by $`r(0)^{-1}\in R`$ gives $`FP+GQ=1`$ in $`R[X]`$ with $`F=r(0)^{-1}K`$ and $`G=-r(0)^{-1}s(Q)`$.

Since $`p>0`$, the $`i=0`$ factor of $`Q`$ is $`z`$. Write $`Q=zQ_1`$, taking $`Q_1=1`$ when $`p=1`$. Now let $`m\in\mathbb N`$ and let $`A`$ be an $`m\times m`$ matrix over $`R`$ with $`P(A)=0`$. Evaluation at $`A`$ gives

```math
(GQ_1)(A)\,z(A)=I.
```

Taking determinants gives a multiplicative inverse for $`\det z(A)`$ in the commutative ring $`R`$. Let $`d\in R^\times`$ be the unit with this underlying value. For $`u\notin S`$, specialization commutes with evaluation and determinant, so $`d_u=\det z_u(A_u)=\det I=1`$. For $`u\in S`$, the formula for the adelic norm of a finite idele supported at one place identifies the norm of $`[d_u]_u`$ with the idele supported at $`b(u)`$ whose component there is the local norm of $`d_u`$. The hypothesis on $`\mu`$ at $`b(u)\in T`$ therefore puts $`[d_u]_u`$ in $`D`$. It belongs to $`D`$ also for $`u\notin S`$, where it is the identity. The subgroup $`D`$ is closed because [the kernel of a character pulled back along the finite idèle norm is clopen](grh_is_clopen_norm_ker.md). For each finite set $`F`$ of places of $`E'`$, the product $`d_F=\prod_{u\in F}[d_u]_u`$ lies in $`D`$ because each factor does. A basic restricted-product neighborhood of $`d`$ prescribes open neighborhoods of $`d_u`$ at finitely many places and requires local integral units elsewhere. Once $`F`$ contains the prescribed places and the finitely many places where $`d_u`$ is not an integral unit, $`d_F`$ agrees with $`d`$ at the prescribed places and has component either $`d_u`$ or $`1`$ elsewhere, both integral units there. Thus $`d_F\to d`$ as $`F`$ increases under inclusion, and closedness gives $`d\in D`$.

For any adelic matrix $`M`$, the component $`(M^H)_u`$ is obtained by transposing $`M_{\bar u}`$ and applying entrywise the complex conjugation between completions $`E'_{\bar u}\to E'_u`$, $`a\mapsto\bar a`$. This is the component formula for the adelic involution induced by the field involution. Put $`Y=Q(\gamma)`$ and $`C=I+e_B(\gamma-I)`$. The calculation of $`Y`$ above gives $`Y_u=\gamma_u`$ on $`S`$ and $`Y_u=I`$ elsewhere. The component formula then gives $`(Y^H)_u=I`$ outside $`\bar S`$ and $`(Y^H)_u=(\gamma^H)_u=\gamma_u^{-1}`$ on $`\bar S`$, using that the inverse of a unitary matrix is its conjugate transpose. On $`S`$, $`(CY^H)_u=\gamma_u=Y_u`$. On $`\bar S`$, $`(CY^H)_u=\gamma_u\gamma_u^{-1}=I=Y_u`$. Outside $`B`$, all three matrices have identity component. Hence $`CY^H=Y`$, since matrices over the finite adeles are determined by their local components.

Finally, take any $`\gamma,a\in G_f`$ satisfying the stated relation and put $`Z=(e_Bz)(\gamma)`$. For $`u\in S`$, both $`u`$ and $`\bar u`$ lie in $`B`$, and $`\bar u\notin S`$. Thus $`Z_u=z_u(\gamma_u)`$, while $`Z_{\bar u}=I`$ because $`z_{\bar u}=1`$. The conjugate-transpose component formula gives $`(Z^H)_u=I`$. Specializing $`aZ^H=Z`$ at $`u`$ now gives $`a_u=z_u(\gamma_u)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeWeight.lean#L23-L44)

```lean
/-- Let μ be trivial at T, T contain no place with its conjugate, B be the places above T and their
conjugates. If z = 1 off T and P ∣ Nm z − X above T, z is a root on B, and z(γ)/z(γ)* is z(γ) above
T. -/
lemma IsStep.isNormRoot_of_one_side {μ} (hμ : IsStep E' μ) {B T} (e : B = placesAbove E' T) (hD :
  ∀ w ∈ T, ∀ x, μ (locIdele w x) = 1) (s : ∀ w ∈ T, star w ∉ T) {p P z} [NeZero p] (hz : ∀ u,
  .below E u ∉ T → z.map (evalAt u) = 1) (N : ∀ u, .below E u ∈ T →
  P.map (evalAt u) ∣ (twistedNorm (.map (adeleMap σ)) p z).map (evalAt u) - X) :
  IsNormRoot n (adeleMap σ) p (idem B) (normKer _ μ) P z ∧ ∀ γ a : Gf E' n, IsRootQuotient γ
  (idem B • z) a → ∀ u, .below E u ∈ T → a.atPlace u = aeval (γ.atPlace u).1 (z.map (evalAt u)) :=
  have I (u : FinPlace E') S := (evalAt_apply ..).trans (idem_apply S u)
  ⟨⟨by ext : 2; simp_all [← evalAt_apply, ← coeff_map]; grind, by
  rintro g rfl
  have N : (twistedNorm (.map (adeleMap σ)) p z).aeval g.1.1 = cutGL (idem_mul_self (.below E ⁻¹'
    T)) g.1 := matrix_ext_evalAt fun u ↦ if a : _ then (N u a).elim (by simp_all [sub_eq_iff_eq_add,
    aeval_self_charpoly, ← charpoly_map]) else by simp [*, (map_map (adeleMap _) (evalAt u) z).trans
    (map_map (evalAt _) (locMap _ rfl) _).symm]
  choose _ _ h using (twistedNorm_map_eq_prod p z ▸ isUnit_aeval_iff_isCoprime.1 ⟨_,
    N.symm⟩).of_prod_right 0 (by grind [NeZero])
  use fun k M _ ↦ (isUnit_det_of_left_inverse (by simpa [*, one_def] using congr(aeval M $h))).imp
    fun d c ↦ ⟨mem_of_locIdele_mem hμ.isClopen_normKer.1 fun u ↦ if a :
    u.below E ∈ T then by simp [adeleNorm_locIdele,
    *] else by simp [show ideleAt u d = 1 by ext; simp_all [ideleAt, map_det]], c⟩,
    matrix_ext_evalAt fun u ↦ by simp_all [← U.inv_val_eq_conjTranspose, Matrix.map_sub]; aesop⟩,
    fun _ _ a u _ ↦ by simpa [*, fun M ↦ (id rfl : Mᴴ.map (evalAt u) =
    (M.map (evalAt _))ᵀ.map (conjLoc (star_star u)))] using! congr(map $a (evalAt u))⟩
```

---
type: lemma
title: "Three criteria for class functions on a finite group: being an irreducible character, being a Z-virtual character, and divisibility in the group algebra"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_inner, grh_is_irr_char_2, grh_fin_mean, grh_is_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "irreducible_criteria_of_isClassFunction"
  module: "Lib.General.Groups.IrreducibleCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/IrreducibleCharacters.lean"
  lines: "20-51"
  statement_hash: "db19b9a9db0b"
  proof_hash: "fedbc558dae5"
---

## Statement

Let $`G`$ be a finite group and let $`f\colon G\to\mathbb C`$ be a class function, meaning $`f(xgx^{-1})=f(g)`$ for all $`g,x\in G`$. Write $`\langle\varphi,\psi\rangle_G=|G|^{-1}\sum_{g}\overline{\varphi(g)}\,\psi(g)`$ for the [averaged conjugate pairing](../definitions/grh_class_inner.md) and $`e_f=\sum_g f(g)g\in\mathbb C[G]`$ for the associated group algebra element. Let $`Z`$ be a commutative semiring with an algebra map $`\iota\colon Z\to\mathbb C`$. Then the following three statements hold.

(1) Suppose there is a class function $`I`$ with $`\langle I,f\rangle_G\ne 0`$, that $`\langle f,f\rangle_G=1`$ and $`\mathrm{Re}f(1)\ge 0`$, and that $`\langle\chi,f\rangle_G\in\mathbb Z`$ for every character $`\chi`$ of $`G`$ satisfying both $`\langle\chi,I\rangle_G\ne 0`$ and $`\chi(1)\,\langle\chi,I(\cdot\,y)\rangle_G=\langle\chi,I\rangle_G\,\chi(y)`$ for all $`y\in G`$. Then $`f`$ [is an irreducible character](../definitions/grh_is_irr_char_2.md) of $`G`$. That is, $`f`$ is a character, $`\langle f,f\rangle_G=1`$, and for every class function $`h`$ and every $`y\in G`$ we have $`f(1)\,|G|^{-1}\sum_t\overline{f(t)}\,h(ty)=\langle f,h\rangle_G\,f(y)`$.

(2) If for every character $`\chi`$ of $`G`$ there is some $`m\in Z`$ with $`\langle\chi,f\rangle_G=\iota(m)`$, then $`f`$ lies in the virtual character algebra $`\mathrm{vchar}_Z(G)`$, the $`Z`$-span of the characters of $`G`$.

(3) Let $`a\in\mathbb C[G]`$. Suppose that for every finite-dimensional complex representation $`V`$ of $`G`$, $`\rho_V(e_f)=0`$ implies $`\rho_V(a)=0`$. Then $`a=u\,e_f\,a`$ for some $`u\in\mathbb C[G]`$.

## Proof

Setup. The algebra $`\mathbb C[G]`$ is semisimple and $`\mathbb C`$ is algebraically closed. So Wedderburn's theorem gives $`n`$, dimensions $`d_1,\dots,d_n\ge 1`$ and a $`\mathbb C`$-algebra isomorphism $`e\colon\mathbb C[G]\to\prod_i M_{d_i}(\mathbb C)`$. For each $`i`$ let $`\rho_i(g)=e(g)_i`$, a representation on $`\mathbb C^{d_i}`$. Let $`\chi_i`$ be the character of the dual of $`\rho_i`$, so that $`\chi_i(y)=\mathrm{tr}e(y^{-1})_i`$. Then $`\chi_i`$ is a character of $`G`$ with $`\chi_i(1)=d_i>0`$. Because $`\chi_i`$ is a character, $`\overline{\chi_i(t)}=\chi_i(t^{-1})`$ by conjugate values on inverse elements.

Step 1 (central images). Let $`h`$ be a class function. Then $`z_h:=\sum_g h(g)g`$ commutes with every element of $`\mathbb C[G]`$ because group algebra elements with class-function coefficients are central. Hence $`e(z_h)`$ is central in $`\prod_i M_{d_i}(\mathbb C)`$, and each component is a scalar: $`e(z_h)_i=\lambda_i(h)\cdot\mathrm{Id}`$, where $`\mathrm{Id}`$ is the identity matrix.

Step 2 (computing $`\lambda_i`$). Fix $`y\in G`$ and compute $`\mathrm{tr}e(z_h y^{-1})_i`$ in two ways. Using Step 1 it equals $`\lambda_i(h)\chi_i(y)`$. Expanding $`z_h`$ it equals $`\sum_g h(g)\mathrm{tr}e(gy^{-1})_i=\sum_g h(g)\chi_i(yg^{-1})`$. Substitute $`g=ty`$. This becomes $`\sum_t h(ty)\chi_i(t^{-1})=\sum_t\overline{\chi_i(t)}\,h(ty)=|G|\,\langle\chi_i,h(\cdot\,y)\rangle_G`$. So:

(w) $`\lambda_i(h)\chi_i(y)=|G|\,\langle\chi_i,h(\cdot\,y)\rangle_G`$ for all $`y`$.

Setting $`y=1`$ gives

(u) $`\lambda_i(h)d_i=|G|\,\langle\chi_i,h\rangle_G`$.

Multiply (w) by $`d_i`$ and use (u). This gives

(B) $`\chi_i(1)\,\langle\chi_i,h(\cdot\,y)\rangle_G=\langle\chi_i,h\rangle_G\,\chi_i(y)`$ for every class function $`h`$ and every $`y`$.

Step 3 (expansion). For $`x\in\mathbb C[G]`$, compute the trace of left multiplication by $`x`$ on $`\mathbb C[G]`$ in two bases.
- In the basis $`G`$ it equals $`|G|`$ times the coefficient of $`1`$ in $`x`$.
- Through $`e`$, left multiplication by $`X=(X_i)`$ on $`\prod_i M_{d_i}(\mathbb C)`$ has trace $`\sum_i d_i\mathrm{tr}X_i`$.

Take $`x=z_hg^{-1}`$. Its coefficient of $`1`$ is $`h(g)`$. So $`|G|\,h(g)=\sum_i d_i\mathrm{tr}e(z_hg^{-1})_i=\sum_i d_i\lambda_i(h)\chi_i(g)`$. By (u) the right side is $`\sum_i|G|\,\langle\chi_i,h\rangle_G\,\chi_i(g)`$. Hence:

(S) $`h=\sum_i\langle\chi_i,h\rangle_G\,\chi_i`$ for every class function $`h`$.

Part (1). Let $`c_i=\langle\chi_i,f\rangle_G`$ and $`a_i=\langle\chi_i,I\rangle_G`$. By (S), $`f=\sum_i c_i\chi_i`$ and $`I=\sum_i a_i\chi_i`$. The pairing is conjugate-linear in its first slot. Therefore:
- $`1=\langle f,f\rangle_G=\sum_i\overline{c_i}\,\langle\chi_i,f\rangle_G=\sum_i|c_i|^2`$.
- $`0\ne\langle I,f\rangle_G=\sum_i\overline{a_i}\,c_i`$.

So some $`i`$ has $`a_i\ne 0`$ and $`c_i\ne 0`$. This $`\chi_i`$ is a character with $`\langle\chi_i,I\rangle_G\ne 0`$, and it satisfies the condition in $`y`$ by (B) with $`h=I`$. By hypothesis, $`c_i=m`$ for some $`m\in\mathbb Z`$, and $`m\ne 0`$.
Then $`1=\sum_j|c_j|^2\ge m^2\ge 1`$. So $`m=\pm 1`$ and $`c_j=0`$ for every $`j\ne i`$, which gives $`f=m\chi_i`$. Now $`\mathrm{Re}f(1)=m\,d_i\ge 0`$ with $`d_i>0`$, so $`m=1`$ and $`f=\chi_i`$.
Check the three clauses in the definition of an irreducible character:
- $`f`$ is a character.
- $`\langle f,f\rangle_G=1`$ by hypothesis.
- The averaging identity is exactly (B) for $`\chi_i`$.

Part (2). Let $`\chi`$ be a character. By hypothesis $`\langle\chi_i,f\rangle_G=\iota(m_i)`$ for some $`m_i\in Z`$. By (S), $`f=\sum_i\iota(m_i)\chi_i=\sum_i m_i\cdot\chi_i`$. Each $`\chi_i`$ is a character, so $`f`$ lies in the $`Z`$-span of the characters, which is $`\mathrm{vchar}_Z(G)`$.

Part (3). By Step 1, $`e(e_f)_i=\lambda_i\,\mathrm{Id}`$ with $`\lambda_i=\lambda_i(f)`$. Apply the hypothesis to $`V=\rho_i`$. Its algebra map $`\mathbb C[G]\to\mathrm{End}(\mathbb C^{d_i})`$ sends $`x`$ to the linear map of $`\mathbb C^{d_i}`$ given by the matrix $`e(x)_i`$, because two algebra maps that agree on $`G`$ are equal. So if $`\lambda_i=0`$ then $`e(a)_i=0`$.
Set $`u=e^{-1}(\mu)`$ with $`\mu_i=\lambda_i^{-1}\cdot\mathrm{Id}`$, using the convention $`0^{-1}=0`$. Then $`e(u\,e_f\,a)_i=\lambda_i^{-1}\lambda_i\,e(a)_i`$.
- If $`\lambda_i\ne 0`$ this equals $`e(a)_i`$.
- If $`\lambda_i=0`$ both sides are $`0`$.

So $`e(u\,e_f\,a)=e(a)`$. Since $`e`$ is injective, $`a=u\,e_f\,a`$. ∎

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/IrreducibleCharacters.lean#L20-L51)

```lean
/-- Let f be a class function on a finite group G. (1) f is an irreducible character if ⟨f,f⟩ =
1, Re f(1) ≥ 0 and some class function I has ⟨I,f⟩ ≠ 0 and ⟨χ,f⟩ ∈ ℤ for each character χ
with ⟨χ,I⟩ ≠ 0 and χ(1)⟨χ,I(·y)⟩ = ⟨χ,I⟩χ(y) for all y. (2) f is a Z-combination of
characters if all ⟨χ,f⟩ come from Z. (3) a ∈ ℂ[G](∑f(g)g)a if a acts as zero on every
finite-dimensional representation on which ∑f(g)g does. -/
lemma irreducible_criteria_of_isClassFunction (h : IsClassFunction f) : (∀ I, IsClassFunction I →
  classInner I f ≠ 0 → classInner f f = 1 → 0 ≤ (f 1).re → (∀ χ, IsChar χ → classInner χ I ≠ 0 →
  (∀ y, χ 1 * classInner χ (I <| · * y) = classInner χ I * χ y) → ∃ m : ℤ, classInner χ f = m) →
  IsIrrChar f) ∧ ((∀ χ, IsChar χ → ∃ m, classInner χ f = algebraMap Z ℂ m) → f ∈ virtualChars Z G) ∧
  ∀ a, (∀ V : FDRep ℂ G, asAlgebraHom V.ρ (groupAlgElem f) = 0 → asAlgebraHom V.ρ a = 0) → ∃ u, a =
  u * groupAlgElem f * a := by
  have ⟨n, d, _, ⟨e⟩⟩ := IsSemisimpleRing.exists_algEquiv_pi_matrix_of_isAlgClosed ℂ ℂ[G]
  let ρ i := (lift ..).symm (toLinAlgEquiv'.toAlgHom.comp ((Pi.evalAlgHom ℂ _ i).comp e.toAlgHom))
  choose χ c v using fun i ↦ (⟨_, ⟨.of (dual (ρ i)), rfl⟩, by simp [← trace_toLin'_eq]; tauto⟩ :
    ∃ χ, IsChar χ ∧ χ 1 = d i ∧ ∀ y, (e (single y 1) i).trace = χ y⁻¹)
  choose a t using fun {f} (h : IsClassFunction (groupAlgElem f).coeff) i ↦
    (IsCentral.mem_center_iff ℂ).1
    (Set.center_pi.le (MulEquivClass.apply_mem_center e (Subring.mem_center_iff.2 h.commute)) i ⟨⟩)
  have w f h i y := (by simpa [IsChar.apply_inv, *, ·, mul_comm (f _), Finsupp.sum_fintype]
    using congr(($((groupAlgElem f * .single y⁻¹ 1).lift_unique e.toAlgHom) i).trace).symm) (@t f h)
  have u := by simpa using (w · · · 1)
  have S {f} h : f = ∑ i, classInner (χ i) f • χ i := funext fun g ↦
    (fun _ _ ↦ by simp_all [classInner, t h, traceAux, Matrix.trace, stdBasis, mul_assoc,
    toMatrix_apply, ← mul_sum, Fintype.sum_prod_type, Fintype.sum_sigma,
    ← single_eq_of_single_single]) (u f h) congr($(traceAux_eq ℂ ((Pi.basis fun _ ↦
    stdBasis ..).map e.symm.toLinearEquiv) (basis ..)) (mulLeft ℂ (groupAlgElem f * .single g⁻¹ 1)))
  use fun I _ z k _ H ↦ ?_, by grind [S h, sum_mem, algebraMap_smul, IsChar.mem_virtualChars,
    Subalgebra.smul_mem], fun _ H ↦ ⟨e.symm ((a h)⁻¹ • 1), e.injective (by
    ext1 i; by_cases z : a h i = 0; simpa [ρ, asAlgebraHom, t h, z] using H (.of (ρ i))
    simp [t h, z])⟩
  rw [congr(classInner $(S ‹_›)), classInner] at *
  simp [sum_mul, finMean_sum, mul_assoc, ← classInner.eq_1, RCLike.conj_mul, -finMean] at z k
  specialize S h; norm_cast at k; have ⟨i, _, z⟩ := exists_ne_zero_of_sum_ne_zero z
  have ⟨m, U⟩ := H _ (c i) (by grind) (by simp [*, classInner, field])
  simp +contextual [sum_eq_single i, by simpa using (fun j l p ↦ (k ▸ single_lt_sum l ‹_›
    (mem_univ j) p (by simp)).not_ge (by simp [U] at *; norm_cast; grind) :), U] at S k
  cases k <;> simp_all [classInner, IsIrrChar]; grind
```

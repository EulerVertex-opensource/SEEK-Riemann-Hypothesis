---
type: lemma
title: "Pushforward of Haar measure under two-sided multiplication on adelic columns"
status: draft
source:
  kind: note
depends_on: [lib_module_linear_automorphism_det, lib_module_gln_finite_adeles]
uses_definitions: [grh_a]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "volume_map_mul_mul_adele"
  module: "Lib.Adelic.Adeles.AdelicModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdelicModulus.lean"
  lines: "90-94"
  statement_hash: "bd37fe294b12"
  proof_hash: "95bd1d0c1d9f"
---

## Statement

Let $`E`$ be a number field and let $`I`$ be a finite index set, possibly empty. Write $`U=\{\ast\}`$ and $`R=\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, the [ring attached](../definitions/grh_a.md) to $`E`$, where $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$. Thus the archimedean factor has one copy of $`\mathbb C`$ at every infinite place, including real places. Let $`\mu`$ be the product of the designated additive Haar measure on $`R`$ over the entries of $`\mathrm{Mat}_{I\times U}(R)`$. For $`u\in R^\times`$, write $`\lvert u\rvert_{\mathbb A}`$ for the idèle module, the product of the squared complex norms at the infinite places and the local norms at the finite places. The finite-place product has only finitely many factors different from $`1`$. Then for every $`a\in\mathrm{GL}_I(R)`$ and every $`b\in\mathrm{GL}_U(R)`$, the map $`T(x)=axb`$ satisfies

```math
T_*\mu=\frac{1}{\lvert\det(b)^{|I|}\det(a)\rvert_{\mathbb A}}\,\mu.
```

The determinants are taken in $`R^\times`$. The measure scalar is the positive real reciprocal viewed in the extended nonnegative reals.

## Proof

Since $`U`$ is a singleton, $`b`$ is a $`1\times1`$ matrix whose entry is $`\beta=\det b\in R^\times`$, and $`axb=(\beta a)x`$ for every column $`x`$, as $`R`$ is commutative. The matrix $`c=\beta a`$ lies in $`\mathrm{GL}_I(R)`$ and $`\det c=\beta^{|I|}\det a=\det(b)^{|I|}\det(a)`$. So it suffices to show that $`x\mapsto cx`$ pushes $`\mu`$ forward to $`\lvert\det c\rvert_{\mathbb A}^{-1}\mu`$ for every $`c\in\mathrm{GL}_I(R)`$.

The designated measure on $`R=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ is the product of Lebesgue measure on each copy of $`\mathbb C`$ and an additive Haar measure on $`\mathbb A_{E,f}`$. Hence, after regrouping coordinates, $`\mathrm{Mat}_{I\times U}(R)=\prod_{w\in V_E^\infty}\mathbb C^I\times\mathbb A_{E,f}^I`$ and $`\mu`$ is the product of Lebesgue measure $`\lambda_w`$ on each $`\mathbb C^I`$ and an additive Haar measure $`\nu`$ on $`\mathbb A_{E,f}^I`$. Multiplication by $`c=((c_w)_w,c_f)`$ acts factorwise, by $`c_w\in\mathrm{GL}_I(\mathbb C)`$ and by $`c_f\in\mathrm{GL}_I(\mathbb A_{E,f})`$, so the pushforward of $`\mu`$ is the product of the pushforwards of the factors.

At an infinite place, [the module of a linear automorphism](../library/weil_basic_number_theory/assets/lib_module_linear_automorphism_det.md) with $`K=\mathbb C`$, where $`\mathrm{mod}_{\mathbb C}(z)=|z|^2`$, gives $`\lambda_w(c_wX)=|\det c_w|^2\lambda_w(X)`$, so the pushforward of $`\lambda_w`$ is $`|\det c_w|^{-2}\lambda_w`$. The squared complex modulus is exactly the archimedean factor of the idèle module. On the finite part, [the pushforward under a finite adelic matrix](../library/weil_basic_number_theory/assets/lib_module_gln_finite_adeles.md) gives $`\lvert\det c_f\rvert_{\mathbb A_f}^{-1}\nu`$. Since $`\det c=((\det c_w)_w,\det c_f)`$, the product of the factors is
```math
\Bigl(\prod_{w\in V_E^\infty}|\det c_w|^2\cdot\lvert\det c_f\rvert_{\mathbb A_f}\Bigr)^{-1}=\lvert\det c\rvert_{\mathbb A}^{-1}.
```
When $`I`$ is empty both sides are the unit mass on the single point and $`\det c=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdelicModulus.lean#L90-L94)

```lean
/-- For a in GL_n(𝔸) and b in GL_1(𝔸), the map x ↦ axb on n×1 adelic matrices pushes the
standard measure forward to |det(b)^n det a|⁻¹ times itself, with |·| the module of an
idele. -/
lemma volume_map_mul_mul_adele (b : GL Unit (𝔸 E)) : volume.map (α := Matrix n Unit (𝔸 E))
  (a.1 * · * b.1) = ENNReal.ofReal (ideleAbs (b.det ^ Fintype.card n * a.det))⁻¹ • volume :=
  map_haar_eq_smul_of_semiconj _ (.mk ⟨.mk _ (· <| Prod.swap ⟨·, ·⟩), vec_add⟩) (.symm <|
  kronecker_mulVec_vec _ · _) ((volume_map_mulVec_adele (kroneckerGL ..)).trans
  (by simp [ideleAbs]; erw [det_kronecker']; simp))
```

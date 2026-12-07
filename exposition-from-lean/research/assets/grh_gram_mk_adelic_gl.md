---
type: lemma
title: "Assembling archimedean and finite adelic Gram identities"
status: draft
source:
  kind: note
depends_on: [grh_map_conj_transpose_mul_mul]
uses_definitions: [grh_cm_type_2, grh_eval_inf, grh_mk_adelic_gl, grh_std_form_2, grh_to_adele_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "gram_mkAdelicGL"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "165-168"
---

## Statement

Let $`E`$ be a [CM number field with a CM type](../definitions/grh_cm_type_2.md) $`\Phi`$, let $`n`$ be a finite index set, let $`s \colon n \to \{\pm 1\}`$ be a signature, and let $`J \in M_n(E)`$. Suppose $`a \colon V_E^\infty \to \mathrm{GL}_n(\mathbb{C})`$ and $`b \in \mathrm{GL}_n(\mathbb{A}_{E,f})`$ satisfy

```math
a_w^\dagger \, \Phi_w(J) \, a_w = \mathrm{diag}(s) \quad \text{for every infinite place } w, \qquad b^\dagger J_f b = I_n,
```

where $`J_f`$ is the entrywise image of $`J`$ in $`M_n(\mathbb{A}_{E,f})`$. The dagger denotes conjugate transpose using complex conjugation over $`\mathbb C`$, the involution induced by CM conjugation over $`\mathbb{A}_{E,f}`$, and the product involution over $`\mathbb{A}_E`$. The dagger denotes conjugate transpose using complex conjugation over $`\mathbb C`$, the involution induced by CM conjugation over $`\mathbb{A}_{E,f}`$, and the product involution over $`\mathbb{A}_E`$.

Let $`x \in \mathrm{GL}_n(\mathbb{A}_E)`$ be the [adelic matrix with components](../definitions/grh_mk_adelic_gl.md) $`a_w`$ at infinity and $`b`$ on the finite adeles. Write $`\iota`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) of $`E`$ into $`\mathbb{A}_E`$, applied entrywise to matrices, and $`J_{s,\mathbb A}`$ for the [standard adelic form of signature](../definitions/grh_std_form_2.md) $`s`$. Then
```math
x^\dagger \, \iota(J) \, x = J_{s,\mathbb A}.
```

## Proof

It suffices to check the identity after [evaluation at each infinite place](../definitions/grh_eval_inf.md) and after projection onto $`\mathbb{A}_{E,f}`$, since these maps determine every adelic entry. The adelic involution acts by complex conjugation in each infinite coordinate and by CM conjugation on the finite adeles. At a finite place $`v`$, the conjugate of a finite adele has as its $`v`$-component the image of its $`\bar v`$-component under the induced isomorphism $`E_{\bar v}\to E_v`$, which preserves the valuation rings.

Each projection $`p`$ therefore preserves the involution, so $`p((x^\dagger)_{ij})=p(\overline{x_{ji}})=\overline{p(x_{ji})}`$. Since $`p`$ is a ring homomorphism, [compatibility with conjugate-transpose congruence](grh_map_conj_transpose_mul_mul.md) gives $`p(x^\dagger\,\iota(J)\,x)=p(x)^\dagger\,p(\iota(J))\,p(x)`$. At $`w`$ the images of $`x`$, $`\iota(J)`$ and $`J_{s,\mathbb A}`$ are $`a_w`$, $`\Phi_w(J)`$ and $`\mathrm{diag}(s)`$, respectively. On the finite factor they are $`b`$, $`J_f`$ and $`I_n`$. The two hypotheses give exactly these projected identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L165-L168)

```lean
lemma gram_mkAdelicGL {E : Type*} [Field E] [CMType E]
    {J a b} (ha : ∀ w, (a w).1ᴴ * map J (Φ w) * (a w).1 = signMatrix s)
    (hb : b.1ᴴ * J.map (↑) * b.1 = 1) : (mkAdelicGL (a, b)).1ᴴ * J.map toAdele * (mkAdelicGL (a,
  b)).1 = stdForm E s := by apply matrix_ext_𝔸 <;> simpa [↓Matrix.map_mul]
```

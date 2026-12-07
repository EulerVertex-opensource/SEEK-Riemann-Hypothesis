---
type: definition
title: "The group G = G_∞ × G_f identified with the adelic unitary group of the standard form"
status: draft
depends_on: [grh_std_form_2, grh_mk_adelic_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.toUnitary"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "218-223"
  statement_hash: "5ef5fccd04c0"
  proof_hash: "630227535c1d"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`s : n \to \{\pm1\}`$ a sign vector. Write $`\mathbb A_E = \bigl(\prod_{v\in V_E^\infty} \mathbb C\bigr) \times \mathbb A_{E,f}`$, the adele ring of a totally complex $`E`$. For a commutative ring $`R`$ with involution and a matrix $`J`$ over $`R`$, let $`U(J) = \{g \in \mathrm{GL}_n(R) : g^{\mathrm H} J g = J\}`$, where $`g^{\mathrm H}`$ is the conjugate transpose.

**Objects.** $`G_\infty = \prod_{v \mid \infty} U(\mathrm{diag} s)`$ is a product of complex unitary groups with Gram matrix $`\mathrm{diag}(s)`$ inside $`\mathrm{GL}_n(\mathbb C)`$. $`G_f = U(1) = \{g \in \mathrm{GL}_n(\mathbb A_{E,f}) : g^{\mathrm H} g = 1\}`$, where the involution on $`\mathbb A_{E,f}`$ is induced from the complex conjugation of the CM field $`E`$. $`G = G_\infty \times G_f`$. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A} \in M_n(\mathbb A_E)`$ is the diagonal matrix whose $`i`$-th entry is the adele that is $`s_i`$ at every infinite place and $`1`$ at the finite part.

**Definition.** We write $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$ for the group isomorphism given as follows.
- Forward map: $`(g_\infty, g_f) \mapsto ((g_\infty(v))_v, g_f)`$, the [element](grh_mk_adelic_gl.md) of $`\mathrm{GL}_n(\mathbb A_E)`$ with these components, whose $`(i,j)`$ entry is $`\bigl((g_\infty(v)_{ij})_v, (g_f)_{ij}\bigr)`$. It lies in $`U(J_{s,\mathbb A})`$ because, by extensionality for adelic matrices, the identity $`g^{\mathrm H} J_{s,\mathbb A}\, g = J_{s,\mathbb A}`$ reduces to each infinite place $`v`$, where it reads $`g_\infty(v)^{\mathrm H} \mathrm{diag}(s)\, g_\infty(v) = \mathrm{diag}(s)`$, and to the finite part, where it reads $`g_f^{\mathrm H} g_f = 1`$.
- Inverse map: $`g \mapsto \bigl((g_v)_{v\mid\infty},\ \mathrm{pr}_f(g)\bigr)`$, obtained by entrywise application of the ring homomorphisms $`a\mapsto a_v`$ and $`\mathrm{pr}_f`$, where $`a \mapsto a_v`$, $`\mathbb A_E \to \mathbb C`$, is the $`v`$-th infinite coordinate and $`\mathrm{pr}_f : \mathbb A_E \to \mathbb A_{E,f}`$ is the finite projection. The map $`a\mapsto a_v`$ sends $`J_{s,\mathbb A}`$ to $`\mathrm{diag}(s)`$, and $`\mathrm{pr}_f`$ sends $`J_{s,\mathbb A}`$ to $`1`$. Both ring homomorphisms are required to commute with the involution, which holds by direct computation.
- Multiplicativity: the forward map is multiplicative because two elements of $`U(J_{s,\mathbb A})`$ with the same underlying matrix are equal and the assembly $`(a,b)\mapsto((a_w)_w,b)`$ is a monoid homomorphism.
- The two inverse laws, that the forward and inverse maps are mutually inverse, are also part of the definition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L218-L223)

```lean
/-- The isomorphism from G = G_∞ × G_f to the unitary group over the adeles of the standard form
`stdForm`. -/
def G.toUnitary : G E s ≃* U (stdForm E s) where
  toFun g := ⟨mkAdelicGL (_, g.2), by apply matrix_ext_𝔸 <;> simp [stdForm,
          ↓Matrix.map_mul, -mul_one, -Matrix.mul_one]; exacts [(g.1 · |>.2), g.2.2]⟩
  invFun g := by refine (fun w ↦ U.map (evalInf w) ?_ ?_ g, U.map (.snd ..) ?_ ?_ g) <;>
    simp [stdForm, signMatrix]
  map_mul' _ _ := Subtype.ext (.symm (map_mul ..).symm)
```

---
type: definition
title: "Continuous characters of the norm-one adeles trivial on diagonal field elements"
status: draft
depends_on: [grh_chars_trivial_on_rat, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar"
  module: "Lib.ClassField.HeckeCharacter.CharacterDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterDefs.lean"
  lines: "27-27"
  statement_hash: "a2e2688544e4"
  proof_hash: "f48052331959"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a complex embedding $`\Phi_w:E\to\mathbb C`$ inducing each infinite place $`w`$ of $`E`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places and $`\mathbb A_{E,f}`$ is the ring of finite adeles. The [diagonal map](grh_to_adele_2.md) $`\iota:E\to\mathbb A_E`$ sends $`a`$ to $`((\Phi_w(a))_{w\mid\infty},a)`$, with $`a`$ embedded diagonally in $`\mathbb A_{E,f}`$.

Let $`c`$ be the CM involution of $`E`$. At each infinite place $`v`$, set $`(u^*)_v=\overline{u_v}`$. At each finite place $`w`$, write $`c(w)`$ for the conjugate place and $`c_w:E_{c(w)}\to E_w`$ for the isomorphism of completions induced by $`c`$. Then $`(u^*)_w=c_w(u_{c(w)})`$. Each $`c_w`$ carries the local ring of integers onto the one at $`w`$, so this formula preserves the restricted product. The norm-one adelic group is $`U(1)(\mathbb A_E)=\{u\in\mathbb A_E:u^*u=uu^*=1\}`$. We write $`\widehat{[U(1)]}`$ for the group of continuous characters of $`U(1)(\mathbb A_E)`$ trivial on diagonal field elements: an element of $`\widehat{[U(1)]}`$ is a continuous multiplicative monoid homomorphism $`\chi:U(1)(\mathbb A_E)\to S^1`$, with $`S^1`$ the multiplicative unit circle, satisfying the condition

```math
\forall u\in U(1)(\mathbb A_E),\qquad u\in \iota(E)\ \Longrightarrow\ \chi(u)=1,
```

where $`u`$ is viewed as an element of $`\mathbb A_E`$. Thus $`\chi`$ preserves the identity and multiplication, and the group operation on these characters is pointwise multiplication.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/CharacterDefs.lean#L27-L27)

```lean
/-- The group of continuous circle-valued characters of U(1)(𝔸), the norm-one adeles of the CM
field E, trivial on elements coming from E. -/
abbrev AutChar := ↥(charsTrivialOnRat E (unitary _) Subtype.val)
```

---
type: definition
title: "Diagonal Hermitian space with a prescribed sign pattern and an adelic point"
status: draft
depends_on: [grh_space_2, grh_norm_neg_one_idele, grh_to_adele_2, grh_norm_neg_one, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "signedSpace"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "203-204"
  statement_hash: "d30d15722c19"
  proof_hash: "91d5d5112052"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen complex embedding $`\Phi_w`$ inducing $`w`$. Assume $`E`$ is stably unramified in the sense that it contains a primitive $`5040`$th root of unity. Let $`n`$ be a finite index set, possibly empty, and let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$.

Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles. The [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ uses $`\Phi_w`$ at each infinite place and the canonical finite-adele embedding on the finite factor. Let $`\varepsilon`$ be the fixed [unit of norm](grh_norm_neg_one.md) $`-1`$ in the subring of finite adeles integral at every finite place. It satisfies $`\bar\varepsilon\varepsilon=-1`$ for the involution induced by CM conjugation, and its inverse is $`-\bar\varepsilon`$. The [chosen idele](grh_norm_neg_one_idele.md) is $`\varepsilon_{\mathbb A}=((1)_w,\varepsilon)\in\mathbb A_E^\times`$.

The signed diagonal space, denoted $`I_s`$, is the [Hermitian space with an adelic point](grh_space_2.md) of signs $`s`$ whose matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and adelic point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ are given by

```math
J=\mathrm{diag}_{i\in n}(s(i)),\qquad
x=\mathrm{diag}_{i\in n}(a_i),\qquad
a_i=\begin{cases}
1 & \text{if }s(i)=1,\\
\varepsilon_{\mathbb A} & \text{if }s(i)=-1.
\end{cases}
```

The entries of $`J`$ use the images of the integer units in $`E`$. The diagonal entries of $`x`$ are adelic units. The Gram condition holds:

```math
x^*\,\iota(J)\,x=J_{s,\mathbb A},
```

where $`x^*`$ is the conjugate transpose of the underlying matrix, $`\iota`$ is applied entrywise to $`J`$, and the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is the diagonal adelic matrix with entries $`((s(i))_w,1)`$, using the sign $`s(i)`$ in every infinite component and $`1`$ in the finite-adele component.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L203-L204)

```lean
/-- For stably unramified E, the space I_{p,q} with matrix diag(s); its point is diagonal, with
entry 1 where s_i = 1 and `normNegOneIdele` where s_i = −1. -/
def signedSpace s : Space E n s := ⟨diagonal (s ·), diagGL fun i ↦
  ite (s i = 1) 1 (normNegOneIdele E), by simp_all [apply_ite, ite_apply, normNegOneIdele]⟩
```

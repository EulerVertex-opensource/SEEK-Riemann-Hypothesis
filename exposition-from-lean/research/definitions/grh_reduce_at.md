---
type: definition
title: "Reduction modulo a finite place on the integral unitary subgroup $K_0$"
status: draft
depends_on: [grh_reduce_at_2, grh_kf]
uses_definitions: [grh_kf_map, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Kf.reduceAt"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "185-185"
  statement_hash: "55f61b08da28"
  proof_hash: "7d89c6db64f5"
---

## Statement

**Description.** For a finite place $`w`$ of $`E`$, entrywise reduction modulo $`w`$ is the group homomorphism that reduces each matrix entry of an element of $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ modulo $`w`$, landing in $`\mathrm{GL}_n`$ of the residue field at $`w`$.

**Scope and conventions.** Let $`E`$ be a CM number field and let $`n`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. Its subring $`\widehat{\mathcal O}_E`$ of integral finite adeles consists of the $`x`$ with $`|x_v|_v\le 1`$ for every finite place $`v`$, where $`|\cdot|_v`$ is the nonarchimedean absolute value at $`v`$. Let $`k_w`$ be the residue field of the local ring of integers at $`w`$. The unitary group $`G_f=U(1)\subset\mathrm{GL}_n(\mathbb A_{E,f})`$ consists of the matrices $`g`$ with $`g^*g=I_n`$, where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation on $`E`$ and $`I_n`$ is the identity matrix. The [integral subgroup](grh_kf.md) $`K_0`$ consists of the elements of $`G_f`$ that lie in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$.

**Definition.** Let

```math
\rho_w\colon\widehat{\mathcal O}_E\to k_w
```

be the [ring homomorphism for reduction modulo](grh_reduce_at_2.md) $`w`$. It takes the component $`x_w`$, which lies in the local ring of integers because $`|x_w|_w\le 1`$, and sends it to its residue class. Then

```math
\mathrm{red}_w := \mathrm{GL}_n(\rho_w)\big|_{K_0}
\colon K_0\longrightarrow\mathrm{GL}_n(k_w)
```

defines a group homomorphism. Here $`\mathrm{GL}_n(f)\big|_{K_0}`$ is the inclusion $`K_0\hookrightarrow\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ followed by [applying](grh_kf_map.md) $`f`$ to every matrix entry. Thus, for $`k\in K_0`$,

```math
\mathrm{red}_w(k)_{ij}=\rho_w(k_{ij})\quad\text{for all }i,j\in n.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L185-L185)

```lean
def Kf.reduceAt := map n (_root_.reduceAt w)
```

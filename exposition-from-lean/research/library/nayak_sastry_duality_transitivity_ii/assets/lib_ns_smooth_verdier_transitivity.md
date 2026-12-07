---
type: theorem
title: "Smooth Verdier transitivity has the relative-forms-first normalization"
status: draft
source:
  kind: paper
  paper_id: nayak_sastry_duality_transitivity_ii
  location: "Theorem 7.2.4 with (7.2.1)–(7.2.3), §7.2, p. 35; ζ_{g,f} defined in (7.1.1), §7.1, p. 34 (printed page = PDF page) (checked 2026-12-01)"
depends_on: []
uses_definitions: ["lib_ns_ordinary_duality", "lib_ns_verdier_isomorphism", "lib_ns_smooth_composition_map"]
tags: [batch13_source_registration, coherent_duality, primary_source]
---

## Statement

Let $`X\xrightarrow fY\xrightarrow gZ`$ be separated smooth maps of finite type between [ordinary noetherian schemes](../definitions/lib_ns_ordinary_duality.md), of pure relative dimensions $`m,n\ge0`$. For the [specified Verdier maps](../definitions/lib_ns_verdier_isomorphism.md), the [transform](../definitions/lib_ns_smooth_composition_map.md) $`\zeta_{g,f}`$ of the canonical composition map is the isomorphism

```math
\varphi_{g,f}:f^*\omega_g[n]\otimes^{\mathbf L}_{\mathcal O_X}\omega_f[m]\xrightarrow{\sim}\omega_{gf}[m+n]
```

whose map on $`H^{-(m+n)}`$ is locally

```math
f^*(dt_1\wedge\cdots\wedge dt_n)\otimes(ds_1\wedge\cdots\wedge ds_m)
\longmapsto ds_1\wedge\cdots\wedge ds_m\wedge f^*(dt_1\wedge\cdots\wedge dt_n).
```

Here $`t_1,\ldots,t_n`$ and $`s_1,\ldots,s_m`$ are étale relative coordinates for $`g`$ and $`f`$. The local formula is independent of those coordinates. In particular $`m=0`$ is allowed, and that formula then sends $`f^*\beta\otimes1`$ to $`f^*\beta`$ for every local section $`\beta`$ of $`\omega_g`$.

## Source scope

This is the ordinary-scheme specialization of the source's smooth maps in $`G`$. It records the map on shifted complexes through its unique nonzero cohomology sheaf, so no additional shift-permutation convention is imposed. Identifying $`v_f`$ itself for étale $`f`$ with the comparison (2.2.1) requires the length-zero diagonal argument; that additional deduction is not asserted as extra wording of Theorem 7.2.4.

## Proof sketch from the source

The proof on pp.35–38 first treats composable power-series formal schemes, identifying both maps by the residue trace pairing and transitivity. Flat base change gives the completed-section case. In general, base change by the composite and completion along the diagonal reduce to that case; pulling back along the diagonal section recovers the original maps. This imports the source's theorem; none of its subsidiary results is being claimed as independently proved here.

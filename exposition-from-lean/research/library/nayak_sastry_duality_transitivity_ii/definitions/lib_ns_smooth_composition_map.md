---
type: definition
title: "Definition (Verdier transform of the smooth composition map)"
status: draft
source:
  kind: paper
  paper_id: nayak_sastry_duality_transitivity_ii
  location: "§7.1, (7.1.1), p. 34; χ[g,f] introduced in §1.3, pp. 8–9 (printed page = PDF page) (checked 2026-12-01)"
depends_on: ["lib_ns_verdier_isomorphism"]
tags: [batch13_source_registration, coherent_duality, primary_source]
---

## Statement

For composable separated smooth finite-type maps $`X\xrightarrow fY\xrightarrow gZ`$ of ordinary noetherian schemes, with pure relative dimensions $`m,n`$, let

```math
\chi_{[g,f]}:Lf^*g^!\mathcal O_Z\otimes^{\mathbf L}_{\mathcal O_X}f^!\mathcal O_Y\longrightarrow(gf)^!\mathcal O_Z
```

be the source's canonical abstract composition map (designated as [NS1, Definition 7.2.16] in (7.1.1)). Use the [specified Verdier maps](lib_ns_verdier_isomorphism.md). The map $`\zeta_{g,f}`$ is defined by

```math
\zeta_{g,f}=v_{gf}^{-1}\circ\chi_{[g,f]}\circ(f^*v_g\otimes v_f):
f^*\omega_g[n]\otimes^{\mathbf L}_{\mathcal O_X}\omega_f[m]\longrightarrow\omega_{gf}[m+n].
```

The pullback is ordinary on these locally free sheaves because $`f`$ is flat. This definition keeps the order of tensor factors in the source: the $`g`$ factor precedes the $`f`$ factor.

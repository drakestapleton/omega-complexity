# omega-complexity

**P vs NP, VP vs VNP & Proof Complexity Barriers Collider**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite attacking P vs NP and VP vs VNP barriers across Geometric Complexity Theory (GCT) Kronecker coefficients, algebrization, MCSP, TFNP, matrix rigidity, monotone Razborov–Tardos bounds, Smolensky–Williams AC0[p], and IPS boolean bridges.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **P vs NP, VP vs VNP & Proof Complexity Barriers Collider** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 18
- **Live Zenodo Publications:** 18
- **Lean 4 Proof Files (`.lean`):** 13
- **Pure Seeded `OM-2` Source Files (`.om`):** 47
- **Tracked Archive Files:** 245

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `boolean_multiplicative_complexity_exact_cert` | `paper/boolean_multiplicative_complexity_exact_cert.omp` | [10.5281/zenodo.24738083](https://zenodo.org/records/24738083) |
doi=10.5281/zenodo.24738083
url=https://zenodo.org/records/24738083
| `butson_hadamard_bh242_6_nonkronecker` | `paper/butson_hadamard_bh242_6_nonkronecker.omp` | [10.5281/zenodo.24765366](https://zenodo.org/records/24765366) |
doi=10.5281/zenodo.24765366
url=https://zenodo.org/records/24765366
| `butson_hadamard_bh38_10_zero_kronecker` | `paper/butson_hadamard_bh38_10_zero_kronecker.omp` | [10.5281/zenodo.24767082](https://zenodo.org/records/24767082) |
doi=10.5281/zenodo.24767082
url=https://zenodo.org/records/24767082
| `gct_kronecker_spd_collider` | `paper/gct_kronecker_spd_collider.omp` | [10.5281/zenodo.24736839](https://zenodo.org/records/24736839) |
doi=10.5281/zenodo.24736839
url=https://zenodo.org/records/24736839
| `ips_boolean_bridge` | `paper/ips_boolean_bridge.omp` | [10.5281/zenodo.24735731](https://zenodo.org/records/24735731) |
doi=10.5281/zenodo.24735731
url=https://zenodo.org/records/24735731
| `mcsp_witt_ghost_collider` | `paper/mcsp_witt_ghost_collider.omp` | [10.5281/zenodo.24729854](https://zenodo.org/records/24729854) |
doi=10.5281/zenodo.24729854
url=https://zenodo.org/records/24729854
| `monotone_kw_razborov_tardos_collider` | `paper/monotone_kw_razborov_tardos_collider.omp` | [10.5281/zenodo.24737012](https://zenodo.org/records/24737012) |
doi=10.5281/zenodo.24737012
url=https://zenodo.org/records/24737012
| `omega_pnp_debugger` | `paper/omega_pnp_debugger.omp` | [10.5281/zenodo.24730102](https://zenodo.org/records/24730102) |
doi=10.5281/zenodo.24730102
url=https://zenodo.org/records/24730102
| `pnp_quadrillion_cumulant` | `paper/pnp_quadrillion_cumulant.omp` | [10.5281/zenodo.24730351](https://zenodo.org/records/24730351) |
doi=10.5281/zenodo.24730351
url=https://zenodo.org/records/24730351
| `pnp_witt_frontier` | `paper/pnp_witt_frontier.omp` | [10.5281/zenodo.24730361](https://zenodo.org/records/24730361) |
doi=10.5281/zenodo.24730361
url=https://zenodo.org/records/24730361
| `pvsnp_algebrization_mcsp_barriers_collider` | `paper/pvsnp_algebrization_mcsp_barriers_collider.omp` | [10.5281/zenodo.24737234](https://zenodo.org/records/24737234) |
doi=10.5281/zenodo.24737234
url=https://zenodo.org/records/24737234
| `pvsnp_proof_complexity_tfnp_collider` | `paper/pvsnp_proof_complexity_tfnp_collider.omp` | [10.5281/zenodo.24737398](https://zenodo.org/records/24737398) |
doi=10.5281/zenodo.24737398
url=https://zenodo.org/records/24737398
| `smolensky_williams_ac0p` | `paper/smolensky_williams_ac0p.omp` | [10.5281/zenodo.24736763](https://zenodo.org/records/24736763) |
doi=10.5281/zenodo.24736763
url=https://zenodo.org/records/24736763
| `valiant_rigidity_barriers` | `paper/valiant_rigidity_barriers.omp` | [10.5281/zenodo.24736745](https://zenodo.org/records/24736745) |
doi=10.5281/zenodo.24736745
url=https://zenodo.org/records/24736745
| `vpvnp_1pflop_collider` | `paper/vpvnp_1pflop_collider.omp` | [10.5281/zenodo.24733989](https://zenodo.org/records/24733989) |
doi=10.5281/zenodo.24733989
url=https://zenodo.org/records/24733989
| `vpvnp_audit` | `paper/vpvnp_audit.omp` | [10.5281/zenodo.24730374](https://zenodo.org/records/24730374) |
doi=10.5281/zenodo.24730374
url=https://zenodo.org/records/24730374
| `vpvnp_borda_hilbert_frontier` | `paper/vpvnp_borda_hilbert_frontier.omp` | [10.5281/zenodo.24735778](https://zenodo.org/records/24735778) |
doi=10.5281/zenodo.24735778
url=https://zenodo.org/records/24735778
| `vpvnp_frontier_extensions` | `paper/vpvnp_frontier_extensions.omp` | [10.5281/zenodo.24734310](https://zenodo.org/records/24734310) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** [MIT License](LICENSE) for first-party software and bundled docs (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Other items retain their original terms.

# Every Generalized SQG Equation Between Euler and SQG Has Smooth Periodic Solutions That Blow Up in Finite Time

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/RXWQX.NTFLM  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25667160  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25645759

## Abstract

For every 0 < β < 1 we construct smooth periodic initial data of zero mean for which the unforced, inviscid generalized surface quasi-geostrophic equation ∂_t θ + u · ∇θ = 0, u = ∇^⊥(−Δ)^{−1+β/2} θ on 𝕋² develops a singularity in finite time: the smooth solution has a finite maximal time of existence T_*, and ∫_0^{T_*} ‖∇θ(t, ·)‖_{L^∞(𝕋²)} dt = ∞. The initial datum can be taken even, with its strict global maximum at the origin, where all its derivatives of positive order vanish. At β = 0 the equation is the two-dimensional Euler equation in vorticity form, whose smooth periodic solutions exist for all time, so global regularity is lost as soon as β becomes positive. The proof adapts Silvestre's recent construction for the surface quasi-geostrophic equation, the case β = 1: a cascade of ever thinner unstable strips, in which a slowly growing wave on each strip stretches the next one. For β < 1 the truncated velocity operators are no longer bounded uniformly in the truncation radius, the velocity is much larger relative to the width of a strip, and errors are amplified on the long periodic cylinder on which the wave is constructed. We overcome this with estimates on horizontal strips that do not depend on the truncation radius, a continuity argument that confines the flow near the origin, and a slow modulation of the phase of the growing wave. The proof is self-contained.

## Contents

- `paper/generalized_sqg_finite_time_blowup_v2.pdf`: the paper (v2, 61 pages).
- `paper/generalized_sqg_finite_time_blowup_v2.tex`: its LaTeX source.
- `paper/sec1_3.tex, paper/sec4.tex, paper/sec5.tex, paper/sec6_10.tex, paper/sec11_13.tex`: its LaTeX section files.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 03:20:22 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981635** (`2026-12-26 03:55:38 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_generalized-sqg-finite-time-blowup/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 20:03:04 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981731** (`2026-12-26 20:25:50 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->

# Certified observing schedules for separating achromatic timing signals

Alexander M. Tishin — reproducibility package v71 (28 December 2026).

This repository accompanies the study of deterministic observing-schedule guarantees for PSR J1614−2230. It contains code, frozen design matrices, certificates, diagnostic outputs and source provenance, not the manuscript or its private working archive.

## Reproduce

Download `DG_PTA_v71_CODE_DATA_2026-12-28.zip`, extract it and enter `DG_PTA_v71/`. Verify its internal file checksums with `sha256sum -c SHA256SUMS`. Python 3.10+, NumPy and SciPy are required. Run with assertions enabled:

```sh
python -B verify.py
python -B verify_cal.py
python -B verify_spin.py
python -B verify_ng.py
OPENBLAS_NUM_THREADS=1 python -B astro_checks.py
OPENBLAS_NUM_THREADS=1 python -B matched_checks.py
python -B rho_zero.py
python -B empirical_checks.py
python -B calibration_status.py
```

The original mathematical certificates and frozen inputs are unchanged from v70. The v71 calibration diagnostic uses a nominal one-sided asymptotic profile-likelihood endpoint, not a deterministic bound. See `README_v71.txt` inside the archive for details.

## Data attribution

Indian Pulsar Timing Array DR2: [official release](https://github.com/inpta/InPTA.DR2), Rana et al., PASA 42, e108 (2025), doi:10.1017/pasa.2025.10066. NANOGrav 15-year timing data: Agazie et al., ApJL 951, L9 (2023), doi:10.3847/2041-8213/acda9a; [tutorial data](https://github.com/nanograv/15yr_stochastic_analysis). Source commits, hashes and mirror URLs are in the package. Original numerical release data remain subject to their source terms.

Archive SHA-256: `53baaf5326b2a9e845600d58015458dbcac13ed21b6b060063b3da2814d5001f`.

# PEFY AutoGPT Security Remediation Plan

This branch is reserved for a narrow supply-chain remediation of the Classic LiteLLM dependency constraint. Do not merge broad upstream changes here.

Required controls before promotion:

- Block LiteLLM 1.82.7 and 1.82.8.
- Verify the exact locked and installed LiteLLM version.
- Search SBOMs, build caches, images, and CI artifacts for affected versions.
- Preserve the current qualified lockfile unless a controlled regeneration is separately approved.
- Rebuild from a clean environment with provenance and hashes.
- Run PEFY L0-L8 and ΩBENCH security/reliability checks.
- Keep rollback evidence: previous image SHA, lockfile, SBOM, and configuration snapshot.

The intended dependency constraint is >=1.17.9,<1.82.7, matching the smallest known upstream remediation while avoiding unrelated package churn.

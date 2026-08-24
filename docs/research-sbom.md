# SBOM and reproducible-release research

## Sources

1. GitHub Docs, *Using artifact attestations to establish provenance for builds*: https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds

2. GitHub Docs, *Artifact attestations*: https://docs.github.com/en/actions/concepts/security/artifact-attestations

3. CycloneDX Python, *CycloneDX Software Bill of Materials generator for Python*: https://github.com/CycloneDX/cyclonedx-python

4. CycloneDX Python documentation: https://cyclonedx-bom-tool.readthedocs.io/

5. Reproducible Builds, *SOURCE_DATE_EPOCH specification*: https://reproducible-builds.org/specs/source-date-epoch/

## Decision record

Shipwright already produced signed provenance for wheel and sdist artifacts. The next supply-chain gap was the absence of a downloadable component inventory. The selected improvement is a reproducible CycloneDX JSON SBOM generated from the clean consumer virtual environment, signed with `actions/attest-sbom`, and attached to the GitHub Release. The SBOM complements `pip-audit`; it is not itself a vulnerability verdict.

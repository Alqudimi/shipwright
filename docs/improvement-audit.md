# Shipwright Improvement Audit

## Decision

Shipwright remains the strongest flagship project for this account. It adds a release-engineering and maintainer-experience layer that complements, rather than duplicates, the account's existing Python, AI tooling, MCP, web, and security projects.

## Competitive evidence

[OpenSSF Scorecard][1] is the established security-health comparator: its public repository reports 5,652 stars, 707 forks, and 3,104 commits at the time of review, and its official site describes 18 checks across source, build, dependencies, testing, and maintenance. Scorecard intentionally treats its checks as heuristics and does not claim to be a definitive one-size-fits-all report.[1][2]

A narrower alternative, [Repository Release Readiness Checker][3], already validates the existence of a release-readiness use case through a read-only CLI that checks documents, local Markdown links, test presence, CI, gitignore coverage, and conservative secret signatures. The [GitHub repo-audit topic][4] also shows an active cluster of launch-check, agent-readiness, README-claim, and repository-audit projects.

The defensible Shipwright gap is therefore not another generic score. It is an explainable, local-first release contract that connects repository evidence to a maintainer decision and then extends that contract into packaging and consumer trust: policy-as-code, JSON/Markdown/SARIF, reproducible wheel and sdist builds, version integrity, clean-consumer smoke testing, signed build provenance, and a separately attested CycloneDX SBOM.

## Highest-leverage engineering choices

| Area | Decision | Rationale |
|---|---|---|
| Core engine | Keep deterministic and local-first. | No target-code execution, no source upload, no database, and predictable offline behavior. |
| Security | Compose `pip-audit` and `zizmor` in CI instead of reimplementing them. | Dedicated tools have narrower, better-maintained domains; Shipwright records readiness evidence. |
| Release integrity | Keep version guard, reproducible rebuild comparison, provenance, SBOM attestation, and consumer verification. | These gates validate the artifact a user receives, not just the source tree. |
| Output contract | Preserve JSON, Markdown, and SARIF with stable evidence paths. | Supports humans, CI, dashboards, and GitHub Code Scanning without coupling the domain model to a UI. |
| Product surface | Keep the Evidence Ledger viewer and strengthen installation/release documentation. | Makes the project understandable to maintainers and reviewers within minutes. |

## Current hardening status

The published [v0.4.4 release][5] is the first successful completion of the latest SBOM hardening sequence. v0.4.2 was blocked by invalid JSON after normalization; v0.4.3 fixed that and exposed an incorrect attempt to verify the SBOM with the SLSA build-provenance predicate; v0.4.4 separates those predicates and passes Release, CI, Security, SBOM attestation, artifact upload, and consumer verification.

## Remaining bounded opportunities

The next high-value additions are optional SPDX/dependency-manifest checks, a documented independent SBOM verification example, PyPI Trusted Publishing, and a Docker smoke test in a runner that provides a container runtime. None requires changing the local deterministic core or adding a database.

## References

[1]: https://github.com/ossf/scorecard "OpenSSF Scorecard repository"
[2]: https://scorecard.dev/ "OpenSSF Scorecard official site"
[3]: https://github.com/loganpendragonmultiverse/repository-release-readiness-checker/blob/main/README.md "Repository Release Readiness Checker README"
[4]: https://github.com/topics/repo-audit "GitHub repo-audit topic"
[5]: https://github.com/Alqudimi/shipwright/releases/tag/v0.4.4 "Shipwright v0.4.4 release"

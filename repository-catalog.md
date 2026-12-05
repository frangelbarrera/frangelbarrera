# Public Repository Catalog

This catalog indexes the public projects maintained under [frangelbarrera](https://github.com/frangelbarrera). It is intended to help technical reviewers, collaborators, and readers navigate the portfolio while keeping project scope and maturity descriptions precise.

**Catalog version:** 1.0.2  
**Last reviewed:** 2026-12-04  
**Entries:** 21 public projects

## Scope

The catalog includes public repositories owned by the account, excluding the profile index repository itself. It excludes private repositories, temporary pull-request forks, and unrelated upstream mirrors.

The `wstg` repository is the sole fork exception. It is maintained as a Spanish translation of the OWASP Web Security Testing Guide and is linked from the upstream project's translation list. Temporary contribution forks are not portfolio entries.

## Editorial rules

Repository summaries are based on public GitHub metadata, README content, and relevant public project documentation reviewed on **2026-12-04**.

The catalog does not infer production readiness, regulatory compliance, certification, benchmark superiority, complete detection coverage, or security guarantees. Explicit project limitations are retained in each entry's `caveat` field where they materially affect interpretation.

Maturity labels are conservative:

- `not_assessed`: no maturity claim is made.
- `early_stage`: the repository explicitly identifies an early or Alpha stage.
- `research`: the repository is primarily research or academic work.
- `curated`: the repository is an editorial guide, list, or directory.
- `translation`: the repository is a maintained translation.
- `prototype`: the repository is a prototype or reference implementation rather than a validated production deployment.

## Categories

The controlled category vocabulary is defined in the `taxonomy` object of [`repository-catalog.json`](./repository-catalog.json). The portfolio is grouped across curated resources, AI-agent infrastructure, OSINT and threat intelligence, network and infrastructure security, ICS/OT and SCADA security, application and AI security, research, software quality, translations, software prototypes, and cloud security.

## Verification and maintenance

This file and the JSON catalog are a curated snapshot, not a live security assessment. Repository visibility, licenses, dependencies, capabilities, and external services can change. Recheck the upstream project before using any entry for procurement, deployment, compliance, incident response, or safety-critical decisions.

Update each entry's `last_verified` value whenever its public sources are reviewed. Keep summaries narrower than promotional descriptions and preserve meaningful caveats. References to ISO/IEC, IEC, NIST, OWASP, CIS, or other frameworks describe relevant project scope or guidance; they do not imply certification or regulatory compliance.

## Files

- [`repository-catalog.json`](./repository-catalog.json): machine-readable catalog of the 21 public projects.
- [`repository-catalog.schema.json`](./repository-catalog.schema.json): JSON Schema for catalog structure.
- [`repository-catalog.md`](./repository-catalog.md): scope, editorial rules, and maintenance methodology.

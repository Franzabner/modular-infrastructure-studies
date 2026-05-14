# AGENTS.md

This repository is a local-only Phase 2 scaffold for `modular-infrastructure-studies`.

## Scope

Work in this repository must stay public-safe, synthetic, and review-gated. The repository may document modular infrastructure studies, assumptions, diagrams, serviceability notes, simplified calculation notes, and validation methods.

## Boundary Rules

- Do not include production rack topology.
- Do not include real facility layout.
- Do not include production CAD.
- Do not include private dimensions.
- Do not include customer infrastructure.
- Do not include sensitive site data.
- Do not include private thermal measurements.
- Do not include internal company product details.
- Do not include credentials, endpoints, Forgejo internals, or sealed YOSO-YAi LLC source.
- Examples, diagrams, generated outputs, and renders must be synthetic unless explicitly marked as reviewed public material.

## Status Rules

Use only `planned`, `scaffolded`, `published`, `released`, `paused`, `deprecated`, or `private/not-public`.

This local scaffold starts as `scaffolded`. It is not published and not released.

## Validation

Before any commit, publication, profile routing, or proof-stack routing, run `scripts/validate-public-boundary.sh` and complete human boundary review.

# Contributing to ACTSConnect

## Current contribution boundary

The reviewed primary repository has no root `LICENSE` file. Until the owner selects and publishes a licence and contributor terms, do not submit code, documentation, assets or data intended for redistribution. Use issues for review and discussion only.

## Canonical source must be resolved first

The repository currently contains a `frontend/` directory and `acts-connect-backend/`, while `.gitmodules` declares a frontend submodule at a different owner/path. Separate account repositories named `acts-connect-frontend` and `acts-connect-backend` also exist, but their current equivalence with the primary repository copies is not established.

Before inviting implementation contributors:
1. Identify one canonical frontend source and one canonical backend source.
2. Decide whether the standalone repositories are maintained, archived or mirrors.
3. Reconcile submodule metadata, package manifests, build/test instructions and deployment documentation.
4. Document supported runtime versions, local environment setup and reproducible test commands.
5. Establish the API contract and integration environment for frontend/backend changes.

## Security and data handling

ACTSConnect handles profiles, posts, networking and career-related user information. Do not commit real user data, tokens, database exports, email credentials or production configuration. Review authentication, authorization, access control, rate limiting, data deletion and privacy boundaries before accepting changes.

## AI-assisted contributions

Disclose tools/models used, files or sections assisted, human review performed, and tests/validation rerun. Contributors remain accountable for correctness and security. Do not submit unreviewed bulk-generated changes or fabricated evidence.

## Validation gate

The repository had no Actions workflow or release evidence in this review. A reproducible frontend/backend build, integration test, dependency audit and secret scan are required before calling the project contributor-ready. This guide does not grant a licence or accept code contributions.

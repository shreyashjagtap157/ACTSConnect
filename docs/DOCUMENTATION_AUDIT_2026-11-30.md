# ACTSConnect — Documentation Audit — 2026-11-30

Scope: documentation-only audit performed through a connector-based repository scan on 2026-11-30. No build or integration test was executed by this audit. Observations come from the repository's own documentation and commit history as observed on this date. This audit covers the primary ACTSConnect repository and its two standalone sibling snapshots.

## Purpose

ACTSConnect is a social and professional networking application intended to connect current students and alumni of the ACTS organization: student and alumni profiles, posts and community updates, professional networking and referrals, job-opportunity sharing, accommodation information, and real-time or video-related experiences where configured.

## Primary repository state recorded by README (as of 22 October 2026)

- Full-stack source present: frontend/ (React 18, Material UI, Redux Toolkit, Axios, React Router, Formik, Tailwind CSS) and acts-connect-backend/ (Spring Boot 3.3.2, Java 17, Spring Web, Spring Data JPA, MySQL, Spring Security, JWT libraries); additional historical material under ACTS Connect/ and ACTS Connect.zip.
- Source-of-truth discrepancy: .gitmodules declares a frontend submodule (acts-connect-frontend/ActsConnect_Frontend from another GitHub owner) that conflicts with the observed root layout (frontend/ and acts-connect-backend/). The README requires resolving this and documenting one canonical source before releases.
- No recent GitHub Actions runs or releases found; production deployment not independently verified; treat as a development project until build, integration, and security gates pass.
- Known engineering work: longstanding issues on asynchronous operations, backend test coverage, connection pooling, and caching; an open pull request addressing an auto-generated constructor stub.
- Validation priorities recorded: consolidate source layout and correct the stale submodule; add CI for frontend and backend; test registration, authentication, authorization, profiles, posts, and networking end to end; audit JWT/session handling, password storage, input validation, database access; document a reproducible development setup and only advertise verified deployment URLs.

## Sibling repositories

- acts-connect-backend (standalone): Spring Boot 3.3.2 backend snapshot; Java 17, Spring Web/Data JPA, MySQL Connector/J, Spring Security + JWT, H2 for tests; created 2024-08-22, last observed push 30 August 2024; no CI or releases; not verified equivalent to acts-connect-backend/ inside the primary repo.
- acts-connect-frontend (standalone): React 18 snapshot (React Router, Material UI, Redux Toolkit, Axios, Formik, Tailwind); created 2024-08-15, last observed push 15 August 2024; no CI or releases; legacy until compared with the primary repo's frontend/ directory.
- A fourth, empty repository named https---github.com-shreyashjagtap157-ACTSConnect (created 2024-08-22) appears to be an accidental creation from pasting a URL as a repository name; it contains no content.

## Observed activity

- Primary ACTSConnect: docs/status commits on 2026-10-22 (verified repository status and limitations). Latest push observed 2026-10-22. Sibling repos: no commits since 2024.

## Observations and recommended documentation actions

1. The submodule-versus-directory conflict is the primary documentation debt; once one canonical source is chosen, update .gitmodules, all setup instructions in both siblings, and cross-links so every README points at the same tree.
2. Neither sibling README should be cited as authoritative until the comparison with the primary repo's directories recorded in their maintenance priorities is done; both say so explicitly.
3. The empty misnamed repository has no documentation value; consider archiving or deleting it to reduce profile noise (owner action; not done by this audit).
4. CI absence is the main verification gap; the README's validation priorities already enumerate the right order (layout, CI, end-to-end, security audit, reproducible setup).
5. Historical material (ACTS Connect/ directory and zip) is referenced but unexplained; a short provenance note in the README would clarify whether it is a source snapshot or dead material.

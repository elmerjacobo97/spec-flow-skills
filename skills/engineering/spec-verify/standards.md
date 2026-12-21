# Standards Baseline for `/spec-verify`

Used by **Axis 2 (Standards & Smells)** of `/spec-verify`: Fowler smells, file/function size, and a security baseline.

## Precedence rules

1. **Repo standards win:** if the repository has `docs/CODING_STANDARDS.md` (or root `CODING_STANDARDS.md`, `CONTRIBUTING.md`, or explicit coding rules in `CLAUDE.md`/`AGENTS.md`), those override this baseline. For security, a repo `SECURITY.md` or security section in those files also wins.
2. **Smells are judgement calls, never hard violations:** tag smells as `SUGGESTION` (or `WARNING` only when they introduce clear maintenance or bug risk). Hard violations of explicit repo standards are `WARNING` or `CRITICAL` depending on impact. Security findings follow their own severity rules (see Security Baseline).
3. **Skip what tooling already enforces:** never report formatting, unused imports, or lint/type errors that the project's linter, formatter, or typechecker already checks. The same applies to security scanners the repo already runs (gitleaks, `npm audit`/`pip-audit`, Dependabot, CodeQL/Semgrep in CI).

## Fowler Smell Baseline (what it is → how to fix it)

- **Mysterious Name:** identifier hides intent or contradicts `GLOSSARY.md` → rename to match the domain concept.
- **Duplicated Code:** same non-trivial logic repeated across hunks → extract into a shared helper/module once the shape is clear.
- **Feature Envy:** function reaches repeatedly into another module's internals → move the behavior onto the module that owns the data.
- **Data Clumps:** same 3+ parameters travel together across signatures → group into a named type/object.
- **Primitive Obsession:** raw strings/numbers carrying domain rules or invariants → introduce a narrow type or parser at the boundary.
- **Repeated Switches:** same tag/status discriminated in multiple places → centralize behind a single dispatch table or polymorphic seam.
- **Shotgun Surgery:** one small logical change forces edits across many unrelated files → deepen the module so the concern lives in one place.
- **Divergent Change:** one module changes for multiple unrelated reasons → split along responsibility seams.
- **Speculative Generality:** hooks, flags, or abstractions built for a single hypothetical caller → inline/delete until a second real caller exists.
- **Message Chains:** `a.b().c().d()` coupling caller to object graph → expose one direct method on the owning module.
- **Middle Man:** pass-through wrapper that adds no invariants or leverage → delete it and call the underlying module directly.
- **Refused Bequest:** subclass/adapter ignores or throws on part of the interface it implements → narrow the interface or prefer composition.

## Smart File & Function Size Checks

Apply only to production files created or modified by this spec (skip generated files, lockfiles, snapshots, pure data/i18n tables, and long test suites). Repo limits in `docs/CODING_STANDARDS.md` always override these defaults:

- **Large file (> ~400–500 lines):** `SUGGESTION` *only* if it mixes distinct responsibilities.
- **God file (> ~800–1000 lines):** `WARNING` — strong signal of `Divergent Change` and hard for humans/agents to maintain.
- **Long nested function (> ~60–80 lines with deep branching/nesting):** `SUGGESTION` or `WARNING`.
- **Anti-noise rule:** never flag line count blindly. Name the **distinct responsibilities** mixed inside the file/function and the **concrete seam** to split along — if a file is cohesive and splitting would create shallow wrappers, do not flag it.

## Security Baseline (what to look for → how to fix it)

Aligned with the OWASP Top 10:2025 and the OWASP Secure Code Review Cheat Sheet. Review only the code this spec introduced or modified, and only the categories that apply to its stack (skip web-only checks for a CLI, LLM checks when no model is called, etc.).

- **Secrets & sensitive data (A04):** hardcoded credentials, tokens, API keys, or private keys; `.env`/key files added to the diff; secrets, tokens, or PII written to logs, error messages, analytics, or client bundles → move to env/secret manager, add to `.gitignore`, redact before logging. If a real secret was committed, say it must be rotated, not just deleted.
- **Access control (A01):** new endpoint, route, action, job, or admin function without an authorization check; resource fetched by id without verifying the caller owns it (IDOR); role or ownership taken from client input; permissive default instead of default-deny; check done only on the client → enforce server-side, reuse the project's central policy/guard/middleware.
- **Injection & untrusted input (A05):** SQL, shell commands, HTML, paths, or queries built by string concatenation/interpolation; `eval`/`exec`/`innerHTML`/`dangerouslySetInnerHTML`/unsafe deserialization on external data; user paths reaching the filesystem without containment (path traversal); mass assignment (whole request body bound to a model); input validated only on the client → parameterized queries, allowlist validation at the boundary, explicit field allowlists, context-aware output encoding.
- **Server-side requests & uploads (A01):** server fetches a user-supplied URL (SSRF); file uploads without type/size checks or stored under user-controlled names → allowlist hosts/schemes, validate content type and size, generate storage names.
- **Authentication & sessions (A07):** new login, reset, token, or OTP flow without rate limiting or lockout; tokens without expiry; session not rotated on login or privilege change; password hashing with anything other than a slow adaptive algorithm (bcrypt/argon2/scrypt) → reuse the framework's auth primitives instead of hand-rolled ones.
- **Crypto & randomness (A04):** weak algorithms (MD5/SHA-1 for security, ECB, custom crypto); `Math.random`/non-CSPRNG for tokens, ids, or codes; disabled TLS/certificate verification → use the platform's CSPRNG and vetted libraries.
- **Failing open & error handling (A10, A09):** a `catch`, timeout, or missing config that falls back to *allowing* access or skipping a check; stack traces or internal details returned to the client; security-relevant events (auth failures, permission denials) silently swallowed → fail closed, return generic errors, log server-side without secrets.
- **Misconfiguration (A02):** debug mode, verbose errors, wildcard CORS with credentials, permissive file/IAM/bucket permissions, or disabled security headers introduced by this spec → tighten to the minimum the feature needs.
- **Supply chain & integrity (A03, A08):** new dependency without justification, unpinned or from an unofficial source, or abandoned; install/postinstall scripts or CI steps that fetch and run remote code; unsigned/unverified update or webhook payloads → pin versions, prefer maintained packages, verify signatures.
- **LLM & agent features (OWASP LLM Top 10):** model output passed to `eval`, shell, SQL, or HTML without validation; untrusted content (user input, fetched pages, files) mixed into system prompts; tools or credentials granted to an agent beyond what the feature needs; destructive actions without human confirmation → treat model output as untrusted input, least-privilege tools, human-in-the-loop for irreversible actions.

**Severity for security findings:**

- **CRITICAL** — exploitable as written: committed secret, missing authorization on a reachable path, injection with attacker-controlled input, fail-open on a security check.
- **WARNING** — real risk that depends on context or a second condition: missing rate limiting on auth, weak randomness for tokens, permissive config, unjustified dependency.
- **SUGGESTION** — hardening with no concrete exploit path: defense in depth, stricter headers, narrower permissions.

**Anti-noise rule:** every security finding names the concrete data flow (where the untrusted input enters → where it reaches the sink, with `file:line`). No "consider validating input" without a specific path. If the project's framework already handles it (ORM parameterization, template auto-escaping, auth middleware applied globally), do not flag it.

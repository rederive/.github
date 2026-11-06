# Security Policy

rederive makes verification tooling. A bug that lets it say "verified" about something it did not verify is the worst bug it can have, so we want to hear about security problems privately and first.

## How to report

Do not open a public issue or pull request for a security problem, and please hold public disclosure until a fix is out.

- Preferred: open a private advisory from the affected repository's **Security** tab ("Report a vulnerability").
- Email: **security@rederive.ai**. Put the repository name in the subject line.

We will acknowledge your report within 3 business days, agree a disclosure timeline with you, keep you posted while the fix is in progress, and credit you in the advisory unless you ask to stay anonymous.

## What we consider a vulnerability

Anything that lets code or a claim pass as verified when it is not, or lets a verification step reach more than it should. Examples:

- `rdv check` or `sir-factory` reporting a unit VERIFIED when the implementation does not satisfy its contract or oracle, including any way to make the verifier grade its own work or to let a blind re-emitter read the original source.
- A published `@rederive/*` bundle that runs anything at install time. Zero install hooks is a structural guarantee, not a convention.
- `dep-guard` staying green on a dependency add it should have blocked, or being steered by content from the pull request it is gating.
- `sir-review` treating text from a pull request as an instruction, writing outside the PR it was invoked on, or exposing the token it runs with.
- The VS Code extension or `rdv lsp` executing code from a file it was only asked to analyze.
- Injection into generated code, oracles, or SIR text from inputs a contributor controls.

In scope: every repository in this organization, the npm packages `rederive`, `sir-factory` and `@rederive/*`, the `rederive/sir-review` GitHub Action, the `rederive.sir-lang` VS Code extension, and rederive.ai.

Out of scope: vulnerabilities in third-party dependencies (report those upstream; a heads-up to us is welcome), findings that require an already compromised machine or maintainer account, and social engineering.

## Coordinated disclosure

We ask for a reasonable window to fix and release before anything is published. 90 days is our default, and we will go faster whenever we can. If the weakness also affects an upstream or downstream project, we will help coordinate disclosure with them.

## Supported versions

Security fixes land on the latest released line of each package. The advisory will say which releases a fix covers.

---

This policy is the organization default. It applies to every rederive repository that does not carry its own `SECURITY.md`.

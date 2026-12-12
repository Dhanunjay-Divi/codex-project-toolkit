---
name: project-starter
description: Route a new project or material feature through the smallest relevant set of existing Codex guidance, optional tools, acceptance checks, and rollback steps.
---

# Project Starter

Use this at project kickoff or before a material feature. Start with the repository's instructions, current stack, and the owner's request. Check the repository's test commands and available connectors before evaluating another tool.

## Make the route explicit

Write a compact decision record before implementation:

1. The user journey or operational outcome, the acceptance scenarios, and the local/test evidence that will prove them.
2. The selected route and why existing tooling is insufficient or sufficient.
3. The precise versioned source being consulted, if any; use the catalog links rather than an unpinned branch or `@latest`.
4. The current baseline for existing projects. Record the revision and run the relevant checks before changing behavior. Use the same fixture and assertions to compare the candidate, including existing clients and data when they are in scope.
5. The rollback boundary: the commit, migration reversal, feature flag, or deployment procedure that returns to the previous state. If nothing is installed or activated, say that the rollback is no-op.

Use the smallest applicable route:

| Need | First choice | Evidence |
| --- | --- | --- |
| Product requirements or a material change | Convert the request into acceptance scenarios; use GitHub Spec Kit as a method only if its structure helps. | Scenarios map to focused tests or manual checks. |
| Web UI | Use installed UI/UX Pro Max and Vercel React guidance; use the pinned frontend-design reference for visual direction when needed. | Desktop/mobile, keyboard, loading/error/empty-state review. |
| Local browser behavior | Use the browser app selected by the user, or Playwright against local fixtures. | Saved test output, screenshots, or repeatable assertions; never a real customer session. |
| Repository, issue, PR, or CI state | Use the already connected native GitHub integration first. | Confirm the account/repository in scope and report the observed state. |
| Dependency/API documentation | Use version-specific official documentation; use Context7 only when it is already active. | The selected project version and the source consulted. |
| UI components | Evaluate selected shadcn/ui primitives against the existing stack and keyboard behavior. | Component-level visual and interaction checks. |
| Authentication or data backend | Compare Better Auth, PocketBase, and Supabase only for a concrete architecture decision. Make identity ownership and authorization enforcement explicit. | Test/dev configuration and authorization checks; no credentials or production attachment. |
| Self-hosting | Consider Coolify only after the environment, persistence, TLS, backups, and rollback owner are defined. | A non-production deployment plan and recovery check. |
| Phased service migration | Use the repository's existing contract fixtures and deployment tools. Keep the current service and data compatible while the new path is opt-in. | Baseline and candidate results, migration replay, and evidence that the old routing or binary can still be restored. |
| Security or requirements review | Use Trail of Bits references strictly for defensive review and spec-to-code traceability. | Evidence-backed findings and regression checks; no exploit development or offensive automation. |
| Reusable guidance | Use the locally bundled skill-creator to revise a skill, then run its validator. | Validator output and a narrow regression test. |

Read [the reviewed catalog](references/tool-catalog.md) before choosing an external reference or connector. It records pins and activation limits. Existing project instructions, installation state, and official documentation remain authoritative.

## Boundaries

- Reuse existing native GitHub access; do not add a GitHub MCP server to active configuration.
- Do not globally install a catalog project, run an upstream installer or untrusted script, attach production, use credentials, or copy account data.
- Keep browser work to local/test fixtures and a user-selected browser app or isolated Playwright session.
- Treat every catalog item as optional. Confirm a connector is available with a harmless in-scope read before relying on it.
- Do not claim a tool ran, a deployment worked, or a rollback exists without the corresponding evidence.

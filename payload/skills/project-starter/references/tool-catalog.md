# Project starter tool catalog

These are reviewed source references, not installation instructions. Every link is fixed to a reviewed revision where the source is a repository. Prefer existing native Codex, UI/UX Pro Max, Vercel, and GitHub capabilities; choose an optional entry only for the route in `../SKILL.md`.

## Guidance and review

| Candidate | Reviewed source | Use only when | Guardrail |
| --- | --- | --- | --- |
| Superpowers | [verification-before-completion](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/verification-before-completion/SKILL.md) | Connecting a completion claim to concrete test evidence. | Inspect the command output and exit status yourself. |
| Anthropic frontend-design | [frontend-design](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/SKILL.md) | A UI needs a deliberate visual direction. | Use alongside installed UI/UX Pro Max; review at realistic sizes. |
| Vercel React Best Practices | [react-best-practices](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/react-best-practices/SKILL.md) | Reviewing React data flow, server actions, and client state. | Prefer the existing Vercel guidance when available. |
| Trail of Bits skills | [audit context](https://github.com/trailofbits/skills/blob/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/audit-context-building/skills/audit-context-building/SKILL.md) and [spec compliance](https://github.com/trailofbits/skills/blob/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/spec-to-code-compliance/skills/spec-to-code-compliance/SKILL.md) | Defensive review or requirements traceability. | Defensive review only; no exploit development or offensive automation. |
| OpenAI skill-creator | [skill-creator](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.system/skill-creator/SKILL.md) | Updating reusable local guidance. | Prefer the bundled skill and its validator. |

## Project building blocks

| Candidate | Reviewed source | Use only when | Guardrail |
| --- | --- | --- | --- |
| GitHub Spec Kit | [8a16f2e](https://github.com/github/spec-kit/tree/8a16f2ee1b67b61d4c1ac5a608751659beca2204) | Acceptance scenarios need more structure. | Do not install its CLI or generate files without project authorization. |
| shadcn/ui | [c666d3c](https://github.com/shadcn-ui/ui/tree/c666d3cf934de461faf5ebfb24717cf06ab3bbd5) | A selected component primitive fits the current UI stack. | Validate variants, keyboard behavior, and visual tokens. |
| Coolify | [c93657b](https://github.com/coollabsio/coolify/tree/c93657b4d7724200caf267374a5b3f4ae2c9e9ae) | Planning a defined self-hosted environment. | No production attachment; document persistence, backups, TLS, and rollback first. |
| PocketBase | [7f2773e](https://github.com/pocketbase/pocketbase/tree/7f2773ec234b62d0b80ca47c508397cb3d0da3ea) | Evaluating an embedded backend. | Use official docs and review access rules/upgrades. |
| Better Auth | [32a1bb3](https://github.com/better-auth/better-auth/tree/32a1bb3c7389c64dbdf6bbd9036565d168ba04f7) | A TypeScript auth decision is in scope. | Keep sessions, adapters, and production configuration out of the toolkit. |

PocketBase, Better Auth, and Supabase can overlap around identity. Choose one authoritative identity path and specify where customer/admin authorization is enforced before combining them.

## Optional connectors and browser checks

| Candidate | Reviewed source | Use only when | Guardrail |
| --- | --- | --- | --- |
| Context7 | [1d1ee6e](https://github.com/upstash/context7/tree/1d1ee6edbfc4654057a3dfee0bcf35d07d0c45ee) | An already active connector can resolve version-specific docs. | Otherwise use official documentation; do not change MCP configuration. |
| Chrome DevTools MCP | [eed66ae](https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/eed66ae3859a5f93dfa2d150001358482dbd7c62) | Debugging local/test console, network, screenshot, or performance signals. | Use a test browser profile and inspect the requested signal. |
| Playwright MCP | [d4f1668](https://github.com/microsoft/playwright-mcp/tree/d4f1668e7c0b9cd25621548e512f64a5a56ff6d1) | Exploring a local/test build; use the repository suite for repeatable assertions. | Use isolated local fixtures, not production or customer accounts. |
| GitHub MCP | [0f01201](https://github.com/github/github-mcp-server/tree/0f01201313c2858dd127010aa04262747054463c) | The native GitHub connector is unavailable for a concrete in-scope read. | Prefer the already installed connector; do not add active MCP config. |
| Supabase MCP | [fbb8664](https://github.com/supabase-community/supabase-mcp/tree/fbb866474a8a513b2379399d50b0d3379cbefef6) | A selected development project needs a scoped read. | No production attachment; start read-only and use the project's migrations. |

## Activation and rollback policy

No global installation. No `@latest`. No credentials. No production attachment. No untrusted upstream scripts. No tool addition to active MCP configuration.

Before an optional item changes a project, record: the source revision, why the existing setup is insufficient, acceptance evidence, the owner of the target environment, and a rollback path. If a connector is present, verify it with a harmless operation in the selected scope; presence in a catalog or app inventory does not prove access or success.

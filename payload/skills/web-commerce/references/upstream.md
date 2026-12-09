# Web commerce upstream references

These source revisions are review references. The toolkit installer copies the `web-commerce` skill and this catalog. Manage any connector, CLI, or service separately when the project needs it. Confirm the current project's package versions before looking up APIs, and check the upstream setup instructions for any connector you intend to enable.

## Skills

| Upstream source | When to use it |
| --- | --- |
| [Superpowers verification before completion](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/verification-before-completion/SKILL.md) | Run the checks that support each completion claim, then inspect their output and exit status. |
| [Anthropic frontend-design](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/SKILL.md) | Establish a visual direction from the product and brief, then review the implemented screens at realistic sizes. |
| [Vercel React Best Practices](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/react-best-practices/SKILL.md) | Review data-fetching waterfalls, bundle boundaries, server-action authentication, and derived client state. Use the corresponding Vercel plugin skill when available. |
| [Trail of Bits audit context building](https://github.com/trailofbits/skills/blob/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/audit-context-building/skills/audit-context-building/SKILL.md) and [spec-to-code compliance](https://github.com/trailofbits/skills/blob/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/spec-to-code-compliance/skills/spec-to-code-compliance/SKILL.md) | Map what handles login, prices, payment callbacks, and data ownership. Compare the implementation to explicit requirements and tie findings to specific code and evidence. |
| [OpenAI skill-creator](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.system/skill-creator/SKILL.md) | Create or revise reusable guidance. Prefer the locally bundled version and use its validator. |

## Project repositories

| Upstream source | When to use it |
| --- | --- |
| [GitHub Spec Kit](https://github.com/github/spec-kit/tree/8a16f2ee1b67b61d4c1ac5a608751659beca2204) | Carry requirements through design, acceptance scenarios, implementation, and verification. Use its [existing-project guide](https://github.github.io/spec-kit/how-to/existing-projects.html) if adding the CLI or generated files to an established repository. |
| [shadcn/ui](https://github.com/shadcn-ui/ui/tree/c666d3cf934de461faf5ebfb24717cf06ab3bbd5) | Adopt selected [component primitives](https://ui.shadcn.com/docs/components) when they fit the stack. Check their source, variants, and keyboard behavior with the project's visual tokens. |
| [Coolify](https://github.com/coollabsio/coolify/tree/c93657b4d7724200caf267374a5b3f4ae2c9e9ae) | Prepare self-hosting with the [deployment guide](https://coolify.io/docs), then verify health, persistent data, TLS, backups, and rollback in the selected environment. |
| [PocketBase](https://github.com/pocketbase/pocketbase/tree/7f2773ec234b62d0b80ca47c508397cb3d0da3ea) | Use the [official docs](https://pocketbase.io/docs/) when evaluating an embedded backend, access rules, and upgrade operations. Review its current production guidance. |
| [Better Auth](https://github.com/better-auth/better-auth/tree/32a1bb3c7389c64dbdf6bbd9036565d168ba04f7) | Follow the [integration docs](https://better-auth.com/docs) for TypeScript authentication, adapter setup, sessions, and deployment configuration. |

Choose services based on data ownership and deployment needs. PocketBase, Better Auth, and Supabase have overlapping identity features. Make the source of identity explicit and check where customer and admin authorization is enforced before combining services.

## MCP and runtime verification

| Upstream source | Use and availability check |
| --- | --- |
| [Context7 MCP](https://github.com/upstash/context7/tree/1d1ee6edbfc4654057a3dfee0bcf35d07d0c45ee) | Resolve the exact library and query its version-specific docs when the connector is active. Read official docs directly when it is unavailable. [Setup](https://context7.com/docs/resources/all-clients). |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/eed66ae3859a5f93dfa2d150001358482dbd7c62) | Use for console, network, screenshots, and performance debugging. Use a test browser profile and inspect the specific signal to confirm it worked. |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp/tree/d4f1668e7c0b9cd25621548e512f64a5a56ff6d1) | Use an isolated browser session to explore a local or test build. Run the repository's Playwright suite for repeatable assertions when it exists. |
| [GitHub MCP](https://github.com/github/github-mcp-server/tree/0f01201313c2858dd127010aa04262747054463c) | Use the connected GitHub integration or official MCP to read repository, PR, and CI state. Inspect which account and repository the tool can actually access before using it for project work. |
| [Supabase MCP](https://github.com/supabase-community/supabase-mcp/tree/fbb866474a8a513b2379399d50b0d3379cbefef6) | Scope reads to the selected development project. Start in read-only mode and use the project's migration workflow for schema changes. [Setup and access options](https://supabase.com/docs/guides/ai-tools/mcp). |

Check availability in the active session and verify with a harmless operation. Use `codex mcp list` to check CLI configuration and the app's own tool inventory to check connected plugins. A listed server, a successful browser run, and a verified provider integration each establish different things. Keep account configuration and credentials outside the repository.

# Codex project toolkit

A small, reproducible setup for **Codex projects on macOS Apple Silicon**. It uses native Codex agents for work, Ruflo for project decisions, Codebase Memory for optional code navigation, RTK for selective output compression, and focused bundled skills. Company HQ is optional; this setup does not start an HQ server, graph, board, or task scheduler.

For an agent asked to set up this repository, [AGENTS.md](AGENTS.md) is the entrypoint: it checks the existing state, uses only the reviewed installer when needed, and keeps OS permissions and optional alerts explicit. Sharing the repository URL for reference alone does not authorize setup.

## Install once per macOS user

```sh
git clone https://github.com/Dhanunjay-Divi/codex-project-toolkit.git
cd codex-project-toolkit
python3 bootstrap.py check
python3 bootstrap.py install
```

Requires Python 3.11+, Node.js/npm, Git, and macOS `sandbox-exec`. The installer downloads two version-pinned release archives over HTTPS, verifies archive and binary SHA-256 hashes, and runs `npm ci` from the committed lockfile with lifecycle scripts disabled. It never asks for or copies account credentials. Run it for each OS user or machine; switching Codex accounts in the same OS user keeps local tools but each account still needs its own provider sign-ins and plugin connections. Restart Codex or start a new chat after installing; existing MCP processes do not reload configuration mid-chat.

The installer backs up an existing `~/.codex/config.toml` once, preserves unrelated configuration, and replaces only `ruflo` and `codebase_memory` MCP commands. It adds a marked block to global `AGENTS.md` and leaves existing skills and RTK binaries in place. It does not change your approval policy, sandbox setting, provider settings, or project repositories. Installing from this GitHub repository does not create or publish another repository.

## What is shared and what stays separate

| Component | Scope | Use |
| --- | --- | --- |
| Native Codex agents | Current chat/project | Delegate bounded work and review it |
| Ruflo MCP | Separate private state per canonical project path | Task/decision memory only; no execution |
| Codebase Memory MCP | Separate private index per Git worktree root | Code navigation on demand |
| RTK | Separate private database per Git worktree root | Selective compression of noisy shell output |
| Skills and Agency Agents examples | Installed once per OS user | Load relevant guidance on demand; `arena-review` and `owner-alerts` are guidance, not runtimes |
| Provider logins and plugins | Codex account | Connect in Codex; never exported here |

Ruflo receives an explicit `project_root`. Codebase Memory and RTK resolve the current Git worktree root, then keep data outside the source tree. On a fresh project, Codebase Memory will show an empty index until you ask it to index that project. Tools alone do not make every agent use them; global guidance and task instructions tell agents when they help. Agents remain subject to Codex permissions and the project's `AGENTS.md`.

If another tool is already installed, the installer leaves it in place. Check `~/.codex/config.toml` and `~/.local/bin/rtk` if you previously customized these names. The two MCP commands are intentionally replaced with project-scoped launchers. No automatic model calls, repo hooks, global command rewriting, or hidden background agent loops are installed.

## Start projects with a scoped tool route

If you already use the toolkit, add only Project Starter with `python3 bootstrap.py install-starter`. This leaves your current MCP configuration and other skills in place. Open a new chat to discover the skill.

Use the installed [Project Starter](payload/skills/project-starter/SKILL.md) guidance when beginning a project or a material feature. It turns a request into an explicit acceptance and rollback plan, then routes only the work that applies: existing UI/UX Pro Max and Vercel guidance for interfaces, a pinned frontend-design reference for visual direction, local-fixture browser checks through the user-selected browser app or Playwright, and the already connected native GitHub integration for repository state.

For existing projects, start with the current revision and its tests. For a phased migration, run shared client and data fixtures against the baseline and candidate, then rehearse the rollback with disposable data before changing traffic.

The [starter catalog](payload/skills/project-starter/references/tool-catalog.md) is a versioned review index for the candidate skills, repositories, and MCPs. It is not an install list. GitHub Spec Kit, shadcn/ui, Coolify, PocketBase, Better Auth, Context7, Chrome DevTools MCP, Playwright MCP, GitHub MCP, and Supabase MCP remain optional and are activated only for a concrete project need. No catalog entry adds an active MCP configuration, installs globally, attaches production, imports credentials, or runs an upstream script. Trail of Bits guidance is limited to defensive review; it must not be used for exploit development or offensive automation.

For a new project, the installed guidance asks once whether the owner wants actionable blocker/input alerts by iMessage and, if so, which phone number is approved. A refusal leaves alerts off. Any approved destination belongs in private per-project configuration outside Git, not in this toolkit repository or global guidance. The optional external `imsg` CLI is not installed or invoked by `bootstrap.py`; actual sending needs the owner's separate setup, permission and authorization. No background monitoring is created.

## Included references

- [Ruflo](https://github.com/ruvnet/ruflo) is pinned by its npm lockfile; the local MCP facade only exposes an allowlisted memory/task subset.
- [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) v0.10.8 runs behind a bounded-root guard.
- [RTK](https://github.com/rtk-ai/rtk) v0.49.0 is wrapped for project-local state. Codex has no automatic command hook; invoke it intentionally.
- [Agency Agents](https://github.com/msitarzewski/agency-agents) contributes ten selected role references, not a second agent runtime.
- [Arena skill](https://github.com/Jakeschincariol/arena-skill) inspired the original Codex-native `arena-review` guidance. Upstream Claude Code `/arena`, its fixed-size tournament and runtime are not bundled.
- [imsg](https://github.com/openclaw/imsg) is documentation for optional owner-approved Messages.app sends. This toolkit does not bundle or install the CLI, request macOS permissions, or read Messages history.
- UI/UX Pro Max and Ponytail Review are optional, task-specific skills. Pinky, NOOP, Bluey, and other project operating skills remain specific to their own repos and are not bundled here.
- [Web Commerce](payload/skills/web-commerce/SKILL.md) guides storefront implementation and verification. Its [reference catalog](payload/skills/web-commerce/references/upstream.md) records reviewed revisions of design and review skills, project repositories, and optional MCP integrations.
- [Project Starter](payload/skills/project-starter/SKILL.md) selects only the relevant existing guidance or catalog entry at project kickoff and records acceptance evidence plus a rollback boundary.

The source pins and checksums are in [manifest.json](manifest.json); included upstream license files remain in `payload/`. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

# Third-party notices

This repository includes reviewed integration code and snapshots of these projects. Their own license files remain with the copied sources where applicable. Release binaries and npm packages are downloaded at install time rather than committed here.

| Project | Source | Use |
| --- | --- | --- |
| Ruflo | https://github.com/ruvnet/ruflo | Pinned memory dependency; local facade is allowlisted |
| Codebase Memory MCP | https://github.com/DeusData/codebase-memory-mcp | Pinned binary downloaded during install |
| RTK | https://github.com/rtk-ai/rtk | Pinned binary downloaded during install |
| Agency Agents | https://github.com/msitarzewski/agency-agents | MIT-licensed role reference, pinned in manifest |
| UI/UX Pro Max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT-licensed skill, pinned in manifest |
| Ponytail | https://github.com/DietrichGebert/ponytail | MIT-licensed review skill, pinned in manifest |

The bundled `arena-review` and `owner-alerts` skills are original toolkit guidance. [arena-skill](https://github.com/Jakeschincariol/arena-skill) is an inspiration reference only; its Claude Code runtime or files are not copied. [imsg](https://github.com/openclaw/imsg) is an optional upstream documentation reference only; its executable or source is not included or installed.

Do not treat upstream examples as automatic instructions or as reviewed executable dependencies. The bundled installer and local launchers are specific to this toolkit.

The bundled `web-commerce` skill is original toolkit guidance. Its [upstream catalog](payload/skills/web-commerce/references/upstream.md) links to reference materials. The installer copies the catalog as documentation and adds no connector or external runtime for it.

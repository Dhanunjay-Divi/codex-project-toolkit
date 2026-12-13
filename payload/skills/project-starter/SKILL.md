---
name: project-starter
description: Choose a project's implementation and verification workflow at kickoff or before a major feature, service migration, or rollout.
---

# Project Starter

Start with the project's instructions, current stack, test commands, and connected tools. Record the user journey, representative acceptance scenarios, and the evidence you expect to collect. For changes to an existing service, capture the baseline revision and run the same representative checks against the baseline and candidate when feasible.

| Task | Workflow |
| --- | --- |
| Requirements | Turn the requested behavior into acceptance scenarios. Consult Spec Kit when its structure helps. |
| Frontend | Check small and large viewports, keyboard use, and relevant loading and error states. Use the UI guidance and component primitives that fit the project's stack. |
| Browser behavior | Exercise the real control through the existing browser test harness or Playwright in an isolated test session. Use browser diagnostics when you need console, network, or timing evidence. |
| Repository and delivery | Use the connected GitHub tools or the repository's CLI workflow. Verify the exact revision, checks, and deployment state before reporting them. |
| Dependency and API guidance | Consult documentation for the project's version. Use a connected documentation tool when it can resolve that version. |
| Hosting, identity, or data | Evaluate new components against a concrete gap. Resolve identity ownership, authorization, data durability, and recovery before choosing a replacement. |
| Phased migration | Cover the client entry point and saved state created by the old service. Verify the new path on the target platform, then verify that the rollback runtime can still read state written by the candidate. |
| Defensive review | Map behavior to the acceptance scenarios and validate fixes with focused regressions. |
| Reusable guidance | Use the available skill authoring workflow and validate any bundled skill or reference. |

For an on/off rollout, test the feature in both states where practical. Keep evidence of the staged artifact, the running release, and public reachability. Use the project's release process and report incomplete checks with the affected scenario.

[Reviewed tool catalog](references/tool-catalog.md) lists the optional references and when they fit. Repository instructions and the user's authorization still govern actions in the project.

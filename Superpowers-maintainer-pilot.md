# Superpowers maintainer pilot

The [companion pilot](https://github.com/guisam/agent-profiles-superpowers/tree/74caac270c66acfc8c933da85106e15cf7e1f1af/workflow/drift) checks a proposed upstream update against four inactive Claude Code candidates. [The first Actions run](https://github.com/guisam/agent-profiles-superpowers/actions/runs/50524087525) compares Superpowers 7.0.2 with 7.1.0. No candidate is enabled.

## Try it

Use the pilot branch of the companion repository with Git and Node 24. Follow the linked setup to fetch Agent Profiles at commit 2de3c7b and the pinned upstream revision. Run the baseline first, then the incoming comparison. Add `--details` for verified excerpts. The North Stars are local review proposals. Check them against upstream intent before relying on them.

## Upgrading

The private pilot tooling starts at 0.1.0. No npm release, configuration migration or change to the active skill packages is required. Existing Agent Profiles 0.19.4 delivery experiments remain pinned. Use the separate 0.36.0 source checkout for drift review. For another update, change the pinned upstream commit, fetch it and inspect the report before revising any reviewed values.

## Decision

Record human setup time, time to identify affected models and reasons, missed changes, false alerts, baseline maintenance time and repeat use on [issue #138](https://github.com/guisam/Agent-Profiles/issues/138). Automated runtime alone cannot establish maintainer benefit. Cross-client use and hosting demand remain open.

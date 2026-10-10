# PySandboxes documentation

This index is organized around common reader tasks. Start with a working
example, understand the security model and its limits, then select a provider
and verify the scenarios your application needs.

## Get started and configure

- [Quick start and use cases](https://github.com/pprados/pysandboxes/blob/develop/README.md) — run an application in complete mode and follow links to partial mode.
- [Configuration files](configuration) — locate `.py-sandboxes`, compose files with `include`, and configure a module.
- [FAQ](faq) — answers to common usage and troubleshooting questions.
- [Samples](samples) — framework integrations and instructions for running the sample projects.
- [Integrating with the MCP SDK](mcp) — configure a sandbox for an MCP server.
- [Database](database) — use the database-backed data table.

## Understand the security model

- [Weaknesses](weaknesses) — known limits and residual risks of the Python layer.
- [Security assessment of the Python layer](audit-python-security) — attacks, mechanisms, regression tests, and open paths.
- [Security assessment of dynamically evaluated code](audit-eval-security) — the `eval-*` guard's behavior and limits.
- [Dynamically evaluated code](eval) — configuration reference for the `eval-*` rules.
- [Transport unpickle guard](transport-unpickle-guard) — validation of objects received from the sandbox child.
- [Native guard study](audit-native-guard-study) — the native-extension approach considered and the decision made.
- [Related CVEs](related-cves) — published vulnerabilities in adjacent agent frameworks.

## Choose and operate an OS provider

- [Provider comparison](os-providers) — enforcement mechanisms, prerequisites, compatibility, and trade-offs.
- [Landlock](landlock)
- [Bubblewrap (`bwrap`)](bwrap)
- [Firejail](firejail)
- [Unshare](unshare)
- [QEMU](qemu)
- [DNS and network filtering](dns) — DNS resolution and `iptables` behavior.
- [Docker Hub images](docker-hub) — pull and run published provider images.

## Test and evaluate

- [Test coverage map](tests) — test suites, provider matrix, skipped scenarios, and approximate counts.
- [Learning from tests](learning-from-tests) — use full or partial test runs to discover and review sandbox permissions.
- [Alternative sandboxes](alternatives) — comparison with other sandboxes, frameworks, and hosted services.
- [Use cases](use-cases) — threat scenarios and suitable isolation levels.

## Maintain and explore the project

- [Implementation](implementation) — framework architecture and execution flow.
- [Coding-agent skills and plugin](coding-agents) — learn and review rules from tests with a human approval gate.
- [Roadmap](roadmap) — planned work and project direction.
- [Releasing](release) — release and publication process for maintainers.
- [Confining Python by observation](https://github.com/pprados/pysandboxes/blob/develop/research/confining-python-by-observation.md) — research background for the policy-learning approach.

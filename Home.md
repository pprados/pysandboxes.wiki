# PySandboxes documentation

PySandboxes runs Python under a deny-by-default policy stored in `.py-sandboxes`. On Linux, an OS provider can add a kernel boundary. Choose a reading path below.

## Reading paths

**Overview (5 minutes)**

1. [README](https://github.com/pprados/pysandboxes/blob/develop/README.md): the demo, the quick start, the limits at a glance.
2. [Use cases](use-cases): which scenario, which protection level.

**Try it (30 minutes)**

1. Run the [quick demo](https://github.com/pprados/pysandboxes/blob/develop/samples/quick-demo/README.md): learn a policy, then see it refuse an attack.
2. [Usage](usage): complete mode or partial mode.
3. [Configuration files](configuration): read and lock a `.py-sandboxes`.
4. [Provider comparison](os-providers): choose the OS layer.
5. [Alternatives](alternatives): how it compares with containers, microVMs and hosted services.

**Security review**

1. [Security model](security-model): the layers and the filters.
2. [Weaknesses](weaknesses): known limits and residual risks.
3. [Python-layer assessment](audit-python-security) and [`eval-*` assessment](audit-eval-security): attack by attack.
4. [Test coverage map](tests): what is exercised, and what is not.
5. [SECURITY.md](https://github.com/pprados/pysandboxes/blob/develop/SECURITY.md): what counts as a vulnerability, and how to report one.

## Get started and configure

- [README](https://github.com/pprados/pysandboxes/blob/develop/README.md): run an application in complete mode, with the limits at a glance.
- [Usage](usage): complete mode, partial mode, `@sandbox`, `init_fn`, learning.
- [Configuration files](configuration): locate `.py-sandboxes`, compose files with `include`, and configure a module.
- [FAQ](faq): answers to common usage and troubleshooting questions.
- [Samples](samples): framework integrations and instructions for running the sample projects.
- [Integrating with the MCP SDK](mcp): configure a sandbox for an MCP server.
- [Database](database): use the database-backed data table.

## Understand the security model

- [Security model](security-model): why, the layers, the risks addressed and the filters.
- [Weaknesses](weaknesses): known limits and residual risks of the Python layer.
- [Security assessment of the Python layer](audit-python-security): attacks, mechanisms, regression tests, and open paths.
- [Security assessment of dynamically evaluated code](audit-eval-security): the `eval-*` guard's behavior and limits.
- [Dynamically evaluated code](eval): configuration reference for the `eval-*` rules.
- [Transport unpickle guard](transport-unpickle-guard): validation of objects received from the sandbox child.
- [Native guard study](audit-native-guard-study): the native-extension approach considered and the decision made.
- [Related CVEs](related-cves): published vulnerabilities in adjacent agent frameworks.

## Choose and operate an OS provider

- [Provider comparison](os-providers): which provider for which situation, enforcement mechanisms, prerequisites, compatibility, and trade-offs.
- [AppContainer for Windows](appcontainer): provider implementation, validation status, and limits.
- [Subprocess](subprocess): process separation, no OS boundary.
- [Landlock](landlock)
- [Bubblewrap (`bwrap`)](bwrap)
- [Firejail](firejail)
- [Unshare](unshare)
- [QEMU](qemu)
- [QEMU microvm](qemu-microvm)
- [gVisor](gvisor)
- [smolvm](smolvm)
- [docker-sandbox](docker-sandbox)
- [macOS `sandbox-exec` (Seatbelt)](sandbox-exec)
- [DNS and network filtering](dns): DNS resolution and `iptables` behavior.
- [Docker Hub images](docker-hub): pull and run published provider images.

## Compare and evaluate

- [Alternative sandboxes](alternatives): comparison with other sandboxes, frameworks, and hosted services.
- [Use cases](use-cases): threat scenarios and suitable isolation levels.
- [Test coverage map](tests): test suites, provider matrix, skipped scenarios, and approximate counts.
- [Learning from tests](learning-from-tests): use full or partial test runs to discover and review sandbox permissions.

## Maintain and explore the project

- [Implementation](implementation): framework architecture and execution flow.
- [Coding-agent skills and plugin](coding-agents): learn and review rules from tests with a human approval gate.
- [Roadmap](roadmap): planned work and project direction.
- [Releasing](release): release and publication process for maintainers.
- [Confining Python by observation](https://github.com/pprados/pysandboxes/blob/develop/research/confining-python-by-observation.md): research background for the policy-learning approach.

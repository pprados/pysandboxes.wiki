# PySandboxes wiki

Index of the documentation pages.

## Design and overview

- [Implementation](implementation) — how the framework is put together.
- [Roadmap](roadmap) — planned work and direction.
- [Releasing](release) — how a pre-release reaches test.pypi.org and Docker Hub (maintainers).
- [Images on Docker Hub](docker-hub) — pulling and running the published provider images.
- [Use cases](use-cases) — agent skills, tools and MCP servers, AI coding agents, dependency updates, CI.
- [FAQ](faq) — common questions.
- [Alternatives](alternatives) — comparison with eighteen other sandboxes, frameworks and cloud services.
- [Configuration files](configuration) — where `.py-sandboxes` is looked up, `include`, and integration in a module.

## Security model

- [Weaknesses](weaknesses) — the known limits of the Python layer, stated plainly.
- [Security assessment of the Python layer](audit-python-security) — attacks and what stops them.
- [Native guard study and decision](audit-native-guard-study) — why the general C-extension approach was not pursued.
- [Security assessment of the eval-* guard](audit-eval-security) — attacks against dynamically evaluated code.
- [The transport unpickle guard](transport-unpickle-guard) — how the parent safely deserializes what the sandboxed child sends back.
- [Dynamically evaluated code](eval) — the `eval-*` rules.
- [Related CVEs](related-cves) — published vulnerabilities in agent frameworks.

## OS-level sandbox providers

- [Choosing a provider](os-providers) — what each technology enforces, and the paranoia levels.
- [Bubblewrap (bwrap)](bwrap)
- [Firejail](firejail)
- [Unshare](unshare)
- [QEMU](qemu)
- [LandLock](landlock)

## Networking and integration

- [DNS and iptables](dns) — name resolution and network filtering.
- [Database](database) — the data-table backend.
- [Integrating with the MCP SDK](mcp)

## Testing and samples

- [Test coverage map](tests) — what is exercised, where.
- [Samples](samples) — worked examples.

## Research

- [Confining Python by observation](https://github.com/pprados/pysandboxes/blob/develop/research/confining-python-by-observation.md) — the conceptual paper behind the design.

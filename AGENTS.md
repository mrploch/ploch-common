<!-- codex-claude-source:start -->
## Claude source alignment

Before working in this repository, read [`CLAUDE.md`](CLAUDE.md) and the task-relevant rules under
[`.claude/rules/`](.claude/rules/). They are the source of truth for agent guidance here.
<!-- codex-claude-source:end -->

# AGENTS.md

Guidance for Codex and other agents that read `AGENTS.md`. It is deliberately short: the verified repository knowledge
lives in one place so it cannot drift between agent files.

- **Entry point:** [`CLAUDE.md`](CLAUDE.md) covers the build and test commands, the rules that break the build or the
  release, the behaviour that surprises people, and the workflow.
- **Detail, loaded on demand:** [`docs/ai/`](docs/ai/README.md) has `ARCHITECTURE.md`, `TECH-STACK.md`,
  `CONVENTIONS.md`, `BACKLOG.md` and `AGENT-CONFIG.md`.
- **Solution:** `Ploch.Common.slnx`. Build with `dotnet build Ploch.Common.slnx`; test with
  `dotnet test Ploch.Common.slnx`. The sibling `../mrploch-development` checkout is required (it holds the central
  package versions).

When this file and `CLAUDE.md` disagree, `CLAUDE.md` wins; fix this file.

<!-- ploch-dotnet:begin (managed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1; edits inside this block are overwritten) -->
## .NET standards (ploch-dotnet)

Before creating or changing a file that matches a rule's globs, read that rule in full and follow it.

| Rule | Applies to | Covers |
|---|---|---|
| [code-quality](.agents/rules/code-quality.md) | `**/*.cs` | Code quality: minimal readable code, error handling, logging format, no PII, IDE0058 discard policy |
| [naming](.agents/rules/naming.md) | `**/*.cs` | C# identifier naming: casing, Async suffix, verbs, booleans, acronyms, no abbreviations |
| [project-naming](.agents/rules/project-naming.md) | `**/*.csproj`, `**/*.slnx`, `**/*.sln`, `**/Directory.Build.props` | Project, assembly, namespace and package naming (Ploch.<Domain>, .Model suffix) |
| [project-structure](.agents/rules/project-structure.md) | `**/*.csproj`, `**/*.slnx`, `**/*.sln`, `**/Directory.*.props`, `**/Directory.*.targets`, `**/src/**/README.md`, `**/src/**/CLAUDE.md`, `**/tests/**/README.md`, `**/tests/**/CLAUDE.md` | Repository layout: src/tests/samples, Directory.Build/Packages.props hierarchy, Data vs Data.Provider projects |
| [documentation](.agents/rules/documentation.md) | `**/*.cs`, `**/*.md` | XML documentation on every public API, British English, README and docs upkeep |
| [dependencies](.agents/rules/dependencies.md) | `**/Directory.Packages.props`, `**/*.csproj`, `**/global.json` | Dependency management: centrally pinned versions, no floating versions, upgrade process |
| [writing-dotnet-tests](.agents/rules/writing-dotnet-tests.md) | `**/*Tests/**/*.cs`, `**/*Tests.cs` | Tests: xUnit v3, FluentAssertions, AutoFixture, AAA, Member_should_behaviour_when_condition snake-case naming |
<!-- ploch-dotnet:end -->

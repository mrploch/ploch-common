# Commit the .NET agent rules (PLO-919)

Repository housekeeping only; there is no build, API or runtime behaviour change, and nothing breaks.

- The MrPloch .NET rules for AI coding agents (code-quality, naming, project-naming, project-structure,
  documentation, dependencies, writing-dotnet-tests) are now committed, installed from `ploch-ai-configuration`
  with `scripts/Install-DotnetAgentPlugins.ps1`: `.claude/rules/` for Claude Code, `.github/instructions/` for
  Copilot, `.agents/rules/` for Antigravity, and an index block in `AGENTS.md` for Codex. They replace the
  workspace-level copies, which had drifted from the maintained ones.
- `.gitignore` whitelists the seven installed rules; `.claude/settings.json` and `.codex/` stay ignored.
- The installed files are owned by the installer and are overwritten when it runs again. Put repository-specific
  rule adjustments in a separate file.

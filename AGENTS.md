# AppKit

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) and [AGENTS.project.md](AGENTS.project.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/csharp.md`, `code/shell.md`, `code/typescript.md`.

## Commands

```bash
dotnet restore AppKit.slnx -p:Platform=x64 --locked-mode && dotnet build AppKit.slnx -p:Platform=x64 -warnaserror && dotnet test tests/KofTwentyTwo.AppKit.Tests
```

## Map

`src/` separates core and updates from the UI adapters. `samples/` exercises both Windows shells and `build/` enforces coverage.

## Traps

Keep platform adapters out of the core. UI tests drive the desktop and need an idle Windows session.

## Differences

Maintainers handle merging and publication. Sign commits and include DCO sign-off.

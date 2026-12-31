# UO: Crucible — Agent instructions

## Scope and authority
- Work only on the explicitly requested milestone or task. Do not implement future roadmap items, redesign mechanics, or perform unrelated refactors.
- Before gameplay work, read the local sibling documentation repository `E:\UOProject\Crucible-Docs`: GAME_DESIGN.md, ROADMAP.md and relevant TECHNICAL_DEBT.md entries. If unavailable, ask for the approved specification; do not guess.
- Agreed design directions are not necessarily complete specifications. Provisional numbers and open decisions require user approval before implementation. Live UO as described by UOGuide is the default design baseline unless explicitly changed; verify actual code behavior independently.
- Report conflicts, assumptions, unresolved decisions and security risks. Do not silently choose gameplay rules.
- Inspect git status and current branch before editing. Preserve user changes. Work on crucible (main for Docs); never reset, clean, force-push, switch branches, import external code, commit or push without explicit authorization. Preserve upstream instructions.
- Keep original licenses and attribution. Record imported code/assets and exact provenance; never add proprietary game data, secrets, local configuration, saves, or generated binaries to git.
- Use minimal changes consistent with existing architecture. Server is authoritative for inventory, combat and progression; client and assistant restrictions are not a security boundary.
- Run relevant build and tests; distinguish actual results from unrun tests. Do not claim gameplay acceptance without user testing. Report changed files, commands, failures, warnings and manual test steps.
- Update documentation for approved changes; only mark features implemented after verification. Keep design proposals separate from release notes.
- Never modify the original working ZIP installations. Avoid destructive operations or changing runtime saves/configuration without approval.

## Assistant
- .NET Framework 4.7.2, Windows x64. Use Visual Studio MSBuild from repo root.
- Restore: `msbuild Razor.sln /t:Restore /p:Configuration=Release /p:RestorePackagesConfig=true /v:minimal`.
- Build: `msbuild Razor.sln /t:Build /m /p:Configuration=Release /p:Platform=x64 /v:minimal`.
- Output: bin/x64/Release. Integration location: client bin/dist/Data/Plugins/Razor. Copy build files only when requested, preserving local settings.
- Test login, stats, inventory, hotkeys, macros and shutdown. Do not introduce gameplay automation restrictions until specified and approved.

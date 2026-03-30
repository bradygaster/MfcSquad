# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Diff engine analysis | Data | Core comparison algorithms, string diffs, merge logic |
| File handling analysis | Data | Encoding detection, directory traversal, file transforms |
| Plugin system analysis | Data | COM plugins, scripting, plugin API surface |
| UI layer analysis | LaForge | MFC dialogs, views, menus, MDI framework, Win32 UI |
| Build system analysis | Worf | MSBuild, .sln files, CI/CD, installers, dependencies |
| Architecture & synthesis | Picard | Cross-subsystem analysis, modernization roadmap, report |
| Code review / QA | Riker | Review analyses, validate claims, risk assessment |
| Scope & priorities | Picard | What to analyze next, trade-offs, decisions |
| Session logging | Scribe | Automatic — never needs routing |
| Work monitoring | Ralph | Backlog tracking, work queue management |

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Picard |
| `squad:picard` | Architecture, synthesis, report | Picard |
| `squad:data` | Engine, file I/O, plugin analysis | Data |
| `squad:laforge` | UI layer analysis | LaForge |
| `squad:worf` | Build, CI, installer analysis | Worf |
| `squad:riker` | Review, QA, risk assessment | Riker |

## Rules

1. **Eager by default** — spawn all agents who could usefully start work, including anticipatory downstream work.
2. **Scribe always runs** after substantial work, always as `mode: "background"`. Never blocks.
3. **Quick facts → coordinator answers directly.** Don't spawn an agent for simple questions.
4. **When two agents could handle it**, pick the one whose domain is the primary concern.
5. **"Team, ..." → fan-out.** Spawn all relevant agents in parallel as `mode: "background"`.
6. **Anticipate downstream work.** Launch Riker to review while analysis agents are still working.
7. **Issue-labeled work** — when a `squad:{member}` label is applied to an issue, route to that member.

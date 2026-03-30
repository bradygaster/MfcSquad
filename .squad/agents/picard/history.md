# Project Context

- **Owner:** Brady
- **Project:** WinMerge — Legacy C++ diff/merge tool. MFC/Win32/COM. Modernization analysis.
- **Stack:** C++, MFC, Win32 API, COM, MSBuild, InnoSetup
- **Created:** 2026-03-16

## Learnings

<!-- Append new learnings below. Each entry is something lasting about the project. -->

### 2026-03-16: Modernization Report Structure

Created comprehensive WinMerge Modernization Report synthesizing 5 subsystem analyses into single presentable document.

**Document Structure Decision:**
- Used narrative + technical approach — businesslike but conversational tone, avoiding dry PhD-thesis style
- Organized as 10 chapters: Executive Summary → Architecture → 5 Subsystems → Roadmap → Risks → Recommendations
- Emphasized **selective modernization over rewrite** — key insight across all subsystems is that architecture is sound, tools are dated
- Created 8+ Mermaid diagrams for visual flow (architecture, data flow, timelines, risk relationships)
- Kept chapter summaries tight (2-3 paragraphs), let tables/diagrams carry the detail

**Cross-Subsystem Insights:**
- **Diff Engine is the architectural star** — zero Win32/MFC coupling despite being core of an MFC app, proving clean separation is possible
- **UI/logic separation is better than typical MFC** — Document/View pattern properly followed, views delegate to docs, docs orchestrate engines
- **Plugin system is preservation territory** — COM deeply embedded, backward compatibility is non-negotiable, modernization ROI is low
- **CrystalEdit dominates UI modernization** — 47.7K LOC text editor tightly coupled via inheritance, replacement would be biggest single effort
- **Build system's real problem is CI coverage** — only x64 tested in automation, 11 other configs (4 platforms × 3 configs - 1) untested
- **Dependency management uses 3 strategies** — submodules + vendored + downloaded binaries = fragile but functional

**Phased Roadmap Logic:**
- Phase 1 (Low-Hanging Fruit): Quick wins that don't break anything — Poco→C++17, CI expansion, checksums
- Phase 2 (Encapsulation): Hide implementation details before changing them — wrap diffutils structs, plugin abstraction
- Phase 3 (Infrastructure): Build foundation for UI changes — tests, release automation, vcpkg evaluation
- Phase 4 (UI Modernization): XAML Islands incremental approach — Options dialog first, then new features in WinUI 3
- Phase 5 (Big Bets): Optional multi-year efforts — COM replacement, CrystalEdit rewrite, full WinUI 3 conversion

**Key Recommendation:** Start with CI expansion (immediate), commit to Phases 1-3 (18 months), evaluate Phase 4 based on results. Phase 5 is "maybe someday" unless business case emerges.

**Tone Achievement:** Successfully humanized technical analysis — used analogies (plugin system as "switchboard operator"), direct language ("here's the remarkable part"), and frank assessments ("this is the hard stuff"). Avoided both sugarcoating ("COM is deeply embedded") and technical jargon walls.

# Project Context

- **Owner:** Brady
- **Project:** WinMerge — Legacy C++ diff/merge tool. MFC/Win32/COM. Modernization analysis.
- **Stack:** C++, MFC, Win32 API, COM, MSBuild, InnoSetup
- **Created:** 2026-03-16

## Learnings

<!-- Append new learnings below. Each entry is something lasting about the project. -->

### 2026-03-16 — Build System Analysis Complete

- **Solution structure:** `WinMerge.sln` is the primary dev solution (core app + tests). `ALL.sln` is the superset including all externals (WinIMerge, FreeImage chain, Frhed, Merge7z). Each has a `.vs2017.sln` variant.
- **Build entry points:** `BuildAll.cmd` → `BuildManual.cmd` → `BuildBin.cmd` → `UnitTests.exe` → `BuildInstaller.cmd` → `BuildArc.cmd`. VS2022 variant: `BuildAll.vs2022.cmd`.
- **Platform support:** x86, x64, ARM, ARM64. x86 uses `v141_xp` toolset (Windows XP compat). Others use v142/v143/v145.
- **Core project:** `Src\Merge.vcxproj` — MFC Application. Uses `.vcxitems` shared items for editlib, xdiff, diffutils, CompareEngines, FilterEngine, CrashLogger, POCO Foundation/XML.
- **Dependencies:** 11 git submodules, 7 vendored libraries (boost, poco, crystaledit, googletest, StackWalker, xdiff), ~12 packages downloaded by `DownloadDeps.cmd` from hardcoded URLs (no checksums).
- **No package managers:** Zero NuGet, vcpkg, or Conan usage.
- **CI:** GitHub Actions (`main.yml`) + AppVeyor — both build only x64 Release. CodeQL runs daily.
- **Installer:** InnoSetup primary (9 `.iss` files, ~6,600 lines). WiX experimental (not wired into build). InnoSetup 5 for x86/x64, InnoSetup 6 for ARM64.
- **Version management:** `SetVersion.cmd` → hardcoded version numbers → `ExpandEnvironmenStrings.js` → `Version.h`. Currently v2.16.55.0.
- **Key file paths:** `DownloadDeps.cmd`, `BuildBin.cmd`, `BuildInstaller.cmd`, `SetVersion.cmd`, `CreateRelease.cmd`, `Externals\versions.txt`, `Installer\InnoSetup\WinMergeX64.iss`.
- **Architecture boundary:** `.vcxitems` shared items are monolithically compiled into Merge.exe — no separate library artifacts. Plugins and ShellExtension are the only well-separated build targets.
- **Modernization verdict:** CMake migration impractical (MFC, multi-toolset, Windows-only). Focus on CI expansion, dependency integrity, and batch script cleanup.

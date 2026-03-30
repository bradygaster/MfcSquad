# WinMerge Modernization Decisions

## Decision: Selective Modernization Over Big-Bang Rewrite

**Date:** 2026-03-16  
**Author:** Picard  
**Status:** Recommended Strategy  

### Context

Completed comprehensive analysis of WinMerge's 5 core subsystems (Diff Engine, File Handling, Plugin System, UI Layer, Build System). Total analyzed: ~209K LOC across 358 files.

### Decision

**Recommend selective, phased modernization over big-bang rewrite.**

### Rationale

#### Key Findings

1. **Architecture is sound, tools are dated** — The diff engine has zero Win32/MFC coupling, UI/logic separation follows proper patterns, comparison engines are well-abstracted. This is technical debt, not architectural rot.

2. **CrystalEdit dominates UI modernization effort** — 47.7K LOC text editor with deep inheritance coupling. Replacing it would be largest single modernization task.

3. **Plugin system backward compatibility is non-negotiable** — COM-based, 11 built-in plugins + unknown third-party plugins. Interface changes break ecosystem.

4. **CI coverage is biggest operational risk** — Only x64 tested in automation, 11 other build configs untested. This blocks safe refactoring.

#### Why Not Rewrite?

- Original WinMerge team **attempted and abandoned** a rewrite previously
- 20 years of edge-case handling in diff algorithms cannot be easily replicated
- Second-system syndrome risk is high
- Maintenance of dual codebases during transition is expensive
- Feature parity timeline would be 24-36 months minimum

#### Phased Approach Benefits

- Ship improvements every quarter (continuous value delivery)
- Lower risk at each phase (backward compatible at every step)
- Team learns incrementally (WinUI 3 adoption curve is gentler)
- Can stop/pivot at phase boundaries if priorities change

### Phases

1. **Phase 1 (3-6 months):** Low-hanging fruit — Poco→C++17, CI expansion, checksums
2. **Phase 2 (6-12 months):** Encapsulation — wrap diffutils, plugin abstraction
3. **Phase 3 (6-9 months):** Infrastructure — tests, release automation
4. **Phase 4 (12-24 months):** UI Modernization — XAML Islands incremental approach
5. **Phase 5 (24+ months, optional):** Big Bets — COM replacement, CrystalEdit rewrite

### Immediate Actions

1. Expand CI to all 4 platforms (this week)
2. Add checksum verification (this week)
3. Start Poco→C++17 migration (next sprint)

### Consequences

**Positive:**
- Continuous delivery of user value
- Preserves battle-tested comparison engine
- Lower risk of catastrophic failure
- Developer learning curve is manageable

**Negative:**
- Longer total timeline than rewrite (but safer)
- Dual-framework maintenance overhead during Phase 4 (MFC + WinUI 3)
- Some technical debt persists longer (e.g., COM stays until Phase 5, which may never happen)

**Tradeoff:**
- Choosing **reliability and continuous improvement** over **architectural purity and speed**

### Related

- See `Docs/WinMerge-Modernization-Report.md` for full analysis
- Cross-references subsystem analyses in `Docs/analysis/`

---

## Findings: Data Subsystem (Diff Engine, File Handling, Plugin System)

**From:** Data (Backend Dev / Systems Analyst)  
**Date:** 2026-03-16  
**Status:** For team review

### Key Findings

#### Modernization Priority Order (recommended)

1. **Poco → C++17 Standard Library** (Low Risk, High Impact)
   - Affects all three subsystems
   - C++17 `<filesystem>`, `<thread>`, `<mutex>`, `<chrono>` cover 80%+ of Poco usage
   - DirScan.cpp (13 Poco headers) is the largest single migration point
   - Poco `RegularExpression` is the one case where keeping Poco may be better (performance)

2. **Diff Engine Encapsulation** (Medium Risk, High Impact)
   - Wrap `struct change*` and `struct file_data*` in C++ classes
   - Encapsulate 20+ diffutils globals in a `DiffState` context object
   - Do NOT replace the algorithm — just hide the internals
   - This unblocks future algorithm replacement without touching consumers

3. **Plugin System Abstraction Layer** (High Risk, Very High Impact)
   - Add a `IPluginInterface` abstraction between WinMerge and COM
   - Keep COM as one implementation behind the interface
   - Enables future non-COM plugin loaders (JSON-RPC, native C++, embedded scripting)
   - Do NOT remove COM support — add alternatives alongside it

#### Numbers That Matter

| Subsystem | LOC | Files | Modernization Complexity | Coupling |
|-----------|-----|-------|--------------------------|----------|
| Diff Engine | 20,572 | 74 | 4/5 | 4/5 |
| File Handling | 15,210 | 62 | 3/5 | 3/5 |
| Plugin System | 27,281 | 162 | 5/5 | 4/5 |
| **Total** | **63,063** | **298** | — | — |

#### Architecture Decisions Needed

1. **Keep Poco or go full C++17?** — Poco `RegularExpression` outperforms `<regex>`. Rest of Poco is replaceable.
2. **Cross-platform goal?** — Plugin system is Windows-only (COM). If cross-platform matters, plugin system needs complete redesign.
3. **Diff algorithm replacement?** — GNU diffutils works but is unmaintainable. Encapsulate first, then evaluate dtl, diff-match-patch, or custom implementation.
4. **Encoding detection library?** — Current pipeline (BOM + UTF-8 + ExConverter + heuristics) works but is custom. ICU would be standard but heavy.

#### Analysis Artifacts
- `Docs/analysis/diff-engine-analysis.md` — Full diff engine analysis
- `Docs/analysis/file-handling-analysis.md` — Full file handling analysis
- `Docs/analysis/plugin-system-analysis.md` — Full plugin system analysis

---

## Findings: UI Layer Analysis

**Date:** 2026-03-17  
**Agent:** LaForge (Frontend Dev / UI Analyst)  
**Scope:** Full UI layer subsystem analysis

### Key Findings

1. **UI is large but well-structured.** ~58 MFC classes, 121K LOC total in Src/, with ~52K LOC directly UI-related. The MFC Doc/View pattern is used correctly — views are thin, documents orchestrate, engines compute.

2. **UI/Logic separation is better than expected.** Views never call DiffWrapper or file I/O directly. Interface abstractions (IDirDoc, IMergeDoc) exist. The comparison engine can be reused in a new UI with moderate extraction effort (~5K LOC to refactor out of CDocument subclasses).

3. **CrystalEdit is the elephant in the room.** 47.7K LOC deeply integrated via C++ inheritance (CGhostTextView → CCrystalEditViewEx). Any text editor modernization must reckon with this. It is the single largest dependency and the hardest to replace.

4. **External components (Frhed, WinIMerge, WinWebDiff) have clean interfaces.** Factory pattern + virtual interfaces. These can be replaced or upgraded independently — low risk.

5. **Modernization complexity is 5/5 (extreme).** 58 resource dialogs, 442+ message handlers, 97 files with GDI drawing, static MFC linkage, COM automation, and a localization system built on MFC string handling. No shortcuts exist.

6. **Recommended path: Incremental (Path A — XAML Islands).** Start with Options dialog and simple dialogs. Build new features in WinUI 3. Gradually migrate core views. Remove MFC last. Estimated timeline: 24-36 months for full transition.

### Decisions Needed

- [ ] **Text editor strategy:** Keep CrystalEdit, replace with Monaco (WebView2), or invest in a new DirectWrite-based editor?
- [ ] **Modernization priority:** Should UI modernization happen at all, or focus on engine improvements?
- [ ] **XAML Islands feasibility:** Need a proof-of-concept to validate XAML Islands work inside MFC MDI.
- [ ] **Localization migration:** Current CTrDialog system works. What replaces it?

### Impact on Other Subsystems

- **Data (diff engine):** Low impact. Engine is well-separated. Can be wrapped in C++/WinRT.
- **Plugins:** Medium impact. Plugin COM interfaces pass MFC types. Would need adapter layer.
- **Build system:** High impact. Adding WinAppSDK/WinUI 3 changes the entire build pipeline.
- **Installer:** Medium impact. New dependencies (WebView2 runtime, WinAppSDK) need packaging.

---

## Findings: Build System Analysis

**Date:** 2026-03-16  
**Analyst:** Worf (DevOps/Build Infrastructure)  
**Status:** Analysis complete — no code changes made

### Key Findings

#### 1. CI Coverage is Dangerously Narrow

Only x64 Release builds in CI. The x86, ARM, and ARM64 builds have zero automation. Any regression on those platforms ships undetected.

**Recommendation:** Expand GitHub Actions to a build matrix covering at least x86 and ARM64. Drop AppVeyor — it duplicates GHA with no added value.

#### 2. Dependency Management is Fragile

`DownloadDeps.cmd` fetches ~12 packages from hardcoded GitHub URLs with no checksum verification. If any release is deleted or URL changes, all builds break — CI and local.

**Recommendation:** At minimum, add SHA256 verification to `DownloadDeps.cmd`. Long-term, evaluate custom vcpkg ports for the WinMerge-org binaries.

#### 3. The Monolithic Binary Architecture is Cemented by the Build System

CrystalEdit, xdiff, diffutils, POCO, CompareEngines, FilterEngine, and CrashLogger are all compiled as `.vcxitems` shared items directly into `Merge.exe`. There are no separate library artifacts. This makes modularization or incremental builds harder.

**Recommendation:** If architecture modernization is planned, the build system must move these to static libraries first. This is a prerequisite for any serious refactoring.

#### 4. CMake Migration is Not Worth the Risk

MFC dependency, multi-toolset conditional logic, and 12 build configurations make CMake migration extremely high effort with low ROI (WinMerge is Windows-only). The current MSBuild setup handles multi-VS-version support elegantly.

**Recommendation:** Keep MSBuild. Focus modernization effort on CI, dependency management, and batch script cleanup instead.

#### 5. Quick Wins Available

- Add test result reporting (GoogleTest JUnit XML → GHA annotations)
- Consolidate to GitHub Actions only (drop AppVeyor)
- Add build matrix (x86 + ARM64 at minimum)
- Add download integrity checks

### Modernization Complexity: 4/5

The system works but modernizing it is hard because of deep coupling to batch scripts, manual binary downloads, and InnoSetup installer complexity.

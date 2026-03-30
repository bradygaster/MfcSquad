# Project Context

- **Owner:** Brady
- **Project:** WinMerge — Legacy C++ diff/merge tool. MFC/Win32/COM. Modernization analysis.
- **Stack:** C++, MFC, Win32 API, COM, MSBuild, InnoSetup
- **Created:** 2026-03-16

## Learnings

<!-- Append new learnings below. Each entry is something lasting about the project. -->

### 2026-03-16: Subsystem Analysis Complete

**Diff Engine (20,572 LOC, 74 files)**
- Core algorithm is an embedded, heavily modified GNU diffutils (5,442 LOC of C). Custom fields added to `struct change` (`trivial`, `match0`, `match1`).
- 20+ thread-local globals from diffutils are managed via TLS for thread safety.
- `CDiffWrapper` (1,902 LOC) is the central orchestrator. It has 39 public methods.
- `DiffList` holds results as `DIFFRANGE` items, with 41 public methods.
- GNU diffutils internals (`struct change*`, `struct file_data*`) leak into public API — this is the #1 coupling problem.
- CompareEngines/ directory contains 7 clean, well-factored engine classes (Binary, Byte, ByteComparator, TimeSize, Existence, FullQuick, Image, DiffUtils wrapper).
- Zero Win32/MFC dependencies in core diff algorithms — architecturally clean.
- `xdiff_gnudiff_compat.cpp` provides an adapter between xdiff and GNU diffutils output format.
- Key paths: `Src/DiffWrapper.cpp`, `Src/DiffList.cpp`, `Src/stringdiffs.cpp`, `Src/CompareEngines/`, `Src/diffutils/`

**File Handling (15,210 LOC, 62 files)**
- Poco C++ Libraries are the heaviest dependency: 19 headers, 13 in DirScan.cpp alone for parallel directory scanning.
- Win32 APIs: `FindFirstFileEx` (with Win7+ LARGE_FETCH optimization), `ReadDirectoryChangesW` (overlapped I/O), BCrypt hashing (Win64 only).
- `DirWatcher.cpp` is completely isolated — zero coupling to other WinMerge subsystems. Best candidate for reuse.
- Encoding detection is a multi-stage pipeline: BOM → UTF-8 validation → ExConverter → format heuristics (XML/HTML charset parsing via `markdown.cpp`).
- `FilterExpressionNodes.cpp` (2,476 LOC) is the largest single file — full expression evaluator for file filters.
- `UniFile.cpp` (Common/) provides Unicode file I/O with BOM, encoding, and line-ending handling.
- `charsets.c` is derived from HTML Tidy — maps encoding names to Windows codepages.
- Key paths: `Src/DirScan.cpp`, `Src/FileTransform.cpp`, `Src/DirWatcher.cpp`, `Src/codepage_detect.cpp`, `Src/Common/UniFile.cpp`, `Src/FilterEngine/`

**Plugin System (27,281 LOC, 162 files)**
- Built entirely on Windows COM/OLE Automation. Every plugin call flows through `IDispatch::Invoke`.
- 4 plugin formats: .sct (JScript/VBScript via WSH), .wsc, .ocx (VB), .dll (C++ COM).
- 7 event categories: BUFFER_PREDIFF, FILE_PREDIFF, EDITOR_SCRIPT, BUFFER_PACK_UNPACK, FILE_PACK_UNPACK, FILE_FOLDER_PACK_UNPACK, URL_PACK_UNPACK.
- Per-thread plugin instances via `CScriptsOfThread`, with `CoInitialize` per thread.
- `Plugins.cpp` (1,713 LOC) handles discovery, loading, invocation, and thread management.
- `WinMergePluginBase.h` (639 LOC) provides full IDispatch/ITypeInfo implementation for C++ plugins.
- `InternalPlugins.cpp` (1,086 LOC) loads XML-configured internal plugins via Poco SAX parser.
- 11 built-in .sct plugins including Office document comparison (Excel, Word, PowerPoint, Visio).
- `lwdisp.c` (831 LOC in Common/) is a critical custom lightweight COM dispatch loader.
- `src_VCPP/` contains 14,796 LOC of legacy C++ COM plugin examples, including 8,000+ lines of encoding map tables.
- IMergeApp COM interface exposes: Translate, GetOption, SaveOption, MsgBox, InputBox, LogError to plugins.
- Key paths: `Src/Plugins.cpp`, `Src/InternalPlugins.cpp`, `Src/WinMergePluginBase.h`, `Src/Common/lwdisp.c`, `Plugins/dlls/*.sct`

**Architecture Patterns**
- Poco C++ Libraries are pervasive: threading, regex, XML, timestamps, directory iteration. C++17 `<filesystem>`, `<thread>`, `<mutex>` are viable replacements for most uses.
- COM is only in the plugin system — diff engine and file handling are COM-free.
- MFC dependencies are minimal outside the UI layer: `afxinet.h` in 7zCommon.cpp only.
- `Common/` directory (26,653 LOC) contains shared utilities: unicoder, paths, options managers, COM dispatch wrapper.

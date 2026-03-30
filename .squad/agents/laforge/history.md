# Project Context

- **Owner:** Brady
- **Project:** WinMerge — Legacy C++ diff/merge tool. MFC/Win32/COM. Modernization analysis.
- **Stack:** C++, MFC, Win32 API, COM, MSBuild, InnoSetup
- **Created:** 2026-03-16

## Learnings

<!-- Append new learnings below. Each entry is something lasting about the project. -->

### 2025-07-17 — UI Layer Analysis Complete

- **Architecture:** Standard MFC MDI Doc/View. CMergeApp → CMainFrame (CMDIFrameWnd) → child frames (CMergeFrameCommon : CMDIChildWnd) → documents (CDocument) → views (CView).
- **Scale:** ~58 MFC-derived classes. ~121K LOC in Src/, ~52K directly UI-related. 58 DIALOGEX resources, 442+ message map entries.
- **Custom base classes:** CTrDialog (CDialog + DlgUtils mixin), OptionsPanel (CTrPropertyPage + IOptionsPanel), CTrDialogBar. These provide translation support and utility methods.
- **UI/Logic separation is good:** Views are thin shells that call `GetDocument()->Method()`. Documents orchestrate via DiffWrapper/DiffThread. Interface abstractions (IDirDoc, IMergeDoc) decouple major components.
- **CrystalEdit (Externals/crystaledit/, 47.7K LOC)** is the single largest and most deeply coupled dependency. Deep C++ inheritance chain: CMergeEditView → CGhostTextView → CCrystalEditViewEx.
- **External components have clean interfaces:** Frhed (IHexEditorWindow), WinIMerge (IImgMergeWindow), WinWebDiff (IWebDiffWindow) — all use factory pattern + virtual interfaces.
- **GDI usage is widespread** (~97 files). No GDI+. Custom BCMenu (84 GDI calls), memdc.h for double-buffering.
- **COM/OLE used for:** taskbar progress (ITaskbarList3), jump lists (IShellLink), file dialogs (IFileDialog), plugin automation, MergeApp automation class.
- **Key files:** MainFrm.cpp (3535 LOC), MergeEditView.cpp (4076 LOC), DirView.cpp (4655 LOC), MergeDoc.cpp (3237 LOC), ImgMergeFrm.cpp (2171 LOC), WebPageDiffFrm.cpp (1569 LOC).
- **Modernization complexity: 5/5.** Recommended path is incremental XAML Islands approach over 24-36 months.
- **Output:** `Docs/analysis/ui-layer-analysis.md`, `squad/decisions/inbox/laforge-ui-analysis.md`

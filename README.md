# Neevis v1.12.0
**Neevis** is a productivity and coordination add-in for **Autodesk Navisworks Manage 2026 and 2027**.

It is designed to make day-to-day BIM coordination faster by helping you create and maintain clash tests, manage Search Sets, review and report clashes, synchronize coordination data between models, manage viewpoints and model files, and exchange coordination geometry with Reeviz in Revit.

You can use many Neevis tools independently. For project-wide coordination, **Workspace** acts as the shared coordination layer and **Sync Data** keeps supported information aligned between verified Navisworks models.

---

## Start Here

If you are new to Neevis, the typical project workflow is:
1. **Tests and Sets** — prepare Search Sets and Clash Tests.
2. **Workspace** — create or load the project Workspace (`.nws`).
3. **Analyzer / Reporter** — review, analyze, record, and report clashes.
4. **Viewpoint Manager / Export tools** — organize viewpoints or export coordination data as needed.

If you only need a single utility, such as finding an element by Revit ID or exporting IFC, you can use that tool directly.

---

# Tools

## Tests and Sets

### Matrix to Tests
Creates Navisworks Clash Tests from an Excel clash matrix.

**Use it when:** you already have a coordination matrix in Excel and want to build the required Clash Tests automatically instead of creating them one by one.

### Tests Editor
Exports Clash Test definitions to Excel, lets you edit supported settings in a table, then applies the changes back to Navisworks.

**Use it when:** you need to review or update many Clash Tests faster than editing every test manually in Clash Detective.

### Search Set Builder
Creates and maintains Navisworks Search Sets from a dedicated editor and Excel workflow.

You can create folders and Search Sets, edit conditions, use AND / OR / NOT logic, assign model properties and values, import/export through Excel, and update existing Search Sets.

**Use it when:** you need to build or maintain a large, structured Search Set library.

---

## Utility Tools

### Get Revit ID
Copies the Revit Element ID from the selected Navisworks object to the clipboard.

**Use it when:** you need to identify the corresponding element in Revit.

### By Revit ID
Finds and selects a Navisworks object using its Revit Element ID.

**Use it when:** someone gives you a Revit Element ID and you need to locate that element in the federated Navisworks model.

---

## Clashes

### Clashes Data Transfer
Transfers supported clash review information between the current model and the Workspace.

Supported coordination data includes review status and fields such as Priority, Description, Comments, Assigned To, Approved By, and Clash Group information where applicable.

**Use it when:** multiple Navisworks models or users need to share clash-review information through the same Workspace.

### Clash Grouper
Groups clash results using defined criteria such as location, model information, properties, priority, or status.

**Use it when:** you need to turn a long flat clash list into practical coordination groups.

---

## Reviewing

### Analyzer
The main Workspace-based clash review and analysis tool.

Analyzer provides:
- Clash Summary
- Clashes Table
- Clashes Matrix
- Priority Items
- Clash Timeline
- Main Groups and Combo Groups
- Clash recordings/history
- Model isolation and review views
- Report and selected-test export workflows, including NWD export with selectable target compatibility where supported

Analyzer follows the active Workspace scope, including **Group Screen** and **Volume Screen** where applicable.

**Mini Mode:** Cycle between Clashes Summary, a five-column Clashes Table filtered by Priority Item, and Priority Items. The Clashes Table displays the current model name, and remembers the most recently selected Priority Item for the same model and Workspace on this computer. Summary and table rows support isolation and contextual clash actions. Mini Mode moves freely; normal Analyzer retains magnetic docking.

**Use it when:** you want to understand clash status, priorities, trends, relationships between disciplines, or review a focused part of the coordination model.

### Viewpoint Manager
Organizes Saved Viewpoints and supports comments, text markups, Excel reporting with images, and viewpoint import/export workflows.

It also supports **Operation Viewpoints** for transferring only the viewpoints currently included in an operation while preserving unrelated viewpoints.

**Use it when:** Saved Viewpoints are part of your coordination, review, or reporting workflow.

### Reporter — BETA
Creates configurable clash reports from Navisworks clash data.

You can control report fields, statuses, comments, grouping, filters, and report splitting.

**Use it when:** you need a shareable clash report for coordination meetings, issue distribution, or project records.

> **BETA:** Reporter image export is available in the Public Release. Images are embedded directly in the exported HTML, and exported clash captures use a consistent Front-Right-Top orientation with clash-centered framing.

---

## Exporting

### Results Count
Exports clash-result counts as either a table or a Search Set-style matrix.

**Use it when:** you need a quick numerical clash summary for Excel, dashboards, or coordination tracking.

### NaviSolid
Exports selected Navisworks geometry to DWG and can transfer it to an opened AutoCAD drawing.

**Use it when:** you need solid/model geometry from Navisworks in AutoCAD.

> AutoCAD is required for the DWG transfer workflow.

### Export
Exports selected Navisworks mesh geometry to **IFC4 (.ifc), FBX (.fbx), Wavefront OBJ (.obj), or binary STL (.stl)**. IFC is the default.

The main tool lets you choose export content from the Selection Tree and select a format from the drop-down. Neevis Right Click Options can also export the current selection directly using the file-type list in the Save dialog.

Exports use transformed world coordinates. IFC uses metres, FBX stores centimetres with unit metadata, OBJ coordinates are in metres, and STL coordinates are in millimetres. OBJ and STL have no standardized embedded unit metadata. The new mesh formats export geometry, not BIM properties, object hierarchy, textures or materials.

**Use it when:** you need selected/federated geometry for model interchange, visualization or mesh workflows.

### NWCreate
Exports what is visible in the view to a new **NWD** or **NWC**, keeping the original selection tree, names, colors and properties.

It works with or without a section. Without one, everything that is not hidden is exported. With section planes or a Section Box, elements crossing the section can be **cut**, **kept whole** or **left out**.

Two options are available for NWC:
- **Flatten hierarchy** removes the source-file levels, so the tree starts at the levels or layers, or at the categories when there are none. Groups with the same name from different files are joined.
- **Explode** writes a separate NWC for each source file into a new folder.

NWC files, and NWD files with cut elements, contain surfaces only: lines, points, text and material textures are not included. An NWD without cutting is published by Navisworks and keeps them. The Section Box must not be rotated.

**Use it when:** you need to share only a part of a federated model, or combine its files into one clean NWC.

### Portal
Connects Neevis in Navisworks with **Reeviz in Revit**. For this release, the intended companion is Reeviz v0.4.0.

Reeviz can send the active Revit Section Box to Neevis. Neevis identifies the intersecting Navisworks geometry and returns it for temporary transfer into Revit while excluding the originating Revit model.

The Portal supports source visibility controls, source colors, original Navisworks colors, Section Box application, and direct model-session pairing with Reeviz. Opening Portal from the Neevis ribbon requests the Blue Portal in a compatible open Revit session. Temporary geometry transfers reuse compatible spatial cache regions; Permanent transfers retain original element identity where available. Point Cloud transfer (BETA in Reeviz) supports selected ReCap sources; scan alignment and derived surfaces require review. Pairing is tied to the open Revit/Navisworks models rather than the Portal windows, so either Portal can be closed and reopened without losing the active pair.

**Use it when:** a Revit user needs surrounding federated Navisworks coordination geometry directly inside the current Revit view.

---

## Centralization

### Workspace
Workspace is the shared project coordination layer used by Workspace-aware Neevis tools.

A Workspace is stored as a portable **`.nws`** file and can hold project coordination definitions and shared data such as:
- Workspace Items and Groups
- Clash Test definitions and assignments
- Clash records and metadata
- Analyzer recordings
- Source-file relationships
- Saved Viewpoint synchronization data
- Shared coordination settings

Workspace also provides verification tools that compare the current Navisworks model with the loaded Workspace and identify differences that need attention. Desktop Connector cache files use their portable Autodesk cloud path identity, so the same ACCDocs, Autodesk Docs, or BIM 360 cache remains recognized when the Windows user or machine changes. For an opened NWF, **Create Local NWF** can create a Documents copy with `_Local` appended to the file name while retaining the same Workspace assignment.

### Group Screen
Group Screen limits Workspace-aware workflows to selected Workspace groups/items.

**Use it when:** you want to work only with a defined coordination group rather than the whole Workspace.

### Volume Screen — BETA
Volume Screen limits Workspace-aware workflows to a saved 3D **Volume Box**.

You can create, save, rename, recapture, and delete Volume Boxes or switch back to **Whole Model**.

Volume Screen is used by supported workflows including Analyzer, Reporter, Clash Grouper, Clashes Data Transfer, and Sync Data.

**Use it when:** you want Neevis to focus on a specific building zone, floor, area, or 3D volume.

### Sync Data
Synchronizes supported information between the current verified Navisworks model and the loaded Workspace.

It supports full synchronization and selected Main Group synchronization, depending on the workflow and data type.

**Quick Sync** provides a lightweight clash-data path for day-to-day review updates. After at least one normal Sync has established the compact synchronization journal, Quick Sync transfers only precisely detected changed clash data in changed Clash Tests. It does not rerun/update Clash Tests, create Analyzer recordings, synchronize Clash Groups, or synchronize Saved Viewpoints. Its status workflow preserves Reviewed and Approved clashes, including Approved By, and transports an explicitly assigned True Clash state without treating a normal native New/Active result as an explicit True Clash.

Supported synchronized data includes coordination information such as Clash Data, Clash Groups, and Saved Viewpoints where enabled.

**Use it when:** project models need to exchange the latest Workspace coordination data. Use Quick Sync for small review-status/metadata deltas and normal Sync for the full synchronization lifecycle.

---

## File Tools

### Purger
Deletes selected categories of saved Navisworks model data.

**Use it when:** you need to clean unwanted saved information from the current Navisworks file.

### File Manager
Lists loaded model/cache files with their source information, paths, and update dates.

It supports reviewing, sorting, and managing loaded files. Right-click one or more selected files to remove or reload them; rename is available for a single file. Multiple-file Reload From uses a folder containing matching cache filenames.

**Use it when:** you need to inspect or manage the files that make up the federated Navisworks model.

---

## Neevis

### Hotkeys
Assigns two-key shortcuts to Neevis tools and supported Navisworks commands. Assigned native commands are collected under **Native Navisworks Tool** with their original ribbon tab shown. The default native shortcuts include **Zoom Extend = FF** and, while Sectioning is enabled, **Fit Selection = FS**, **Move = MS**, and **Rotate = RS**. **Switch Select Mode = SS** alternates the Home-tab Select and Select Box tools. Under Right Click Options, **Group Clashes = GG** by default.

**Use it when:** you want faster keyboard access to frequently used coordination commands.

### About
Shows Neevis version and product information and provides access to supported settings, updates, appearance options, settings import/export, license management, **Report Issue**, and **Send Suggestion**.

---

# Additional Neevis Features

## Right Click Options
Adds Neevis actions to the Navisworks selection context menu.

Depending on the selected objects and workflow, actions can include clash isolation, review/approval operations, grouping/report access, geometry export, and view reset commands.

**Isolate Clashes** shows the clashes of the selected objects whose status is included in Universal Clash Capture Settings. While the isolation is active, the view follows Clash Detective: a clash you resolve, review or approve (when that status is not included) is hidden automatically, without moving the camera. Reset View or closing the Clashes Mini Tool Kit ends the isolation.

## Universal Clash Capture Settings
Provides common clash-view/capture appearance settings used by supported Neevis clash workflows.

**Use it when:** you want clash isolation and capture views to follow a consistent visual standard.

---

# Feature Status

| Feature | Status |
| --- | --- |
| Search Set Builder | No Designation |
| Volume Screen | BETA |
| Reporter Images | BETA |

**BETA** features are available for use but are still under wider project validation.

**ALPHA / Coming Soon** features are still under development and are not enabled for normal use in the Public Release.

---

# Known Issues

- **NWCreate:** Confirmation on more project models is pending for Flatten hierarchy, Explode, section planes, and the file icons and background of NWD files with cut elements.
- **Portal Switch Back:** Navisworks → Revit Switch Back remains under observation until confirmed stable on representative central models.
- **Portal geometry transfer:** Dense or highly instanced federations can still take significant time to read and transfer; long-running geometry requests and response timeouts remain under observation.
- **Portal Point Cloud:** Scan coordinate registration and derived surface quality can vary with source placement; approximate alignment is not survey verification.
- **Clashes Data Transfer / Sync Data:** The import/apply path was optimized to skip unchanged native clash fields and batch host edits, but the developer previously reported intermittent long import times; large real-project datasets still require confirmation.
- **File Manager:** The previously reported premature right-click menu dismissal has received a correction; confirmation in Navisworks is pending.
- **Hotkeys / Switch Select Mode:** Neevis continues to execute the exact parameterized native Select/Select Box ribbon item instead of resolving only by command ID. This release requires Navisworks host confirmation of the reported failure scenario.

---

# Compatibility

- Autodesk Navisworks Manage 2026
- Autodesk Navisworks Manage 2027
- Windows x64
- .NET Framework 4.8
- AutoCAD required only for NaviSolid DWG transfer to an opened AutoCAD drawing

---

# Author

Developed by **Mustafa Hesham**.

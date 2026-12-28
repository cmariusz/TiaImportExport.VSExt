# Change Log

All notable changes to the **CMsoft Import for TiaPortal** extension (formerly TIA Portal Import) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [4.21.0] - 2026-12-28

### Removed

- **The library file of the project library** — **Import Project Library Types** and `tia_export_library` no longer write the whole library as TIA Portal's binary library file (`Library/<project>.zal21_1` with `Library/_library.json`), and the way back, **Export to TIA Portal: Library File** and `tia_import_library`, is gone too: such a file cannot be read or edited outside TIA Portal. To take faceplates to another project use a global library in TIA Portal. The files 4.19.0 and 4.20.0 wrote can be deleted.

### Changed

- **`tia_export_library`** writes the types of the project library as text files only (TIA Portal V21.1: blocks, PLC data types, WinCC Unified script modules). WinCC Unified faceplates have no file format in TIA Portal; the answer names them with their versions (`withoutFileFormat`), and so does the output of the command.

## [4.20.0] - 2026-12-28

### Fixed

- **A data block in an `.scl` file stopped the export of its folder** — **Check and overwrite differences** (and `tia_import_folder`, which compares by default) turns the block of TIA Portal into source text first, and TIA Portal writes a data block only into a `.db` file. The comparison used the extension of your file, so a folder with an existing data block kept as `.scl` ended with *Sources from DB can only be exported when the target file has the extension '.db'*. Such a block is now compared like any other: skipped when it is identical, otherwise replaced.

## [4.19.0] - 2026-12-28

### Added

- **The project library with its faceplates, in both directions (TIA Portal V21.1)** — TIA Portal has no file format for WinCC Unified faceplate types, so **Import Project Library Types** now writes the project library as TIA Portal's own library file too when it has such types: `Library/<project>.zal21_1` with every type of the library, and beside it `Library/_library.json`, which lists the types with their versions and the types they use. A library that did not change keeps its file. **Export to TIA Portal: Library File** (right-click the library file, `_library.json` or the `Library` folder) compares it with the project library, shows the planned changes and adds the types and versions the project does not have — faceplates with the script modules and PLC data types they use. Nothing is deleted. With TIA Portal V17 - V21 the import of the library types works as before. AI tools: `tia_export_library`, `tia_import_library`. PRO.

### Fixed

- **Faceplates were imported as empty files (TIA Portal V21.1)** — the import of the project library wrote an `.xml` file for each WinCC Unified faceplate type that held only its version, author and comment. Such files are no longer written, and the import removes the ones it wrote earlier; the faceplates are in the library file.
- **Tag export to WinCC in TIA Portal V21.1** — `tia_export_wincc_tags` said the add-on "SIMATIC SCADA export" was not installed, also when it was. TIA Portal V21.1 does not offer this export through Openness, even with the add-on installed. The answer now says so and names the way around it: in TIA Portal right-click the PLC > **Export to SIMATIC SCADA**, then give that zip to the WinCC add-on (`wincc_import_tia_tags`, `filePath`).

## [4.18.0] - 2026-12-16

### Fixed

- **Classic WinCC panels needed WinCC Unified** — with TIA Portal V21 or newer installed without WinCC Unified, the HMI imports (also `tia_export_device`) and **Compile HMI** of a Comfort, Basic or Advanced panel stopped with *Siemens.Engineering.WinCCUnified … not found*, and so did **Export HMI to TIA Portal** on a folder of such a panel. Classic panels no longer need WinCC Unified, and WinCC Unified panels and the project structure no longer need classic WinCC. A command that needs an HMI product this TIA Portal does not have says which one to install.
- **TIA Portal closed itself on a classic WinCC tag table or screen** — **Export HMI to TIA Portal** let TIA Portal close itself (unsaved changes lost) when a tag of a tag table had a data type or a connection the HMI device does not have, or when a screen had another size than the screens of the device. Such a file is now left out with a message that names the tag or the sizes; correct it and export it again.
- **Classic WinCC screen buttons that open a new screen** — a screen whose button opens a screen created later in the same **Export HMI to TIA Portal** kept an invalid link. It is now written once more at the end, so the link works.

## [4.17.0] - 2026-12-16

### Added

- **HWD as an HW format (TIA Portal V21.1)** — the row **Format HW** of the Connection view now offers **HWD (YAML)**. **Import HW Configuration** then writes the HWD document of the project, and the commands of a device or a device category write one HWD document per device into its HW folder. The questions **I/O channels**, **Addresses**, **Network configuration** and **Subnets** choose what the documents keep; TIA Portal assigns what is left out when it imports the document. TIA Portal V21.1 does not export some devices as HWD yet (HMI panels, SCALANCE, SIMOCODE, some CPUs) and imports an HWD document only into an empty project. AI tools: `tia_export_hw_config` with `format: "hwd"`, the include options and `device`.
- **OPC UA server and client** — **Import OPC UA Configuration** (context menu of a PLC) writes the OPC UA configuration of the PLC to `OpcUa/<PLC>.opcua.json`: the server and client settings (on / off, port, sessions, intervals, security policies, ...), the server interfaces with their nodesets, the reference namespaces (listed), the SIMATIC server interfaces, the access control (TIA Portal V21 and newer) and the client interfaces with their read, write and method lists (TIA Portal V21.1). **Export to TIA Portal: OPC UA Configuration** shows the changes and writes them in one step - as a warning when something is deleted. The permissions for the namespace of a new server interface can be given in the same file, and after writing every permission is as the file says. The password of a client connection is typed in VS Code and never stored. AI tools: `tia_export_opcua`, `tia_import_opcua`. PRO.
- **Users, user groups and roles** — **Import Users and Roles** (menu of the project view) writes the users, user groups and roles of the project to `Security/<project>.users.json`: project users with their roles, the anonymous user, UMC user groups and users, custom roles with their device function rights, the password policy, and for reference the system roles and the rights each device offers. **Export to TIA Portal: Users and Roles** shows the changes and writes them in one step; the first password of a new user is typed in VS Code and never stored. AI tools: `tia_export_users`, `tia_import_users` - the user always confirms the write. PRO.

### Changed

- **Export to TIA Portal: Network File** — when the file removes modules or replaces devices, the question before the write is a warning and says how many.

### Fixed

- **Export to TIA Portal: Network File** — the question before the write listed the planned changes by internal names ("1 setIpAddress"); it names them in words again ("1 IP addresses", "3 modules plugged").
- **Log Details had no visible effect** — the switch in the Connection view and the setting `tiaImport.showImportExportDetails` turned on detail lines the Output channel does not show at its default level, and a value in the workspace settings kept the switch from changing anything. With Log Details on, the details now appear in the log, and the switches of the Connection view change the setting where it is defined.

## [4.16.0] - 2026-12-14

### Fixed

- **The `.tia` folder could end up in Git** — it holds the port and token of the MCP server and the CLI bridge and the local audit log. With CMsoft Viewer for TiaPortal installed, its `.gitignore` could leave these files out. Git now always ignores the whole folder, and the cache folder `TiaExport/.tia-cache` too, also without Prepare Workspace.

## [4.15.0] - 2026-12-05

### Added

- **Leave HMI screens out of an import** — when TIA Portal closes itself while it reads a WinCC Unified screen, the message offers **Leave This Screen Out**: the screen is left out of the HMI imports of this workspace, and the other screens are imported. The list is the Workspace setting `tiaImport.hmi.skipScreens` (screen names, `*` and `?` as wildcards), so every workspace has its own. AI tools: `tia_export_device` takes `skipScreens`, and `startAtScreen` to go on from a given screen.

### Changed

- **HMI screens are exported last** — the HMI tags, connections, alarms, lists and scripts are exported first. If the export of a screen fails, everything else is already in the workspace.

### Fixed

- **Paths a few characters over 260** — imports and exports still failed with *The specified path, file name, or both are too long* when a path was only a little too long, for example because of deep block groups and long block names. The short link the extension uses for long paths now starts at the device folder and is used whenever it makes a path shorter; tag tables saved as Excel workbooks no longer fail close to the limit. If the part of a path inside the device folder alone is longer than about 200 characters, shorten the names of the deepest groups or blocks.
- **TIA Portal V21 closed itself during an HMI export** — this happened on a WinCC Unified screen with a faceplate or dynamic widget whose interface property has a tag dynamization with a range or bit table. The entries of such tables are no longer exported, and a warning names them: check them in TIA Portal. If TIA Portal still closes on a screen, the message names the screen and explains how to export the rest without it.
- **License check-in** — closing or reloading a VS Code window was not reported to the license server, and with several windows open only one of them checked in every two hours. Now every window checks in at its start and every two hours, and reports when it closes, as the privacy policy describes.

## [4.14.0] - 2026-11-30

### Added

- Support for **TIA Portal V21.1**.

## [4.13.0] - 2026-11-27

### Added

- **Move a license to another computer** — **Release license from this computer** in the license panel gives the seat back. On the other computer choose **I already have a license**, enter the e-mail address, company and country of the purchase, then the code sent to that e-mail address. If the old computer is broken or out of reach, the new one can take its seat over; the old computer loses the license when it next starts the extension. A seat can change computers 3 times in 30 days. Free trials cannot be moved.
- **License check at every start** — the extension confirms the license with the CMsoft license server at every start and every two hours while it runs. Without a connection PRO keeps working for 30 days after the last confirmation, and a reminder appears in the last week. Licenses CMsoft issues for computers without internet can work offline without this limit.
- **One license for several computers** — the purchase page asks for the number of computers; you get one license with that many seats (one license ID, one e-mail address, one invoice). Each other computer activates it with **I already have a license**.
- **Change seats** — **Change seats…** in the license panel adds computers to a subscription, or removes free ones. **Show price** shows what is charged now for the rest of the period and what each renewal costs; the change is confirmed before Paddle charges it.
- **Blocked license** — if more computers use one license at the same time than it has seats, the license server blocks it. PRO features stop, and the extension shows the license number with a **Contact CMsoft** button. Once CMsoft has unblocked the license, **Refresh license status** brings PRO back.

### Changed

- **License validity** — the license panel and the CMsoft status bar item show the end of the license, and the panel shows the date of the next online check separately.
- **License documents** — EULA 1.4, Terms of Sale 1.4 and Privacy Policy 1.5 describe moving licenses, the online check and the automatic block.
- **License panel buttons** — **Refresh license status**, **Release license from this computer**, **Change seats…** and the other buttons of the license panel have an outline and a hover colour, so they look like buttons in every colour theme.

### Fixed

- **License panel after Activate License Key** — after you enter the key of another license, the panel shows that license's plan, renewal and seats right away, not the previous license's until **Refresh license status**.

## [4.12.0] - 2026-11-21

### Fixed

- **WinCC Unified screens written from files: selecting an item no longer closes TIA Portal** — on a screen that **Export HMI to TIA Portal** or the AI tools (`tia_import_file`, `tia_import_folder`) created or replaced, TIA Portal V21 put the items on no layer: the *Layers* pane listed none of them, and selecting one closed TIA Portal. The items are now on the first layer (*Layer_0*). A screen written by an earlier version keeps the problem until it is written again: export its file with **Overwrite All** (the AI tools: `compareBeforeImport: false`), because a compare skips a screen whose content did not change — or delete the screen in TIA Portal first.
- **Values a property does not have** — the warning for a value in a screen or HMI file that the property does not have now lists the values it accepts (for example *'TextOnly' is not a value of HmiContentMode - use one of: GraphicOrText, GraphicAndText, Text, Graphic*), so you or an AI agent can correct the file. A number that is none of the values is reported the same way.
- **Export to TIA Portal from the Command Palette checks the files too** — files and folders picked in the file dialog of an export command (for example **Export Blocks to TIA** run from the Command Palette) went to TIA Portal without the check before the export; they now get the same question as a selection in the Explorer.
- **`tia_connect` to another TIA Portal instance** — while connected, `tia_connect` with the `processId` of another instance answered "connected" for the instance already connected, with its project; with the `projectName` of a project open in another instance it said the project was not found. It now switches to that instance. A process or project that no running instance has is an error that lists the running instances, and the connection stays.

## [4.11.0] - 2026-11-20

### Added

- **Check before the export to TIA Portal** — **Export to TIA Portal** of files and folders (XML and block files, folders, the PLC program, a software unit, CFC charts) first checks the files, without TIA Portal: blocks, data types and S7 sources with the check of CMsoft Viewer for TiaPortal 2.5 or newer (when it is installed - its graphical preview shows the same findings as soon as a file opens), CFC charts with the rules of the CFC export. It never blocks an export: when TIA Portal would probably refuse files, one question names them with the first error and its line - **Export All**, **Export Only the N Files Without Errors**, or **Show Problems** / Cancel. A choice to export files with errors is not asked again while those files do not change. Every finding is in PROBLEMS on its line. Setting `tiaImport.export.checkBeforeExport`: `ask` (default), `summary` (findings only in the log and PROBLEMS) or `off`.
- **The AI tools report the check** — the answers of `tia_import_file`, `tia_import_folder` and `tia_import_unit` (Copilot, MCP, CLI) carry the findings of the check before the export (`checkBeforeExport`), so an agent can correct its files; they never ask and never stop.

### Changed

- **CFC charts with errors in their files can be exported** — after the check before the export, **Export All** sends chart files with errors to TIA Portal too; what TIA Portal does not take is listed per chart after the export, as before. A chart that waits for a block type update in TIA Portal is still not exported: such an export once hung TIA Portal - update the block types first (*Charts > Chart sequence & extras > Block types > Update block(s)*).
- **Check CFC Charts is no longer in the context menus** (Explorer, editor, the CFC Charts node): chart files are checked when they open in the preview of CMsoft Viewer for TiaPortal 2.5 or newer and before every export. The command stays in the Command Palette, and the AI tool `tia_check_cfc_charts` / CLI `check_cfc_charts` stay for agents.

## [4.10.0] - 2026-11-20

### Added

- **CFC charts: block type update after a change of an FB or FC** — STEP 7 CFC keeps the old block type of an FB or FC the charts use until the block types are updated in TIA Portal, and TIA Portal Openness cannot do that. When an export to TIA Portal writes such a block, the extension now says so (not for a new FB: it has no block type yet) — a notification, a warning in PROBLEMS on the block's file, the answer of the AI tools — with the steps: *Charts > Chart sequence & extras > Block types > Update block(s)*. A compilation that reports the type update shows the same steps in PROBLEMS and in the answer of `tia_compile`.
- **Check CFC Charts** — the new command (on the **CFC Charts** node of a PLC, on chart files and folders in the Explorer, in an open `.cfc.xml` file) and the AI tool `tia_check_cfc_charts` (Copilot, MCP, CLI `check_cfc_charts`) check chart files the way the export to TIA Portal does, without exporting and without changing them, so a chart you or an AI agent wrote can be corrected first. Errors and warnings go to PROBLEMS on their lines: elements and attributes TIA Portal would silently ignore (a typo), IDs used twice, unknown block types and pins, values that do not fit their pins, connections to blocks that do not exist, blocks outside the sheets. Connected to TIA Portal, the FBs and FCs in the PLC are checked too. Free, no limits.
- **CFC chart files explained for AI agents** — **Prepare Workspace** adds `.github/instructions/tia-import-cfc.instructions.md`: the exact structure of a chart file with a complete example, the value formats, connections, sheets, nested charts and run order, and a checklist for agents. GitHub Copilot reads it for every `*.cfc.xml` file; `AGENTS.md` and `CLAUDE.md` point to it.

### Changed

- **Export to TIA Portal of a folder with CFC charts** — a changed chart that uses an FB or FC the same export wrote is no longer exported: it would keep the old block type. Update the block types in TIA Portal, then export the chart again. Unchanged charts, and a new FB with its new chart, go in as before.
- **Export of a changed CFC chart while a block type update is pending** — when the compile reports a block type of the chart as not up-to-date, the chart is not exported (it would keep the old type). Update the block types in TIA Portal, then export it again.
- **`tia_import_folder` skips identical files** — like *Check and Overwrite Differences* of the commands (`compareBeforeImport`, default true): an unchanged block is no longer written again, so its charts need no block type update.

### Fixed

- **Run sequence of CFC charts** — an export of several charts to TIA Portal could change the order of the charts in their task. TIA Portal's order is kept; a changed order is reported.
- **New CFC charts ran first** — TIA Portal puts a chart created by an export at the start of the run sequence of its task, before the charts there. The export now says so on the chart, so you can move it in *Chart sequence & extras*.
- **Messages of TIA Portal about a CFC chart export as a whole** — a changed run sequence or a refused import was missing in the output and in the answer of the AI tools; it is shown now (`issues`).
- **CFC charts refused with "… is not compiled and does not compile"** — when the export compiled an FB of the charts and TIA Portal reported errors of other objects only (charts waiting for a block type update), the charts were not exported although the FB was compiled. The FB itself decides now.
- **CFC chart with a block without a partition** — *Check CFC Charts* called it valid and the export to TIA Portal failed. The block now goes on the chart's first partition, with a warning.
- **CFC chart export that exported nothing** — the AI tools answered without the reason; the reason of every chart is in the answer now.
- **CFC chart file that is no valid XML** — the error was partly in the language of Windows; it is in English now, with line and position.
- **CFC charts of an S7-1200** — the export said only that TIA Portal wrote no file; it now says that STEP 7 CFC does not support every CPU.
- **Compile-and-fix loop** — `tia_fix_compile_errors` also returned problems of other files (a chart check); it returns those of the compilation and of the files it wrote.
- **FREE plan wait** — the license dialog of *Import CFC Charts* did not say how long to wait; it names the minutes now.
- **Disconnect from a TIA Portal the extension opened** — TIA Portal V21 stays open with the project; the extension now says so, so you can close it when you are done.
- **Export CFC Charts to TIA Portal on folders** — the command was missing from the Explorer menu of the `Charts` folder and its chart groups; it is there now, next to **Check CFC Charts**.
- **Export CFC Charts to TIA Portal ended with an error** — when a chart had a warning or an error, the export ran but then showed *Cannot read properties of undefined (reading 'logLevel')* instead of its summary, and the log stopped at that chart.
- **CFC chart files reported as wrong** — the export to TIA Portal rejected valid connections to blocks whose name contains `/` (written in quotes), to the inputs and outputs of nested charts and to the extensible outputs of instructions such as TERMINAL. A symbolic reference whose target is missing is now a warning: TIA Portal keeps it open.
- **CFC charts with empty texts** — a chart exported from TIA Portal with an empty text was reported as changed, or as not taken, after every export to TIA Portal. TIA Portal drops empty texts; they no longer count as a difference.
- **Run order of CFC charts** — when a chart file has no run order, the one the extension builds now also follows connections written only at their output end.

## [4.9.0] - 2026-11-18

### Added

- **CFC charts back to TIA Portal** — **Export CFC Charts to TIA Portal** on the **CFC Charts** node of a PLC or on chart files and folders in the Explorer, and the AI tool `tia_import_cfc_charts` (Copilot, MCP, CLI `import_cfc_charts`), put `<chart>.cfc.xml` files into the PLC: each chart becomes exactly like its file, a new chart is created in the chart group of its folder, unchanged charts are left alone. **Export to TIA Portal** on a folder takes its chart files too, after the blocks. The files are checked first (block types, pins, connections, partitions, with the line in PROBLEMS), and what TIA Portal needs is completed; afterwards the charts are read back and whatever TIA Portal did not take is listed per chart. The FBs and FCs of the charts must be in the PLC. Needs TIA Portal V21 with SIMATIC STEP 7 CFC; the PLC must be offline. FREE: 10 chart files per operation.

## [4.8.0] - 2026-11-18

### Added

- **Export of the PLC tags to WinCC** (PRO) — **Export Tags to WinCC (SIMATIC SCADA)** on a PLC in the **Project Structure** view and the AI tool `tia_export_wincc_tags` (Copilot, MCP, CLI `export_wincc_tags`) write the SIMATIC SCADA export file of the PLC, the same file as the TIA context menu *Export to SIMATIC SCADA*: the PLC tags with their symbolic addresses, the data blocks, PLC data types and PLC alarms for WinCC classic (Runtime Professional). The file goes to `WinccTagExport/<PLC>.zip` in the export folder of the device; WinCC Classic Import takes the tags from it into Tag Management (`wincc_import_tia_tags`). Needs the TIA Portal add-on *SIMATIC SCADA export* (TiaPortalExport) and an S7-1200 / S7-1500 PLC.
- **CFC charts in the workspace** — **Import CFC Charts** on the new **CFC Charts** node of a PLC in the **Project Structure** view and the AI tool `tia_export_cfc_charts` (Copilot, MCP, CLI `export_cfc_charts`) write the CFC charts of the PLC to the workspace: one `<chart>.cfc.xml` per chart in `Charts/<chart group>/` of the PLC folder, in the chart groups of TIA Portal. Export all charts, or only the ones you choose — seconds instead of minutes on a big PLC. A chart that did not change keeps its file, so version control shows only real changes. Needs TIA Portal V21 with SIMATIC STEP 7 CFC; the PLC must be offline. FREE: 10 charts per operation, as for blocks.

### Changed

- **Blocks generated by STEP 7 CFC are left alone** — the task OBs of the CFC charts (programming language CFC) are no longer exported with the program blocks, imported from a file or deleted as orphans, and an SCL file no longer replaces them: their logic is in the CFC charts and STEP 7 CFC rebuilds them.

## [4.7.0] - 2026-11-11

### Added

- **HMI tags and alarms read by two threads at once** (PRO) — importing a WinCC Unified HMI reads its tags and alarms another 1.3 – 1.6 times as fast, and the TIA Portal window stays responsive. The new setting `tiaImport.hmi.readThreads` (1 – 4, default 2) sets how many threads read at once; 1 reads one object after the other, as before.
- **Project graphics** (PRO) — the graphics of the project (Languages & resources > Project graphics in TIA Portal), shown by WinCC graphic views, buttons and screens, now come into the workspace and go back: **Import Project Graphics** writes every graphic to `Languages & resources/Project graphics` (one `<name>.xml` with its images in `<name> files`), and importing a WinCC Unified HMI brings the graphics its screens, lists and scripts use by itself. **Export Project Graphics to TIA Portal** (on **Languages & resources**, or on the folder or a graphic in the Explorer) puts them into a TIA Portal project; graphics of the same name are replaced after a confirmation. CMsoft Viewer for TiaPortal shows these graphics in its web preview of the HMI.

### Changed

- **The HMI comes with the devices** (PRO) — **Import Entire Project**, **Import All Devices in Category** (formerly *Import Programs for All Devices in Category*) and **Import Device** now also import the HMI of every HMI device, as **Import All HMI Elements** does; until now they imported only PLC programs. An HMI device has its own import icon in the **Project Structure** view. With the FREE plan the HMI is left out and the closing message says so.
- **Import HMI Screens on a screen group** imports the screens of that WinCC Unified screen group and its subgroups, no longer every screen of the device.

### Fixed

- **Paths longer than 260 characters** — in a workspace folder with a long path, imports and exports failed with *The specified path, file name, or both are too long* as soon as a file path reached 260 characters (folder paths: 248), a limit Windows sets for VS Code and TIA Portal. The extension now hands the paths below a long workspace folder to TIA Portal through a short link to that folder; the files are still written to and read from the workspace folder itself.
- **The HMI tree showed old or wrong content until a node was expanded again** — a screen group and a tag group of the same name (and two WinCC Unified panels) got the same node, so after **Refresh** one of them showed the other's content. Every node now stays apart.
- **TIA Portal closed itself during an HMI import** — importing a WinCC Unified HMI into the workspace made TIA Portal V21 close itself on a screen with a **System diagnostics control**: TIA Portal cannot hand out what the columns of the control's script diagnostics view show. The extension no longer reads that value, so it is not in the screen file and stays as it is in TIA Portal. Should TIA Portal close in another place, the log now names the object that was being read.
- **Every event script was reported as values that could not be read** — the scripts of buttons, screens and other events filled the log with *… is not supported for event script action*, although nothing was missing. These warnings are gone.
- **The HMI tags took long to import and showed nothing until the end** — the tags of a WinCC Unified HMI are now read twice as fast (the alarms in a third less time) and imported table by table: the notification shows the progress in tags with the time left, **Cancel** stops after the table being read, and the output lists each tag table as soon as it is written.
- **No progress in the log of an HMI import** — the output showed one line for the whole import and only the total at the end. It now lists each screen as soon as it is read, then the tag tables, connections, alarms, logs, lists and script modules, one line per object, as for PLC blocks. **Log Details** adds the file of each object and the whole list of details (the values TIA Portal Openness could not read), which is otherwise shortened to its first and last lines.

## [4.6.0] - 2026-11-04

### Added

- **PROFINET networks from a network file** (PRO) — a `*.network.json` file describes PROFINET devices with their modules and I/O addresses, IP addresses, PROFINET device names and numbers, the IO system, the port interconnections (topology) and the MRP roles — for example generated by a script from an Excel list. Right-click the file in the Explorer, **Export to TIA Portal: Network File**: the extension checks the file, lists what it will change in the project and, after you confirm, writes only the differences. A failure leaves TIA Portal as it was, and one **Edit > Undo** in TIA Portal takes the whole import back. A PLC or an HMI is never deleted or replaced, only its network settings change. **Import Network File** (the **…** menu of the **Project** view) writes the network of the project to `Devices/Network/<project>.network.json`. Unlike the CAx (AML) import of TIA Portal, the network file keeps the MRP roles and the device numbers.
- **AI tools and network files** — `tia_import_hw_config` and `tia_import_file` import a network file and `tia_export_hw_config` with `format: "network"` writes one, so an agent or a script can generate a network and bring it into TIA Portal over MCP or the CLI bridge. The agent instructions of **Prepare Workspace** describe the format.
- **Import and export problems in PROBLEMS** — every object that an import from TIA Portal did not export, or exported with a warning (for example *Inconsistent blocks and PLC data types (UDT) cannot be exported.*), and every file that an export to TIA Portal did not write is now an entry in the PROBLEMS panel with TIA Portal's reason; for an object without a file, a click shows TIA Portal's whole message. The notification offers **Show Problems**, and an entry stays until its object is transferred again. The AI tools fill the same entries, and `tia_get_problems` returns them.

### Fixed

- **`tia_connect` over MCP and the CLI bridge waited for a click** — with several TIA Portal instances running, it now attaches to the instance that has the project named in `projectName`, or answers with the list of instances so the caller can name one. In Copilot Chat the instance picker still appears.
- **Long AI tool calls over MCP were given up by the client** — a running call now sends a progress notification every 20 seconds when the client asks for progress, so the client keeps waiting while TIA Portal works.
- **A project open in TIA Portal that the extension did not see** — **Connect** and **Select Project** found no project although TIA Portal showed it: TIA Portal Openness gives no access to a project that needs support packages (HSP, GSD files) or products not installed on the PC. The extension now says so and what to do — install what is missing (TIA Portal: **Options > Support packages**), restart TIA Portal, open the project and connect again — with **Open Help** and **Show Logs**; for a V21 project the message lists the support packages the project uses. The AI tools give the same reason.

## [4.5.0] - 2026-10-30

### Added

- **WinCC Unified screens as JSON files** (PRO) — **Import HMI Screens** and **Import All HMI Elements** write every WinCC Unified screen to `Screens/<screen groups>/<screen>.json`: its screen items with their properties, dynamizations and events (TIA Portal has no export format of its own for these screens). TIA Portal Openness does not say which screen items are grouped, so a screen with groups is not written; the tab **Screens with groups of screen items** lists such screens. Ungroup them in TIA Portal (Ctrl+A, **Ungroup**) and click **Import Again** — Ctrl+Z in TIA Portal restores the groups afterwards — or tick a screen to import it anyway. The import shows its progress and the time left; **Cancel** stops it after the current screen.
- **WinCC Unified script modules** (PRO, TIA Portal V19 or newer) — imported as `Scripts/<module>.hmi.yml` + `<module>.hmi.js` (TIA Portal's own format) and exported back.
- **WinCC Unified tags, alarms, logs, connections, lists and runtime settings** (PRO) — **Import All HMI Elements**, **Import HMI Tags** and **Import HMI Connections** write the tag tables, alarms, logs, connections and runtime settings as JSON files, and the text and graphic lists in TIA Portal's own format (system text lists: TIA Portal V20 or newer, graphic lists: V21 or newer). **Export HMI to TIA Portal** writes them back: an existing object is updated, a missing one created.
- **Classic WinCC in both directions** (PRO, Comfort / Advanced / Professional) — the import from TIA Portal also writes the screen management (templates, pop-up and slide-in screens, global screen, screen overview), the cycles, the text and graphic lists and the VB scripts as SimaticML. **Export HMI to TIA Portal** writes these files back, each into the folder of its file — except the global screen and the screen overview, which TIA Portal Openness can only read. Empty folders are kept in both directions.
- **Export HMI to TIA Portal** (PRO) — right-click an HMI file or folder in the Explorer to write it to the HMI device. As for blocks, **Check and Overwrite Differences** skips identical files, and after the export of a folder the deletion preview lists the HMI objects the folder no longer has — deleted only when you confirm. A WinCC Unified screen is replaced as a whole and loses its groups of screen items (an unchanged screen is skipped and keeps them; one Undo in TIA Portal brings the old screen back); a screen with dynamic widgets is updated in place and keeps them. A value TIA Portal refuses rolls back the whole screen or file, and the log lists every refused value.
- **Compile HMI** (FREE) — compiles the HMI software of an HMI device (Command Palette, project tree). Errors and warnings appear in OUTPUT and PROBLEMS — for WinCC Unified on the line of the screen item in the screen file. **Compile after Export** applies to the HMI export too.
- **AI tools and the HMI** — `tia_export_device`, `tia_import_file`, `tia_import_folder`, `tia_fix_compile_errors` and `tia_compile` (`target: "hmi"`) work with HMI devices too, so an AI agent can correct a screen until it compiles. WinCC Unified screens with groups of screen items are left out (the agent asks you to ungroup them), and HMI objects without a file are deleted only with `deleteOrphans: true`.
- **What's New** — after an update the extension opens the *What's New* tab once: the new functions and a video in which an AI agent builds a complete PLC and HMI project with this extension (the README shows it too). **CMsoft Import for TiaPortal: What's New** opens the tab again.

### Fixed

- **OBs exported from `.s7dcl` files became program cycle OBs** — TIA Portal imports every OB from an `.s7dcl` file as a program cycle OB, also in place of an existing one: a cyclic interrupt OB30 became a program cycle OB, and the compilation still succeeded. An `.s7dcl` file now never replaces an OB other than the program cycle OB 1 (the export stops with a message), and the import from TIA Portal writes such OBs as `.xml`, which keeps their type, number and cycle time. **Check the interrupt, startup and error OBs** of projects that received `.s7dcl` files from an earlier version (*Properties > General*: type, number, cycle time).
- **A file TIA Portal rejected deleted the block** — exporting an `.s7dcl` or `.xml` file deleted the existing block before TIA Portal checked the file, so one typo could remove a block. A rejected file now leaves the block in TIA Portal unchanged.
- **Check and Overwrite Differences rewrote inconsistent blocks** — a block TIA Portal could not export for the comparison (for example a caller of a function block that was just written) was written without a comparison, which could change the start information of an OB so that the PLC no longer compiled. Such a block is now compiled and compared first.
- **`tia_import_folder` moved blocks into a wrong group** — for a folder more than one level below `Program blocks`, the AI tool and the CLI bridge moved the blocks into a new group at the root. The whole group path is kept now.
- **Instance DBs recreated with a manual number** — an instance DB created again from its `.xml` keeps automatic numbering now, and inside a Software Unit its namespace (which caused compile errors and a second instance DB of the same name).
- **Technology objects in groups** — exporting a technology object of a user group failed with *object already exists*, and **Check and Overwrite Differences** never found one identical. Both work now; a new technology object goes to the group of its folder (TIA Portal V19 or newer).
- **HW Config of a device in a TIA device folder** — the device was not found, yet the import reported success. Such devices are found now, a failure is reported, and **Compare and skip identical** skips an unchanged device.
- **Tag tables as XML instead of Excel workbooks** ([#13](https://github.com/cmariusz/TiaImportExport.VSExt/issues/13)) — with **Format PLC Tags** set to *XLSX*, the imports of devices, of the project, of tag table groups and of Software Units wrote tag tables as `.xml` on some computers. They are always written as `.xlsx` now; the `.xml` of an earlier import is replaced at the next import.
- **Unchanged files written again** — importing again from TIA Portal rewrote unchanged tag table workbooks, `_unit.json` and CAx files, which showed up as changes in Git. They are written only when their content changes.
- **Project library types always as `.xml`** — library types are written like blocks now (SCL as `.scl`, LAD / FBD / STL as `.s7dcl` + `.s7res`, PLC data types as `.udt`); a type written as XML says why.
- **WinCC Unified tag tables and connections missing** — tag tables with PLC tags were not written and the connections not imported. Every tag table is written as JSON now (older `.hmi.yml` files can still be exported to TIA Portal), the connections to `Connections/Connections.json`.
- **Classic WinCC imported again** — a second import of the screens, tag tables or connections of a classic WinCC device failed for every existing file; the files are replaced now.
- **Imports from TIA Portal with failed items** — **Import All HMI Elements** reported success although screens had failed. An import with failed items now shows a warning with their number and the first reason.
- **Export commands on TIA device folders** — the Explorer offered **Export to TIA - Program and HW**, **Export to TIA - Program without HW** and **Export to TIA Portal: HW Config Folder** on a TIA device folder instead of on the PLC folder inside it. They are on the device folders now.
- **Long MCP tool calls lost their answer** — MCP clients gave up after 5 minutes (*fetch failed*) while TIA Portal was still working, for example on an HMI export with many screens. The answer is an event stream now (`text/event-stream`) with a keep-alive every 15 seconds; your own scripts read the JSON message from its `data:` line.
- **AI tools** — `tia_export_project` counts and names the objects TIA Portal refused to export; `tia_list_blocks`, `tia_list_devices` and the export tools no longer list blocks an import has deleted; `tia_select_project` with the name of no open project keeps the selected project; the answers report skipped identical files and how many files were imported, skipped and failed; and every license refusal of the AI tools and the CLI bridge says how to get PRO.
- **Log flooded during exports** — *Device folders for the Explorer menus* is no longer logged every second or two.
- **Refresh license status with an active license** — it asked to accept the license terms first in some VS Code profiles; it now renews the key and reports the license as up to date.
- **User manual: Import Entire Project** — the manual said it imports the hardware too. It imports the programs of every device; the hardware comes with **Import HW Configuration**, the HMI with **Import All HMI Elements**.

### Changed

- **Export Blocks to TIA asks less** — files in the folder of a PLC go to that PLC without asking; the Software Unit question comes only when the PLC has Software Units or the files lie below `Units/<Unit>/`.
- **Import confirmations are dialogs** — **Import Entire Project**, **Import Project Library Types** and **Import Languages & Project Texts** ask in a dialog instead of a notification that could be missed.
- **Safer defaults in the export dialogs** — the deletion preview defaults to **Keep in TIA Portal** (Enter no longer deletes), and **Export Blocks to TIA** offers **Check and Overwrite Differences** first.

### Removed

- The setting `tiaImport.preserveTimestamps` — it had no effect.

## [4.3.1] - 2026-10-24

### Changed

- **User manual: SVGHMI widgets** — a new section shows **Bind SVGHMI Widget to WinCC Unified** step by step with an example.

## [4.3.0] - 2026-10-24

### Added

- **Compile PLC Software** (FREE) — compiles the PLC software of a device whenever you want (Command Palette, project tree); the results appear in OUTPUT and PROBLEMS.
- **Bind SVGHMI Widget to WinCC Unified** (PRO, TIA Portal V18 or newer) — right-click a `.svghmi` widget that **CMsoft Viewer for TiaPortal** generated from a GRAPH sequence: the command places it on a WinCC Unified screen and binds its parameters to the PLC tags listed in `<widget>.bindings.json`, creating or updating the HMI tags. Until TIA Portal has the widget in its *Dynamic widgets* palette, the command says how and offers **Retry**.

### Changed

- **FREE plan: 10 objects per import or export, 15 minutes between operations** — in the FREE plan one operation (a command or an AI tool call) transfers at most 10 objects in either direction, and the next import or export is possible 15 minutes after the previous one ended. An operation over the limit is refused before anything changes. PRO and the free trial have no limits.
- **Compile after export is PRO** — **Compile after Export** and the AI tool `tia_fix_compile_errors` need PRO or the free trial; `tia_compile` and **Compile PLC Software** stay FREE.
- **License check after an update** — the first start after an update asks the license server about the license once, so a renewal, changed PRO features or a revoked license arrive right away. **Privacy Policy 1.4** names the check.
- **License dialog: one button** — **Buy License** opens the license panel: buy a subscription, start the free trial or activate a license key.
- **Purchase wording** — PRO is sold as a monthly or yearly subscription that renews automatically until cancelled.

### Fixed

- **Hardware configuration in FREE** — the HW Config imports asked for their options and then failed for every device; they now show the license dialog first.
- **Project texts imported again** — a second **Import Languages & Project Texts** failed; the workbook is replaced now.
- **Project texts with warnings** — **Export Project Texts to TIA Portal** says how many texts TIA Portal did not take over and why, and opens TIA Portal's log.
- **Compare and skip identical with AutomationML** — an unchanged `.aml` file is skipped now, like an `.xml` file.
- **License messages for AI agents and scripts** — a PRO function in FREE answered with the bare code `LICENSE_REQUIRED`; the answer now says what is missing and how to activate a license.
- **CLI Bridge row in FREE** — shows `On (PRO)`, since the CLI bridge needs PRO.
- **Project tree** — an HMI device no longer offers PLC commands, and the commands of tree nodes are no longer in the Command Palette.

## [4.2.0] - 2026-10-17

### Fixed

- **License panel: the FREE vs PRO table** — it listed the hardware configuration export as FREE. The table now shows what the license check does: the hardware configuration is PRO in both directions, the MCP server offers the FREE operations, and the CLI bridge and **Prepare Workspace** are PRO.

### Changed

- **README: FREE and PRO** — a link to [www.cmsoft.com.pl](https://www.cmsoft.com.pl) and a table of what FREE covers and what PRO adds.

## [4.1.0] - 2026-10-17

### Added

- **The user manual inside the extension** — **CMsoft Import for TiaPortal: Open User Manual** shows the manual in VS Code, offline; **Search the User Manual** opens a chapter or section. The manual also opens from the *Get Started* walkthrough, the empty **Project Structure** view and **Open Help** after a failed connection. **Help: CMsoft Manuals…** and the **CMsoft** status bar item list the manuals of all installed CMsoft extensions.
- **Preview before anything is deleted in TIA Portal** — the exports to TIA Portal list the TIA objects missing in the workspace first and delete them only after **Delete in TIA Portal**.
- **Audit log of deletions** — every deletion in TIA Portal is recorded in `<workspace>/.tia/audit.log`.
- **Reinitializing data blocks during a PLC download** — when a download needs to reinitialize data blocks (the PLC stops and their values, retain data included, are reset to the start values), the row **DB Reinit on Download** of the **Connection** view (setting `tiaImport.lmTools.reinitializeDataBlocks`) decides: **Never**, **Ask** (default) or **Always**. *Ask* asks you in VS Code, never the AI model. Before, such a download always failed.
- **A failed connection says why** — when **Connect** cannot attach to TIA Portal (TIA Portal Openness not installed, user not in the *Siemens TIA Openness* group, …), a message shows the reason with **Open Help** and **Show Logs**.
- **License panel** — in English; with an active license it shows *Your license* with **Extend license** and **Cancel subscription**. When buying you choose a monthly or yearly subscription that renews automatically and enter the company and country for the license. Every purchase has a 14-day money-back guarantee, and each license covers one computer ([Terms of Sale](TERMS.md)). The **CMsoft** status bar item replaces *TIA: PRO / FREE* and lists the licenses of all installed CMsoft extensions.
- **Prepare Workspace next to other CMsoft extensions** — the agent instructions are in files named after the extension, and `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.gitignore` and `Tools/README.md` get a section of their own, so one workspace can hold the instructions of several CMsoft extensions. Running it again updates only that section and those files; your own text stays.
- **`tiaImport.lmTools.allowOutputOutsideWorkspace`** — the AI tools write exports only into the open workspace folders unless this setting allows other folders.

### Changed

- **New name: CMsoft Import for TiaPortal** — formerly *TIA Portal Import*. The commands, views, the Output channel, the walkthrough, the chat participant (still `@tia`) and the MCP server carry the new name; the extension ID, the settings and the files it writes stay the same. The companion extensions are now *CMsoft Viewer for TiaPortal* (formerly TIA Viewer) and *CMsoft Import for Step7* (formerly Step7 Import/Export).
- **New icons**.
- **Agents delete nothing unless asked** — `tia_import_folder` and `tia_import_unit` keep TIA objects without a local file unless the call says `deleteOrphans: true` (`tia_import_unit` deleted them by default before), and then they always ask.
- **One TIA Portal operation at a time** — the commands, Copilot, `@tia`, MCP and the CLI bridge wait for a running operation instead of running in parallel; a busy TIA Portal is reported as busy, not as lost.
- **Native module repair asks first** — when the native module does not load in a new VS Code version, the extension asks before it downloads the matching package from npm.
- **`tia_export_hw_config` without `includeSubnets`** — the option never had an effect.
- **The CMsoft shop has its own address** — <https://shop.cmsoft.com.pl>.
- **Disclaimer of liability** — the user manual and the README sum up the disclaimer of the End User License Agreement, and the *Get Started* walkthrough has a step **Work safely**: imports, exports and PLC downloads are at your own risk, and code written by an AI assistant is not reviewed or verified by CMsoft. `@tia` and the instructions of **Prepare Workspace** tell assistants to leave safety programs alone unless you confirm an independent review. The terms of the documents are unchanged.

### Removed

- The setting `tiaImport.license.deliveryMode` — the license panel offers the ways to buy directly.

### Fixed

- **A source with an error was imported as an empty block** — an `.scl`, `.db` or `.udt` file with a syntax error (for example a member named `Counter`) was reported as imported while TIA Portal created the data block or data type empty — also in place of an existing one. The export of such a file now fails with TIA Portal's message and line, and TIA Portal stays unchanged. Errors in the code of an FB, FC or OB still import the block and show up when compiling.
- **Importing a block file deleted an unrelated block** — a file such as `Pump_Station_DB.db` whose block did not exist yet could be taken for the block `Pump_Station`, which was deleted. The target is now only the block named like the file or named inside it.
- **The export to TIA Portal could delete blocks that still existed in the workspace** — for example a block whose file name has a number suffix, or every object of a group whose folder was empty or could not be read. Fixed; know-how protected and system blocks are never deleted.
- **`overwriteExisting: false` still overwrote changed objects** — it now leaves every object that exists in TIA Portal unchanged and only creates the missing ones.
- **Check and overwrite differences stopped at a LAD block** — the export of `Main.scl` failed for the LAD `Main [OB1]` of every new project. A block in LAD, FBD, GRAPH, CFC or SFC now counts as different and is replaced; know-how protected and fail-safe blocks are kept and reported.
- **Software Units** — the export of a unit no longer fails without a reason when the unit has an empty `PLC data types` folder or tag tables as `.xlsx`, the `.xlsx` tag tables of a unit reach TIA Portal now, and a folder named "Units" elsewhere is no longer taken for a Software Unit.
- **Unchanged `.xlsx` tag tables rewritten on every export** — unchanged tables are skipped now, and a Software Unit table keeps its *Published* state.
- **`@tia` ran no tools** — the chat participant now runs the tools the model calls, with the confirmations in the chat, and offers every TIA tool.
- **A busy TIA Portal was reported as a lost connection** — after a long project load, or while TIA Portal showed a dialog, operations failed and the extension even disconnected. The connection check now waits up to 30 seconds and disconnects only when the session is really gone; `tia_connect` then reconnects.
- **AI tools** — every TIA tool says in the chat what it does (for example *Export block "Main" of "PLC1"*) instead of showing its raw input; failed imports name the failing items; `tiaImport.lmTools.maxFixIterations` limits `tia_fix_compile_errors` in Copilot too; device and project exports over MCP and the CLI no longer wait for a question nobody sees; and `tia_export_cross_references` writes to the device export folder.
- **Compile errors of PLCs in TIA device folders did not reach PROBLEMS** — fixed.
- **Cross-reference export wrote empty records** — every line of `cross-references.jsonl` was `{}`; export the cross-references again to replace such files.
- **WinCC Unified export failed for screens and tag tables inside groups** — fixed.
- **The rows of the Connection view did not follow the Settings editor** — they update at once now.
- **The *Get Started* walkthrough was never shown** — it is now.
- **Messages** — a missing component for the selected TIA Portal version names the version instead of saying *edge-js is required*, and groups TIA Portal could not read are reported as warnings instead of vanishing from the tree.
- **Local servers (MCP, CLI bridge)** — requests from web pages or with a foreign `Host` header are refused (DNS rebinding), request bodies are limited to 10 MB, idle MCP sessions are closed after 30 minutes, and the `.tia` folder gets a `.gitignore` so session tokens are never committed.
- **Documentation without Node.js** — the README no longer lists Node.js and the .NET 8 runtime as requirements: the extension runs on the .NET Framework 4.8 of Windows and the runtime of VS Code. The CLI examples call the bridge from PowerShell or with the `tia` function of the user manual.

## [4.0.9] - 2026-09-24

### Added

- **TIA Portal instance picker on connect** — with several TIA Portal instances running, **Connect to TIA Portal** (and `tia_connect`) lets you choose one (project, process ID, mode); `tia_connect` also accepts a `processId`. With one instance it connects without asking, and a reconnect goes back to the same instance.

### Changed

- **Offline support for Electron 43 and 44** — the package includes the native module for Electron 39–44 (before: 37–42), so VS Code on Electron 43 also works offline. VS Code on Electron 37 or 38 needs an older version of the extension or a newer VS Code.

## [4.0.8] - 2026-09-23

### Changed

- **`.tia` state files only where needed** — the MCP server and the CLI bridge write their state file into the workspace only when it is used for TIA work (the copy in the global storage is always written); `tiaImport.mcp.writeWorkspaceStateFile` turns the workspace copy off. Stopping them removes an empty `.tia` folder.

## [4.0.7] - 2026-09-21

### Added

- **MCP server (Model Context Protocol)** — a localhost-only MCP server offers the same 26 `tia_*` tools as Copilot to any MCP client (VS Code, Claude Desktop, Cursor, your own agents). It is on by default (`tiaImport.mcp.enabled`); VS Code 1.99+ finds it automatically, other clients read the address and token from `.tia/mcp.json`. `tia_download_to_plc` stays blocked unless `tiaImport.lmTools.allowPlcDownload` allows it, and PLC credentials are always asked from you, never passed through the MCP client.

## [4.0.0] - 2026-09-21

### Changed

- **⚠️ License change: MIT → commercial End User License Agreement** — from version 4.0.0 the extension is proprietary commercial software under [`LICENSE.md`](LICENSE.md). Versions 3.1.85 and earlier remain under the MIT License. The extension package may be redistributed only by the Visual Studio Marketplace and the Open VSX Registry. Third-party components keep their own open-source licenses ([`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)). Files you export or edit with the extension remain yours.

### Added

- **[`LICENSE.md`](LICENSE.md)** — the End User License Agreement. Everything the extension imports, exports, converts or generates, AI-generated code included, is your responsibility and must be reviewed and tested before it reaches a machine.
- **[`TERMS.md`](TERMS.md)** — terms of sale for paid plans.
- **[`PRIVACY.md`](PRIVACY.md)** — privacy policy: no telemetry, no usage analytics; project data, PLC programs and source code never leave your computer.
- The extension requires a trusted, non-virtual workspace.

## [3.1.84] - 2026-09-16

### Fixed

- **Single-block export wrote into a duplicated `Program blocks\Program blocks` folder** ([#11](https://github.com/cmariusz/TiaImportExport.VSExt/issues/11)) — and importing such a file again could put the block into a wrong group. Fixed.

## [3.1.83] - 2026-09-15

### Added

- **Companion extensions wizard** — after an installation or update a checklist offers the companion extensions TIA Viewer (checked) and Step7 Import/Export (unchecked); each is offered once. **Install Companion Extensions** opens it again.

## [3.1.81] - 2026-09-05

### Fixed

- **Single-block export through the CLI bridge or the AI tool failed with *Could not find device/PLC path*** ([#9](https://github.com/cmariusz/TiaImportExport.VSExt/issues/9)) — fixed.

## [3.1.80] - 2026-08-27

### Added

- **Download to PLC** — the AI tool `tia_download_to_plc` loads the changes (default), the whole software, or hardware and software from TIA Portal into the PLC. It is blocked by default (setting `tiaImport.lmTools.allowPlcDownload`, row *PLC Download* of the Connection view), and every download needs your confirmation. When the PLC asks for credentials, you enter them in VS Code — never the model; they are neither logged nor stored. A failed download returns TIA Portal's complete messages.
- **`download_to_plc` in the CLI bridge** — the same for scripts; user name and password are parameters of the call.

## [3.1.71] - 2026-08-26

### Added

- **TIA Portal V17 support** — selectable in the version picker. Functions that need a newer TIA Portal (cross-references, Software Units, WinCC Unified groups) say so, and the SD format falls back to XML.

## [3.1.70] - 2026-08-10

### Added

- **Technology objects in both directions** — **Import Technology Objects** (context menu of a device) writes the technology objects of a PLC (PID_Compact, motion axes, counters, …) to `Technology objects/` as `.xml`, with their groups as folders (V19+); **Import Device** and **Import Entire Project** include them. Exporting the files to TIA Portal writes them back, with comparison and the removal of deleted objects.

### Removed

- **Block viewer, HTML / web preview and ACT preview** — moved to the companion extension **[TIA Viewer](https://marketplace.visualstudio.com/items?itemName=MariuszCzyrnek.tia-viewer)** (now *CMsoft Viewer for TiaPortal*); their settings were removed.

## [3.1.60] - 2026-08-06

### Added

- **PLC data types as SCL sources (`.udt`)** — UDTs can be imported as `.udt` files and exported back to TIA Portal, in the order of their dependencies.

### Fixed

- **Sources of a Software Unit landed in the main PLC tree** — `.scl`, `.db` and `.udt` files go into the unit now, and a new `.udt` type is no longer deleted right after the import.

## [3.1.44] - 2026-08-04

### Added

- **Block viewer** — tooltips on the pins of called FB / FC blocks, STL networks as highlighted source text, and the interface of classic non-optimized DB sources.

## [3.1.40] - 2026-08-03

### Added

- **Web preview of a whole PLC** — **Generate Web Preview** on a PLC folder renders every block into standalone HTML pages with a navigator (`index.html`): folder tree, filter, two blocks side by side, dark and light theme; the tag tables get their own pages, sorted by address.
- **Resizable columns** in the interface table of the viewer.

### Fixed

- **Viewer tooltips** — comments of global DB members (also in GRAPH transitions) and the comments of GRAPH transitions are shown.

## [3.1.26] - 2026-08-03

### Added

- **Viewer tooltips for global tags and DB members** — comments from the exported tag tables and data blocks (an instance DB uses the comments of its FB); a tag without a comment shows its address.
- **"Open block" for calls through an instance DB** in `.s7dcl` sources.

## [3.1.7] - 2026-07-30

### Added

- **GRAPH in the block viewer** — GRAPH FBs are drawn as a sequence of steps, transitions, branches and jumps; a click on a transition shows its condition network, a click on a step its actions.

## [3.0.150] - 2026-07-25

### Added

- **Built-in LAD / FBD / SCL block viewer** — program blocks (SimaticML `.xml`, `.s7dcl` + `.s7res`) are shown as network diagrams in VS Code, with the block interface, operand tooltips, zoom and folding, in the colors of the VS Code theme.

### Changed

- **The built-in viewer is the default preview** — the SIMATIC Automation Compare Tool remains available as an option; the XML preview copy of `.s7dcl` files is off by default.

## [3.0.126] - 2026-07-22

### Fixed

- **The extension did not start after installing 3.0.123** — a file was missing from the package.

### Added

- **Self-repair of the native module** — files of the native module that went missing (broken installation, antivirus quarantine) are restored, instead of failing to connect to TIA Portal.

## [3.0.122] - 2026-07-21

### Fixed

- **HW Config import of GSD and distributed I/O devices failed with *Device '…' not found*** — devices whose name in the project tree differs from their technical name are found now.

## [3.0.121] - 2026-07-21

### Added

- **Names Windows forbids in file names** — **Import Block** and **Import Block Group** stop with a clear message when a TIA object name contains `\ / : * ? " < > |`.

### Fixed

- **An import no longer stops at the first failing block** — blocks, groups, tag tables, UDTs and watch tables with such names are reported one by one, with a hint to rename them in TIA Portal, and the import goes on with the rest.

## [3.0.114] - 2026-07-20

### Added

- **Timings in the log** — with **Log Details** on, the log shows how long each phase of connecting and of reading the project takes, and which devices are the slowest.

### Changed

- **Faster project selection** — the HMI structure is read when you first expand the HMI node, and the tag table, UDT and watch table lists are no longer read twice.

## [3.0.103] - 2026-07-18

### Added

- **Languages & resources** — a new node in the Project Explorer. **Import Languages & Project Texts from TIA** writes the language settings (`languages.json`) and the project texts as Excel workbooks for translation (one workbook on V21, one per language pair on V18–V20); **Export Project Texts to TIA Portal** writes a translated workbook back into the same project.
- **AI tools for languages and project texts** — `tia_get_project_languages`, `tia_export_project_texts` and `tia_import_project_texts`, also in the CLI bridge.

### Fixed

- **The connection to TIA Portal broke about 30 seconds after connecting** ([issue #5](https://github.com/cmariusz/TiaImportExport.VSExt/issues/5)) — fixed for good (completes the fix of 3.0.97); project selection reconnects when TIA Portal ended the session, and a broken connection is reported clearly.

## [3.0.97] - 2026-07-18

### Fixed

- **Project selection failed with `EngineeringObjectDisposedException` (TIA Portal V19)** ([issue #5](https://github.com/cmariusz/TiaImportExport.VSExt/issues/5)) — on large hardware configurations, after about 30 seconds. The device tree is read in one pass with fewer calls to TIA Portal, and project selection retries when TIA Portal ends its session.

### Thanks

- [@KaiserFranz-98](https://github.com/KaiserFranz-98) for the outstanding bug report in [issue #5](https://github.com/cmariusz/TiaImportExport.VSExt/issues/5).

## [3.0.63] - 2026-07-07

### Fixed

- **HMI screen import errors** — WinCC Unified devices that cannot be exported report a clear error instead of being skipped silently, and **Import HMI Screens** no longer shows an empty error message.

## [3.0.56] - 2026-06-22

### Fixed

- **HW Config of devices in TIA Portal folders** — written to `Devices/<Category>/<Folder>/<Device>/DeviceConfiguration`, keeping the folder hierarchy (also for IO devices).

## [3.0.46] - 2026-06-22

### Added

- **Export Software Unit to TIA Portal** — right-click a `Units/<Unit>/` folder to write the whole unit to TIA Portal V18+: the unit is created if needed and gets its properties from `_unit.json`, its blocks, data types and tags are imported, and objects that no longer exist locally are removed.
- **AI tool `tia_import_unit`** — the same for Copilot.

### Fixed

- **Devices in TIA Portal folders** — shown in the project tree under their folder and imported and exported to `Devices/<Category>/<Folder>/<Device>`, including their HW Config.
- **Software Units: tag tables as `.xlsx`** — `tiaImport.tagTableFormat` applies to Software Units too.
- **Toggle CLI Bridge** — works when the setting is defined in the workspace settings.

## [3.0.11] - 2026-06-17

### Changed

- **The CLI bridge is opt-in** — `tiaImport.cli.enabled` is off by default; turning it on or off takes effect at once.

### Added

- **CLI Bridge row in the Connection view** and **Start CLI Bridge** in the view title — turn the bridge on without opening Settings.
- **ACT preview: network actions** — **Open XML in network *N*** and **Clear logic in network *N*** next to **Remove network *N***.

## [3.0.0] - 2026-06-10

### Added

- **CLI bridge for scripts** — a localhost-only, authenticated JSON API for PowerShell, Python and other scripts (setting `tiaImport.cli.enabled`; address and token in `.tia/cli.json`): connect, open a project by its path (`open_project`), list devices and blocks, import, export, compile, diagnostics and cross-references. The workspace gets an example Python client in `Tools/`.

### Changed

- **The CLI block import follows the format settings** — `import_blocks` / `tia_import_blocks` use the configured export formats instead of XML.

## [2.0.146] - 2026-06-01

### Fixed

- **TIA Portal V18: project selection failed with `TypeLoadException`** on some installations with WinCC Unified — fixed.

## [2.0.144] - 2026-06-01

### Changed

- **Log Details** — available before connecting, and adds the warnings and errors of TIA Portal Openness to the log.

### Fixed

- **Failed project selection** — the log shows the error and the projects TIA Portal Openness can see.

## [2.0.141] - 2026-06-01

### Fixed

- **No empty IO device folders** are left after importing the HW configuration.

## [2.0.134] - 2026-05-29

### Fixed

- **Offline use** — without internet access the extension no longer tries to reinstall the native module; it says which VS Code versions the package supports.

### Changed

- **Smaller package**.

## [2.0.127] - 2026-05-28

### Fixed

- **ACT preview stayed on *Loading...*** after multiline network comments — fixed.

## [2.0.123] - 2026-05-28

### Fixed

- **ACT preview** — FBD operands are on one line again, and multiline network comments keep their line breaks.

## [2.0.119] - 2026-05-27

### Added

- **ACT preview** — variable comments in the tooltips, and quick toggles for Overview, Interface, Attributes and folding all networks.

### Changed

- **ACT preview** — more room for the diagram (the side panels are hidden by default), and long operand names are wrapped.

## [2.0.106] - 2026-05-11

### Added

- **Progress with percentage and time left** — the imports of a project, a device or a device category (also HW Config) show their progress in the notification and the status bar. The setting `tiaImport.importProgress.itemsPerSecond` adapts the estimate to a faster or slower PC.

## [2.0.99] - 2026-05-11

### Added

- **Compare with Git Revision in ACT** — compares two revisions of an `.xml` or `.s7dcl` block graphically in VS Code with the SIMATIC Automation Compare Tool.

## [2.0.88] - 2026-05-11

### Added

- **Outdated `.s7dcl` previews are detected** — the ACT preview warns when its XML copy is older than the `.s7dcl` / `.s7res` files; **Open Stale XML Anyway** opens it nevertheless.

## [2.0.70] - 2026-05-08

### Added

- **LAD / FBD preview of SimaticML files** — **Preview XML with Automation Compare Tool** (Explorer context menu) shows the networks of a block as TIA Portal does, with the installed SIMATIC Automation Compare Tool, in the VS Code theme and with full operand names.

## [2.0.0] - 2026-05-06

### Added

- **TIA Portal V18 support**.
- **Cross-references for AI** — `tia_export_cross_references` writes the cross-references of a PLC to `cross-references.jsonl`, `cross-references.csv` and `unused-symbols.csv` (TIA Portal V18+).
- **Setting `tiaImport.autoExportCrossReferences`** (`always` / `ask` / `never`, default `ask`) — cross-references after a device or project import; in `ask` mode the question is skipped after 5 s. TIA Portal can take several minutes to generate them, more than 10 on large PLCs.

## [1.0.223] - 2026-05-06

### Added

- **`CLAUDE.md` and `AGENTS.md`** — **Prepare Workspace** also writes instructions for Claude Code and other AI agents (Cursor, Aider, Codex, Gemini CLI, …) that share the Copilot rules; `CLAUDE.local.md` is git-ignored.

## [1.0.221] - 2026-05-06

### Added

- **Every UI workflow available to Copilot** — new tools `tia_export_project` (the whole project, optionally with the HW Config), `tia_import_hw_config` (HW Config from the workspace into TIA Portal) and `tia_refresh` (read the project structure again); `@tia` offers all 17 tools.

## [1.0.215] - 2026-05-04

### Added

- **Project library types** — **Import Library Types**, **Import Library Folder** and **Import Library Type** on the Library node write the types to `<project>/Library/Types/…` following the export format setting: LAD / FBD / STL as `.s7dcl` / `.s7res` (TIA Portal V20+), SCL as `.scl`, the other types as `.xml`. Master copies are not exported.

## [1.0.197] - 2026-04-30

### Added

- **TIA Portal version in the Connection view** — shows the selected version (V19 / V20 / V21) and switches it with a click; also the command **Select TIA Portal Version**.

## [1.0.172] - 2026-04-30

### Fixed

- **TIA Portal V19 / V20: the extension did not load** (*Could not load file or assembly 'Siemens.Engineering.Base, Version=21.0.0.0'*) — the extension now has a build for each TIA Portal version, and changing the version also resets a `tiaImport.tiaPortalPath` that pointed to the previous version.

### Changed

- **Default TIA Portal version: V21.**

## [1.0.171] - 2026-04-30

### Added

- **TIA Portal V19 and V20** besides V21 (`tiaImport.tiaPortalVersion`).

### Changed

- **SD format on V19** — LAD / FBD / STL blocks are imported as XML (`.s7dcl` needs V20), and exporting `.s7dcl` files to V19 stops with a clear message.

## [1.0.164] - 2026-04-27

### Added

- **CAx (AutomationML) format for HW Config** — the hardware configuration in both directions as `.aml` files; the **Format HW** row of the Connection view switches between XML and CAx (`tiaImport.hwConfigFormat`).

### Changed

- **CAx logs in the Output panel** instead of log files in the workspace, and **Import HW Config** of a device category follows **Format HW**.

## [1.0.141] - 2026-04-22

### Changed

- **More reliable project opening** when connecting, and a more stable order of blocks in the export to TIA Portal.

## [1.0.126] - 2026-03-17

### Fixed

- **`UserFiles/` is always created** in the workspace.

## [1.0.123] - 2026-03-16

### Fixed

- **Instance DBs showed false differences** when imported again from TIA Portal — only their start values are compared now.

## [1.0.102] - 2026-03-16

### Added

- **`Tools/` and `UserFiles/` in the workspace** — utility scripts with their descriptions, and a folder for their output (not imported into TIA Portal, not versioned).

## [1.0.101] - 2026-03-12

### Fixed

- **`.db` export with "Check and overwrite differences"** failed with *Sources from DB can only be exported when the target file has the extension '.db'* — fixed.

## [1.0.98] - 2026-03-11

### Added

- **Global data blocks as `.db` sources** — setting `tiaImport.dbExportFormat` (default `db`; instance DBs stay XML); **Export Blocks to TIA** writes them back.
- **Log Details** — the setting `tiaImport.showImportExportDetails` and a row in the Connection view switch the detailed section of the log on or off.

### Fixed

- **Blocks imported from `.db` files are no longer deleted** by the cleanup.

## [1.0.89] - 2026-03-11

### Fixed

- **Connect** selects the project at once when only one project is open, and single-PLC devices no longer show the PLC twice in the tree.

## [1.0.53] - 2026-02-18

### Changed

- Stability fixes.

## [1.0.0] - 2026-01-01

### Added

- Initial stable release
- TIA Portal ↔ VS Code in both directions through TIA Portal Openness
- Import of the whole project: blocks, tag tables, UDTs, watch tables, HMI, HW configuration
- Export to TIA Portal V21 with comparison and removal of deleted objects
- Export formats: XML (SimaticML), SD (`.s7dcl` / `.scl`), XLSX (tag tables)
- Project Explorer tree view with context menus
- Connection status in the status bar
- Workspace preparation with `.gitignore` and `.github/` templates
- Import in the order of dependencies (UDT → FB → FC → OB → DB)
- HMI support (screens, tags, connections)
- Hardware configuration import/export (XML, AML, CAx)
- Compile after export (Always / Ask / Never), compile errors in the PROBLEMS panel at their file and line
- Detection of know-how protected blocks
- Cancellation of long operations

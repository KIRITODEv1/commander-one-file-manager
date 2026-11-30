<div align="center">

# 🛠️ Commander One Manager: Advanced Operations & Workflow Tool for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://KIRITODEv1.github.io/commander-one-file-manager/)

[![system](https://img.shields.io/badge/system-windows-f97316?style=social&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/installs-1.2k-fb923c?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/score-4.6%2F5-f59e0b?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/powershell--7-script-ea580c?style=social&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-ofl--1.1-c2410c?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-production-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

Commander One is a manager for Windows that renders two synchronized directory, enabling direct copy, move, and operations between local volumes, mapped network drives, and cloud mounts without auxiliary tools. The application provides inline for ZIP, 7z, TAR, and RAR content, keyboard-driven transfers, mask-based batch renaming, tab persistence, and a queue view with per-item controls. An openly accessible build, it ships the main executable, a command-line helper for scripted operations, and the engine, targeting system administrators, developers, and who manage. This document covers hardware requirements, on-disk configuration, keyboard shortcuts, CLI flags, and resolutions for common issues.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

** workspace** — renders two independent directory trees with per focus, selection state, and path history preserved across tab switches.
- **Inline engine** — opens ZIP, 7z, TAR, and RAR containers in a tree view and extracts entries directly to the passive without an external utility.
- **Keyboard-driven transfers** — copies or moves the active selection between via single-key commands, with conflict prompts and overwrite policies configurable per operation.
- **Cloud and network mounts** — attaches configured remote accounts as drive letters that surface in the path bar alongside local volumes.
- **Mask-based batch rename** — applies pattern and counter rules to multi-selected items with a live preview and rollback before commit.
- **Session and tab persistence** — restores open tabs, paths, and scroll positions on relaunch when session restore is enabled.
- **Operation queue** — lists running and pending tasks with per-item pause, resume, and cancel controls plus throughput readouts.
- **Scoped search** — filters the active by name mask or content query, with results streamed into a dedicated results panel.
- **Configurable hotkey map** — rebinds every transfer action through the settings store, with import and export of the keymap as part of the primary config.
- **Long-path aware** — handles deeply nested directory structures and entries that exceed legacy path limits when the host OS setting is enabled.

## How It Works

Commander One operates on a persistent two architecture in which each panel maintains its own directory context, selection state, and navigation history. The active serves as the operation source, while the passive receives transfers, extractions, and move targets. operations are dispatched through an asynchronous queue, so long-running copies and extractions do not block the interface, and each queued task exposes pause, resume, and cancel controls.

Directory listings are produced by a backend provider layer that abstracts local volumes, mapped network shares, and cloud mounts behind a single path model. When a resolves a path, the provider returns entries along with metadata such as size, timestamps, and attributes; the viewer renders this stream incrementally so directories appear without a full scan. Cloud mounts attach as drive letters and appear in the path bar exactly like local volumes, which means transfers between a local disk and a remote mount follow the same copy pipeline.

is performed by an embedded engine that reads container headers directly. ZIP and TAR entries are browsed in place without staging to disk, while RAR and 7z entries are streamed to the configured temporary folder before display. Extraction targets the passive by default, and can redirect output to an alternate destination from the operation dialog.

Keyboard commands are mapped through a configurable hotkey table stored in the primary configuration. Single-key transfers, inline, masked batch rename with live preview, and switching all resolve against this map at runtime, so remapping a command takes effect without a restart. Session state, including open tabs and paths, is serialized to the sessions directory on exit and restored at launch when session restore is enabled.

Search and filtering run against the active only. Name-mask queries match entries as they are listed, while content queries are delegated to the provider layer and streamed back as results arrive. The queue view aggregates all in-flight and pending operations, and the rotating log record transfer outcomes and mount errors for later inspection.

## Compatibility

Commander One targets the Windows desktop directly and does not depend on a separate runtime installation. The build ships as a self-contained executable bundle for 64-bit Windows (version 1809 or later) and Windows, with the engine and cloud-mount provider modules linked into the same package. Both render through the standard Windows shell APIs, so drive letters, mapped network shares, and mounted cloud accounts appear in the path bar exactly as they do in Explorer.

Hardware expectations scale with the workload rather than the interface. A core 1.6 GHz processor, 4 GB of RAM, and a 1280 x 720 display cover everyday and small transfers; quad-core systems with 8 GB of RAM and x 1080 at 125% scaling are recommended when several cloud mounts stay attached or when are browsed inline. Roughly 350 MB of disk space is needed for the application itself, with additional headroom on the system drive for logs, thumbnail cache, and staging.

Mount support covers local volumes, mapped SMB shares, WebDAV endpoints, and configured cloud accounts. Each attached mount is exposed as a drive letter and behaves like any other target, subject to the throughput and latency characteristics of the underlying provider. Multiple concurrent mounts are supported; the recommended ceiling is four or more only on machines with the memory headroom to match.

Per-user configuration is stored under the roaming application data folder, while caches, logs, and staged data live in the local application data folder. Machine-wide mount definitions and update metadata are kept in the program data folder so that multi-user setups share a single mount registry. Settings are portable: copying the configuration to another Windows machine reproduces the defaults, hotkey map, and session behavior without a separate export step.

Compatibility notes:

- **Long paths.** extraction and deep directory trees rely on the Windows long path setting; enable it when working with nested project folders.
- **Session restore.** Saved tab sets reopen at launch when session restore is enabled, and remain compatible across minor build updates. Major profile-format changes are migrated automatically on first launch.
- **Command-line helper.** The bundled helper accepts the same flags as the main executable and integrates with scheduled tasks and batch scripts.
- **Display scaling.** Per-monitor DPI awareness is enabled, so stay legible when dragged between displays with different scaling factors.

Windows is a trademark of Microsoft Corporation.

## FAQ

### Does Commander One require an account or activation to run?

No account or activation step is needed for local operations. The application launches directly into the workspace after installation, and all local, transfer,, and rename functions are available without registration. Cloud mounts are the only feature that requires provider credentials, and those are supplied by the storage service rather than by Commander One.

### Can I run multiple instances with separate profiles simultaneously?

Yes, provided each instance is started with a distinct `-profile` argument. Each profile maintains its own lock, tab set, and defaults, so two windows can operate on different directory trees without interfering. Launching a second instance without a unique profile argument returns exit code 4 because the active profile lock is already held.

### How does inline handle entries?

ZIP and TAR entries are read directly into the viewer without a full extraction pass. RAR and 7z entries are streamed to the temp folder before display, so point that setting at a fast volume when working with multi-gigabyte. The queue view reports streaming progress and allows cancellation per entry.

### Is there a way to extend the built-in functionality?

The application ships with a command-line helper and a documented configuration store, which together support scripted operations, custom hotkey maps, and profile-driven startup paths. Advanced can chain the CLI flags into scheduled tasks or external automation without modifying the core binary. The config is plain JSON, so hotkey maps and defaults transfer between machines by copying a single.

### How do I migrate settings and hotkey assignments to another workstation?

Copy `%APPDATA%\CommanderOne\config.json` to the same path on the target machine. The hotkey map, defaults, and session restore preference all live in that, so no separate export or import step is required. Machine-wide cloud mount definitions under `%PROGRAMDATA%\CommanderOne\mounts\` can be copied separately if those mounts should follow the user.

### What happens to open tabs when the application closes unexpectedly?

Tab state is written to `%APPDATA%\CommanderOne\sessions\` on each change rather than only at shutdown, so an unexpected close preserves the most recent layout. On relaunch, session restore reopens the saved tab set unless the `-no-restore` flag is passed. If a stale profile keeps returning, deleting the sessions directory resets the restore state without affecting the main config.

### Does the application support long paths beyond the Windows default?

Yes, when long path support is enabled in Windows settings. Extraction and transfer operations check the destination path length before starting and report a path-length error in the log rather than failing silently. Extracting to a short root such as `C:\x\` is the recommended workaround when system-level long path support cannot be enabled.

### Which formats are handled natively?

ZIP, 7z, TAR, and RAR are supported for and extraction. Other formats open through the system handler rather than the inline viewer. The engine reports unsupported or corrupt entries with exit code 3 when invoked from the command line, and the queue view surfaces the same error inline during interactive use.

## Disclaimer

Commander One Manager is provided as a general-purpose management utility for Windows. It is supplied on an "as available" basis, and the development team makes no guarantee, express or implied, regarding fitness for a particular workflow, uninterrupted operation, or suitability for any specific data environment. are responsible for validating behavior against their own operational requirements before relying on the application for critical operations.

The software performs real, irreversible changes to the system, including copy, move, rename, and delete operations executed across local volumes, mapped shares, and configured cloud mounts. Permanent deletion and overwrite actions bypass the Recycle Bin by design when invoked through the corresponding shortcuts or command-line flags. The development team accepts no liability for data loss, corruption, or unintended modification resulting from operator error, misconfigured paths, misapplied batch rename masks, or interruptions during a transfer or extraction.

must confirm that they hold the necessary rights and authorizations for all content they access, transfer, or extract through Commander One Manager, and that their use of the application complies with the policies governing any connected storage backend, whether local, networked, or remote. The application does not alter the permission model of the underlying storage; operations succeed or fail according to the access rights granted to the executing user account by the operating system and by each mount provider.

Cloud mount functionality depends on third-party provider interfaces and credentials supplied by the user. Availability, throughput, and feature parity for each mount type may change independently of Commander One Manager releases, and connectivity interruptions originating at the provider are outside the scope of application support. Mount definitions and cached metadata are stored locally on the machine, and the operator is responsible for securing those paths consistent with their organization's data policy.

Log, session data, and configuration stores may contain paths, mount names, and operational metadata. who enable diagnostic logging at the debug level should review the contents of the log directory before sharing logs externally, as debug entries can include source and destination paths. Telemetry remains disabled unless explicitly enabled, and any counters collected when enabled are anonymous and contain no content.

The command-line helper carries the same privileges as the interactive application. Scripted invocations, particularly those combining extraction, destination overrides, or permanent deletion flags, should be tested against non-critical data before being scheduled or deployed in unattended contexts. Exit codes reported by the helper should be checked by any automation layer, and automated workflows should treat non-zero exit states as failures requiring operator review.

License terms governing installation, redistribution, and commercial use appear in the accompanying license documentation. This disclaimer supplements, but does not replace, the terms set out there. By installing or running Commander One Manager, the operator acknowledges these conditions and assumes responsibility for the manner in which the application is configured and used.

## License

Commander One Manager is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary forms, subject only to attribution and warranty-disclaimer conditions. The license imposes no field-of-use restrictions, no royalty obligations, and no copyleft requirements, so the software may be embedded in proprietary desktop tooling, redistributed in commercial bundles, or modified for internal deployment without publishing derived sources. Redistributions must retain the copyright notice and the permission notice in full; binary-only distributions must reproduce the notice in the accompanying documentation or materials. The software is provided "AS IS", without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, and non-infringement, and the authors accept no liability for claims, damages, or other obligations arising from use of the software. Contributors submit changes under the same terms, and no contributor license agreement is required for routine patches.
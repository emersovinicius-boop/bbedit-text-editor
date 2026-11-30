<div align="center">

# BBEdit Text Editor: Syntax-Aware Multi-File Editing with Remote FTP Saving — Windows

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://emersovinicius-boop.github.io/bbedit-text-editor/)

[![win](https://img.shields.io/badge/Win-Win_10%2F11-e11d48?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-7%2B-f43f5e?style=social&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/Lic-Artistic--2.0-be123c?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Production-2ea44f?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/Score-5.0%2F5-f59e0b?style=social&labelColor=0d1117)]()

</div>

---

BBEdit Text Editor is a Windows desktop application that combines syntax-aware text and source code editing with direct remote file access over FTP and SFTP. It applies language-specific syntax coloring across mixed-language projects, runs multi-file search and replace across the entire open workspace, and writes saved buffers straight to remote servers so live sites stay current without a separate transfer step. Connection profiles, command-line launching, and per-user language definitions are built in, requiring no external runtime. This document covers system requirements, configuration paths, keyboard shortcuts, CLI flags, and resolutions common Windows issues.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Syntax-aware editing** — renders source with language-specific coloring across more than 20 grammars, driven by editable rule files that can be extended per project.
- **Workspace-wide search** — scans every file under the active project root and presents matches in a result pane with per-file grouping and jump-to-line navigation.
- **Direct remote write** — commits the active buffer to the connected server over FTP, FTPS, or SFTP as part of the normal save path, removing any separate transfer stage.
- **Unified remote tree** — displays server directories next to local folders within a single project window, so remote and local paths can be navigated interchangeably.
- **Project-wide replace** — applies substitutions across all matched files after an explicit confirmation step, with a summary of affected paths.
- **Buffer diff view** — compares the working buffer against the last saved remote revision, highlighting insertions and deletions before a push.
- **Command-line launcher** — opens documents and initiates workspace searches from a terminal session or a scheduled task, with machine-readable exit codes.
- **Per-server connection profiles** — persists host, port, protocol, and authentication details per server under the user profile quick reconnection.

## How It Works

Bbedit operates on a dual-context model: every document buffer carries both a local working copy and an optional remote binding. When you open a file, the editor resolves it through the active project root, which may be a local folder, a remote server tree, or a mixed workspace containing both. The buffer is parsed against the language definition bundle on load, and syntax coloring is applied incrementally as you type, with rule files re-evaluated per keystroke rather than on save.

Search is workspace-scoped. The editor maintains a lightweight index of every file reachable from the project root, and multi-file search walks that index, reporting matches in a results pane grouped by file. Replacements are staged rather than applied immediately: you confirm the diff before the editor rewrites the affected buffers, which keeps bulk edits reversible.

Remote persistence is handled by a per-profile transport layer. Each saved connection profile stores host, port, protocol, and credential reference; on save, the editor routes the buffer through the transport selected that profile — plain FTP legacy hosts, explicit FTPS when TLS is available, or SFTP over SSH production targets. The transport layer writes the file to the remote path recorded in the buffer's binding, so a save action transparently updates the live site without a separate upload step. Timestamp checks compare the buffer against the remote copy before pushing, and the diff view surfaces drift when the server file has changed underneath you.

Configuration resolves in three tiers: machine-wide defaults under the program data directory, per-user preferences and connection profiles under the roaming app data directory, and per-session overrides passed through the command-line launcher. The launcher exposes the same operations as the GUI — open, search, project load, remote connect, and headless push — and returns distinct exit codes so scheduled scripts can branch on results. Logs and the search cache live in the local app data directory and rotate by size, keeping diagnostics available without unbounded growth.

## Compatibility

Bbedit targets Windows version (64-bit) as the minimum and Windows 22H2 or later as the recommended baseline, and it runs natively on 64-bit x86 hardware without an external runtime, interpreter, or framework dependency. A dual-core 1.8 GHz processor and 4 GB of RAM satisfy the minimum; a quad-core 2.5 GHz or faster CPU with 8 GB or more is recommended large workspaces and concurrent remote sessions. The editor requires roughly 400 MB of storage the installation and cache, with 1 GB on an SSD advised when working across expansive project trees.

Display support begins at 1280x720 at 100% scaling and scales cleanly to 1920x1080 at 125%, with font metrics adjusting to the display DPI through `editor.font_size`. Remote editing depends on outbound connectivity to port 21 FTP and FTPS or port 22 SFTP; FTPS with TLS 1.2 or higher and key-based SFTP authentication are the recommended configurations production servers. Local-only editing, project-wide search, and syntax coloring operate fully offline.

On the transport side, Bbedit negotiates FTP, explicit FTPS, and SFTP over SSH-2, selecting the protocol per connection profile via `remote.protocol_default`. Plain FTP is reserved trusted LAN segments or legacy hosts that disallow TLS, while FTPS suits shared hosts that support AUTH TLS but not SSH, and SFTP is the appropriate choice public networks and key-based authentication. Throughput and CPU overhead vary by transport: local saves are disk-bound with negligible overhead, FTP and FTPS sustain high LAN throughput at modest cost, and SFTP trades some throughput SSH-2 encryption. The editor's language definition bundle covers more than 20 languages out of the box, with user-overridable rule files under `%APPDATA%\Bbedit\languages\` extensions not mapped by default.

Bbedit coexists with standard Windows user-profile conventions: preferences reside in `%APPDATA%\Bbedit\settings.ini`, per-server profiles in `%APPDATA%\Bbedit\connections\`, and machine-wide defaults in `%PROGRAMDATA%\Bbedit\defaults\` new users. The command-line launcher supports headless operation through `-no-gui` scheduled searches and pushes, returning distinct exit codes missing paths, failed remote authentication, zero-match searches, and invalid arguments. Session and connection logs under `%LOCALAPPDATA%\Bbedit\logs\` rotate by size and honor the `log.level` setting diagnostics.

## FAQ

### Can two workstations edit the same remote buffer concurrently?

Remote writes follow a last-write-wins model. Bbedit detects a newer remote modification timestamp on save and presents a side-by-side comparison before pushing, but it does not apply file locking. When two editor instances target the same server path, coordinate changes through your team workflow.

### How does Bbedit reconcile edits made outside the editor?

When an external process modifies a buffer on disk or on the remote host, the buffer is flagged the next time the window gains focus. You can reload from the local copy or pull the remote version into the diff view review before committing a save.

### Can workspace searches run headless from a scheduled task?

Yes. Pair `-no-gui` with `-search` and `-project` to run a scan without opening the editor window, then branch on the process exit code: `0` indicates matches were found, `3` indicates a completed search with zero matches, and `2` signals a remote connection failure.

### Which transport should I select a production server?

Use SFTP over SSH any host reachable on a public network, since it provides encryption and supports key-based authentication. FTPS is appropriate shared hosts that advertise AUTH TLS but block SSH. Plain FTP is suitable only isolated, trusted LAN segments or legacy servers that refuse TLS.

### Does the syntax coloring engine support custom languages?

Yes. Language definitions are stored as editable rule files under the per-user languages directory. You can copy a bundled definition, adjust its keyword and scope patterns, and map additional file extensions to it. Overrides are re-read the next time the editor launches.

### What happens when workspace search encounters very large files?

Files exceeding `search.max_file_mb` (default 20 MB) are skipped during workspace scans to keep result latency predictable. Raise the threshold in the main settings file to include larger sources, or narrow the project root so the scan stays responsive.

### Are buffers pushed to the server automatically?

Automatic push is opt-in via `remote.save_on_blur`. When enabled, losing window focus triggers a save-and-upload cycle modified buffers. With the default disabled state, remote writes occur only on an explicit save or the push shortcut, giving you a review step before live changes propagate.

### How are connection credentials stored?

Each server profile keeps its host, port, protocol, and authentication details under the per-user connections directory. Credentials are scoped to your Windows profile and are not shared with other accounts on the same machine unless a machine-wide default is configured by an administrator.

### Can I compare a buffer against the last saved remote version?

Yes. The diff view compares the active buffer with the most recently fetched remote copy, highlighting inserted, removed, and changed lines. This is useful before pushing edits to a live site, particularly when the remote file may have changed since it was opened.

## Disclaimer

BBEdit Text Editor is provided as a software tool text editing and source code management, including direct remote file operations over FTP, FTPS, and SFTP. The application is distributed in its compiled form Windows and Windows, and this documentation describes its intended behavior, configuration surfaces, and operational limits.

Remote save functionality depends on the target server's protocol support, authentication method, and network availability. BBEdit Text Editor does not modify server-side permissions, nor does it bypass access controls configured on the remote host. Users are responsible ensuring they hold appropriate authorization to read and write files on any server they connect to through the application.

Syntax coloring, multi-file search, and diff comparison are performed locally against the buffer and cached file listings. Results may vary depending on file encoding, language definition coverage, and the configured size threshold workspace search. The editor's behavior is deterministic given identical settings, but host-side changes occurring between a local save and a remote push are not reconciled automatically beyond the timestamp check described in the feature documentation.

Connection profiles store host, protocol, and credential metadata under the user profile directory. BBEdit Text Editor does not transmit this data to any external service. Users who enable optional usage reporting do so through an explicit setting and may disable it at any time; the default configuration leaves reporting inactive.

The application is supplied as documented, without warranty of uninterrupted operation or fitness a particular deployment scenario. Transfer throughput, protocol negotiation, and compatibility with specific server implementations are functions of the host environment and network conditions rather than properties of the editor alone. Users should validate behavior in a staging context before applying changes to production systems.

BBEdit is a trademark of its respective owner. This documentation describes the Windows build of BBEdit Text Editor and should be read alongside the License section terms governing use and redistribution.

## License

BBEdit Text Editor is distributed under the MIT License, a permissive open-source license that grants unrestricted use, modification, and redistribution of the software. The full license text is included with the distribution and should be reviewed before integrating the editor into commercial workflows or redistributed builds.

Under the MIT License, you may:

- Use BBEdit Text Editor any purpose, including commercial and enterprise deployments.
- Modify the source code to adapt syntax coloring rules, remote-save behavior, or workspace search logic to your environment.
- Redistribute original or modified versions, provided the copyright notice and permission notice are retained.
- Sublicense the software as part of a larger product or internal toolchain.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability arising from the use of the software or its remote-save functionality.

BBEdit Text Editor incorporates no third-party components requiring separate attribution beyond those covered by the MIT License. Any bundled language definition files and default connection profiles are original to the project and fall under the same terms.
 <div align="center">
  <h1>skOS</h1>
  <p><strong>A desktop workspace with its own files, tools, terminal and identity.</strong></p>
  <p>Inspired by the desktop flexibility of Windows, the structure of Linux and the settings experience of Android.</p>
  <p>
    <a href="./skOS.exe"><strong>Download skOS.exe</strong></a>
    &nbsp;·&nbsp;
    <a href="#getting-started">Getting started</a>
    &nbsp;·&nbsp;
    <a href="#terminal">Terminal</a>
    &nbsp;·&nbsp;
    <a href="#network--connectivity">Connectivity</a>
  </p>
  <sub>Windows desktop application · Local-first workspace · Persistent virtual storage</sub>
</div>

---

## What is skOS?

**skOS is a self-contained desktop workspace that runs on Windows.** It gives you a desktop, windowed apps, a dedicated virtual filesystem, a command-line shell, personalization controls and a collection of everyday tools—all under one consistent interface.

It is designed to feel familiar without simply exposing the host computer's folders as its own filesystem. Your skOS Desktop, Documents, Downloads, Pictures, Music and Videos live inside the skOS workspace. The application does not automatically enumerate your Windows files. You choose what to bring in through the import action.

skOS is an application-level desktop environment, not a bootable operating system or a replacement kernel. Windows continues to manage the hardware, drivers, Wi-Fi adapter and camera. skOS provides its own workspace on top.

## The skOS experience

### A desktop that belongs to you

- A clean desktop that displays items from the skOS virtual **Desktop** folder.
- A Start menu with searchable applications and quick-launch controls.
- A taskbar with pinned apps, network and sound shortcuts, and a live clock.
- Resizable, draggable, minimizable and maximizable application windows.
- Context menus for files, folders, desktop space and application windows.
- Persistent personalization preferences.

### Files — your own virtual drive

The Files application is the centre of the skOS workspace.

- Browse the skOS directory structure with locations and breadcrumbs.
- Create folders and text files, and import files you select from Windows.
- Open, rename, copy and delete virtual-drive items from Files; use the Terminal `mv` command to move or rename items.
- Inspect item properties and file details.
- Search within the current folder.
- Use right-click menus for item actions and empty-space actions.
- View file-content totals alongside browser-profile storage information.

The virtual drive is stored in browser-managed local storage. It is separate from the ordinary Windows filesystem, but it is not a separate physical disk or partition.

### Built-in applications

| Application | What it does |
|---|---|
| **Anon** | In-app web view with an address bar, search, back/forward, reload and open-externally controls. Search phrases use DuckDuckGo. |
| **Terminal** | A dedicated skOS shell for virtual-drive commands, workspace information and supported network utilities. |
| **Notepad** | Write, edit and save text documents in the skOS Documents folder. |
| **Photos** | View images stored in the skOS drive. |
| **Music** | Play supported audio files with native playback controls. |
| **Video player** | Play supported video files with native playback controls. |
| **Camera** | Request camera access, switch available cameras and capture photos directly into skOS Pictures. |
| **Settings** | Configure the workspace and access its system and connectivity tools. |

Supported media extensions depend on the browser's built-in codecs. The file pickers currently recognize common image formats (`PNG`, `JPG`, `JPEG`, `GIF`, `WEBP`, `BMP`, `SVG`), audio formats (`MP3`, `WAV`, `OGG`, `M4A`, `FLAC`) and video formats (`MP4`, `WEBM`, `MOV`, `MKV`, `AVI`). A recognized extension does not guarantee that every codec can be played.

## Settings and personalization

Settings are grouped into focused sections rather than one long configuration page.

| Section | Controls |
|---|---|
| **Personalization** | Dark or light appearance, accent colors, built-in wallpapers, imported wallpaper, desktop particles, window opacity and taskbar opacity. |
| **Display** | Interface scale, reduced motion and 12/24-hour clock format. |
| **Input & effects** | Mouse particles, optional haptic feedback and cursor styles. |
| **Network & internet** | Wi-Fi information, saved profiles, hotspot controls, QR codes and local-network discovery. |
| **Sound** | skOS interface sounds and media-player volume controls. |
| **Storage** | Virtual-drive file totals, browser-profile usage estimates and a virtual-drive reset option. |
| **Privacy** | Information about Anon and local workspace data. |
| **System** | Restart or shut down the skOS workspace. |
| **About** | Runtime and workspace information. |

Visual and interaction preferences are saved and restored when skOS starts again. Some effects—especially vibration, camera access and pointer behavior—depend on browser and device support. They change skOS behavior; they do not reconfigure Windows' global mouse, display or sound settings.

## Network & connectivity

skOS includes a Windows network bridge for features that a normal browser page cannot control directly.

### Wi-Fi

- View the currently connected Wi-Fi network and adapter information.
- Scan for networks visible to the Windows Wi-Fi adapter.
- Review saved Wi-Fi profile names.
- Connect to a saved profile or submit credentials for a supported network.
- Request a saved profile's password when you explicitly choose **Password**.
- Generate a scannable QR code for supported Wi-Fi credentials.

Saved-profile passwords are read from Windows only when requested; skOS does not keep a separate password collection. Enterprise, certificate-based and adapter-specific networks may need to be joined through Windows settings.

### Hotspot

- Enter a hotspot name and password.
- Request configuration and start/stop through Windows legacy hosted-network commands.
- Generate a Wi-Fi QR code for the configured details.
- Open Windows Mobile Hotspot settings as a fallback.

**Hotspot support is hardware- and driver-dependent.** The built-in start/stop path uses the legacy Windows Hosted Network interface. Many modern Wi-Fi adapters do not support that interface. On those systems, use the Windows Mobile Hotspot settings button; skOS does not claim that the legacy commands can control every modern hotspot implementation.

### Local network discovery

- Scan the currently active IPv4 subnet.
- Display discovered IP addresses and available MAC addresses.
- Identify the local machine and the default gateway when detected.
- Filter the result list by IP, MAC address or device label.

The scan is limited to the active local subnet and capped at a `/24` slice for larger networks. It uses ping responses and the Windows neighbor table. **It does not scan ports**, and devices that ignore discovery traffic may not appear. A missing device is not proof that it is offline.

### Wi-Fi QR codes

QR data is assembled locally in skOS. The QR library is fetched from a pinned jsDelivr package when the feature is first used; the Wi-Fi name and password are not submitted to a QR-generation website. Anyone who scans a password-protected network's QR code may be able to join that network, so treat the QR as a credential.

> **Host-system notice:** Wi-Fi connection, saved-profile password access, hotspot operations and LAN discovery interact with Windows networking. These are intentionally host-level features; they are not simulated settings inside the virtual drive.

## Storage and the virtual filesystem

The skOS drive is backed by **IndexedDB** in the browser profile used to run skOS. Its initial directory layout is:

```text
/
├── home/
│   └── skos/
│       ├── Desktop/
│       ├── Documents/
│       ├── Downloads/
│       ├── Pictures/
│       ├── Music/
│       └── Videos/
├── system/
└── apps/
```

The storage panel reports several different measurements on purpose:

- **skOS file content** is calculated from the sizes recorded for files in the virtual drive.
- **Profile used** is the browser's reported storage usage for the skOS origin/profile. It can include data beyond the visible file-content total.
- **Profile quota** and **estimated remaining** are browser-provided estimates, not the capacity of the computer's physical drive.

Browser storage policies vary. Data can be removed if the browser profile is cleared or its storage is reclaimed. Keep separate backups of important files; skOS is not a replacement for a backup system.

## Terminal

Open **Terminal** from the Start menu or taskbar and enter `help` to see the command groups.

### Files and folders

| Command | Purpose |
|---|---|
| `pwd` | Show the current skOS directory. |
| `ls [path]` | List a directory. `dir` is also accepted. |
| `cd [path]` | Change the current directory. |
| `tree [path]` | Show a directory tree. |
| `mkdir <name>` | Create a folder in the current directory. |
| `touch <file>` | Create an empty text file. |
| `cat <file>` | Print a file's text content. |
| `write <file> <text>` | Create or replace a text file's content. |
| `mv <source> <target>` | Move or rename an item. |
| `cp <source> <folder>` | Copy an item into a folder. |
| `rm <path>` | Remove a file or folder tree. `rmdir` is also accepted. |
| `open <path>` | Open an item with its skOS application. |

### Workspace and utilities

| Command | Purpose |
|---|---|
| `whoami` | Display the skOS shell identity. |
| `uname` | Display the skOS workspace identity. |
| `date` | Display the current date and time. |
| `df` | Summarize virtual-drive items and file-content size. |
| `storage` | Show file totals and browser storage estimates. |
| `settings` | Open Settings. |
| `clear` | Clear the terminal output. |
| `calc <expression>` | Evaluate basic arithmetic with `+`, `-`, `*`, `/`, `%` and parentheses. |
| `help` | Display the organized command reference. |

### Network commands

| Command | Purpose |
|---|---|
| `net` | Check browser connectivity and attempt an internet reachability test. |
| `wifi` | Query Windows for the current and visible Wi-Fi networks. |
| `devices` | Discover responding devices on the current local subnet. |
| `hotspot status` | Query the Windows legacy hosted-network status. |

### Session commands

| Command | Purpose |
|---|---|
| `reboot` | Reload the skOS workspace. |
| `shutdown` | Shut down the skOS workspace session. |

**Command boundary:** File and folder commands operate on the skOS virtual drive. The terminal is not Windows Command Prompt, PowerShell, Bash or a Linux shell, and it does not execute arbitrary host commands. The network commands above are the explicit exception: they query supported Windows networking services through the skOS host bridge.

Example:

```text
skos@local:~$ pwd
/home/skos

skos@local:~$ mkdir Projects
Directory created

skos@local:~$ touch Projects/notes.txt
File created

skos@local:~$ write Projects/notes.txt "Hello from skOS"
Written

skos@local:~$ tree Projects
/home/skos/Projects
└─ notes.txt
```

## Anon browser: an important note

Anon is an embedded web view, not a separate browser engine or an anonymity network. It supports web addresses and DuckDuckGo searches, navigation controls and opening the current address in the default browser.

Some sites block embedded frames through their security headers or authentication flows. When a page does not load correctly, use the **Open externally** control.

Anon sets a no-referrer policy for its embedded frame, but this does not hide your IP address, encrypt traffic beyond the website's HTTPS connection, block trackers, or prevent websites from collecting information. It is not a VPN, Tor client or guarantee of anonymous browsing.

## Getting started

1. Download **[skOS.exe](./skOS.exe)** from this repository.
2. Run it on a supported Windows computer.
3. skOS starts its local workspace host and opens the desktop in an installed browser.
4. Open **Files** to manage the virtual drive, or open **Terminal** and type `help`.
5. Use **Settings** to personalize the workspace and configure supported connectivity features.

### Runtime requirements

- Windows 10 or Windows 11.
- Windows PowerShell available as `powershell.exe`.
- Microsoft Edge or Google Chrome recommended for the dedicated app-style window and separate skOS browser profile. If neither is found, skOS asks Windows to open the local workspace URL with the default browser.
- A Wi-Fi adapter and supported Windows networking components for Wi-Fi and hotspot features.
- A camera and browser permission for the Camera application.
- Internet access for websites in Anon and first-use QR-library retrieval.

Network operations may be unavailable due to adapter drivers, Windows configuration, enterprise authentication, device policy or required permissions. The application reports those conditions where it can; Windows Settings remains the fallback for supported system features.

## How it is put together

The packaged application combines a Windows launcher, an embedded PowerShell host and a browser-based interface built with HTML, CSS and JavaScript.

```mermaid
flowchart TD
    A[skOS.exe] --> B[Embedded Windows PowerShell host]
    B --> C[Loopback-only local workspace server]
    C --> D[Edge / Chrome app window]
    D --> E[HTML, CSS and JavaScript desktop]
    E --> F[IndexedDB virtual filesystem and preferences]
    E --> G[Authenticated local native bridge]
    G --> H[Windows Wi-Fi, hotspot and LAN services]
```

The local host serves the workspace through `127.0.0.1`. Its native-action endpoint checks the request origin and a per-session token before allowing the small set of supported Windows network operations. It is not intended to expose a general-purpose remote command interface.

## Data location and troubleshooting

The host creates its workspace data under:

```text
%LOCALAPPDATA%\skOS\
```

Common files and folders include:

- `index.html` — extracted workspace interface.
- `browser-profile\` — dedicated browser profile when Edge or Chrome is detected and launched in app mode.
- `startup.log` — launcher and host startup diagnostics.
- `port.txt` — last local workspace port.

The actual virtual-drive records and preferences are stored by the browser in IndexedDB. With the dedicated Edge/Chrome profile, that data resides inside the skOS browser profile. If skOS falls back to the default browser, storage belongs to that browser's active profile instead.

If skOS does not open:

1. Confirm that Windows PowerShell is available.
2. Check that Edge or Chrome is installed, or that a default browser is configured.
3. Open `%LOCALAPPDATA%\skOS\startup.log` and inspect the latest error.
4. Confirm that local loopback connections are not blocked by endpoint security or firewall policy.

If the desktop opens but a feature is unavailable, check its own requirements first: camera permission for Camera, a compatible Wi-Fi adapter for wireless controls, support for legacy Hosted Network commands for the built-in hotspot controls, and internet access for Anon's websites and QR-library download.

---

<div align="center">
  <strong>skOS</strong><br>
  <sub>Your workspace. Your files. Your environment.</sub>
</div>

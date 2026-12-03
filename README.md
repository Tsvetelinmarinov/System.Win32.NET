<div align="center">

# System.Win32.NET

**A lightweight .NET library for selected Win32 capabilities and low-level operating-system operations.**

Build practical Windows functionality with a clean, static C# API — backed by source-generated native interop where direct OS access is needed.

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![Language](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)](https://learn.microsoft.com/dotnet/csharp/)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue)](LICENSE.txt)
[![Dependencies](https://img.shields.io/badge/External%20Dependencies-None-brightgreen)](#technical-overview)

</div>

---

## Overview

**System.Win32.NET** is a dependency-free class library targeting **.NET 10**. It brings together a focused set of low-level and operating-system features behind small, easy-to-use static C# APIs.

The library includes bit manipulation, unmanaged process-heap memory management, native Windows message boxes, console input/output, command launching, default-browser navigation, and shortcuts for opening built-in Windows utilities.

For native interop, the project uses **source-generated P/Invoke with `LibraryImport`**. Native declarations are separated from the public API, keeping the exposed surface simple while making the interop implementation easier to inspect and maintain.

## Key Features

- **Win32 interop** — access selected Windows APIs such as `MessageBoxW`, `HeapAlloc`, `HeapReAlloc`, `HeapFree`, `ReadConsoleW`, and `WriteConsoleW`.
- **Simple static APIs** — use focused entry points such as `MessageWindow.Show()`, `Memory.Allocate()`, and `Terminal.PrintLine()`.
- **Cross-platform helpers** — perform bit operations, launch shell commands, and open HTTP(S) links on supported platforms.
- **Platform-aware behavior** — Windows-specific functionality checks the operating system and reports unsupported platforms.
- **Layered interop design** — public APIs, internal cores, platform abstraction, and native declarations are separated in the interop-oriented modules.
- **No external package dependencies** — the project relies on the .NET runtime and operating-system APIs.
- **XML documentation** — XML documentation generation is enabled in the project configuration.

## Modules and Platform Support

| Module | Namespace | Platform | Description |
|---|---|---|---|
| `Bit` | `System32.BitOperations` | Cross-platform | Bit-level operations on `long` values: change a selected bit, invert all bits, or set all bits. |
| `MessageWindow` | `System32.GUI` | Windows | Display native Windows message boxes with configurable buttons and icons. |
| `Memory` | `System32.Memory` | Windows | Allocate, reallocate, and release unmanaged memory from the process heap. |
| `Launcher` | `System32.ProcessLauncher` | Windows, Linux, macOS | Pass a command to the platform C runtime's `system()` function. |
| `Terminal` | `System32.Terminal` | Windows | Read console input, write output, change console colors, and play a beep. |
| `WebBrowser` | `System32.Web` | Cross-platform* | Open an absolute HTTP or HTTPS URL in the system's default browser. |
| `WindowsApps` | `System32.WindowsAppsManager` | Windows | Launch built-in Windows tools and open File Explorer at a selected folder. |

\* `WebBrowser` uses `Process.Start` with shell execution. Successful browser launching depends on the operating system's configured default handler for HTTP(S) links.

> **Platform note:** The library targets `net10.0`, but not every module is available on every operating system. Check the platform column before calling an API. Windows-only modules throw `PlatformNotSupportedException` when their guarded functionality is used on a non-Windows platform.

## Technical Overview

### Architecture

The interop-oriented modules follow a layered design that separates the public API from native operating-system calls:

```mermaid
flowchart LR
    A[Public Static API] --> B[Internal Core and Factory]
    B --> C[Platform Abstraction Layer]
    C --> D[Interop Service - LibraryImport]
    D --> E[Native OS APIs]
```

| Layer | Responsibility |
|---|---|
| **Public API** | Exposes the static methods used by application code. |
| **Internal Core** | Implements the public contract and delegates work to the relevant platform layer. |
| **Platform Abstraction Layer** | Performs platform checks, validates inputs, converts managed values, and handles native results. |
| **Interop Service** | Contains the source-generated P/Invoke declarations for native functions. |

This diagram describes the native interop path used by modules such as `MessageWindow`, `Memory`, and `Terminal`. Other modules use managed .NET APIs or their own internal implementation where appropriate.

### Technical Stack

| Area | Implementation |
|---|---|
| Language | C# |
| Target framework | `net10.0` |
| Native interop | `LibraryImport` source-generated P/Invoke |
| Windows libraries | `kernel32.dll`, `user32.dll` |
| Cross-platform process calls | Platform C runtime `system()` |
| Nullable reference types | Enabled |
| Implicit usings | Enabled |
| Unsafe code | Enabled for native pointer interop |
| XML documentation | Generated during build |
| External NuGet dependencies | None |

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Windows for the Windows-only modules (`GUI`, `Memory`, `Terminal`, and `WindowsAppsManager`)

### Build from Source

```bash
git clone https://github.com/Tsvetelinmarinov/System.Win32.NET.git
cd System.Win32.NET
dotnet build System.Win32.NET.csproj --configuration Release
```

### Reference the Project

From the directory containing your application project, add a project reference:

```bash
dotnet add reference ../System.Win32.NET/System.Win32.NET.csproj
```

Alternatively, add a `ProjectReference` to your application `.csproj`:

```xml
<ItemGroup>
  <ProjectReference Include="../System.Win32.NET/System.Win32.NET.csproj" />
</ItemGroup>
```

### Reference the Prebuilt Assembly

A compiled assembly and its XML documentation file are included in `Compiled ready-to-use DLL/`.

```xml
<ItemGroup>
  <Reference Include="System.Win32.NET">
    <HintPath>path\to\Compiled ready-to-use DLL\System.Win32.NET.dll</HintPath>
  </Reference>
</ItemGroup>
```

Make sure the consuming application uses a compatible .NET runtime.

## Usage Examples

The examples below demonstrate the public API. Examples that call Windows-specific modules must be run on Windows.

### 1. Bit Operations — Cross-platform

The public `Bit` API operates on `long` values. Bit positions are zero-based, starting from the least significant bit.

```csharp
using System32.BitOperations;

long value = 0b_0000_1001;

long enabled  = Bit.ChangeBitAt(value, bitPosition: 1, BitState.Active);
long disabled = Bit.ChangeBitAt(value, bitPosition: 3, BitState.Inactive);
long toggled  = Bit.ChangeBitAt(value, bitPosition: 0, BitState.Switch);

long inverted = Bit.InvertAllBits(value);
long allOn     = Bit.SetAllBits(value, BitState.Active);
long allOff    = Bit.SetAllBits(value, BitState.Inactive);
```

`BitState` defines the operation applied to the selected bit:

| Value | Meaning |
|---|---|
| `Active` | Set the bit to `1`. |
| `Inactive` | Set the bit to `0`. |
| `Switch` | Toggle the bit between `0` and `1`. |

### 2. Native Message Boxes — Windows only

Display a standard Windows message box and handle the typed response:

```csharp
using System32.GUI;

Response result = MessageWindow.Show(
    message: "Do you want to continue?",
    title: "Confirmation",
    windowType: WindowType.WithButtonsYesNo | WindowType.WithQuestionMark);

if (result == Response.Yes)
{
    // Continue with the operation.
}
```

`WindowType` provides button-layout and icon constants. Combine a button constant and an icon constant with the bitwise OR operator. When omitted, the title and window configuration use the library's defaults.

Available response values include `OK`, `Cancel`, `Abort`, `Retry`, `Ignore`, `Yes`, `No`, `TryAgain`, and `Continue`.

### 3. Unmanaged Memory — Windows only

`Memory` provides direct access to the current process heap:

```csharp
using System32.Memory;

nint block = Memory.Allocate(256);

try
{
    // Use the unmanaged memory block here.

    // Reallocation may move the block, so always store the returned pointer.
    block = Memory.Reallocate(block, 512);
}
finally
{
    // Release the final pointer exactly once.
    Memory.Free(block);
}
```

> **Important:** This API provides manual unmanaged memory management. The caller is responsible for keeping pointers valid and releasing every allocated block. A pointer returned by `Reallocate` may differ from the original address. Do not use the pointer after it has been freed.

### 4. Process Launching — Windows, Linux, and macOS

`Launcher` passes a command string to the platform C runtime's `system()` function:

```csharp
using System32.ProcessLauncher;

Launcher.Launch("notepad.exe"); // Windows example
Launcher.Launch("ls -la");      // Linux / macOS example
```

The command is interpreted by the platform shell. The returned integer is the status reported by the underlying `system()` implementation; its interpretation may differ by platform.

> **Security note:** Only pass commands you trust. Avoid building shell command strings from unvalidated user input.

### 5. Console Input and Output — Windows only

`Terminal` provides console operations through Windows console APIs rather than `System.Console`:

```csharp
using System32.Terminal;

Terminal.ChangeTerminalColors(
    TerminalForeground.LightGreen,
    TerminalBackground.Black);

Terminal.PrintLine("Enter your name:");
string name = Terminal.GetLine();

Terminal.PrintLine($"Hello, {name}!");
Terminal.ResetColors();

Terminal.Beep(duration: 300, frequency: 1000);
```

`Print` and `PrintLine` accept an `object` and convert it to text. The color values are provided by `TerminalForeground` and `TerminalBackground`.

### 6. Default Web Browser — Cross-platform*

Open the default browser with a specific HTTP(S) address, or use the default home-page address:

```csharp
using System32.Web;

WebBrowser.Open("https://github.com");
WebBrowser.Open(); // Opens the library's default URL.
```

Only absolute `http` and `https` URLs are accepted by the URL validation logic.

\* Actual launching depends on the host operating system and its configured URL handler.

### 7. Built-in Windows Applications — Windows only

Launch common Windows utilities through one-line methods:

```csharp
using System32.WindowsAppsManager;

WindowsApps.OpenCalculator();
WindowsApps.OpenNotepad();
WindowsApps.OpenTaskManager();
WindowsApps.OpenFileManager(SystemFolders.Documents);
```

Available methods:

- `OpenCalculator()`
- `OpenNotepad()`
- `OpenPaint()`
- `OpenSnippingTool()`
- `OpenTerminal()` — opens Command Prompt
- `OpenPowershell()`
- `OpenTaskManager()`
- `OpenControlPanel()`
- `OpenServices()`
- `OpenRegistryEditor()`
- `OpenResourceMonitor()`
- `OpenFileManager(string? path = null)`

`SystemFolders` exposes common folder paths: `Desktop`, `Documents`, `Music`, `Pictures`, `Videos`, and `Windows`. When no path is supplied to `OpenFileManager`, it opens the Desktop folder.

## Error Handling and Usage Considerations

- **Platform availability:** Use the platform matrix above. Windows-only functionality reports unsupported platforms with `PlatformNotSupportedException` where the platform guard is implemented.
- **Bit positions:** Negative bit positions are rejected. Use zero-based positions within the width of the value type.
- **Bit states:** `ChangeBitAt` and `SetAllBits` expect a defined `BitState` value.
- **Unmanaged memory:** The caller owns the allocation lifecycle. Always release memory and never reuse a freed pointer.
- **Shell commands:** `Launcher` executes through the platform shell. Treat command strings as executable input and do not pass untrusted content directly.
- **Browser launching:** `WebBrowser` requires an absolute HTTP(S) URL and relies on the host's default URL handler.

## Project Structure

```text
System.Win32.NET/
├── BitOperations/                 # Bit manipulation API and implementation
├── GUI/                           # Native Windows message boxes
├── Interoperability/
│   ├── Helpers/                   # Shared interop constants and errors
│   ├── InternalServices/          # LibraryImport declarations
│   └── PlatformAbstractionLayer/  # Platform checks and native-call wrappers
├── Memory/                        # Process-heap memory management
├── ProcessLauncher/               # Cross-platform system() wrapper
├── Terminal/                      # Windows console input/output
├── Web/                           # Default-browser launching
├── WindowsAppsManager/            # Built-in Windows utility launchers
├── Compiled ready-to-use DLL/     # Prebuilt assembly and XML documentation
├── System.Win32.NET.csproj
├── System.Win32.NET.slnx
├── LICENSE.txt
└── README.md
```

## License

This project is distributed under the **Apache License 2.0**. See [LICENSE.txt](LICENSE.txt) for the full license text.

---

<div align="center">

**System.Win32.NET** · .NET 10 ·

</div>

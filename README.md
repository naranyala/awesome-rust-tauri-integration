# Rust Tauri Integration Possibilities

> A catalog of integration points, plugins, tools, and architectural patterns for Tauri applications.

[Tauri](https://tauri.app/) is a toolkit for building cross-platform desktop and mobile applications (Windows, macOS, Linux, Android, iOS) using a Rust backend and web frontend. Current major version: **v2.x** (requires Rust 1.77.2+). Tauri v2 added mobile support (Android/iOS).

---

## Table of Contents

- [Core Architecture](#core-architecture)
- [Configuration](#configuration)
- [Integration Patterns](#integration-patterns)
- [Capabilities & Permissions](#capabilities--permissions)
- [State Management](#state-management)
- [Event System](#event-system)
- [Window & Webview](#window--webview)
- [Menu System](#menu-system)
- [System Tray](#system-tray)
- [Asset Handling](#asset-handling)
- [Custom Protocol Handlers](#custom-protocol-handlers)
- [Official Plugins](#official-plugins)
- [Community Plugins](#community-plugins)
- [Rust Crate Ecosystem](#rust-crate-ecosystem-common-in-tauri)
- [Frontend Framework Integrations](#frontend-framework-integrations)
- [Type-Safe IPC Bindings](#type-safe-ipc-bindings)
- [Sidecar & External Binary Integration](#sidecar--external-binary-integration)
- [Updater](#updater)
- [Development Tools](#development-tools)
- [Testing & Debugging](#testing--debugging)
- [CI/CD & Distribution](#cicd--distribution)
- [Security Model](#security-model)
- [Platform Support Matrix](#platform-support-matrix)
- [Notable Applications](#notable-applications)
- [Resources](#resources)

---

## Core Architecture

### Core Crates
- [**tauri**](https://crates.io/crates/tauri) – Main framework crate
- [**tauri-build**](https://crates.io/crates/tauri-build) – Build-time code generation, permission schema generation
- [**tauri-cli**](https://crates.io/crates/tauri-cli) – CLI binary (`cargo tauri`)
- [**tauri-codegen**](https://crates.io/crates/tauri-codegen) – Compile-time config parsing, asset embedding/hashing/compression
- [**tauri-utils**](https://crates.io/crates/tauri-utils) – Shared utilities: config parsing, platform detection, CSP injection, asset management
- [**tauri-macros**](https://crates.io/crates/tauri-macros) – Procedural macros for `#[tauri::command]`
- [**tauri-plugin**](https://crates.io/crates/tauri-plugin) – Plugin infrastructure
- [**tauri-runtime**](https://crates.io/crates/tauri-runtime) – Runtime abstraction layer
- [**tauri-runtime-wry**](https://crates.io/crates/tauri-runtime-wry) – WRY-based runtime implementation

### Underlying Engines
- [**wry**](https://github.com/tauri-apps/wry) – Webview Rendering librarY; abstracts over WebView2 (Windows), WebKitGTK (Linux), WKWebView (macOS/iOS)
- [**tao**](https://github.com/tauri-apps/tao) – Cross-platform window creation (fork of winit)
- [**muda**](https://github.com/tauri-apps/muda) – Menu library
- [**tray-icon**](https://github.com/tauri-apps/tray-icon) – System tray icon management

### Less-Documented Core Features
- **`tauri::ipc::Channel`** – Cross-context data streaming
- **IPC Raw Payloads** – Bypass JSON serialization for large data; supports bson, protobuf, avro
- **`tauri::async_runtime`** – Tokio-based async runtime; `tauri::async_runtime::spawn()` for background tasks
- **`tauri::image`** – `Image`, `JsImage`, `include_img!` macro for compile-time image embedding
- **`tauri::path::PathResolver`** – Unified cross-platform path resolution
- **`tauri::is_dev()`** – Runtime dev mode detection
- **`tauri::DragDropEvent`** – Drag-and-drop event type (renamed from `FileDropEvent` in v2)
- **`tauri::Rect`**, **`tauri::EventId`** – New types in v2
- **Platform hooks** – `on_download`, `on_navigation`, `on_page_load`, `cleanup_before_exit`
- **`RunEvent::Reopen`** – macOS dock click event
- **`RunEvent::Opened`** – Deep link event
- **`start_resize_dragging`** / **`ResizeDirection`** – Custom window resize handling

---

## Configuration

### `tauri.conf.json` Top-Level Fields

| Field | Type | Description |
|-------|------|-------------|
| `identifier` | `string` | Reverse-domain notation (e.g., `com.example.app`). Used for bundle ID and webview data directory |
| `productName` | `string \| null` | App display name |
| `version` | `string \| null` | Semver or path to `package.json`. Falls back to `Cargo.toml` version |
| `mainBinaryName` | `string \| null` | Overrides output binary filename |
| `build` | `BuildConfig` | Build/dev settings |
| `app` | `AppConfig` | Runtime behavior, windows, security, tray |
| `bundle` | `BundleConfig` | Packaging targets, icons, resources |
| `plugins` | `object` | Plugin-specific configurations |

### `build` Sub-fields
`devUrl`, `frontendDist`, `beforeDevCommand`, `beforeBuildCommand`, `beforeBundleCommand`, `additionalWatchFolders`, `features`, `removeUnusedCommands` (strips unused plugin commands, requires tauri 2.4+), `runner`

### `app` Sub-fields
`windows` (array of `WindowConfig`), `security` (CSP, devCsp, pattern, capabilities, headers, assetProtocol, freezePrototype), `withGlobalTauri`, `trayIcon` (iconPath, id, iconAsTemplate, menuOnLeftClick, title, tooltip), `enableGTKAppId`, `macOSPrivateApi`

### `bundle` Sub-fields
`active`, `targets`, `icon`, `resources`, `externalBin`, `createUpdaterArtifacts`, `identifier`, `category`, `copyright`, `homepage`, `license`, `licenseFile`, `fileAssociations`, platform-specific configs (`android`, `iOS`, `linux`, `macOS`, `windows`)

### Key Config Changes from v1
`package` object removed; `productName`/`version` moved to top-level. `tauri` object renamed to `app`. `build.devPath` → `build.devUrl`. `tauri.bundle.updater` → `plugins.updater`. Bundle configs flattened.

---

## Integration Patterns

| Pattern | Description |
|---------|-------------|
| **Commands** | Rust functions callable from JS via `invoke()` |
| **Events** | Bidirectional event emitter (Rust ↔ JS) |
| **Plugins** | Modular Rust crates extending Tauri |
| **Sidecars** | Bundled external binaries |
| **Assets** | Embedded static files in binary |
| **Resources** | Platform-specific resource bundling |
| **Custom Protocols** | `tauri://` and custom URI schemes |
| **Window API** | Programmatic window management |

---

## Capabilities & Permissions

### Three-Layer Model

1. **Permissions** – On/off toggles for individual commands
   - Default: `<plugin>:default` (auto-added when plugin is installed via CLI)
   - Command-level: `<plugin>:<command-name>`
   - Identifiers: ASCII lowercase `[a-z]`, namespaced by plugin name, max 116 chars
   - Defined in **TOML only**: `src-tauri/permissions/<identifier>.toml`

2. **Scopes** – Parameter validation for commands (path/resource restrictions)
   - Defined within permission TOML: `[[scope.allow]]` and `[[scope.deny]]`
   - Support path variables (`$HOME`, `$RESOURCE`, etc.) and custom keys
   - Enforced at command implementation level in Rust

3. **Capabilities** – Attach permissions/scopes to specific windows/webviews
   - JSON or TOML files in `src-tauri/capabilities/`
   - Fields: `identifier`, `description`, `permissions`, `windows`, `webviews`, `platforms`, `remote` (`{ urls: [...] }`), `local` (boolean)
   - Auto-included if no explicit `capabilities` array in `tauri.conf.json`

### Permission TOML Structure
```toml
[[permission]]
identifier = "unique-id"
description = "Description"
commands.allow = ["cmd1", "cmd2"]

[[scope.allow]]
path = "$HOME/*"

[[set]]
identifier = "bundle-id"
permissions = ["plugin:read-files", "plugin:scope-home"]
```

### Custom Commands Restriction
All `#[tauri::command]` functions are globally accessible by default. To restrict, use `AppManifest::commands` in `src-tauri/build.rs`.

### Security Boundaries
Capabilities protect against frontend compromise, accidental exposure, and privilege escalation. They do NOT protect against: insecure Rust code, lax scope checks, WebView vulnerabilities, supply chain attacks.

---

## State Management

### Registration
State is registered in `Builder::setup()`:
```rust
.setup(|app| {
  app.manage(AppData { field: "value" });           // Immutable
  app.manage(Mutex::new(AppState::default()));      // Mutable
  Ok(())
})
```

### Accessing in Commands
Via `State<'_, T>` parameter injection:
```rust
#[tauri::command]
fn get_data(state: State<'_, AppData>) -> String {
  state.field.clone()
}
```

### Accessing via Manager Trait
`tauri::Manager` trait implemented by `App`, `AppHandle`, `Window`, `Webview`, `WebviewWindow`:
```rust
use tauri::Manager;
let state = app_handle.state::<Mutex<AppState>>();
```

### Key Rules
- State is stored as shared reference; use `std::sync::Mutex` for sync, `tokio::sync::Mutex` for async
- `Arc` not required – Tauri handles reference counting internally
- Type in `manage()` must **exactly** match type in `State<'_, T>` – mismatches cause runtime panic
- `AppHandle` is designed to be cheaply cloned and moved into threads/closures

---

## Event System

### Rust API (`tauri::Emitter` / `tauri::Listener` traits)
```rust
fn emit(&self, event: &str, payload: impl Serialize) -> Result<()>;
fn emit_to(&self, target: &str, event: &str, payload: impl Serialize) -> Result<()>;
fn listen<F>(&self, event: &str, handler: F) -> EventId;
fn once<F>(&self, event: &str, handler: F) -> EventId;
fn unlisten(&self, id: EventId);
```

### JavaScript API (`@tauri-apps/api/event`)
```typescript
async function emit(event: string, payload?: unknown, options?: { target?: string }): Promise<void>;
async function listen<T>(event: string, handler: (event: Event<T>) => void): Promise<UnlistenFn>;
async function once<T>(event: string, handler: (event: Event<T>) => void): Promise<UnlistenFn>;
```

### Scope
- `emit()` without target broadcasts to all webviews
- `emit_to(label, ...)` targets a specific window
- JS `listen()` is scoped to the calling webview context
- Rust `listen()` on a `WebviewWindow` captures events routed to that target
- Payloads must be JSON-serializable (`serde::Serialize`)

---

## Window & Webview

### Architecture Change in v2
`tauri::Window` / `tauri::WebviewWindowBuilder` for webviews with OS windows. `tauri::Webview` / `tauri::WebviewBuilder` for standalone webviews without their own OS window. This enables **multiple webviews within a single OS window** (unstable feature flag).

### Static Windows
Defined in `app.windows` array in `tauri.conf.json`. Each gets a `label` (defaults to "main").

### Runtime Window Creation (Rust)
```rust
let window = tauri::WebviewWindowBuilder::new(app, "label", tauri::WebviewUrl::App("page.html".into()))
    .title("My Window")
    .inner_size(800.0, 600.0)
    .build()?;
```

### Runtime Window Creation (JS)
```typescript
import { WebviewWindow } from '@tauri-apps/api/webviewWindow';
const win = new WebviewWindow('label', { url: 'page.html', width: 800, height: 600 });
```

### Permission Requirement
Requires `webview:allow-create-webview-window` in capabilities to create webview windows from frontend.

### Window Options (v2)
`label`, `url`, `width`, `height`, `x`, `y`, `minWidth`, `minHeight`, `maxWidth`, `maxHeight`, `resizable`, `maximizable`, `minimizable`, `closable`, `fullscreen`, `focus`, `visible`, `decorations`, `transparent`, `alwaysOnTop`, `alwaysOnBottom`, `center`, `skipTaskbar`, `shadow`, `title`, `titleBarStyle` ("Visible"/"Transparent"/"Overlay"), `hiddenTitle`, `acceptFirstMouse`, `contentProtected`, `incognito`, `devtools`, `javascriptDisabled`, `scrollBarStyle`, `backgroundThrottling`, `userAgent`, `backgroundColor`, `parent`, `dataDirectory`, `visibleOnAllWorkspaces`, `zoomHotkeysEnabled`, `windowClassname`, `windowEffects`, `tabbingIdentifier` (macOS), `useHttpsScheme`

### Platform-Specific Window Options
`additionalBrowserArgs` (Windows), `trafficLightPosition` (macOS), `allowLinkPreview` (macOS/iOS), `disableInputAccessoryView` (iOS), `browserExtensionsEnabled` (Windows)

### Window Identification
By `label` (unique string). `getAllWindows()` / `getCurrentWindow()` in JS. Cannot create two windows with the same label (runtime panic).

---

## Menu System

### Menu Item Types
`MenuItem` (standard), `CheckMenuItem` (toggleable), `IconMenuItem` (requires `image-ico` or `image-png` Cargo features), `PredefinedMenuItem` (Copy, Cut, Paste, Undo, Redo, SelectAll, Separator)

### Rust API
```rust
MenuBuilder::new(app)
    .text("file", "File")
    .check("autosave", "Auto Save", true)
    .separator()
    .copy()
    .build()
```

### JavaScript API
```typescript
import { Menu, MenuItem, Submenu, CheckMenuItem } from '@tauri-apps/api/menu';
const menu = await Menu.new({ items: [...] });
await menu.setAsAppMenu();
```

### Menu Events
Rust: `app.on_menu_event(move |app_handle, event| { event.id().0.as_str() })`. JS: `action` callback on item creation.

### Dynamic Updates
`.set_text()`, `.set_checked()`, `.set_icon()`, `.set_native_icon()`, `.set_accelerator()` on items.

### macOS Constraint
All top-level items must be inside a submenu. First submenu auto-maps to native "About" menu.

---

## System Tray

### Cargo Feature
`tauri = { version = "2", features = ["tray-icon"] }` (renamed from `system-tray` in v1).

### Creation
Rust: `TrayIconBuilder::new().build(app)?`. JS: `TrayIcon.new(options)` from `@tauri-apps/api/tray`.

### Options
`icon`, `menu`, `menuOnLeftClick` (default true), `id`, `tooltip`, `title`.

### Mouse Events
`Click`, `DoubleClick`, `Enter`, `Move`, `Leave`. Payload includes `type`, `button`, `buttonState`, `rect.position`. **Note:** `Enter`, `Move`, `Leave` are unsupported on Linux.

### Event Handlers
Rust: `.on_tray_icon_event(|tray, event| match event { TrayIconEvent::Click { button, .. } => ... })`. JS: `action` callback in options.

---

## Asset Handling

### Embedding Files
Via `bundle.resources` in `tauri.conf.json`:
- **Array syntax:** `["path/to/file.txt", "folder/"]` – copies to `$RESOURCE` dir. Supports globs (`"resources/**/*.md"`)
- **Object syntax:** `{"source/path": "target/path"}` – precise destination control

### Path Syntax
`dir/` copies recursively; `dir/*` non-recursively; `dir/**/*` all files recursively; `..` replaced with `_up_`.

### Accessing Embedded Files
Rust: `app.path().resolve("relative/path", BaseDirectory::Resource)`. JS: `resolveResource('relative/path')` from `@tauri-apps/api/path`.

### Asset Protocol
Controlled via `app.security.assetProtocol`: `{ enable: boolean, scope: string[] }`. Defines allowed path globs.

### Android Specifics
Resources packaged as APK assets, accessed via `asset://localhost/` URI prefix. Must use `fs` plugin.

---

## Custom Protocol Handlers

### Method
`register_uri_scheme_protocol` on `tauri::Builder`.

### Handler Signature
Returns `http::Response` directly (changed in v2 – no longer `Result<http::Response>`).

### Async Variant
`register_asynchronous_uri_scheme_protocol` added to prevent main thread blocking.

### Scheme Behavior
Windows and Android use `http` scheme instead of `https` for custom protocols.

### Cargo Feature
`custom-protocol` feature is deprecated/ignored. Use `#[cfg(not(dev))]` to detect production.

---

## Official Plugins

Source: [plugins-workspace](https://github.com/tauri-apps/plugins-workspace). All support Tauri v2. Platform support varies per plugin.

### System & Core
| Plugin | Crate | Function |
|--------|-------|----------|
| **autostart** | [tauri-plugin-autostart](https://crates.io/crates/tauri-plugin-autostart) | Launch at system startup |
| **cli** | [tauri-plugin-cli](https://crates.io/crates/tauri-plugin-cli) | CLI argument parsing via `clap` |
| **deep-link** | [tauri-plugin-deep-link](https://crates.io/crates/tauri-plugin-deep-link) | URL protocol handler registration |
| **localhost** | [tauri-plugin-localhost](https://crates.io/crates/tauri-plugin-localhost) | Local HTTP server in production |
| **log** | [tauri-plugin-log](https://crates.io/crates/tauri-plugin-log) | Logging via `log` crate |
| **os** | [tauri-plugin-os](https://crates.io/crates/tauri-plugin-os) | OS information |
| **process** | [tauri-plugin-process](https://crates.io/crates/tauri-plugin-process) | Current process info |
| **shell** | [tauri-plugin-shell](https://crates.io/crates/tauri-plugin-shell) | Spawn child processes |
| **single-instance** | [tauri-plugin-single-instance](https://crates.io/crates/tauri-plugin-single-instance) | Single app instance enforcement |

### File & Data
| Plugin | Crate | Function |
|--------|-------|----------|
| **dialog** | [tauri-plugin-dialog](https://crates.io/crates/tauri-plugin-dialog) | Native open/save/message dialogs |
| **fs** | [tauri-plugin-fs](https://crates.io/crates/tauri-plugin-fs) | File system access with scoped permissions |
| **sql** | [tauri-plugin-sql](https://crates.io/crates/tauri-plugin-sql) | SQL via `sqlx` (SQLite, MySQL, PostgreSQL) |
| **store** | [tauri-plugin-store](https://crates.io/crates/tauri-plugin-store) | JSON-based key-value persistence |
| **stronghold** | [tauri-plugin-stronghold](https://crates.io/crates/tauri-plugin-stronghold) | Encrypted storage (IOTA Stronghold) |
| **upload** | [tauri-plugin-upload](https://crates.io/crates/tauri-plugin-upload) | HTTP file upload from frontend |

### Communication
| Plugin | Crate | Function |
|--------|-------|----------|
| **http** | [tauri-plugin-http](https://crates.io/crates/tauri-plugin-http) | HTTP client (Rust-based) |
| **websocket** | [tauri-plugin-websocket](https://crates.io/crates/tauri-plugin-websocket) | WebSocket connections |

### UI & Window
| Plugin | Crate | Function |
|--------|-------|----------|
| **clipboard-manager** | [tauri-plugin-clipboard-manager](https://crates.io/crates/tauri-plugin-clipboard-manager) | Clipboard read/write |
| **global-shortcut** | [tauri-plugin-global-shortcut](https://crates.io/crates/tauri-plugin-global-shortcut) | System-wide keyboard shortcuts |
| **notification** | [tauri-plugin-notification](https://crates.io/crates/tauri-plugin-notification) | System notifications |
| **opener** | [tauri-plugin-opener](https://crates.io/crates/tauri-plugin-opener) | Open files/URLs in default apps |
| **positioner** | [tauri-plugin-positioner](https://crates.io/crates/tauri-plugin-positioner) | Window positioning presets |
| **updater** | [tauri-plugin-updater](https://crates.io/crates/tauri-plugin-updater) | In-app updates with signature verification |
| **window-state** | [tauri-plugin-window-state](https://crates.io/crates/tauri-plugin-window-state) | Persist window geometry |

### Mobile (Android/iOS)
| Plugin | Crate | Function | Platform |
|--------|-------|----------|----------|
| **barcode-scanner** | [tauri-plugin-barcode-scanner](https://crates.io/crates/tauri-plugin-barcode-scanner) | QR/barcode scanning | Android, iOS |
| **biometric** | [tauri-plugin-biometric](https://crates.io/crates/tauri-plugin-biometric) | Fingerprint/Face ID | Android, iOS |
| **geolocation** | [tauri-plugin-geolocation](https://crates.io/crates/tauri-plugin-geolocation) | GPS location tracking | Android, iOS |
| **haptics** | [tauri-plugin-haptics](https://crates.io/crates/tauri-plugin-haptics) | Haptic feedback | Android, iOS |
| **nfc** | [tauri-plugin-nfc](https://crates.io/crates/tauri-plugin-nfc) | NFC tag read/write | Android, iOS |

### Scope
| Plugin | Crate | Function |
|--------|-------|----------|
| **persisted-scope** | [tauri-plugin-persisted-scope](https://crates.io/crates/tauri-plugin-persisted-scope) | Persist filesystem scope across sessions |

---

## Community Plugins

Listed on the [official Tauri plugins page](https://v2.tauri.app/plugin/).

### Networking
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-tcp** | [crates.io](https://crates.io/crates/tauri-plugin-tcp) | TCP communication |
| **tauri-plugin-mqtt** | [crates.io](https://crates.io/crates/tauri-plugin-mqtt) | MQTT protocol |
| **tauri-plugin-graphql** | [crates.io](https://crates.io/crates/tauri-plugin-graphql) | GraphQL IPC bridge |
| **tauri-plugin-ota** | [crates.io](https://crates.io/crates/tauri-plugin-ota) | OTA updates via JS manifest |
| **tauri-plugin-shellx** | [crates.io](https://crates.io/crates/tauri-plugin-shellx) | Shell execution |

### Storage
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-cache** | [crates.io](https://crates.io/crates/tauri-plugin-cache) | Memory/disk caching |
| **tauri-plugin-libsql** | [github](https://github.com/HuakunShen/tauri-plugin-libsql) | libsql + encryption |
| **tauri-plugin-fs-pro** | [crates.io](https://crates.io/crates/tauri-plugin-fs-pro) | Extended filesystem ops |
| **tauri-plugin-sqlcipher** | [github](https://github.com/nicbarker/tauri-plugin-sqlcipher) | SQLCipher encrypted SQLite |
| **tauri-plugin-preferences** | [crates.io](https://crates.io/crates/tauri-plugin-preferences) | Native preferences API |

### Device Hardware
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-system-info** | [crates.io](https://crates.io/crates/tauri-plugin-system-info) | System information |
| **tauri-plugin-screenshots** | [crates.io](https://crates.io/crates/tauri-plugin-screenshots) | Screen capture |
| **tauri-plugin-battery** | [crates.io](https://crates.io/crates/tauri-plugin-battery) | Battery status |
| **tauri-plugin-native-camera** | [crates.io](https://crates.io/crates/tauri-plugin-native-camera) | Native camera capture |
| **tauri-plugin-device-info** | [crates.io](https://crates.io/crates/tauri-plugin-device-info) | Device hardware info |

### Serial & BLE
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-serialport** | [crates.io](https://crates.io/crates/tauri-plugin-serialport) | Serial port (RS-232/USB) |
| **tauri-plugin-serialplugin** | [crates.io](https://crates.io/crates/tauri-plugin-serialplugin) | Serial port v2 |
| **tauri-plugin-hid** | [crates.io](https://crates.io/crates/tauri-plugin-hid) | USB HID devices |
| **tauri-plugin-blec** | [crates.io](https://crates.io/crates/tauri-plugin-blec) | BLE client (btleplug-based) |

### Mobile Features
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-android-fs** | [crates.io](https://crates.io/crates/tauri-plugin-android-fs) | Android filesystem |
| **tauri-plugin-android-battery-optimization** | [crates.io](https://crates.io/crates/tauri-plugin-android-battery-optimization) | Battery optimization exemptions |
| **tauri-plugin-keep-screen-on** | [crates.io](https://crates.io/crates/tauri-plugin-keep-screen-on) | Prevent screen sleep |
| **tauri-plugin-intent** | [crates.io](https://crates.io/crates/tauri-plugin-intent) | Android/iOS intents |
| **tauri-plugin-ios-photos** | [crates.io](https://crates.io/crates/tauri-plugin-ios-photos) | iOS Photos library access |
| **tauri-plugin-mobile-sharetarget** | [crates.io](https://crates.io/crates/tauri-plugin-mobile-sharetarget) | Mobile Share Intent FIFO queue |
| **tauri-plugin-sharesheet** | [crates.io](https://crates.io/crates/tauri-plugin-sharesheet) | Android Sharesheet / iOS Share Pane |
| **tauri-plugin-in-app-review** | [crates.io](https://crates.io/crates/tauri-plugin-in-app-review) | Native rating prompts |
| **tauri-plugin-view** | [crates.io](https://crates.io/crates/tauri-plugin-view) | View/share files on mobile |

### Desktop/OS Features
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-nspanel** | [crates.io](https://crates.io/crates/tauri-nspanel) | macOS NSPanel |
| **tauri-nspopover-plugin** | [crates.io](https://crates.io/crates/tauri-nspopover-plugin) | macOS NSPopover |
| **tauri-plugin-decorum** | [crates.io](https://crates.io/crates/tauri-plugin-decorum) | Window decorations |
| **tauri-plugin-window-vibrancy** | [crates.io](https://crates.io/crates/tauri-plugin-window-vibrancy) | Vibrancy effects |
| **tauri-plugin-systray** | [crates.io](https://crates.io/crates/tauri-plugin-systray) | System tray |
| **tauri-plugin-clipboard-next** | [crates.io](https://crates.io/crates/tauri-plugin-clipboard-next) | Extended clipboard (text/image/html/rtf/files) |
| **tauri-plugin-clipboard-x** | [crates.io](https://crates.io/crates/tauri-plugin-clipboard-x) | Clipboard + change listener |
| **tauri-plugin-desktop-underlay** | [crates.io](https://crates.io/crates/tauri-plugin-desktop-underlay) | Window below desktop icons, above wallpaper |
| **tauri-plugin-dragout** | [crates.io](https://crates.io/crates/tauri-plugin-dragout) | macOS drag-out file promises |
| **tauri-plugin-macos-permissions** | [crates.io](https://crates.io/crates/tauri-plugin-macos-permissions) | macOS permission check/request |
| **tauri-plugin-nosleep** | [crates.io](https://crates.io/crates/tauri-plugin-nosleep) | Block OS power save |
| **tauri-plugin-theme** | [crates.io](https://crates.io/crates/tauri-plugin-theme) | Dynamic theme switching |
| **tauri-plugin-context-menu** | [crates.io](https://crates.io/crates/tauri-plugin-context-menu) | Native context menu |
| **tauri-plugin-prevent-default** | [crates.io](https://crates.io/crates/tauri-plugin-prevent-default) | Disable default browser shortcuts |

### Auth & Security
| Plugin | Source | Function |
|--------|--------|----------|
| **sentry-tauri** | [crates.io](https://crates.io/crates/sentry-tauri) | Error reporting (JS errors, Rust panics, crash minidumps) |
| **tauri-plugin-webauthn** | [crates.io](https://crates.io/crates/tauri-plugin-webauthn) | WebAuthn/Passkeys |
| **tauri-plugin-auth** | [crates.io](https://crates.io/crates/tauri-plugin-auth) | ASWebAuthenticationSession (iOS) |
| **tauri-plugin-iap** | [crates.io](https://crates.io/crates/tauri-plugin-iap) | In-app purchases (Android/macOS/iOS/Windows) |
| **tauri-plugin-keystore** | [lib.rs](https://lib.rs/crates/tauri-plugin-keystore) | Keychain/Keystore |
| **tauri-plugin-keygen** | [crates.io](https://crates.io/crates/tauri-plugin-keygen-rs2) | Keygen.sh licensing |
| **tauri-plugin-notifications** | [crates.io](https://crates.io/crates/tauri-plugin-notifications) | Push notifications (FCM/APNs) |

### Developer Tools
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-tracing** | [crates.io](https://crates.io/crates/tauri-plugin-tracing) | Structured logging, JS-to-Rust log bridging, flamegraphs |
| **tauri-plugin-aptabase** | [crates.io](https://crates.io/crates/tauri-plugin-aptabase) | Privacy-first analytics |
| **crabnebula-dev/devtools** | [github](https://github.com/crabnebula-dev/devtools) | Event inspection |
| **tauri-mcp-server** | [crates.io](https://crates.io/crates/tauri-mcp-server) | MCP server for AI |
| **tauri-remote-ui** | [crates.io](https://crates.io/crates/tauri-remote-ui) | Web app bundle as dev/test web page |

### RPC/IPC
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-awesome-rpc** | [crates.io](https://crates.io/crates/tauri-awesome-rpc) | WebSocket-based custom invoke |
| **taurpc** | [crates.io](https://crates.io/crates/taurpc) | Typesafe IPC wrapper |

### State Management
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-svelte** | [crates.io](https://crates.io/crates/tauri-plugin-svelte) | Persistent Svelte stores |
| **tauri-plugin-pinia** | [crates.io](https://crates.io/crates/tauri-plugin-pinia) | Vue Pinia persistence |

### Backend Runtimes
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-js** | [crates.io](https://crates.io/crates/tauri-plugin-js) | Electron-like JS backends (Bun/Node/Deno) via kkrpc |
| **tauri-plugin-python** | [crates.io](https://crates.io/crates/tauri-plugin-python) | Python in backend |

### Other
| Plugin | Source | Function |
|--------|--------|----------|
| **tauri-plugin-velesdb** | [crates.io](https://crates.io/crates/tauri-plugin-velesdb) | Vector database (semantic search, BM25+vector) |
| **tauri-plugin-network** | [crates.io](https://crates.io/crates/tauri-plugin-network) | Network info and scanning |
| **tauri-plugin-drpc** | [crates.io](https://crates.io/crates/tauri-plugin-drpc) | Discord Rich Presence |
| **tauri-plugin-thermal-printer** | [crates.io](https://crates.io/crates/tauri-plugin-thermal-printer) | Thermal printer support |
| **tauri-plugin-nostrnative** | [crates.io](https://crates.io/crates/tauri-plugin-nostrnative) | Nostr protocol support |
| **tauri-plugin-pldownloader** | [crates.io](https://crates.io/crates/tauri-plugin-pldownloader) | Cross-platform file downloading (mobile) |
| **tauri-plugin-frame** | [crates.io](https://crates.io/crates/tauri-plugin-frame) | Opinionated window decoration controls |
| **tauri-plugin-fullscreen** | [crates.io](https://crates.io/crates/tauri-plugin-fullscreen) | Fullscreen mode control |
| **tauri-plugin-float-window** | [crates.io](https://crates.io/crates/tauri-plugin-float-window) | Always-on-top window |
| **tauri-plugin-multiwindow** | [crates.io](https://crates.io/crates/tauri-plugin-multiwindow) | Multi-window management |
| **tauri-plugin-global-menu** | [crates.io](https://crates.io/crates/tauri-plugin-global-menu) | Native menu bar |
| **tauri-plugin-launcher** | [crates.io](https://crates.io/crates/tauri-plugin-launcher) | Open external apps |
| **tauri-plugin-dock** | [crates.io](https://crates.io/crates/tauri-plugin-dock) | macOS Dock API |

---

## Rust Crate Ecosystem (Common in Tauri)

Common crates used alongside Tauri for application development:

### Serialization & Data
| Crate | Purpose | Link |
|-------|---------|------|
| **serde** | Serialization framework | [crates.io](https://crates.io/crates/serde) |
| **serde_json** | JSON serialization | [crates.io](https://crates.io/crates/serde_json) |
| **toml** | TOML parsing | [crates.io](https://crates.io/crates/toml) |
| **chrono** | Date/time handling | [crates.io](https://crates.io/crates/chrono) |
| **uuid** | UUID generation | [crates.io](https://crates.io/crates/uuid) |

### Async & Concurrency
| Crate | Purpose | Link |
|-------|---------|------|
| **tokio** | Async runtime | [crates.io](https://crates.io/crates/tokio) |
| **async-trait** | Async trait support | [crates.io](https://crates.io/crates/async-trait) |
| **futures** | Future combinators | [crates.io](https://crates.io/crates/futures) |
| **dashmap** | Concurrent hashmap | [crates.io](https://crates.io/crates/dashmap) |
| **parking_lot** | Synchronization | [crates.io](https://crates.io/crates/parking_lot) |

### HTTP & Network
| Crate | Purpose | Link |
|-------|---------|------|
| **reqwest** | HTTP client | [crates.io](https://crates.io/crates/reqwest) |
| **hyper** | Low-level HTTP | [crates.io](https://crates.io/crates/hyper) |
| **axum** | Web framework | [crates.io](https://crates.io/crates/axum) |
| **tungstenite** | WebSocket | [crates.io](https://crates.io/crates/tungstenite) |

### Database
| Crate | Purpose | Link |
|-------|---------|------|
| **sqlx** | Async SQL | [crates.io](https://crates.io/crates/sqlx) |
| **rusqlite** | SQLite | [crates.io](https://crates.io/crates/rusqlite) |
| **redis** | Redis client | [crates.io](https://crates.io/crates/redis) |
| **tantivy** | Full-text search | [crates.io](https://crates.io/crates/tantivy) |

### File System
| Crate | Purpose | Link |
|-------|---------|------|
| **notify** | FS watching | [crates.io](https://crates.io/crates/notify) |
| **walkdir** | Directory traversal | [crates.io](https://crates.io/crates/walkdir) |
| **zip** | ZIP archives | [crates.io](https://crates.io/crates/zip) |
| **flate2** | GZIP compression | [crates.io](https://crates.io/crates/flate2) |

### Error Handling
| Crate | Purpose | Link |
|-------|---------|------|
| **anyhow** | App error handling | [crates.io](https://crates.io/crates/anyhow) |
| **thiserror** | Error derives | [crates.io](https://crates.io/crates/thiserror) |

### Logging
| Crate | Purpose | Link |
|-------|---------|------|
| **log** | Logging facade | [crates.io](https://crates.io/crates/log) |
| **tracing** | Structured logging | [crates.io](https://crates.io/crates/tracing) |
| **tracing-subscriber** | Log formatting | [crates.io](https://crates.io/crates/tracing-subscriber) |

### CLI
| Crate | Purpose | Link |
|-------|---------|------|
| **clap** | CLI argument parsing | [crates.io](https://crates.io/crates/clap) |
| **indicatif** | Progress bars | [crates.io](https://crates.io/crates/indicatif) |
| **colored** | Terminal colors | [crates.io](https://crates.io/crates/colored) |

### Cryptography
| Crate | Purpose | Link |
|-------|---------|------|
| **ring** | Crypto primitives | [crates.io](https://crates.io/crates/ring) |
| **rustls** | TLS | [crates.io](https://crates.io/crates/rustls) |
| **sha2** | SHA-2 hashing | [crates.io](https://crates.io/crates/sha2) |
| **aes-gcm** | AES-GCM encryption | [crates.io](https://crates.io/crates/aes-gcm) |

### Image/Media
| Crate | Purpose | Link |
|-------|---------|------|
| **image** | Image processing | [crates.io](https://crates.io/crates/image) |
| **symphonia** | Audio decoding | [crates.io](https://crates.io/crates/symphonia) |

### Testing
| Crate | Purpose | Link |
|-------|---------|------|
| **mockall** | Mocking | [crates.io](https://crates.io/crates/mockall) |
| **criterion** | Benchmarking | [crates.io](https://crates.io/crates/criterion) |

### Build Tools
| Crate | Purpose | Link |
|-------|---------|------|
| **cargo-bloat** | Binary size analysis | [github](https://github.com/RazrFalcon/cargo-bloat) |
| **cargo-deb** | Debian packages | [github](https://github.com/mmstick/cargo-deb) |

---

## Frontend Framework Integrations

### Project Templates
| Template | Stack | Source |
|----------|-------|--------|
| **create-tauri-app** | Vanilla/React/Vue/Svelte/Angular + Vite | [github](https://github.com/tauri-apps/create-tauri-app) |
| **nuxtor** | Nuxt 4 + Tauri 2 + TailwindCSS v4 | [github](https://github.com/NicolaSpadari/nuxtor) |
| **tauri-nextjs-template** | Next.js (SSG) + TailwindCSS | [github](https://github.com/kvnxiao/tauri-nextjs-template) |
| **tauri-vue-template** | Vue + TypeScript + Vite + Tailwind | [github](https://github.com/Uninen/tauri-vue-template) |
| **tauri-astro-template** | Astro + Tauri | [github](https://github.com/HuakunShen/tauri-astro-template) |
| **tauri-fastapi-full-stack-template** | FastAPI + React + Tauri | [github](https://github.com/fudanglp/tauri-fastapi-full-stack-template) |
| **tauri-solid-ts-tailwind-vite** | SolidJS + Vite + TypeScript + Tailwind | [github](https://github.com/AR10Dev/tauri-solid-ts-tailwind-vite) |
| **tauri-sveltekit-admin** | SvelteKit Admin template | [github](https://github.com/deid84/tauri-sveltekit-admin-template) |
| **tauri-preact-rsbuild** | Preact with rsbuild | [github](https://github.com/Alfredoes234/tauri-preact-rsbuild-template) |

### Framework Adapters & Bridges
| Package | Framework | Function | Source |
|---------|-----------|----------|--------|
| **tauri-plugin-svelte** | Svelte | Persistent stores to disk | [crates.io](https://crates.io/crates/tauri-plugin-svelte) |
| **tauri-plugin-pinia** | Vue | Pinia persistence layer | [crates.io](https://crates.io/crates/tauri-plugin-pinia) |
| **tauri-htmx-extension** | htmx | Invoke Tauri commands via htmx | [github](https://github.com/ChristianPavilonis/tauri-htmx-extension) |
| **axios-tauri-adapter** | Axios (any framework) | HTTP via Tauri plugin | [crates.io](https://crates.io/crates/axios-tauri-adapter) |
| **vite-plugin-tauri** | Vite | Dev server integration | [crates.io](https://crates.io/crates/vite-plugin-tauri) |

### Supported Frontend Frameworks
React, Vue, Svelte, Angular, SolidJS, Preact, Next.js (SSG), Nuxt, SvelteKit, Astro, htmx, vanilla JS/TS, Any framework that compiles to HTML/CSS/JS

---

## Type-Safe IPC Bindings

### Tauri Specta

Generates TypeScript bindings for Tauri commands and events at compile time.

**Workflow:**
1. Annotate commands with `#[tauri::command]` and `#[specta::specta]`
2. Derive `#[derive(Type)]` (from `specta`) on custom structs/enums
3. Register via `collect_commands![]` macro in `src-tauri/src/lib.rs`
4. On `tauri dev`, bindings auto-generated to `src/bindings.ts`
5. Import in frontend from `@/bindings`

**Version:** `tauri-specta` v2 for Tauri v2 + Specta v2. Supports event type generation.

**Alternative:** `taurpc` – Typesafe IPC wrapper using Specta under the hood with bidirectional support.

---

## Sidecar & External Binary Integration

### Configuration
- Sidecars defined in `tauri.conf.json` under `bundle.externalBin`
- Platform-specific binaries: `binname-{target}` (e.g., `mytool-x86_64-pc-windows-msvc`)

### Sidecar Execution
- Via `@tauri-apps/plugin-shell`: `Command::sidecar()` API
- Stdin/stdout/stderr streaming to/from frontend
- Process lifecycle management (start, stop, restart)

### Patterns
| Pattern | Description |
|---------|-------------|
| **Embedded sidecar** | Binary bundled in app bundle |
| **External binary** | Binary expected at system PATH |
| **Command-based** | Frontend calls Rust commands, which call sidecar |
| **HTTP sidecar** | Sidecar runs as local HTTP server, frontend fetches via HTTP |

### Common Sidecar Use Cases
- Python: ML inference, data science
- Node.js: NPM ecosystem access
- FFmpeg: Video/audio transcoding
- pandoc: Document conversion
- ripgrep/fd: Fast file searching
- Custom Rust binaries: Heavy computation

---

## Updater

### Crate
`tauri-plugin-updater`. Requires Ed25519 signature verification (cannot be disabled).

### Config in `tauri.conf.json`
```json
{
  "bundle": { "createUpdaterArtifacts": true },
  "plugins": {
    "updater": {
      "pubkey": "<ED25519_PUBLIC_KEY>",
      "endpoints": ["https://..."],
      "windows": { "installMode": "passive" }
    }
  }
}
```

### Endpoints
Array of URLs. Supports template variables: `{{current_version}}`, `{{target}}`, `{{arch}}`. Iterates through array; skips on non-2XX. `204 No Content` = no update; `200 OK` = update available.

### Install Modes (Windows)
`"passive"` (default, progress bar), `"basicUi"` (requires interaction), `"quiet"` (silent, needs pre-elevated privileges).

### API
JS: `import { check } from '@tauri-apps/plugin-updater'`; `await update.downloadAndInstall(callback)`.
Rust: `use tauri_plugin_updater::UpdaterExt`; `update.download_and_install(...).await?`.

### Key Generation
`tauri signer generate`. Pubkey pasted directly into config.

---

## Development Tools

### CLI Tools
| Tool | Command | Function |
|------|---------|----------|
| **cargo-tauri** | `cargo tauri init` | Initialize Tauri in existing project |
| **cargo-tauri** | `cargo tauri dev` | Start dev mode with hot reload |
| **cargo-tauri** | `cargo tauri build` | Production build |
| **cargo-tauri** | `cargo tauri android init` | Initialize Android support |
| **cargo-tauri** | `cargo tauri ios init` | Initialize iOS support |
| **cargo-tauri** | `tauri signer generate` | Generate Ed25519 signing key |
| **create-tauri-app** | `npm create tauri-app` | Scaffold new project |

### IDE Support
| IDE | Extension/Plugin |
|-----|------------------|
| **VS Code** | Tauri extension (syntax, snippets) |
| **JetBrains** | Tauri plugin (WebStorm, IntelliJ, RustRover) |
| **Neovim** | rust-analyzer + tauri LSP config |
| **Zed** | Built-in Rust language support |

### Dev Utilities
| Tool | Source | Function |
|------|--------|----------|
| **Tauri Specta** | [github](https://github.com/oscartbeaumont/tauri-specta) | Type-safe command/event exports with TypeScript generation |
| **taurpc** | [crates.io](https://crates.io/crates/taurpc) | Typesafe RPC with auto TS generation |
| **tauri-update-server** | Community | Self-hosted update server |
| **tauri-update-cloudflare** | Community | Cloudflare Workers update deployment |

---

## Testing & Debugging

### Debugging
| Tool | Type | Link |
|------|------|------|
| **WebView DevTools** | Built-in | `Ctrl+Shift+I` / `Cmd+Option+I` |
| **crabnebula-dev/devtools** | Plugin | [github](https://github.com/crabnebula-dev/devtools) |
| **tauri-plugin-debug-tools** | Plugin | [github](https://github.com/8beeeaaat/tauri-plugin-debug-tools) |
| **tauri-plugin-log-viewer** | Plugin | In-app log viewing |
| **tauri-plugin-inspector** | Plugin | Runtime inspection |

### Testing
| Tool | Type | Link |
|------|------|------|
| **WebDriver** | E2E testing | [docs](https://v2.tauri.app/test/webdriver/) |
| **Selenium** | Browser automation | [website](https://www.selenium.dev/) |
| **WebdriverIO** | E2E framework | [website](https://webdriver.io/) |
| **Tauri Mock APIs** | Frontend testing | [docs](https://v2.tauri.app/test/mock-apis/) |
| **cargo test** | Rust unit testing | Standard Rust tooling |

---

## CI/CD & Distribution

### GitHub Actions
| Tool | Source | Function |
|------|--------|----------|
| **tauri-action** | [github](https://github.com/tauri-apps/tauri-action) | Build for macOS/Linux/Windows, upload to GitHub Releases |

### Package Formats (by platform)
| Platform | Formats |
|----------|---------|
| **Windows** | MSI (WiX), NSIS, AppX |
| **macOS** | .app, .dmg, macOS App Bundle |
| **Linux** | AppImage, DEB, RPM, Snap, PKG |
| **Android** | APK, AAB |
| **iOS** | .ipa, Xcode project |

### Distribution Channels
| Channel | Method |
|---------|--------|
| **GitHub Releases** | `tauri-action` automated |
| **Microsoft Store** | MSIX bundle upload |
| **macOS App Store** | App Store Connect upload |
| **Google Play** | AAB upload |
| **Apple App Store** | TestFlight → App Store |
| **Homebrew** | Cask formula |
| **Snap Store** | `snapcraft` upload |
| **AUR** | PKGBUILD submission |
| **CrabNebula Cloud** | Managed CI/CD platform |

### Code Signing
| Platform | Mechanism |
|----------|-----------|
| **Windows** | Authenticode (cert required) |
| **macOS** | Apple Developer ID (notarization required for distribution) |
| **Linux** | No standard signing mechanism |
| **Android** | Keystore signing |
| **iOS** | Apple Developer certificate + provisioning profiles |

---

## Security Model

### Built-in Mechanisms
| Feature | Description | Config Location |
|---------|-------------|-----------------|
| **Capabilities** | Fine-grained permission sets | `capabilities/` directory |
| **Scopes** | Path/pattern restrictions for FS, shell, etc. | Capability definitions |
| **CSP** | Content Security Policy enforcement | `tauri.conf.json` |
| **Isolation Pattern** | Sandboxed `<iframe>` security gateway with AES-GCM encryption via `SubtleCrypto` | `app.security.pattern: { use: "isolation" }` |
| **Brownfield Pattern** | Standard webview security model | `tauri.conf.json` (default) |
| **Updater signatures** | Ed25519-signed updates | `tauri.conf.json` + private key |
| **`dangerousDisableAssetCspModification`** | Selective CSP relaxation | `app.security` |
| **`freezePrototype`** | Prevent prototype pollution | `app.security` |

### Security Resources
| Resource | Link |
|----------|------|
| Security documentation | [v2.tauri.app/concept/security](https://v2.tauri.app/concept/security/) |
| Security advisories | [github.com/tauri-apps/tauri/security/advisories](https://github.com/tauri-apps/tauri/security/advisories) |

---

## Platform Support Matrix

### Desktop
| Platform | WebView | Min OS Version | Architecture Support |
|----------|---------|----------------|---------------------|
| **Windows** | WebView2 | Windows 10 1809+ | x86_64, ARM64 |
| **macOS** | WKWebView | macOS 10.15+ | x86_64, ARM64 (Apple Silicon) |
| **Linux** | WebKitGTK 2.38+ | Varies by distro | x86_64, ARM64 |

### Mobile
| Platform | WebView | Min OS Version |
|----------|---------|----------------|
| **Android** | System WebView | Android 7.0+ (API 24) |
| **iOS** | WKWebView | iOS 14+ |

### Rust Toolchain
| Component | Requirement |
|-----------|-------------|
| **Rust version** | 1.77.2+ |
| **Node.js** | 18+ (for frontend build) |
| **Package managers** | npm, pnpm, yarn (any) |

---

## Notable Applications

| Application | Category | Source |
|-------------|----------|--------|
| **Spacedrive** | File manager | [github](https://github.com/spacedriveapp/spacedrive) |
| **UpVPN** | WireGuard VPN client | [github](https://github.com/upvpn/upvpn-app) |
| **Readest** | Ebook reader | [github](https://github.com/chrox/readest) |
| **PinePods** | Podcast management | [github](https://github.com/madeofpendletonwool/PinePods) |
| **Tauri API example** | Demo app | [github](https://github.com/tauri-apps/tauri/tree/dev/examples/api) |
| **Tauri helloworld** | Minimal example | [github](https://github.com/tauri-apps/tauri/tree/dev/examples/helloworld) |

---

## Resources

### Documentation
| Resource | Link |
|----------|------|
| Tauri v2 documentation | [v2.tauri.app](https://v2.tauri.app/) |
| Tauri Book | [v2.tauri.app/book](https://v2.tauri.app/book/) |
| Plugin documentation | [v2.tauri.app/plugin](https://v2.tauri.app/plugin/) |
| Migration guide (v1→v2) | [v2.tauri.app/start/migrate](https://v2.tauri.app/start/migrate/) |
| Awesome Tauri (community list) | [github.com/tauri-apps/awesome-tauri](https://github.com/tauri-apps/awesome-tauri) |
| crates.io (tauri-plugin search) | [crates.io/search?q=tauri-plugin](https://crates.io/search?q=tauri-plugin) |

### Community
| Channel | Link |
|---------|------|
| GitHub organization | [github.com/tauri-apps](https://github.com/tauri-apps) |
| Discord | [discord.com/invite/tauri](https://discord.com/invite/tauri) |
| Reddit | [reddit.com/r/Tauri](https://www.reddit.com/r/Tauri) |
| GitHub Discussions | [github.com/tauri-apps/tauri/discussions](https://github.com/tauri-apps/tauri/discussions) |

### Governance
| Document | Link |
|----------|------|
| Governance model | [tauri.app/about/governance](https://tauri.app/about/governance) |
| Philosophy | [tauri.app/about/philosophy](https://tauri.app/about/philosophy) |
| Trademark guidelines | [tauri.app/about/trademark](https://tauri.app/about/trademark) |

---

*Index last updated: April 2026. Tauri v2.x.*

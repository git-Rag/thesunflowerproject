# Project Sunflower — Complete Technology & Implementation Guide

> Comprehensive engineering reference explaining **every technology, runtime, database feature,
> cryptographic primitive, UI engine, native bridge, security control, and build/test tool** used in
> Project Sunflower, grounded directly in the workspace codebase.

---

## Table of Contents

1. [Executive Overview & Dual-Runtime Architecture](#1-executive-overview--dual-runtime-architecture)
2. [Complete Technology Stack Matrix](#2-complete-technology-stack-matrix)
3. [Monorepo, TypeScript & Build Pipeline](#3-monorepo-typescript--build-pipeline)
4. [Desktop Shell & Windows Distribution (Tauri v2 + Rust)](#4-desktop-shell--windows-distribution-tauri-v2--rust)
5. [Android Native Runtime & Capacitor 8 Bridge](#5-android-native-runtime--capacitor-8-bridge)
6. [Backend API Engine & Real-Time Streaming (Fastify 5 + Pino + SSE)](#6-backend-api-engine--real-time-streaming-fastify-5--pino--sse)
7. [Local Storage & Indexing Engine (SQLite WAL + FTS5)](#7-local-storage--indexing-engine-sqlite-wal--fts5)
8. [Google Drive OAuth, Sync Engine & Media Pipeline](#8-google-drive-oauth-sync-engine--media-pipeline)
9. [Zero-Knowledge Cryptography & Private Vault (WebCrypto + SDV1)](#9-zero-knowledge-cryptography--private-vault-webcrypto--sdv1)
10. [Frontend Architecture, Design System & Gesture Engine](#10-frontend-architecture-design-system--gesture-engine)
11. [Defense-in-Depth Security Controls](#11-defense-in-depth-security-controls)
12. [Testing, E2E Verification & Benchmarking](#12-testing-e2e-verification--benchmarking)
13. [Codebase vs. Legacy Documentation Notes](#13-codebase-vs-legacy-documentation-notes)

---

## 1. Executive Overview & Dual-Runtime Architecture

Project Sunflower solves a fundamental UX bottleneck in personal cloud storage: browsing, filtering,
searching, and organizing tens or hundreds of thousands of Google Drive photos and files over remote
REST calls introduces noticeable latency on every scroll and search keystroke.

Its architecture separates **cloud durability** from **local compute and indexing**:

- Google Drive remains the canonical source of bytes and cloud truth.
- All library metadata is mirrored locally on the user's device, making timeline queries, folder
  drill-downs, and substring searches execute in sub-millisecond to low-millisecond local I/O.
- **Zero central developer backend exists.** The application compiles the **same React 19 UI**
  (`apps/web`) and **shared domain core** (`packages/shared`) into two distinct local execution
  models routed transparently at runtime by `apps/web/src/lib/api.ts`:

1. **Desktop Mode (Tauri v2 + Fastify 5 Sidecar):** A Rust native window spawns an embedded Node.js
   22 sidecar bound exclusively to loopback `127.0.0.1:3001`, backed by `SQLite 3` (WAL + FTS5), OS
   credential storage (`@napi-rs/keyring`), disk thumbnail/transcode caches, and optional
   `ffmpeg`/`ffprobe`.
2. **Android Mode (Capacitor 8 Zero-Sidecar Standalone):** Runs serverless inside an Android WebView
   using `CapacitorHttp` for native TLS requests directly to Google APIs, `IndexedDB`
   (`SunflowerMobileDB`) + `localStorage` for offline storage, a lightweight custom Java
   `ServerSocket` on `127.0.0.1:3001` for thumbnail caching, video byte-range proxying, and OAuth
   callbacks, and a custom Capacitor plugin (`SunflowerDownloaderPlugin.java`) to save media
   natively into Android `MediaStore`.

### Desktop Architecture Flow

```mermaid
flowchart TD
  User["Desktop User (Windows NSIS / Local Web)"] --> Tauri

  subgraph DesktopHost ["Local Desktop Host (Tauri v2 + Windows)"]
    Tauri["Tauri v2 Rust Shell (src-tauri/src/lib.rs)"]
    WebView["Chromium WebView2: React 19 SPA (apps/web)"]
    Sidecar["Bundled node.exe + server.cjs (127.0.0.1:3001)"]
    Fastify["Fastify 5 API Server (apps/server)"]
    Keyring["OS Keychain (@napi-rs/keyring) + AES-256-GCM Fallback"]
    SQLite["SQLite 3 WAL + FTS5 (sunflower.db, Migrations 001-007)"]
    DiskCache["Magic-Byte Disk Caches (thumbs/ and transcode_cache/)"]
    FFmpeg["On-Demand FFmpeg / FFprobe Transcoder"]

    Tauri -->|"Hosts UI + CSP"| WebView
    Tauri -->|"Spawns CREATE_NO_WINDOW"| Sidecar
    Sidecar --> Fastify
    WebView -->|"REST, SSE, HTTP 206 Range (ds_session / token)"| Fastify
    Fastify --> Keyring
    Fastify --> SQLite
    Fastify --> DiskCache
    Fastify --> FFmpeg
  end

  Fastify -->|"googleapis + Outbound SSRF Guard (HTTPS)"| Google["Google OAuth2 and Drive v3 API"]
```

### Android Standalone Architecture Flow

```mermaid
flowchart TD
  MobileUser["Android User (Capacitor 8 APK)"] --> WebViewUI

  subgraph AndroidSandbox ["Android App Sandbox (Capacitor 8)"]
    WebViewUI["Android WebView: React 19 SPA (apps/web)"]
    MobileClient["Mobile Adapter (mobile-client.ts via api.ts)"]
    IDB["Chromium IndexedDB (SunflowerMobileDB v2)"]
    LS["Private localStorage (ClientID, Secret, Tokens)"]
    CapHttp["CapacitorHttp (CORS-Free Native TLS)"]
    DlPlugin["SunflowerDownloaderPlugin.java (MediaStore)"]
    JavaProxy["MainActivity.java ServerSocket (127.0.0.1:3001)"]
    ThumbCache["App Cache Disk Store (cache/thumbs/)"]

    WebViewUI -->|"isCapacitor() Router"| MobileClient
    MobileClient -->|"Offline Metadata & Vault"| IDB
    MobileClient -->|"Encrypted Sandbox State"| LS
    MobileClient -->|"Direct Drive v3 & OAuth Requests"| CapHttp
    MobileClient -->|"1-Click Gallery Save"| DlPlugin
    WebViewUI -->|"Image / Video Range Elements"| JavaProxy
    JavaProxy --> ThumbCache
  end

  MobileUser -->|"Google Sign-In Consent"| OAuthBrowser["Chrome Custom Tabs (@capacitor/browser)"]
  OAuthBrowser -->|"Loopback :3001 or DeepLink Callback"| JavaProxy
  CapHttp -->|"HTTPS (Drive v3 / OAuth2)"| Google["Google OAuth2 and Drive v3 API"]
  JavaProxy -->|"Bearer Proxied Streams & Thumbs"| Google
  DlPlugin -->|"IS_PENDING = 0 Gallery Write"| Gallery["Android MediaStore / Photos"]
```

---

## 2. Complete Technology Stack Matrix

All versions below are verified directly from workspace manifests (`package.json`,
`apps/*/package.json`, `packages/*/package.json`, `src-tauri/Cargo.toml`, and
`android/variables.gradle`).

| Layer                       | Technology & Version                                                      | Role in Project Sunflower                                                                | Primary Code Location                                                |
| :-------------------------- | :------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------- | :------------------------------------------------------------------- |
| **Monorepo & Runtime**      | `pnpm` workspaces (`>=9.0.0`), Node.js `>=22.0.0`                         | Workspace dependency linking, native WebCrypto/Fetch parity, sidecar runtime             | `pnpm-workspace.yaml`, `package.json`                                |
| **Language**                | TypeScript `5.6.3`                                                        | End-to-end strict type safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`) | `tsconfig.base.json`                                                 |
| **Frontend Framework**      | React `19.0.0`, Vite `6.0.1`, `lucide-react` `1.67.0`                     | Concurrent transitions (`startTransition`), SPA bundling, dev reverse proxy, iconography | `apps/web/src/`, `apps/web/vite.config.ts`                           |
| **Styling & Design System** | Tailwind CSS `3.4.14`, PostCSS `8.4.49`, CSS Custom Properties            | Tokenized dark/light themes (`--ds-*`), safe-area cutouts, shimmer & GPU transitions     | `apps/web/src/styles/globals.css`, `apps/web/tailwind.config.ts`     |
| **Desktop Wrapper**         | Tauri `2.0.0`, `@tauri-apps/cli` `2.12.4`, Rust (2021)                    | Native Windows host, background sidecar lifecycle, WebView2 shell, NSIS installer        | `src-tauri/src/lib.rs`, `src-tauri/tauri.conf.json`                  |
| **Mobile Wrapper**          | Capacitor `8.6.0` (`@capacitor/app`, `browser`, `keyboard`, `status-bar`) | Native Android APK packaging, `CapacitorHttp`, deep linking, back button & status bar    | `capacitor.config.ts`, `android/`                                    |
| **Backend Server**          | Fastify `5.1.0`, `@fastify/cors` `10.0.1`, `@fastify/cookie` `11.1.5`     | Loopback REST API, RFC 7233 media proxy, SSE live sync stream                            | `apps/server/src/index.ts`, `apps/server/src/routes/`                |
| **Logging & Validation**    | Pino `9.5.0`, Zod `4.6.7`                                                 | Redacted structured JSON logs; strict request/query schema validation                    | `apps/server/src/index.ts`, `apps/server/src/routes/*.ts`            |
| **Database Engine**         | SQLite 3 via `better-sqlite3` `13.0.3` (WAL + FTS5)                       | Zero-latency metadata store, trigram full-text search, covering timeline indexes         | `apps/server/src/db/`, `apps/server/migrations/`                     |
| **Credential Storage**      | `@napi-rs/keyring` `2.1.2` + Node `crypto` fallback                       | OS Keychain (Windows DPAPI Credential Manager) + AES-256-GCM encrypted file fallback     | `apps/server/src/auth/keychain.ts`                                   |
| **Google APIs**             | `googleapis` `189.0.0`, `google-auth-library` `11.3.2`                    | OAuth 2.0 PKCE client, Drive v3 `files.list`, `changes.list`, `about.get`, media streams | `apps/server/src/sync/`, `apps/server/src/routes/auth.ts`            |
| **Video Transcoding**       | `ffmpeg` & `ffprobe` (system / bundled / WinGet)                          | On-demand remuxing & H.264/AAC FastStart transcoding for HEVC/ProRes/AVCHD videos        | `apps/server/src/media/transcoder.ts`                                |
| **Cryptography**            | Browser/Node WebCrypto (`crypto.subtle`)                                  | Client-side zero-knowledge PBKDF2 + AES-256-GCM Vault & portable SDV1 chunk engine       | `apps/web/src/lib/vault-crypto.ts`, `packages/shared/src/vault/`     |
| **Packaging & Bundling**    | `esbuild` `0.28.2`                                                        | Minifies backend TS into single `server.cjs` with externalized native `.node` prebuilds  | `scripts/build-desktop-bundle.js`                                    |
| **Quality & Testing**       | Vitest `2.1.5`, Playwright `1.48.2`, ESLint `10.14.0`, Prettier `3.3.3`   | Unit/integration specs, Edge E2E tests, flat type-checked linting, Husky + CI/SAST       | `.github/workflows/`, `eslint.config.mjs`, `apps/*/vitest.config.ts` |

---

## 3. Monorepo, TypeScript & Build Pipeline

### 3.1 `pnpm` Workspaces & Dependency Topology

**What it is:** `pnpm` uses a content-addressable store with strict non-hoisted symlink isolation,
configured in `pnpm-workspace.yaml` over `apps/*` and `packages/*`:

- **`@driveshell/shared` (`packages/shared`)** — Pure TypeScript library with zero Node-only or
  browser-DOM imports (only runtime dependency is `zod` and standard `globalThis.crypto.subtle`),
  allowing identical execution inside Node.js 22, Chromium desktop WebView2, and Android WebView.
  Exports:
  - Media classifier (`isRealMedia`, `hasVideoMetadata`, `HIDDEN_FOLDER_NAMES`)
  - Timeline date formatters (`formatMonthKey`, `formatMonthLabel`)
  - Portable `SDV1` chunked AEAD vault cryptography engine (`packages/shared/src/vault/*`)
- **`@driveshell/server` (`apps/server`)** — Local Fastify API, SQLite engine, keychain manager,
  Google Drive sync scheduler, and media proxy/transcoder.
- **`@driveshell/web` (`apps/web`)** — React 19 + Vite SPA supporting web, Tauri desktop, and
  Capacitor Android.
- **`packages/vault-spec`** — Holds frozen golden test vectors (`test-vectors.json`) for verifying
  SDV1 encryption interoperability.

### 3.2 Strict TypeScript Configuration

`tsconfig.base.json` targets `ES2022` and enables compiler flags designed to catch subtle runtime
bugs at compile time:

- `"strict": true` — full nullability and implicit-`any` prevention.
- `"noUncheckedIndexedAccess": true` — array/dictionary indexing returns `T | undefined`, forcing
  explicit bounds checks across pagination, EXIF parsing, and byte-slice crypto math.
- `"exactOptionalPropertyTypes": true` — distinguishes missing optional properties from explicit
  `undefined`.
- `"noImplicitOverride": true` — ensures subclass methods (if added) declare intent cleanly.

Because `googleapis` exports very large type declaration trees, root `package.json` wraps `build`,
`typecheck`, and `lint` with `cross-env NODE_OPTIONS=--max-old-space-size=4096` and serializes
workspace builds (`--workspace-concurrency=1`), preventing V8 out-of-memory errors during CI and
local builds.

### 3.3 `esbuild` Desktop Sidecar Bundler

**What it is:** `esbuild` is a Go-based JavaScript/TypeScript bundler capable of collapsing
thousands of module imports into a single executable artifact in milliseconds.

**How Project Sunflower uses it (`scripts/build-desktop-bundle.js`):** When compiling the Windows
desktop installer, Tauri invokes `pnpm build && node scripts/build-desktop-bundle.js`. Rather than
shipping a huge `node_modules` tree with thousands of nested symlinks inside the installer:

1. `esbuild.buildSync` compiles `apps/server/src/index.ts` (inlining `@driveshell/shared`,
   `fastify`, `googleapis`, `pino`, `zod`, etc.) into a single minified CommonJS file at
   `src-tauri/resources/server/server.cjs` targeting `node22`.
2. **Native Binary Externals:** C++ and Rust native `.node` bindings cannot be bundled into JS. The
   script marks `better-sqlite3` and `@napi-rs/keyring` as `external`, then manually extracts their
   compiled Windows MSVC binaries (`prebuilds/win32-x64.node` and
   `.pnpm/@napi-rs+keyring-win32-x64-msvc@*/.../keyring.win32-x64-msvc.node`) alongside minimal
   `lib/` and `package.json` manifests into `src-tauri/resources/server/node_modules/`.
3. **Hermetic Node Runtime:** Copies `node.exe` into `src-tauri/resources/bin/node.exe` so end users
   never need Node.js installed on their PC.

### 3.4 Vite 6 Bundling & Development Proxy

**How it is configured (`apps/web/vite.config.ts`):**

- **Workspace Source Aliasing:** Maps `@driveshell/shared` directly to
  `../../packages/shared/src/index.ts` so edits in `packages/shared` trigger instant Hot Module
  Replacement (HMR) without waiting for a separate `tsc` rebuild step during development.
- **Same-Origin Dev/Preview Proxy:** In development (`:5173`) and `vite preview` (`:4173`), Vite
  proxies `/api`, `/auth`, and `/health` to `http://127.0.0.1:3001` (`changeOrigin: true`). This
  lets browser SameSite cookies (`ds_session`) behave identically to single-origin production
  serving.
- **Production Output:** Emits ES2022 chunks with sourcemaps into `apps/web/dist`, which both Tauri
  (`frontendDist`) and Capacitor (`webDir`) consume directly.

### 3.5 Linting, Formatting, Pre-Commit Hooks & CI/SAST

- **ESLint 10 Flat Config (`eslint.config.mjs`) + `typescript-eslint 8.15.0`:** Uses
  `recommendedTypeChecked` with `projectService` across TS/TSX source, enforcing
  `@typescript-eslint/no-floating-promises` (catching unhandled async rejections),
  `@typescript-eslint/no-misused-promises`, `no-unused-vars`, and `eslint-plugin-react-hooks`
  (`rules-of-hooks` error, `exhaustive-deps` warn). Build artifacts, `src-tauri/`, and `android/`
  are excluded.
- **Prettier 3.3.3 + Husky 9.1.7 + `lint-staged 15.2.10`:** Automatically runs `eslint --fix` +
  `prettier --write` on staged `.ts/.tsx` files and Prettier on `.json/.md/.css/.yaml/.yml` files
  before commits.
- **GitHub Actions Workflows (`.github/workflows/`):**
  - `ci.yml`: Runs a two-OS matrix (`ubuntu-latest`, `windows-latest`) on Node 22 / pnpm 9 executing
    frozen install -> `typecheck` -> `lint` -> `format:check` -> `test` -> `build` ->
    `pnpm audit --audit-level=high`.
  - `security.yml`: Runs **Gitleaks** full-history secret scanning, production dependency audits
    (`pnpm audit --prod`), and **Semgrep** static application security testing (SAST) outputting
    SARIF alerts.

---

## 4. Desktop Shell & Windows Distribution (Tauri v2 + Rust)

**What it is:** Tauri v2 is a lightweight desktop framework written in Rust that hosts UI in the
operating system's native web renderer (Edge **WebView2** on Windows) instead of bundling Chromium
per app like Electron (~26.4 MB NSIS installer vs. ~120+ MB typical Electron footprint).

**How Project Sunflower implements it (`src-tauri/src/lib.rs`, `src-tauri/tauri.conf.json`,
`src-tauri/Cargo.toml`):**

1. **Silent Process Sidecar Management:**
   - Inside Tauri's `.setup()` hook, `spawn_server()` locates `node.exe` and `server.cjs` across
     candidate bundle/dev paths.
   - **Windows Extended Path Normalization (`strip_verbatim_prefix`):** Windows APIs frequently
     return canonicalized paths prefixed with `\\?\` or `\\?\UNC\`. Since Node.js's module loader
     can fail on verbatim prefixes in certain working directory contexts, Rust strips them cleanly
     into standard Win32 paths before spawning Node.
   - **No Flashing Terminal Windows:** Uses
     `std::os::windows::process::CommandExt::creation_flags(0x08000000)` (`CREATE_NO_WINDOW`) on
     Windows and redirects `stdout`/`stderr` to `<LOCALAPPDATA>\ProjectSunflower\data\server.log`
     (important for Windows GUI subsystem apps where invalid standard handles can crash Node child
     processes).
   - **Diagnostic & Legacy Data Continuity:** Writes `desktop-startup.log` on launch and
     automatically checks `%LOCALAPPDATA%\SunflowerDrive\data` before creating
     `%LOCALAPPDATA%\ProjectSunflower\data`, preserving existing user libraries seamlessly across
     rebrands.
2. **Safe System Browser OAuth Bridge (`open_browser`):**
   - Exposes a custom Rust `#[tauri::command]` (`open_browser`) registered via
     `tauri::generate_handler![open_browser]`.
   - When the user clicks "Connect with Google" inside desktop mode (`apps/web/src/lib/api.ts`), the
     frontend calls `window.__TAURI_INTERNALS__.invoke('open_browser', { url })`, executing
     `cmd /c start "" <url>` silently (`CREATE_NO_WINDOW`) on Windows (or `xdg-open` on Linux) so
     OAuth runs in the user's real browser rather than an untrusted embedded popup.
3. **Locked Content-Security-Policy (`tauri.conf.json`):**
   - Restricts `default-src` and `connect-src` strictly to `'self'` and `http://127.0.0.1:*` /
     `ws://127.0.0.1:*`, `img-src` to loopback + `https://lh3.googleusercontent.com` +
     `blob:`/`data:`, and `media-src` to `'self'`, loopback, and `blob:`.
4. **Deterministic Teardown:**
   - Stores the spawned `Child` handle in `tauri::State` (`ServerProcess(Mutex<Option<Child>>)`). On
     `RunEvent::ExitRequested` or `RunEvent::Exit`, Rust takes and kills the Node child process so
     no zombie backend process lingers holding SQLite WAL locks or TCP port `3001`.

---

## 5. Android Native Runtime & Capacitor 8 Bridge

**What it is:** Capacitor 8 (`@capacitor/core 8.6.0`) wraps standard web assets into a native
Android Gradle project (`android/`) and exposes native Java APIs to TypeScript through an
asynchronous JSON message bridge.

**Target Android Configuration (`android/variables.gradle`, `capacitor.config.ts`,
`AndroidManifest.xml`):**

- `minSdkVersion = 24` (Android 7.0), `compileSdkVersion = 36`, `targetSdkVersion = 36`.
- `server.androidScheme = 'https'`, `cleartext: true` (specifically permitting loopback
  `http://127.0.0.1:3001` traffic inside the app while keeping remote Google traffic strictly
  HTTPS).
- Dark `StatusBar` (`#09090b`), `Keyboard` resize mode `body` with `resizeOnFullScreen: true`,
  `android:allowBackup="false"` in `AndroidManifest.xml` so Google tokens and private data are
  excluded from unencrypted ADB/cloud device backups, and `launchMode="singleTask"` so OAuth
  redirects resume the existing Activity cleanly via `onNewIntent`.

### 5.1 Native Networking with `CapacitorHttp`

Enabling `CapacitorHttp: { enabled: true }` patches `CapacitorHttp` calls in
`apps/web/src/lib/mobile-client.ts` to execute via Android's native `java.net.HttpURLConnection`
rather than the WebView's JS `fetch` stack:

- Eliminates browser CORS preflight blocks when calling `https://oauth2.googleapis.com/token` and
  `https://www.googleapis.com/drive/v3/files` directly from the phone.
- Transparently refreshes expired OAuth access tokens (`getFreshAccessToken`) 120 seconds prior to
  expiry using the stored `refreshToken` and user-supplied `clientId` / `clientSecret`.

### 5.2 Custom Java Loopback Proxy & OAuth Trampoline (`MainActivity.java`)

Why does the "serverless" Android app still run a lightweight Java HTTP server (`ServerSocket` on
`127.0.0.1:3001`) inside `MainActivity.java`?

1. **Standard `<img src>` & `<video src>` Elements Cannot Attach `Authorization: Bearer` Headers:**
   Android's Chromium `<img>` loader and ExoPlayer-backed HTML5 `<video>` decoder send raw HTTP
   requests with support for `Range: bytes=...` seeking. Calling Google Drive directly with
   `?alt=media` from an HTML tag fails without an Authorization header.
   - `MainActivity.java` solves this locally by listening on `127.0.0.1:3001` on a daemon thread and
     exposing:
     - **`GET /api/media/{fileId}/thumb`**: Checks an on-device disk cache
       (`getCacheDir()/thumbs/{safeId}_{size}.jpg`), returning
       `Cache-Control: public, max-age=604800, immutable`. On cache miss, executes a 3-tier fetch
       strategy (provided `thumbUrl`, fresh Drive metadata `thumbnailLink`, or fallback
       `?alt=media`) and writes the JPEG bytes asynchronously to cache.
     - **`GET /api/media/{fileId}/stream`**: Opens an `HttpURLConnection` to Google Drive with
       `Authorization: Bearer <token>` and forwards the client's `Range` header, streaming back
       `HTTP/1.1 206 Partial Content` (`Content-Range`, `Accept-Ranges: bytes`, 32 KiB chunks) for
       instant video scrubbing.
     - **`GET /api/media/{fileId}/download`**: Proxies attachment downloads with sanitized
       filenames.
2. **OAuth 2.0 Loopback Redirect & Dual App-Return Handoff:**
   - Google OAuth Desktop credentials allow loopback `http://127.0.0.1:3001` redirects without
     custom client verification.
   - When Chrome Custom Tabs (`@capacitor/browser`) redirects back to
     `http://127.0.0.1:3001?code=...&state=...`, `MainActivity` serves a styled dark confirmation
     page (`Tap to return to Project Sunflower` linking to custom scheme
     `com.projectsunflower.app://oauth2redirect?...`) **and** immediately calls
     `dispatchOAuthCode(code, state)`.
   - `dispatchOAuthCode` brings `MainActivity` back to the foreground
     (`FLAG_ACTIVITY_REORDER_TO_FRONT | FLAG_ACTIVITY_SINGLE_TOP`) and executes
     `WebView.evaluateJavascript(...)` firing both a `CustomEvent('sunflower-oauth-code')` and
     `window.onSunflowerOAuthCode(...)`, while `@capacitor/app`'s `appUrlOpen` listener catches the
     custom-scheme deep link as a redundant fallback.

### 5.3 Native 1-Click Gallery Saver (`SunflowerDownloaderPlugin.java`)

Browser `<a download>` anchors inside Android WebView often fail silently, lack Bearer
authorization, or drop files in inaccessible sandbox caches instead of the user's Photos/Gallery
app.

**How Sunflower fixes this natively:**

- `SunflowerDownloaderPlugin.java` registers as Capacitor plugin `"SunflowerDownloader"` and opens a
  background thread exposing `saveMediaToGallery` (URL + Bearer token + manual redirect handling up
  to 5 hops) and `saveBase64ToGallery`.
- It writes incoming bytes via Android's `ContentResolver` into
  `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` or `MediaStore.Video.Media.EXTERNAL_CONTENT_URI`:
  - On Android 10+ (`Build.VERSION_CODES.Q`), sets `RELATIVE_PATH` to `Pictures/ProjectSunflower` or
    `Movies/ProjectSunflower` and sets **`IS_PENDING = 1`** before streaming 32 KiB chunks,
    preventing partial corrupted files from appearing prematurely in Samsung Gallery / Google
    Photos.
  - Flips **`IS_PENDING = 0`** on completion, invokes `MediaScannerConnection.scanFile(...)` to
    trigger instant media indexing, deletes orphaned URIs on failure, and displays a native Android
    `Toast` (`Saved to Gallery: <filename>`).
- `mobile-client.ts` orchestrates a **4-tier failover pipeline** (`downloadMobileFile`):
  1. Direct native stream (`SunflowerDownloader.saveMediaToGallery` -> Drive API)
  2. WebView `fetch` Blob -> `FileReader.readAsDataURL` -> `SunflowerDownloader.saveBase64ToGallery`
  3. Local `127.0.0.1:3001/api/media/.../download` proxy -> `saveMediaToGallery`
  4. External OS browser handoff (`Browser.open`)

### 5.4 Offline Mobile Database (`IndexedDB v2` + Sandbox Storage)

- `openDB()` in `mobile-client.ts` initializes Chromium's **IndexedDB** (`SunflowerMobileDB`,
  version `2`) with three object stores:
  - `files` (`keyPath: 'id'`, non-unique indexes on `taken_at`, `account_id`, and `starred`)
  - `vault_files` (`keyPath: 'id'`)
  - `albums` (`keyPath: 'id'`)
- Credentials (`clientId`, `clientSecret`), OAuth accounts/tokens, PKCE state/verifier, and vault
  canary metadata stay isolated inside the app sandbox's private `localStorage`.
- Sync (`syncMobileDrive`) pages `files.list` (`pageSize=250`, `q='trashed = false'`), classifies
  each row using the shared `@driveshell/shared` `isRealMedia` function, upserts inside read/write
  IDB transactions per page, and broadcasts live progress via
  `window.dispatchEvent(new CustomEvent('sunflower-sync-progress'))`. Favorites/renames/trashes
  update IndexedDB immediately (optimistic local UI) and asynchronously `PATCH` Google Drive.

---

## 6. Backend API Engine & Real-Time Streaming (Fastify 5 + Pino + SSE)

### 6.1 Fastify 5.1.0 & Dynamic Port Probing

**What it is:** Fastify is a low-overhead Node HTTP framework using schema-fast serialization and an
encapsulated plugin hook lifecycle.

**How Project Sunflower uses it (`apps/server/src/index.ts`):**

- **Strict Loopback Binding:** Calls `app.listen({ port, host: '127.0.0.1' })` (never `0.0.0.0`),
  making the API unreachable from external machines on the LAN.
- **Port Resolution (`src/utils/port.ts`):** Starts at `SERVER_PORT` (`3001`) and probes upward if
  occupied so dev or parallel test runs never collide unexpectedly.
- **Per-Verb Empty JSON Tolerance:** Registers a custom `application/json` content-type parser
  returning `{}` on empty strings so `POST` triggers without payloads (e.g., `/api/sync/start/:id`)
  succeed cleanly.
- **Graceful Shutdown:** Hooks `SIGINT` and `SIGTERM` to halt the sync scheduler timers, close
  Fastify keep-alive sockets, run `PRAGMA optimize` on SQLite, and exit `0`.

### 6.2 Pino Structured Logging with Secret Redaction

Fastify's built-in **Pino 9.5.0** logger automatically scrubs sensitive fields from log streams via
wildcard redaction paths in `apps/server/src/index.ts` (`req.headers.cookie`,
`req.headers.authorization`, `*.access_token`, `*.refresh_token`, `*.client_secret`, `*.password`,
`*.code_verifier`, `*.canaryCiphertext`, `*.encryptedPayloadBase64`), replacing any match with
`[REDACTED]`.

### 6.3 Zod 4 Boundary Validation

Each route plugin (`auth.ts`, `files.ts`, `albums.ts`, `vault.ts`) parses untrusted query
parameters, params, and request bodies using **Zod `4.6.7`** schemas with coercion and tight bounds
(e.g., `PhotosQuerySchema` caps `limit` at `200`, enforces `month` against `/^\d{4}-\d{2}$/`, and
constrains `type`; `VaultUploadSchema` caps payloads at `52,428,800` bytes / 50 MiB). Invalid input
immediately fails with HTTP `400` and formatted Zod issues before hitting SQLite or Drive APIs.

### 6.4 Server-Sent Events (SSE) Telemetry & Resilient Client Hook

Rather than polling continuously during large initial syncs, `GET /api/sync/progress`
(`apps/server/src/routes/sync.ts`) opens a unidirectional **SSE** stream:

- Calls `reply.hijack()` so Fastify yields raw Node `http.ServerResponse` ownership.
- Disables TCP Nagle buffering (`raw.socket.setNoDelay(true)`), disables proxy buffering
  (`X-Accel-Buffering: no`), removes socket idle timeouts (`setTimeout(0)`), emits `: heartbeat\n\n`
  comments every `10,000 ms`, and cleans up scheduler listeners automatically on socket `close`.
- **Client Resilience (`apps/web/src/lib/api.ts` & `useSyncStatus.ts`):** `subscribeSyncProgress`
  wraps native `EventSource` with `{ withCredentials: true }` and exponential backoff jitter on
  disconnect (`1s -> 1.5s -> 2.25s ... capped at 15s ± 20%`). `useSyncStatus` combines these
  real-time events with a lightweight `5,000 ms` `GET /api/sync/status` poll and drives the
  compact-to-expanded `SyncToast`.

---

## 7. Local Storage & Indexing Engine (SQLite WAL + FTS5)

### 7.1 `better-sqlite3` & High-Performance `PRAGMA` Tuning

**What it is:** `better-sqlite3` (`13.0.3`) is a synchronous C++ N-API binding around embedded
SQLite 3. Because SQLite queries operate against local memory/disk inside the process without
IPC/network hops, synchronous prepared statements execute faster than async worker queues and make
multi-row transactional batching straightforward without lock contention.

**Configured Startup Pragmas (`apps/server/src/db/connection.ts`):**

| Pragma               | Value       | Engineering Purpose                                                                     |
| :------------------- | :---------- | :-------------------------------------------------------------------------------------- |
| `journal_mode`       | `WAL`       | Allows concurrent reads while sync batch writes append to the Write-Ahead Log           |
| `synchronous`        | `NORMAL`    | Safe with WAL; eliminates extra `fsync` stalls on every small transaction               |
| `temp_store`         | `MEMORY`    | Keeps temporary B-trees (`GROUP BY`, sorting) in RAM instead of disk                    |
| `cache_size`         | `-64000`    | Reserves a **64 MiB** page cache in memory                                              |
| `mmap_size`          | `268435456` | Enables **256 MiB** memory-mapped I/O for near-zero-copy page reads                     |
| `foreign_keys`       | `ON`        | Enforces `ON DELETE CASCADE` integrity across `albums`, `album_items`, and vault tables |
| `busy_timeout`       | `5000`      | Waits up to 5 seconds instead of immediately throwing `SQLITE_BUSY`                     |
| `journal_size_limit` | `67108864`  | Bounds WAL file growth at **64 MiB**                                                    |

On startup, `openDb()` migrates legacy `driveshell.db` files (including `-wal`/`-shm` sidecars) to
`sunflower.db` and executes `PRAGMA quick_check(1)`. On graceful shutdown, `closeDb()` runs
`PRAGMA optimize` so SQLite query planner statistics stay fresh.

### 7.2 Dual Disk + Embedded Schema Migrations (`001` -> `007`)

`apps/server/src/db/migrations.ts` reads numbered `.sql` files in `apps/server/migrations/` in dev
mode **or** falls back seamlessly to `EMBEDDED_MIGRATIONS`
(`apps/server/src/db/embedded-migrations.ts`) when compiled inside the standalone `server.cjs`
desktop bundle. All migrations are strictly **forward-only** inside atomic transactions
(`db.transaction(...)`) recorded in `schema_version`:

1. **`001_initial.sql`**: `schema_version`, `accounts` (keyed by Google Drive's immutable
   `permissionId`), and key-value `settings`.
2. **`002_files.sql`**: `files` table (`INTEGER PRIMARY KEY` explicit `rowid`), `files_fts` FTS5
   trigram table, selective `INSERT`/`UPDATE OF name`/`DELETE` triggers, and base indexes
   (`idx_files_account_starred WHERE starred = 1`,
   `idx_files_account_taken WHERE taken_at IS NOT NULL`).
3. **`003_albums.sql`**: `albums` and `album_items` virtual collections (`ON DELETE CASCADE`).
4. **`004_vault.sql`**: `vault_settings` (salt + canary ciphertext + IV) and `vault_files`
   (`encrypted_payload BLOB`, `iv`).
5. **`005_optimization.sql`**: Covering & expression indexes (`idx_files_photos_timeline_fast`,
   `idx_files_browse_covering`, `idx_album_items_covering`).
6. **`006_media_classification.sql`**: Adds `duration_ms`, `is_media`, `is_hidden`, `hidden_reason`;
   runs a `WITH RECURSIVE hidden_tree` CTE to quarantine `node_modules`, `.git`, `__pycache__`, and
   `.venv` descendants; builds partial gallery timeline index `idx_files_gallery_timeline`.
7. **`007_video_classification.sql`**: Refines video classification so real `video/*` formats render
   without requiring optional `videoMediaMetadata`, while still quarantining `video/mp2t` / `.ts`
   TypeScript code files lacking video stream metadata.

### 7.3 Sub-5ms Hybrid Search: FTS5 Trigram + Escaped `LIKE`

Because file searches often look for mid-word substrings (e.g., `"vacation"` matching
`"2026_summer_vacation.jpg"` or `"img"` matching `"DSC_img_01.png"`), standard word-prefix
tokenizers fail. Project Sunflower solves this in `files.ts` and `002_files.sql`:

- **External-Content FTS5 (`content='files', content_rowid='rowid', tokenize='trigram'`):** Avoids
  duplicating filenames twice on disk while indexing every 3-character sequence.
- **Selective Triggers:** `files_fts_update` is scoped strictly to `AFTER UPDATE OF name ON files`
  so background sync updates to `thumbnail_url`, `starred`, or `trashed` never waste CPU rewriting
  the FTS index.
- **Hybrid Query Routing (`searchFiles`):**
  - Queries with `length >= 3` pass through `sanitizeFts5Query()` (`"token"*`) and query
    `files_fts MATCH ? ORDER BY rank`.
  - Short 1–2 character queries (below trigram length 3) or punctuation fall back cleanly to an
    escaped `LIKE '%q%' ESCAPE '\'` query sorted by `modified_at DESC`.

### 7.4 Covering Indexes & Recursive Tree Filtering

- **Zero-Sort Timeline Pagination (`idx_files_gallery_timeline`):** Indexed on
  `(account_id, COALESCE(taken_at, modified_at) DESC) WHERE is_media = 1 AND is_hidden = 0 AND trashed = 0`,
  matching the gallery SQL `WHERE` and `ORDER BY` clauses verbatim so SQLite reads pages directly in
  sorted index order without temporary heap sorting.
- **Recursive Code-Folder Isolation (`recomputeHiddenFiles`):** Uses a `WITH RECURSIVE hidden_tree`
  Common Table Expression joining `files.parent_id = hidden_tree.id` down arbitrary folder depths so
  source files and test fixtures inside repositories remain searchable under **Files** without
  cluttering the **Photos** timeline.

---

## 8. Google Drive OAuth, Sync Engine & Media Pipeline

### 8.1 OAuth 2.0 PKCE & Scope Hygiene

Implemented with `googleapis` (`189.0.0`) and `google-auth-library` (`11.3.2`) in
`apps/server/src/auth/pkce.ts` and `apps/server/src/routes/auth.ts`:

- **RFC 7636 PKCE (`S256` exclusively):** Generates 32 CSPRNG bytes (`43`-char base64url
  `codeVerifier`) and computes `codeChallenge = BASE64URL(SHA256(codeVerifier))`.
- **CSRF `state`:** 16 CSPRNG bytes (32 hex chars) stored in an in-memory `Map<state, PendingAuth>`
  automatically purged after `10 minutes`.
- **Scope Minimization:** Requests only `https://www.googleapis.com/auth/drive.readonly` by default
  (or `https://www.googleapis.com/auth/drive` when full write features like star/rename/folder
  creation are chosen), requesting `access_type: 'offline'` and `prompt: 'consent'` so Google issues
  a long-lived `refresh_token`.
- **Revocation Resilience (`oauth-client.ts`):** `getAuthenticatedDrive()` eagerly refreshes access
  tokens via `oAuth2Client.getAccessToken()`. If Google returns `invalid_grant` or revoked-token
  errors, the account row is marked `needs_reauth` cleanly in SQLite so the UI prompts re-linking
  rather than crashing in a retry loop.

### 8.2 Native OS Keychain + Encrypted File Fallback (`keychain.ts`)

OAuth Client IDs, Client Secrets, and per-account Refresh Tokens never enter SQLite unencrypted:

1. **Primary (`@napi-rs/keyring 2.1.2`):** Stores secrets in native OS Credential Managers (Windows
   DPAPI Credential Manager, macOS Keychain, Linux `libsecret`). Because Windows Credential Manager
   enforces a **2,560-byte cap per entry**, `keychain.ts` splits credentials into separate entries
   under service `projectsunflower` (`client-id`, `client-secret`, `token-<permissionId>`), with
   transparent read migration from legacy service names (`sunflowerdrive`, `driveshell`).
2. **Fallback (`<dataDir>/keychain.enc.json`, mode `0600`):** Automatically engages if the native
   module fails to load (e.g., headless CI/containers). Derives a 256-bit key via
   `crypto.pbkdf2Sync(..., 100_000, 32, 'sha256')` over a machine-scoped identifier and encrypts
   values via **AES-256-GCM** stored as `salt || iv || authTag || ciphertext`.

### 8.3 Resumable Sync, Changes API & Rate-Limit Backoff

- **Full Resumable Sync (`full-sync.ts`):** Fetches `1,000` files/page from `drive.files.list`
  (`includeRemoved` awareness on sync), transforms each entry via `mapDriveFile()`, upserts pages
  inside a single SQLite `db.transaction`, persists `full_sync_page_token` after every page, pauses
  100 ms between pages to avoid quota spikes, recomputes recursive `hidden_tree` flags, and seals
  completion by storing `drive.changes.getStartPageToken()`.
- **Incremental Sync & Scheduler (`incremental-sync.ts`, `scheduler.ts`):** Maintains a per-account
  mutex (`activeSyncs`) so concurrent triggers never race. Runs an immediate incremental delta pull
  on server startup and every **5 minutes** thereafter via `drive.changes.list`, handling both
  upserts and Drive deletions/trashes while advancing `changes_page_token`.
- **Exponential Backoff with Jitter (`drive-api.ts`):** `withBackoff()` retries transient Google
  errors (`429`, `500`, `502`, `503`, `504`, plus `403` rate/quota reasons) up to 5 times starting
  at `1,000 ms`, doubling up to `60,000 ms` with **±25% jitter** (`0.75 + Math.random() * 0.5`).
- **EXIF & Smart Filename Date Extraction (`extractMediaDate`):** Parses standard
  `YYYY:MM:DD HH:MM:SS` camera EXIF timestamps, then camera/screenshot naming conventions
  (`Screenshot_YYYY-MM-DD`, `IMG_YYYYMMDD`), while explicitly rejecting `Snapchat-...` filenames
  whose random integer IDs start with `20...` to prevent false future/past dates.

### 8.4 Pure Cross-Platform Media Classifier (`@driveshell/shared`)

Repositories stored on Google Drive routinely contain TypeScript sources (`.ts`, `.cts`, `.d.ts`),
which many MIME databases mislabel as **`video/mp2t`** (MPEG-2 Transport Stream). `isRealMedia()`
inside `packages/shared/src/media/media-classifier.ts` solves this identically on both desktop
server and Android client:

- Excludes Google Workspace native files (`application/vnd.google-apps.*`) and known non-media
  extensions (`.pdf`, `.json`, `.js`, `.zip`, `.apk`, etc.).
- Unconditionally excludes TypeScript extensions matched by `/\.(d\.(?:m|c)?ts|c?ts)$/i`.
- Accepts all `image/*` (retaining HEIC/HEIF/RAW for Google Drive server-side thumbnail JPEG
  conversion).
- Accepts non-`mp2t` `video/*` files cleanly, and permits `.mts`/`.m2ts` (`video/mp2t` AVCHD
  camcorder footage) **only** when `videoMediaMetadata` confirms real video dimensions or duration.

### 8.5 High-Throughput Thumbnail Cache & RFC 7233 Streaming (`media.ts`)

1. **Magic-Byte Validated Thumbnail Cache (`GET /api/media/:fileId/thumb`):**
   - Resolves safe cache path inside `<dataDir>/thumbs/<safeId>_s<size>.jpg` (`size` clamped to
     `1..1600`).
   - Validates cached files by inspecting the first 16 bytes for authentic image magic headers
     (**JPEG** `FF D8`, **PNG** `89 50 4E 47`, **WebP** `RIFF....WEBP`, **GIF** `GIF`) before
     streaming from disk with immutable 7-day headers—purging any corrupted leftovers automatically.
   - Cache misses validate Drive's `thumbnail_url` through SSRF guard `fetchWithGuard()`, falling
     back to `drive.files.get` for a fresh Drive-transcoded JPEG link (handling HEIC & RAW camera
     photos seamlessly).
2. **RFC 7233 Byte-Range Video Proxy (`GET /api/media/:fileId/stream`):**
   - Parses `Range: bytes=start-end`, enforces `416 Range Not Satisfiable` bounds checks against
     known file size, and forwards the Range header to Google Drive's `?alt=media` stream.
   - Binds `req.raw.on('close', ...)` to `.destroy()` the upstream Drive TCP stream immediately if
     the user seeks elsewhere or closes the lightbox—preventing leaked cloud downloads.
   - If an upstream response omits `206` and responds with `200`, `createRangeSliceStream()`
     (`Transform` stream) slices chunks accurately to the exact requested byte bounds.

### 8.6 Tier-2 On-Demand FFmpeg Video Transcoder (`transcoder.ts`)

Browsers and WebView2 cannot natively decode certain formats (e.g., HEVC/H.265 without hardware
codec licenses, Apple ProRes `.mov`, AVCHD `.mts`, or Snapchat `.mp4` exports with the `moov`
metadata atom placed at the end of the file).

**Two-Path Fast Optimization:**

1. **Discovery & Single-Flight Coalescing:** `getFFmpegPath()` and `getFFprobePath()` probe
   `FFMPEG_PATH`, bundled sidecar paths, system `PATH` (`where`/`which`), and Windows WinGet package
   folders. Concurrent transcode requests for the same `fileId` share a single in-flight Promise
   inside `activeJobs` (`Map<string, Promise<string>>`).
2. **Disk Download (`raw_*.tmp`):** Downloads upstream Drive bytes to disk first because
   `moov`-at-end MP4s fail on non-seekable `stdin` pipes.
3. **Probe & Zero-CPU Remux vs. Ultrafast Encode:**
   - Queries `ffprobe` for the primary video codec
     (`-select_streams v:0 -show_entries stream=codec_name`).
   - **Fast Path (`isH264`):** Remuxes losslessly in `<150 ms` with **zero video re-encoding** using
     `-c copy -movflags +faststart`, relocating the `moov` atom to the file header for instant range
     playback.
   - **Transcode Path (fallback or non-H.264):** Transcodes cleanly via `libx264`
     (`-preset ultrafast -crf 23 -pix_fmt yuv420p`) and `aac` (`-b:a 128k`) with
     `-movflags +faststart`, then atomically renames the completed output to
     `<dataDir>/transcode_cache/<fileId>_h264.mp4` and serves it via `serveLocalMediaFile()` with
     full `HTTP 206` seeking support.

---

## 9. Zero-Knowledge Cryptography & Private Vault (WebCrypto + SDV1)

Both platforms implement client-side encryption exclusively with standard **WebCrypto
(`window.crypto.subtle`)**—zero plaintext passphrases, unencrypted files, or raw encryption keys
ever reach the server or disk logs.

Notably, the repository contains **two related cryptographic implementations** reflecting active UI
integration alongside the frozen next-generation `SDV1` specification:

### 9.1 Active Vault Layer (UI + SQLite `004_vault.sql` + Mobile IndexedDB)

Used today by `apps/web/src/features/vault/VaultView.tsx`, `apps/web/src/lib/vault-crypto.ts`,
`apps/server/src/routes/vault.ts`, and `mobile-client.ts`:

- **Key Derivation:** Derives a **non-extractable** (`extractable: false`) `AES-GCM` `256`-bit
  `CryptoKey` in browser/WebView RAM from the user's passphrase and a 32-byte CSPRNG salt via
  **PBKDF2-SHA256 (100,000 iterations)**.
- **Zero-Knowledge Canary Authentication:** Encrypts the constant `'driveshell-vault-verified'` with
  a fresh 12-byte IV on setup (`salt`, `canaryCiphertext`, `canaryIv` stored in SQLite
  `vault_settings` or mobile `localStorage`). Unlock succeeds iff AES-GCM authentication and
  decryption recover that exact canary string.
- **Encrypted Storage:** Encrypts uploaded payloads with fresh 96-bit IVs into ciphertext blobs
  (`vault_files` SQLite table or `SunflowerMobileDB` `vault_files` store, up to 50 MiB/request on
  desktop).
- **Operational Privacy (`VaultView.tsx`):** Enforces a **300-second (`5 min`) inactivity
  auto-lock** timer (`AUTO_LOCK_SECONDS`), wipes `CryptoKey` state and passphrases on
  lock/back-navigation, and revokes every decrypted preview `URL.createObjectURL()` blob handle
  immediately on lock or file deletion.

### 9.2 Next-Generation Portable Container Engine (`SDV1` in `packages/shared`)

Implemented and unit-tested (`vault-sdv1.test.ts` + `packages/vault-spec/test-vectors.json`) inside
`packages/shared/src/vault/` (`format.ts`, `vault-engine.ts`, `webcrypto-provider.ts`,
`migration.ts`):

- **Key Hierarchy (`VaultCryptoProvider`):**
  1. Passphrase + Salt -> **KEK (Key Encryption Key)**. _(Note: `WebCryptoProvider.deriveKek`
     currently uses WebCrypto PBKDF2-SHA256 100,000 iterations for zero-WASM WebView portability
     while preserving `{ algorithm: 'argon2id', memoryCostKiB: 65536, timeCost: 3, parallelism: 4 }`
     metadata in types)._
  2. `wrapMasterKey` / `unwrapMasterKey` protects an independent random **Master Key (MK)** with
     AES-256-GCM so passphrase rotation only re-wraps MK without re-encrypting gigabytes of files.
  3. **HKDF-SHA256 Subkeys (`deriveFileKey`):** Derives unique 256-bit per-file subkeys
     (`info = 'sunflower-vault-v1-file-key'`) using a 32-byte per-file salt.
- **SDV1 Binary Framing & Anti-Truncation Nonces:**
  - Header layout:
    `4B Magic (0x53445631 "SDV1") | 2B Version (1) | 32B File Salt | 12B Header IV | 4B Metadata Length | NB Encrypted JSON Metadata | 16B Header Auth Tag`.
  - Streams file payloads in **1 MiB (`1,048,576 B`) AES-256-GCM chunks**, each appended with its
    16-byte authentication tag.
  - **Deterministic 12-Byte Chunk Nonce (`constructChunkNonce`):**
    `[4B fileKey prefix | 7B big-endian chunk index | 1B final flag (0x01 final, 0x00 intermediate)]`.
    Any chunk reordering, deletion, insertion, or tail truncation immediately invalidates GCM tag
    verification.
- **Random-Access Seek Decryption (`decryptRange`) & Memory Hygiene:** Computes exact byte offset
  `headerLength + chunkIndex * (1 MiB + 16B)` to decrypt arbitrary video byte ranges without
  buffering full files, calls `zeroize()` (`buffer.fill(0)`) on sensitive typed arrays, and supplies
  `migrateLegacyToSdv1()` for upgrading legacy single-blob vault files.

---

## 10. Frontend Architecture, Design System & Gesture Engine

### 10.1 React 19 + Unified Platform Adapter (`api.ts`)

**UI State & Concurrency:** Built on **React 19.0.0** without external global state managers
(`App.tsx`, hooks, memoized view components). Heavy state updates (initial photo array hydration,
filter transitions `All` / `Photos` / `Videos` / `Favorites`) are wrapped in `startTransition()` so
header interactions, ripples, and animations remain responsive while lists reconcile.

**Platform Routing (`apps/web/src/lib/api.ts`):** Every UI feature imports functions from `api.ts`
(`getPhotos`, `getPhotoMonths`, `triggerSync`, `triggerFileDownload`, `updateFile`,
`getVaultStatus`, `listAlbums`, etc.), which transparently route calls to:

- `mobile-client.ts` when `isCapacitor()` is true (Android native runtime).
- Loopback Fastify (`http://127.0.0.1:3001` with cached `sunflower_session_token` bootstrapped from
  `/health` in `sessionStorage` + `credentials: 'include'`) when `isTauriDesktop()` is true.
- Same-origin relative `/api/*` with `HttpOnly SameSite=Strict` cookies in standard browser/Vite
  mode.

### 10.2 Tokenized Design System & Adaptive Safe Areas

`apps/web/src/styles/globals.css` + `tailwind.config.ts` define a custom semantic CSS variable
architecture (`--ds-*`):

- **Dark-First 5-Level Zinc Depth + Light Theme:** Uses `--zinc-950` (`#09090b`) through
  `--zinc-850` for elevation hierarchy, toggling smoothly via `[data-theme='light']` attribute
  switches without CSS-in-JS runtime overhead.
- **Respects Hardware & OS Preferences:** Includes `@media (prefers-reduced-motion: reduce)` zeroing
  animation timings and dynamic notch/cutout safe-area offsets
  (`paddingTop: max(env(safe-area-inset-top, 0px), 48px..52px)`, `safe-bottom`) so top toolbars and
  floating pills stay clear of camera punch-holes and gesture bars across devices.
- **GPU Composited Animations:** Custom `@keyframes` (`shimmer`, `fade-in`, `slide-in-left`),
  backdrop glassmorphism (`.glass`), and `.skeleton` placeholders.

### 10.3 High-Density Virtualized Gallery & Ergonomic Density Zoom

Rather than forcing brittle fixed-pixel height lists across varying device widths and column counts,
`GalleryView.tsx` + `VirtualMonthSection.tsx` implement a lightweight, zero-dependency
virtualization and progressive hydration pipeline:

1. **Dual `IntersectionObserver` Virtualization:**
   - **Section Render Gating (`VirtualMonthSection.tsx`):** Observes every Month-Year container with
     a generous **`rootMargin: '1200px 0px 1200px 0px'`**. Off-screen sections collapse to
     lightweight height-estimated placeholders (`minHeight` calculated from `ESTIMATED_COLS[zoom]`
     and `ESTIMATED_ROW_HEIGHTS[zoom]`), emitting **0 tile DOM nodes and 0 `<img>` network
     requests** until scrolled near the viewport. Once mounted, tiles stay mounted for smooth
     backward scrolling without re-decoding flash.
   - **Infinite Scroll Sentinel:** Observes a bottom sentinel (`rootMargin: '600px'`) to paginate
     `120` items per batch (`PAGE_SIZE`), deduplicated by Drive `id` and filtered through
     `isRealMedia`.
   - **Zero-Reflow Active Month Badge:** Uses a top-band `IntersectionObserver`
     (`rootMargin: '-60px 0px -75% 0px'`) to update the active Month header pill
     asynchronously—never polling `getBoundingClientRect()` on scroll events.
2. **Memoized Tile Grid & Adaptive Retry (`GalleryTile.tsx`, `MediaThumbnail.tsx`):**
   - `GalleryTile` wraps `React.memo` with a strict equality comparator (`file.id`, `starred`,
     `zoom`, `globalIndex`).
   - `MediaThumbnail` fades decoded bitmaps smoothly from `opacity-0` to `opacity-100`, performs a
     single 400 ms delayed retry on transient load errors, and degrades gracefully to a file-type
     placeholder icon. _(A standalone `thumbnail-cache.ts` module also defines session
     negative-cache helpers, while `PhotoLightbox.tsx` uses its own `failedVideoPlaybackSet` for
     broken codecs.)_
   - During cold sync (`photos.length === 0`), `PinterestLoadingGrid.tsx` displays a staggered
     multi-column pulse masonry grid.
3. **4-Level Interactive Density Zoom:**
   - Supports levels `1` (`5..11` columns, `200px` thumbs) through `4` (`1..2` columns, `1200px`
     thumbs).
   - Controlled via **two-finger pinch/stretch touch gestures** (`±45px` threshold, `350ms`
     cooldown) anywhere over the grid, keyboard `+`/`-`, desktop header buttons, or an ergonomic
     **floating bottom-right dock** paired with an animated `zoomBadge` HUD pill.

### 10.4 Lightbox Inspection, Video Fallback & Hardware Navigation

- **Photo Inspection & Touch Physics (`PhotoLightbox.tsx`):**
  - Supports **Pinch-to-Zoom (`1.0x–5.0x`)**, **Double-Tap toggle (`1.0x ↔ 2.5x`)**, **2D clamped
    mouse/touch Pan & Drag** while zoomed, **90° rotation**, and **velocity-aware horizontal swipe
    navigation** (`SWIPE_THRESHOLD = 50px` or fast swipe `>25px` with velocity `>0.3`).
  - **Deferred Pre-Fetching:** Waits for `highResLoaded === true` before background-warming adjacent
    images (`+1`, `-1`, `+2`) after `400ms` so the active image retains 100% bandwidth priority.
  - **Video UX & Persistence:** Persists user volume/mute in `localStorage`, tears down video `src`
    buffers cleanly on slide change (`pause()` + `removeAttribute('src')` + `load()`), and catches
    native decode errors to render an inline **Transcode & Play (H.264)**, **Open in Drive**, or
    **Download** recovery panel.
- **GPU Drawer & Compact Toast (`Sidebar.tsx`, `SyncToast.tsx`):**
  - `Sidebar.tsx` operates as a hardware-composited `translate-x-*` overlay
    (`willChange: 'transform'`) over mobile/gallery views so sliding the drawer never reflows the
    grid behind it.
  - `SyncToast.tsx` defaults to a minimal bottom-left floating circular indicator (`40px × 40px`)
    displaying live sync spinner/success/error state, expanding on tap into a detailed
    progress/dismissible card.
- **Android Hardware Back Router (`back-button.ts` + `App.tsx`):**
  - Maintains a **LIFO stack** of React handlers intercepted from `@capacitor/app`'s `backButton`
    event: Lightbox sub-modals (Album Picker / Info / Fullscreen / Zoom) unwind first -> Lightbox
    closes -> Vault locks -> Sidebar/TopBar closes -> Child Views return cleanly to Gallery -> App
    exits only at the root Gallery state.

---

## 11. Defense-in-Depth Security Controls

Every backend and frontend boundary implements explicit defensive controls enforcing invariants
**INV-01 through INV-10**:

| Threat Vector                                | Module / Enforcement Mechanism                | Concrete Implementation                                                                                                                                                                                                                                                                                                                                                    |
| :------------------------------------------- | :-------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Zero Telemetry & Interface Isolation**     | Fastify `listen` + static egress              | Listens strictly on `127.0.0.1` (`src/index.ts`); external calls limited solely to Google OAuth/Drive hosts                                                                                                                                                                                                                                                                |
| **DNS Rebinding Attacks**                    | `session.ts` `onRequest` hook                 | Validates the `Host` header against loopback (`127.0.0.1` or `localhost` with optional port); external hosts receive `HTTP 400 Bad Host header`                                                                                                                                                                                                                            |
| **Cross-Site Request Forgery & Tab Probing** | `session.ts` + `@fastify/cors`                | 128-bit CSPRNG `SESSION_TOKEN` compared via constant-time `crypto.timingSafeEqual`; `ds_session` cookie uses `HttpOnly; SameSite=Strict`; rejects `Sec-Fetch-Site: cross-site` (`403`), untrusted `Origin` on `POST/PUT/PATCH/DELETE`, and `Sec-Fetch-Mode: navigate` on `/api/vault/*`; strips `Cache-Control` via `no-store, no-cache, must-revalidate, private`         |
| **SSRF & Token Forwarding via Proxy**        | `utils/outbound-guard.ts`                     | `validateOutboundUrl` & `fetchWithGuard`: strict `https:`, port `443` only, rejects raw IPv4/IPv6/`localhost`/`169.254.169.254`/embedded userinfo, enforces `.googleusercontent.com` / `.googleapis.com` suffix matching, validates each manual redirect hop (`maxRedirects = 3`), enforces 10 s timeout + 15 MiB body cap, and **never forwards `Authorization` headers** |
| **Stored-XSS via Malicious Drive Files**     | `routes/media.ts`, `auth/security-headers.ts` | Uniform baseline headers (`nosniff`, `X-Frame-Options: DENY`, `COOP: same-origin`, `Permissions-Policy`); `isSafeInlineMime()` restricts inline rendering strictly to safe raster/audio/video formats—forcing `Content-Disposition: attachment` + `application/octet-stream` for `.svg`, `.html`, `.xml`, `.js`, `.pdf`, alongside CRLF/quote filename sanitization        |
| **Path Traversal & NTFS ADS Abuse**          | `utils/path-safety.ts`                        | `resolveSafePath()` rejects `\0` null bytes, `:` (NTFS Alternate Data Streams), `..` / absolute escapes outside base directory via `path.relative`, and Windows DOS reserved names (`CON`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`)                                                                                                                                            |
| **SQL / FTS5 Query Injection**               | `utils/fts-sanitizer.ts`, prepared SQL        | Extracts unicode/alphanumeric tokens, doubles quotes (`"` -> `""`), quotes prefix terms (`"token"*`) so FTS5 boolean operators (`AND`, `OR`, `NEAR`, column filters) cannot throw syntax errors or hijack query logic; all queries use bound parameters                                                                                                                    |
| **Brute Force / Local Abuse**                | `utils/rate-limiter.ts`                       | Sliding-window in-memory rate limiter (`HTTP 429` + `Retry-After`) applied to `/api/setup/credentials` (`20 req/min`) and `/api/vault/*` (`60 req/min`)                                                                                                                                                                                                                    |

---

## 12. Testing, E2E Verification & Benchmarking

Project Sunflower backs its runtime components with automated unit, integration, browser E2E, and
synthetic benchmark tooling:

- **Vitest `2.1.5` Unit & Integration Suites (`pnpm test`):**
  - **`apps/server/test/` (17 test files):** Dedicated suites verify OAuth PKCE challenge
    round-trips, session/CORS boundaries, baseline security headers, Pino log redaction, path
    traversal rejection (`path-safety.test.ts`), rate limiting (`rate-limiter.test.ts`), FTS5
    sanitizer safety (`fts-sanitizer.test.ts`), environment origin enforcement
    (`environment-origin.test.ts`), gallery/file/album/vault DB routes, RFC 7233 range slicing &
    mime safety (`media-stream.test.ts`), media classification (`media-classifier.test.ts`), sync
    engine/backoff (`sync.test.ts`), video metadata backfill (`backfill-video-metadata.test.ts`),
    FFmpeg transcoder flags/coalescing (`transcoder.test.ts`), and `SDV1` cryptographic vectors
    (`vault-sdv1.test.ts`).
  - **`apps/web` (`jsdom 25.0.1`):** Verifies WebCrypto vault round-trips, API client session
    bootstrapping/retry, and UI error states.
  - **`packages/shared`:** Verifies pure classifier rules and timeline helpers with zero Node/DOM
    leakage.
- **Playwright `1.48.2` E2E (`pnpm test:e2e`):** Configured in `apps/web/playwright.config.ts`
  targeting Microsoft Edge (`channel: 'msedge'`) against Vite dev server (`127.0.0.1:5173`) to
  exercise wizard/gallery interactions end-to-end.
- **Reproducible Benchmark Harness (`scripts/bench/` + `apps/server/scripts/seed.ts`):**
  - Invoked via `pnpm bench` (`scripts/bench/run-all.ts`), orchestrating `db-bench.ts` (SQLite query
    latency against seeded 100k synthetic datasets), `server-bench.ts` (cold start, thumb hit
    latency, concurrency throughput, range latency), `sync-bench.ts` (bulk transaction rate &
    event-loop delay p99), `bundle-bench.ts` (production gzip sizes), and `scroll-bench.ts`.

---

## 13. Codebase vs. Legacy Documentation Notes

Because the repository evolved rapidly from its early desktop prototype ("DriveShell") into
v1.0/v1.1 multi-platform **Project Sunflower**, three details differ between older docs/badges and
the live source verified on disk:

1. **Capacitor & Android SDK Versions:** `package.json` and `apps/web/package.json` run **Capacitor
   `8.6.0`** (with `8.x` plugins) and `android/variables.gradle` sets `minSdkVersion = 24` /
   `compileSdkVersion = 36` / `targetSdkVersion = 36`, whereas an older `README.md` badge still
   displays `Capacitor v7` / `API 26+`.
2. **State Management & Gallery Virtualization:** `docs/architecture.md`, `README.md`, and early
   comments in `App.tsx` mention TanStack Query, TanStack Virtual, or Zustand; **none of those
   packages are installed**. The active app intentionally keeps its bundle minimal (~108 KB gzip JS
   baseline) using native React 19 hooks, custom SSE/fetch abstractions (`api.ts`), and native
   `IntersectionObserver` section gating (`VirtualMonthSection.tsx`).
3. **Vault Implementation Progression:** Active UI encryption (`VaultView.tsx` + `vault-crypto.ts` +
   SQLite `vault_files`) uses single-pass PBKDF2-SHA256 + AES-256-GCM blobs, while the frozen
   **SDV1** chunked AEAD format + HKDF per-file keys + byte-range seeking engine lives alongside it
   in `packages/shared/src/vault/` for portable chunked media support.

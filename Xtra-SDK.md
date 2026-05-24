dirplayer-rs ships an **external Xtra plugin system**: you can author a Director Xtra as a standalone Rust crate that compiles to a `.wasm` module, and the host (vm-rust) loads it at runtime through a registry. Lingo `new(xtra "MyXtra")` then routes through the plugin instead of needing a built-in port.

This page documents:

- The SDK crate (`xtra-sdk`) — what plugins implement, the trait surface, the wire format
- How wasm plugins are loaded — registry, on-demand, conventions
- Per-environment configuration — dev / Electron / polyfill / extension / E2E tests
- The submodule + build pipeline
- Worked example (BobbaXtra)

---

## Quick start — write a plugin

```rust
// xtras/my-xtra/src/lib.rs
use xtra_sdk::plugin::{XtraInstance, XtraPlugin, XtraResult};
use xtra_sdk::{Datum, host_env};

pub struct MyPlugin;
pub struct MyInstance { counter: i32 }

impl XtraPlugin for MyPlugin {
    type Instance = MyInstance;
    fn xtra_name() -> &'static str { "MyXtra" }
    fn create_instance(_args: &[Datum]) -> XtraResult<MyInstance> {
        Ok(MyInstance { counter: 0 })
    }
}

impl XtraInstance for MyInstance {
    fn call_handler(&mut self, name: &str, args: &[Datum]) -> XtraResult<Datum> {
        match name {
            "greet" => {
                let who = args.first().and_then(|d| d.as_str()).unwrap_or("world");
                Ok(Datum::String(format!("Hello, {}", who)))
            }
            other => Err(format!("MyXtra: unknown handler {}", other)),
        }
    }
}

xtra_sdk::export_plugin!(MyPlugin);
```

```toml
# xtras/my-xtra/Cargo.toml
[package]
name = "my-xtra"
edition = "2024"
[lib]
crate-type = ["cdylib", "rlib"]
[dependencies]
xtra-sdk = { path = "../../xtra-sdk" }
```

Build and copy to `public/`:

```bash
npm run build-xtras
```

In a Lingo movie:

```lingo
x = new(xtra("MyXtra"))
put x.greet("there")
-- "Hello, there"
```

---

## The plugin contract

### `XtraPlugin` (plugin-level)

Implemented once per plugin on a unit struct.

| Method | When called |
|---|---|
| `xtra_name() -> &'static str` | Returned to the host during registration. Case-insensitive match against Lingo names. |
| `create_instance(args) -> XtraResult<Self::Instance>` | Movie executes `new(xtra "Name", ...)`. |
| `has_static_handler(name) -> bool` (optional, default `false`) | Host asks before dispatching static (no-instance) calls. |
| `call_static_handler(name, args) -> XtraResult<Datum>` (optional) | Static handler dispatch. |
| `has_async_handler(name) -> bool` (optional, default `false`) | Reserved for a later spec version; the SDK has no async dispatch path yet. |

### `XtraInstance` (per-instance)

Implemented on the type used as `XtraPlugin::Instance`.

| Method | When called |
|---|---|
| `call_handler(&mut self, name, args) -> XtraResult<Datum>` | Movie calls `instance.handlerName(...)`. `name` is already lowercased by the host. |
| `destroy(&mut self)` (optional, default no-op) | Movie unloads or player resets. Use to release external resources. |

### `export_plugin!(YourPlugin)`

One macro invocation replaces ~50 lines of C-ABI boilerplate. It emits the per-plugin instance registry plus all eight `__xtra_*` exports plus `__plugin_alloc` / `__plugin_dealloc`, matching the WIT contract in [xtra-sdk/dirplayer-xtra.wit](../blob/main/xtra-sdk/dirplayer-xtra.wit).

```rust
xtra_sdk::export_plugin!(MyPlugin);
```

Plugin authors never touch the C-ABI by hand.

---

## `Datum` — the universal value type

`xtra_sdk::Datum` mirrors Director's value system 1:1. The wire format is **postcard** (a compact serde-derived binary encoding); host and plugin both pull serialization through the SDK so the encoding stays in lockstep.

| Variant | Carries | Wire shape |
|---|---|---|
| `Void` | — | tag only |
| `Int(i32)` | 32-bit signed | varint |
| `Float(f64)` | 64-bit IEEE float | 8 raw bytes |
| `String(String)` | UTF-8 | length-prefixed UTF-8 bytes (validated on decode) |
| `Bool(bool)` | true / false | 1 byte |
| `Symbol(String)` | `#name` | length-prefixed UTF-8 |
| `List(Vec<Datum>)` | linear list | length-prefixed sequence |
| `PropList(Vec<(Datum, Datum)>)` | key→value | length-prefixed pair sequence |
| `Point(f64, f64)` | `(locH, locV)` | 16 raw bytes |
| `Rect(f64, f64, f64, f64)` | `(left, top, right, bottom)` | 32 raw bytes |
| `XtraRef(String, u32)` | `(xtra-name, instance-id)` | name + id |
| `ByteArray(Vec<u8>)` | arbitrary bytes (random output, crypto keys, compressed buffers) | length-prefixed raw run, **no UTF-8 validation** |

> ⚠️ **`String` cannot carry non-UTF-8 bytes** through the wire — postcard's `String` deserializer runs `core::str::from_utf8`. Use `ByteArray` for any handler that round-trips binary data.

Helpers:

```rust
datum.is_void()
datum.as_int()         // Option<i32>
datum.as_str()         // Option<&str>  — matches Datum::String AND Datum::Symbol
datum.as_bool()        // Option<bool>
proplist.prop_get(key) // Option<&Datum>, case-insensitive on String/Symbol keys
```

`Datum::ByteArray` on the plugin side maps to host `Datum::String` via **Latin-1** (byte `b` → `char b`) when returned to Lingo — matching how the multiuser / file-io xtras already expose binary data to scripts.

---

## `host_env` — services the host provides

Plugins call into the host through a single extern (`dx_host_call`) discriminated by an op ID. From a plugin author's perspective these are just normal Rust functions — see [xtra-sdk/src/host_env.rs](../blob/main/xtra-sdk/src/host_env.rs).

| Function | Effect |
|---|---|
| `log(msg: &str)` | Routes to the host's developer console (visible as `[xtra] msg`). |
| `random_fill(len: usize) -> Result<Vec<u8>, String>` | Cryptographically-secure random bytes via `window.crypto.getRandomValues` (1 MB cap). |
| `storage_get(key: &str) -> Option<String>` | Reads from host `localStorage`. |
| `storage_set(key: &str, val: &str) -> Result<(), String>` | Writes to host `localStorage`. |
| `create_xtra_instance(name, args)` | Instantiate another loaded xtra. (Inter-xtra dispatch — reserved; surfaces a clear error until wired up.) |
| `call_xtra_handler(name, instance, handler, args)` | Call into another xtra's instance handler. |
| `destroy_xtra_instance(name, instance)` | Drop another xtra's instance. |

### Adding a new host capability — the "three places" rule

The SDK is designed so adding a new host service touches exactly three places:

1. Append a variant to `HostOp` in [xtra-sdk/src/host_env.rs](../blob/main/xtra-sdk/src/host_env.rs). **Never renumber existing entries** — plugins built against older SDK versions assume these numbers are stable.
2. Add the handler arm in `host_call_dispatch` in [vm-rust/src/player/xtra/external.rs](../blob/main/vm-rust/src/player/xtra/external.rs).
3. Add the matching ergonomic wrapper in `xtra-sdk/src/host_env.rs`.

No JS-side change required — the JS dispatcher in [dirplayer-js-api/index.js](../blob/main/dirplayer-js-api/index.js) is a pure pass-through that doesn't decode postcard.

---

## How wasm plugins are loaded

There are three independent triggers, in priority order:

### 1. Movie's `XTRl` chunk (eager, at movie load)

When the host loads a `.dcr`, the [XTRl chunk parser](../blob/main/vm-rust/src/director/chunks/xtra_list.rs) extracts the movie's declared xtra dependencies (e.g. `BobbaXtra.x32`, `Font Xtra.x32`). The host then matches each declared filename against the **registry** and fires any matched URLs through `loadExternalXtra(url)` before `play()`.

### 2. Runtime on-demand (lazy, at `new(xtra "...")`)

If a script does `new(xtra "BobbaXtra")` and the name **isn't yet registered**, the bytecode dispatcher in [vm-rust/src/player/xtra/manager.rs](../blob/main/vm-rust/src/player/xtra/manager.rs) parks on a `futures::oneshot` and asks JS to resolve the name. JS hits the registry → snake_case convention → `loadExternalXtra(url)` → calls back into `complete_external_xtra_load(name, success)`. The bytecode dispatcher resumes and retries the lookup.

This is what makes Habbo Origins movies "just work" — they don't declare BobbaXtra in their XTRl chunk; they construct it at runtime, and the host loads the plugin on first reference.

### 3. Boot-time URL list (eager, always-loaded)

`localStorage.dirplayer_external_xtras` (a JSON array of URLs) — the dev UI's "load these wasms at boot regardless of any movie" knob. Useful for plugins you're actively developing.

---

## The registry

The registry is a name→URL map consulted by both triggers above. It has three sources, merged in order (later wins per key):

1. **`~/xtra-registry.json`** — committed defaults. Each host fetches this through its own host base.
2. **`localStorage.dirplayer_xtra_registry`** — per-developer override (same shape).
3. **Snake_case convention** — if neither source has an entry **and the lookup is from the on-demand path** (Lingo `new(xtra "...")` for an unknown name), the loader tries `~/<snake_case>.wasm` automatically. So `BobbaXtra` → `~/bobba_xtra.wasm`, `OpenURL` → `~/open_url.wasm`. Drop a wasm matching the convention into the host's xtras directory and it just works.

   The convention is **not** consulted by the XTRl-driven eager path (`resolveAndLoadMovieXtras`). XTRl lists Director's built-in xtras (Multiusr, Font Xtra, Shockwave 3D Asset, INETURL, …) which the host handles natively — speculatively fetching every one of those as a wasm would 404 the lot on every movie load. The on-demand path runs only when Lingo *explicitly* asks for an xtra by name, so a convention-URL 404 there is a genuine "movie expected a plugin we don't have" signal.

### URL forms accepted as registry values

The resolver (`_resolveXtraUrl` in [dirplayer-js-api/index.js](../blob/main/dirplayer-js-api/index.js)) understands four forms:

| Form | Resolves against | Use it when |
|---|---|---|
| `https://cdn.example.com/foo.wasm` | itself (absolute URL, any scheme) | Pinning a specific CDN-hosted plugin |
| `~/foo.wasm` | `setXtraHostBase(...)` (per host) | **Recommended** — portable across all hosts |
| `/foo.wasm` | `document.baseURI` (origin root) | Dev-only; breaks in polyfill / extension because they run on third-party pages |
| `foo.wasm` (bare) | `setXtraMovieBase(...)` (the current movie's directory) | When xtras live next to the `.dcr` |

### Registry JSON format

```json
{
  "BobbaXtra.x32":       "~/bobba_xtra.wasm",
  "RemoteCryptoXtra":    "https://cdn.example.com/v3/remote_crypto.wasm",
  "MovieLocalXtra":      "movie_local.wasm"
}
```

Keys are normalized at lookup time (lowercased, `.x32`/`.x16`/`.xtr`/`.wasm` extensions stripped) — so `"BobbaXtra"`, `"bobbaxtra"`, `"BobbaXtra.x32"` all collapse to the same registry key. Match against the movie's XTRl declarations and Lingo `new(xtra "...")` calls is case-insensitive.

---

## Per-environment configuration

Each of the four host environments owns one entry point that sets `setXtraHostBase(...)` and calls `loadDefaultXtraRegistry()`. The user-facing differences below all stem from where the host points its base.

### Dev (`npm start`)

**Entry point:** [src/components/VMProvider.tsx](../blob/main/src/components/VMProvider.tsx)

| Setting | Value |
|---|---|
| Host base | `document.baseURI` (origin root) |
| Registry JSON | `public/xtra-registry.json` (served at `/xtra-registry.json`) |
| Wasm location | `public/<name>.wasm` (served at `/<name>.wasm`) |
| Override | `localStorage.dirplayer_xtra_registry` (per-dev) |

**Setup:**

```bash
git submodule update --init --recursive   # pull bobba-xtra etc.
npm install
npm run build-vm
npm run build-xtras                       # builds every xtras/<name>/ → public/<name>.wasm
npm start
```

### Electron

**Entry point:** Same as Dev — Electron uses VMProvider.tsx; the only difference is `isElectron()` triggers MCP-server init.

| Setting | Value |
|---|---|
| Host base | `document.baseURI` (resolves against the loaded index.html) |
| Registry JSON | `public/xtra-registry.json` |
| Wasm location | `public/<name>.wasm` |

`npm run build-all` does the right thing; the wasms ship inside the app bundle.

### Polyfill

**Entry point:** [polyfill/src/standalone.tsx](../blob/main/polyfill/src/standalone.tsx)

| Setting | Default | Override |
|---|---|---|
| Host base | Polyfill `<script>` directory (`document.currentScript.src`) | `data-xtra-host-base="..."` on the script tag |
| Registry JSON | `<host-base>/xtra-registry.json` | `data-xtra-registry-url="..."` on the script tag |
| Wasm location | `<host-base>/<name>.wasm` | (changes via host-base) |

The polyfill build (`vite.config.polyfill.js`) sets `publicDir: false`, so `public/` is **not** copied to `dist-polyfill/`. Whoever deploys the polyfill is responsible for serving `xtra-registry.json` and the plugin `.wasm` files alongside `dirplayer-polyfill.js`.

**Embedding examples:**

```html
<!-- Defaults: xtras + registry served next to the bundle -->
<script src="/static/js/dirplayer-polyfill.js"></script>

<!-- Custom wasm location (registry takes its default ~/xtra-registry.json
     against the new base) -->
<script src="dirplayer-polyfill.js"
        data-xtra-host-base="https://cdn.example.com/dirplayer-xtras/v1/"></script>

<!-- Custom registry path; wasms still alongside the bundle -->
<script src="dirplayer-polyfill.js"
        data-xtra-registry-url="/static/cfg/xtras-prod.json"></script>

<!-- Both independent: wasms from CDN, registry from app config endpoint -->
<script src="dirplayer-polyfill.js"
        data-xtra-host-base="https://cdn.example.com/dirplayer-xtras/v1/"
        data-xtra-registry-url="https://app.example.com/api/dirplayer/registry.json"></script>
```

### Extension (Chrome / Firefox)

**Entry point:** [extension/src/content-script.tsx](../blob/main/extension/src/content-script.tsx)

| Setting | Value |
|---|---|
| Host base | `chrome.runtime.getURL('')` (extension root) |
| Registry JSON | `chrome-extension://<id>/xtra-registry.json` |
| Wasm location | `chrome-extension://<id>/<name>.wasm` |

**Required manifest updates** (already in [extension/manifest.json](../blob/main/extension/manifest.json) and [manifest.firefox.json](../blob/main/extension/manifest.firefox.json)):

```json
{
  "web_accessible_resources": [{
    "resources": [
      "vm-rust/pkg/*",
      "charmap-system.png",
      "ruffle/*",
      "xtra-registry.json",
      "*.wasm"
    ],
    "matches": ["<all_urls>"]
  }]
}
```

Vite's default `publicDir` copies `public/*` into `dist-extension/`, so the wasms produced by `npm run build-xtras` and the registry JSON end up at the extension root automatically.

### E2E tests

**Browser tests** ([.github/workflows/e2e.yml](../blob/main/.github/workflows/e2e.yml) → `browser` job) run `npm run build-xtras` before Playwright fires up the dev server. The wasms ship into `public/` from the submodules. The runner uses an importmap-only ESM setup with a stub `dirplayer-js-api` that:

- no-ops UI callbacks (`onMovieLoaded`, etc.) — the real bridge would delegate them to `vmCallbacks` which tests never register
- **re-exports the full xtra-bridge surface from the real production bridge** so registry resolution, `loadExternalXtra(url)`, on-demand `new(xtra "...")` loads, and plugin handler dispatch all run the real code path

`run-browser-tests.mjs` copies `dirplayer-js-api/index.js` into the runner dir as `dirplayer-js-api-real.js` next to the stub. The HTML template calls `setVmModule(wasm)` after `await init()` so plugin host calls (`dx_host_call`, `complete_external_xtra_load`) route back into the test wasm — the bridge's `require('vm-rust')` fallback doesn't exist in pure-ESM mode.

#### Loading a plugin from a Rust e2e test

```rust
// Boot harness, point host base at where the runner serves wasms,
// then load a plugin by URL:
let harness = BrowserTestPlayer::new().await;
harness.load_external_xtra("/bobba_xtra.wasm").await?;
harness.load_movie("/some-habbo-movie.dcr").await;
// Inside the movie's Lingo, `new(xtra "BobbaXtra")` now resolves
// to the loaded plugin and returns an XtraInstance.
```

On-demand loading via the registry works the same way: call `setXtraRegistry({ ... })` before `load_movie` and Lingo's `new(xtra "Foo")` for a name in the registry will trigger an on-demand fetch. The snake_case convention fallback (`~/<snake>.wasm`) also fires from the real `onRequestXtraLoad` handler when the registry misses, so dropping `foo_xtra.wasm` into `public/` is enough for a test movie to find it without explicit registration.

**Native tests** don't load wasms from disk — `cargo test` runs against in-memory `DirPlayer` instances without the JS bridge. If a test movie references `new(xtra "X")` natively, the lookup fails with a `ScriptError` and the test is responsible for either avoiding that path or using a stub. The browser-side flow is the only one that exercises actual plugin loading.

---

## Submodule + build pipeline

Plugin source lives under `xtras/<name>/`, each one a separate Rust crate. Some are tracked as **git submodules** pointing at their own repos (so the SDK and the plugin can evolve independently and a published plugin can be updated without churning the host repo):

```
dirplayer-rs/
├── xtra-sdk/              ← the SDK crate (in-tree)
└── xtras/
    ├── example-xtra/      ← in-tree reference plugin
    └── bobba-xtra/        ← submodule → github.com/chameleonxxl/bobba-xtra
```

Each plugin's `Cargo.toml` has a path-relative dep on the SDK:

```toml
xtra-sdk = { path = "../../xtra-sdk" }
```

From `xtras/<name>/`, `../../xtra-sdk` resolves to `dirplayer-rs/xtra-sdk/` — identical for in-tree crates and submodule crates.

### `npm run build-xtras`

[scripts/build-xtras.mjs](../blob/main/scripts/build-xtras.mjs) scans `xtras/*/Cargo.toml`, runs `cargo build --target wasm32-unknown-unknown --release` in each, copies every produced `.wasm` into `public/`.

```bash
npm run build-xtras            # build all
node ./scripts/build-xtras.mjs bobba-xtra  # build just one
```

Empty `xtras/` (no submodule init) is non-fatal — the script prints a hint and exits 0 so a freshly-cloned-without-submodules checkout still builds the rest of the app.

### Adding a new plugin from a separate repo

```bash
# 1. Create the repo with the standard layout (Cargo.toml, src/lib.rs).
# 2. Add it as a submodule under xtras/:
git submodule add https://github.com/you/your-xtra.git xtras/your-xtra

# 3. Commit the .gitmodules + the submodule pointer.
git add .gitmodules xtras/your-xtra
git commit -m "Add your-xtra submodule"

# 4. Build:
npm run build-xtras
```

CI ([.github/workflows/rust.yml](../blob/main/.github/workflows/rust.yml)) checks out submodules recursively and runs `npm run build-xtras` as a sanity step on every PR.

---

## Worked example: BobbaXtra (Habbo Origins crypto)

[github.com/chameleonxxl/bobba-xtra](https://github.com/chameleonxxl/bobba-xtra) ports the Habbo Origins `BobbaXtra.x32` to the SDK. ~170 KB release wasm. Exposes the same Lingo handlers as the native xtra:

- `Crypto_GeneratePublicKey` / `Crypto_SetServerPublicKey` / `Crypto_IsReady`
- `Crypto_EncryptPayload` / `Crypto_EncryptHeader` / `Crypto_DecryptPayload` / `Crypto_DecryptHeader`
- `Crypto_GetSharedKeyHex` / `Crypto_GetLastError`
- `Device_GetMachineId`

Implements DH on the hard-coded 438-bit prime/generator from the native binary, HKDF-SHA256 with `"BobbaXtraHKDFSalt"` + four per-direction info strings, ChaCha20 (no MAC) for the four directions, BX1-XXXX-... machine-id format.

**Manual smoke test in dev:**

```js
// DevTools, clean profile, no localStorage seeding needed —
// public/xtra-registry.json + the convention fallback handle it.
location.reload();
```

```lingo
-- in the Lingo evaluator after a Habbo Origins movie loads
x = new(xtra("BobbaXtra"))
put x
-- <Xtra child "BobbaXtra" #1>

put x.Crypto_GeneratePublicKey()
-- "84563289... (438-bit decimal)"
```

The console shows `[xtra] [bobba] generate_public_key: pub=... (len=...)` from the plugin's `host_env::log` call, confirming the full chain (registry → on-demand load → JS bridge → wasm dispatch → host_env round-trip).

---

## DevTools helpers

VMProvider exposes a small `dirplayer_*` namespace on `window` so you can drive plugin loading from the JS console without restarting the app. These are dev/Electron-only — set up by [src/vm/callbacks.ts](../blob/main/src/vm/callbacks.ts), so they don't exist when the polyfill or extension is the host.

| Window global | Mirrors | Use it for |
|---|---|---|
| `dirplayer_loadExternalXtra(url)` | `loadExternalXtra` from the JS bridge | Force-load a wasm at an arbitrary URL right now |
| `dirplayer_setXtraRegistry(map)` | `setXtraRegistry` | Merge entries into the in-memory registry without touching localStorage |
| `dirplayer_getXtraRegistry()` | `getXtraRegistry` | Inspect what's currently mapped (normalized keys) |
| `dirplayer_resolveAndLoadMovieXtras()` | `resolveAndLoadMovieXtras` | Re-run XTRl→registry resolution against the currently-loaded movie |

```js
// Load a wasm not declared by any movie:
await dirplayer_loadExternalXtra('/bobba_xtra.wasm');

// Add a per-session registry entry on top of xtra-registry.json:
dirplayer_setXtraRegistry({ 'SomeXtra.x32': 'https://cdn.example.com/some.wasm' });

// Inspect the merged registry (JSON + localStorage + ad-hoc additions):
dirplayer_getXtraRegistry();

// Force re-resolution after editing the registry mid-session:
await dirplayer_resolveAndLoadMovieXtras();
```

The `dirplayer_` prefix groups them in DevTools autocomplete and keeps them from colliding with anything a movie or host page might already have on `window`.

---

## Troubleshooting

### `Crypto_GeneratePublicKey()` returns `""`

Plugin built against an older SDK that used `Datum::String` as a byte container for `random_fill`. Rebuild the plugin against the current SDK (which uses `Datum::ByteArray`):

```bash
cd xtras/<plugin>
git pull
cd ../..
npm run build-xtras
```

### `Xtra X is not registered` from `xtra("X")`

You're on a build predating commit `f1e746a8` — `xtra("name")` used to validate eagerly, blocking the `new(xtra "...")` path from ever triggering on-demand load. Update to the on-demand-aware version of `vm-rust`.

### `loadExternalXtra: cannot resolve '~/...' — no host base set`

Your host bootstrap didn't call `setXtraHostBase(...)` before `loadDefaultXtraRegistry()`. Check the entry point for your host:

- Dev / Electron: [VMProvider.tsx](../blob/main/src/components/VMProvider.tsx) — should call `setXtraHostBase(document.baseURI)`
- Polyfill: [standalone.tsx](../blob/main/polyfill/src/standalone.tsx)
- Extension: [content-script.tsx](../blob/main/extension/src/content-script.tsx)

### Polyfill embed sees 404 on `/xtra-registry.json`

Polyfill embeds run on third-party pages where `/xtra-registry.json` resolves against the embedding site's root. Use `data-xtra-registry-url` on the script tag to point at where you actually serve the file, or rely on the default which fetches `~/xtra-registry.json` (i.e. alongside the polyfill bundle).

### Extension gets `CSP / web_accessible_resources` errors loading a `.wasm`

The manifest's `web_accessible_resources.resources` list needs to include the wasm filename pattern (`"*.wasm"` covers everything you build) and `"xtra-registry.json"`. Reload the extension after editing the manifest.

### `cargo test` fails with `unresolved external symbol "dx_host_call"`

The plugin's tests are running on the native target. Add a non-wasm stub at the top of the plugin's `lib.rs`:

```rust
#[cfg(not(target_arch = "wasm32"))]
#[unsafe(no_mangle)]
extern "C" fn dx_host_call(_op: u32, _ptr: *const u8, _len: u32) -> u64 { 0 }
```

Tests that don't touch `host_env::*` then link cleanly. Tests that do touch host services are best run end-to-end through the browser harness.

---

## Reference: where things live

| What | Path |
|---|---|
| SDK source | [xtra-sdk/](../blob/main/xtra-sdk) |
| WIT contract | [xtra-sdk/dirplayer-xtra.wit](../blob/main/xtra-sdk/dirplayer-xtra.wit) |
| Example plugin | [xtras/example-xtra/](../blob/main/xtras/example-xtra) |
| Host adapter | [vm-rust/src/player/xtra/external.rs](../blob/main/vm-rust/src/player/xtra/external.rs) |
| Dispatch wiring | [vm-rust/src/player/xtra/manager.rs](../blob/main/vm-rust/src/player/xtra/manager.rs) |
| JS bridge | [dirplayer-js-api/index.js](../blob/main/dirplayer-js-api/index.js) |
| XTRl parser | [vm-rust/src/director/chunks/xtra_list.rs](../blob/main/vm-rust/src/director/chunks/xtra_list.rs) |
| Build script | [scripts/build-xtras.mjs](../blob/main/scripts/build-xtras.mjs) |
| Default registry | [public/xtra-registry.json](../blob/main/public/xtra-registry.json) |
| DevTools `dirplayer_*` globals | [src/vm/callbacks.ts](../blob/main/src/vm/callbacks.ts) |
| VMProvider entry | [src/components/VMProvider.tsx](../blob/main/src/components/VMProvider.tsx) |
| Polyfill entry | [polyfill/src/standalone.tsx](../blob/main/polyfill/src/standalone.tsx) |
| Extension entry | [extension/src/content-script.tsx](../blob/main/extension/src/content-script.tsx) |
| Extension manifest | [extension/manifest.json](../blob/main/extension/manifest.json) |
| E2E browser test stub | [vm-rust/tests/browser_templates/dirplayer-js-api.js](../blob/main/vm-rust/tests/browser_templates/dirplayer-js-api.js) |
| E2E browser HTML template | [vm-rust/tests/browser_templates/index.template.html](../blob/main/vm-rust/tests/browser_templates/index.template.html) |
| E2E browser runner script | [scripts/run-browser-tests.mjs](../blob/main/scripts/run-browser-tests.mjs) |
| Rust CI | [.github/workflows/rust.yml](../blob/main/.github/workflows/rust.yml) |
| E2E CI | [.github/workflows/e2e.yml](../blob/main/.github/workflows/e2e.yml) |

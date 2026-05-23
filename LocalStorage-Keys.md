DirPlayer writes a small number of values to the browser's `localStorage`. Some come from movie scripts (Lingo, Xtras), some from the developer UI (the React app at `npm start`). When the polyfill embeds DirPlayer in another page, only the runtime-side keys are touched — the developer UI is never loaded.

## Quick reference

| Key | Type | Writer | Loaded by polyfill / extension? |
|---|---|---|---|
| `dirplayer_pref_<name>` | string | Lingo `setPref` via [movie.rs](../blob/main/vm-rust/src/player/handlers/movie.rs) | **Yes** — written by movies regardless of host |
| `dirplayer_bobba_machine_id_seed` | base64 (32 random bytes) | BobbaXtra `Device_GetMachineId` in [bobba/mod.rs](../blob/main/vm-rust/src/player/xtra/bobba/mod.rs) | **Yes** — written by any Habbo Origins movie using BobbaXtra |
| `dirplayer_budapi_clipboard` | string | (read-only fallback for BudAPI `baPasteText` in [budapi/mod.rs](../blob/main/vm-rust/src/player/xtra/budapi/mod.rs)) | **Read** by movie if present; never written by DirPlayer |
| `breakpoints` | JSON array | Dev UI debugger ([vm/callbacks.ts](../blob/main/src/vm/callbacks.ts)) | No |
| `dirplayer_renderer_backend` | `"canvas"` \| `"webgl2"` | Dev UI Property Inspector ([RenderingOptions.tsx](../blob/main/src/views/PropertyInspector/RenderingOptions.tsx)) | No |
| `dirplayer_pfr_enabled` | `"true"` \| `"false"` | Dev UI Property Inspector | No |
| `recentMovies` | JSON array of URLs | Dev UI Load Movie screen ([LoadMovie/index.tsx](../blob/main/src/views/LoadMovie/index.tsx)) | No |
| `mcp:port` | port number as string | Dev UI MCP server config ([mcp/server.ts](../blob/main/src/mcp/server.ts)) | No |
| `mcp:enabled` | `"true"` \| `"false"` | Dev UI MCP server config | No |

## Set by Lingo movies (active in every embed)

These keys can be written by any loaded `.dcr` regardless of how DirPlayer is hosted — the developer UI, the polyfill on a third-party page, or the browser extension.

### `dirplayer_pref_<name>`

DirPlayer implements Director's `setPref(name, value)` / `getPref(name)` API by writing each preference to a separate localStorage key, namespaced by `dirplayer_pref_`. Names from Lingo come through verbatim — so `setPref("user.score", "1500")` writes the key `dirplayer_pref_user.score`.

```js
// Inspect from the browser console:
Object.keys(localStorage).filter(k => k.startsWith('dirplayer_pref_'))
```

The value is whatever string the movie passed. Director's classic Projector wrote these to a `.txt` file in the system prefs directory; DirPlayer's localStorage backing is per-origin and survives reloads but not browser-data clearing.

### `dirplayer_bobba_machine_id_seed`

BobbaXtra's `Device_GetMachineId` returns an opaque `BX1-XXXX-XXXX-XXXX-XXXX-XXXX` string used by Habbo Origins as a soft device fingerprint. To keep the value stable across sessions we persist a 32-byte random "seed" here (base64-encoded), then SHA-256 + CRC16 it into the final ID on every call.

Effect of clearing this key: BobbaXtra emits a new machine ID on the next call — the Origins server treats the browser as a different device.

### `dirplayer_budapi_clipboard` (read-only)

BudAPI's `baPasteText` reads from this key as a fallback because synchronous clipboard reads aren't available on the open web (`navigator.clipboard.readText` is async and gesture-gated). DirPlayer itself does **not** write to this key. If you want movies that call `baPasteText` to return a useful value, set it externally:

```js
localStorage.setItem('dirplayer_budapi_clipboard', 'pasteable text');
```

`baCopyText` does *not* mirror to this key (it asynchronously calls `navigator.clipboard.writeText` only). Round-tripping via `baCopyText` → `baPasteText` is therefore not symmetrical in the current implementation.

## Set only by the developer UI (`npm start`)

These keys are written by the React app at `localhost:3000`. The polyfill bundle does not include the React UI, so they're absent when DirPlayer is embedded elsewhere.

### `breakpoints`

JSON array of debugger breakpoint locations. Read on Studio reload to restore the user's saved breakpoints across sessions. Format matches the in-memory shape used by `VMProvider`.

### `dirplayer_renderer_backend`

Renderer pick from the Property Inspector → Rendering tab. Values: `"canvas"` (legacy 2D) or `"webgl2"` (GPU). Read on Studio mount in [`Stage/index.tsx`](../src/views/Stage/index.tsx).

### `dirplayer_pfr_enabled`

`"true"` / `"false"` toggle for PFR1 font-system rendering. When `"true"`, the dev UI initializes the PFR1 parser at startup.

### `recentMovies`

Recently loaded movies list shown on the Load Movie screen. Stored as JSON array of URL strings, capped at a small N. Cleared by the "Clear recent" button.

### `mcp:port`

Port for the in-browser MCP (Model Context Protocol) server. Loaded by `src/mcp/server.ts` when the user enables MCP from the dev UI.

### `mcp:enabled`

`"true"` if the user has enabled the MCP server in the dev UI. The server is opt-in and disabled by default.

## Inspecting what's stored

Open DevTools → Application → Local Storage → your origin, and look for entries with the prefixes above. Or from the console:

```js
// All DirPlayer-related keys
Object.fromEntries(
  Object.entries(localStorage).filter(([k]) =>
    k.startsWith('dirplayer_') ||
    k.startsWith('mcp:') ||
    k === 'breakpoints' ||
    k === 'recentMovies'
  )
)
```

## Reset / clear

DirPlayer never auto-purges its localStorage. To wipe everything it has stored:

```js
Object.keys(localStorage)
  .filter(k =>
    k.startsWith('dirplayer_') ||
    k.startsWith('mcp:') ||
    k === 'breakpoints' ||
    k === 'recentMovies'
  )
  .forEach(k => localStorage.removeItem(k));
```

The next load will start fresh — `dirplayer_bobba_machine_id_seed` will regenerate (yielding a new BX1- machine ID), the renderer choice reverts to default, and Lingo `getPref(...)` calls return `VOID` until something writes them again.

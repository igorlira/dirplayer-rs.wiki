dirplayer-rs exposes a handful of helper functions on `window` (and on the
`__vm` wasm module bridge) that you can call from the browser DevTools
console while a movie is loaded. They're useful for inspecting filmloop
internals, dumping Shockwave3D members, and downloading the Lingo trace log.

All commands run against the currently loaded movie — open the page, wait
for the movie to start, then open the console and call them.

## Where they're accessible

The commands are wired up by [src/vm/callbacks.ts](../../blob/main/src/vm/callbacks.ts)
and [src/components/VMProvider.tsx](../../blob/main/src/components/VMProvider.tsx) at
VM-init time, so they're available in **every context that mounts
`VMProvider`**:

| Context | Available? | How to open the console |
|---|---|---|
| **Dev environment** (`npm start`, the React app at [src/App.tsx](../../blob/main/src/App.tsx)) | ✅ | Browser DevTools (F12) |
| **Polyfill** (standalone bundle from [polyfill/src/core.tsx](../../blob/main/polyfill/src/core.tsx)) | ✅ | Browser DevTools (F12) on the host page |
| **Electron** (desktop app) | ✅ | View → Toggle DevTools, or Ctrl+Shift+I |
| **Chrome / Firefox extension** ([extension/src/content-script.tsx](../../blob/main/extension/src/content-script.tsx)) | ✅ | DevTools on the page where the extension is replacing Director content. The commands live on the **page's** `window`, not the extension's isolated world — so use the regular page console (the dropdown should say "top" / the page origin, not "Extension"). |

The commands below are read-only (with the exception of
`dirplayer_flashInstances`, which exposes mutable Ruffle player
references — read-only by convention, but you _can_ poke them) and
have no production-only guard. They're attached unconditionally during
VM init. Calling them on a page where dirplayer-rs hasn't initialised
yet (no movie loaded) will return `undefined` or throw.

---

## `listW3dMembers()`

Lists every Shockwave3D cast member in the currently loaded movie, with
the call you'd use to export each one.

**How to call:**
```js
listW3dMembers()
```

**What you get:**
A multi-line string printed to the console, e.g.:
```
castLib 19  member 27 "BallScene"  (call wasm.exportW3dObj(19, 27) to download)
castLib 19  member 28 "RoomScene"  (call wasm.exportW3dObj(19, 28) to download)
```
If no Shockwave3D members are present: `"No Shockwave3D members found."`

**Use it when:** you want to find the cast lib + member numbers of a 3D
scene before exporting it (`exportW3dObj` / `exportW3dRaw`).

---

## `exportW3dRaw(castLib, castMember)`

Downloads the **raw IFX/W3D binary** of a Shockwave3D cast member as a
`.w3d` file. The downloaded blob starts at the `IFX\0` magic inside the
member's XMED chunk — i.e. it's the unwrapped 3D scene container suitable
for opening in external W3D tools.

**How to call:**
```js
exportW3dRaw(19, 27)
```

**What it does:**
- Looks up the member at `(castLib, castMember)`
- Verifies it's a Shockwave3D member (silent no-op if not)
- Locates the `IFX\0` header inside the member's raw data
- Triggers a browser download named `member_<castLib>_<castMember>.w3d`

**Use it when:** you need the original binary for binary-diffing,
parser debugging, or feeding into another W3D tool.

---

## `exportW3dObj(castLib, castMember)`

Downloads a **ZIP** containing the parsed Shockwave3D scene as standard
3D formats:

| File | Format | Notes |
|---|---|---|
| `<name>.obj` | Wavefront OBJ | references the MTL below |
| `<name>.mtl` | Wavefront MTL | material library |
| `<name>.glb` | glTF 2.0 binary | self-contained scene |
| textures | PNG | one per texture image used by the scene |

Where `<name>` is the cast member's name (spaces replaced with `_`), or
`member_<castLib>_<castMember>` if the member is unnamed.

**How to call:**
```js
exportW3dObj(19, 27)
```

**What it does:**
- Looks up the member at `(castLib, castMember)`
- Logs an error to the console if it's not a Shockwave3D member or has
  no parsed scene
- Builds the OBJ + MTL + GLB payloads from `parsed_scene`
- Bundles them with the scene's texture images into a single ZIP
- Triggers a browser download named `<name>.zip`

**Use it when:** you want to inspect the parsed 3D scene in Blender,
viewer, or other DCC tool.

---

## `downloadTraceLog()`

Downloads whatever Lingo wrote to the movie's `traceLogFile` during the
current session as a plain text file.

**How to call:**
```js
downloadTraceLog()
```

**What it does:**
- Reads the in-memory trace log buffer dirplayer-rs accumulates whenever
  the movie sets `the traceLogFile`
- If the buffer is empty (no `traceLogFile` was set, or nothing was
  written), logs `No trace log available...` and exits
- Otherwise creates a Blob, derives the file name from the original
  trace path the movie set (e.g. `trace.log`), and triggers a browser
  download
- Logs `Downloaded trace log: <fileName> (N bytes)` on success

**Auto-hint on movie load:** when a movie finishes loading and a non-empty
trace log exists, the player prints
`Trace log available: <fileName> (N bytes) - call downloadTraceLog() to save`
to the console as a reminder.

**Browser vs. Electron behaviour:**

| Context | What `the traceLogFile = "..."` actually does |
|---|---|
| **Browser** (dev environment, polyfill, extension) | Writes are **buffered in memory** because the browser sandbox blocks direct filesystem access. The buffered content is what `downloadTraceLog()` reads. The path the movie set (e.g. `"C:\trace.log"`) is preserved only as the suggested *file name* for the download, not as a write target. |
| **Electron** (desktop app) | Writes go **straight to the filesystem** at the path the Lingo movie specified — Electron has system access, so the OS file at the given location is opened/appended in real time. You don't need to call `downloadTraceLog()`; the file is already on disk where the movie asked it to be. The in-memory buffer is still maintained alongside, so `downloadTraceLog()` works as a fallback if you want a copy. |

> **⚠ Browser-only caveat — `traceLogFile` + `traceScript` redirects all output**
>
> When Lingo sets both `the traceLogFile` and `the traceScript` in the
> browser, trace output is **redirected to the in-memory log buffer
> only** — it stops appearing in the message window / DevTools console.
> If you don't realise this you may think the movie has gone silent;
> call `downloadTraceLog()` (or watch the auto-hint on movie load) to
> see what's actually being written. Electron writes to the OS file
> directly *and* keeps console mirroring on.

**Use it when:** the movie has Lingo `put` / `trace` instrumentation
writing to `traceLogFile` and you want to inspect what was logged. In
Electron, also check the actual path the movie set — the OS file is
likely already there.

---

## `__vm.player_print_filmloop_sprites(castLib, castMember)`

Dumps every authored child sprite inside a filmloop member to the
console. Lingo can't reach a filmloop's child sprites directly
(`member.media` is opaque), so this exposes the parsed score state
dirplayer-rs already holds in memory. It resolves keyframes the same way
the renderer does (most-recent `frame_idx ≤ current_frame` per channel).

**How to call:**
```js
__vm.player_print_filmloop_sprites(2, 145)
```

> `__vm` is the wasm module exposed on `window` by `VMProvider.tsx` after
> init — the namespacing is intentional so this debug helper doesn't
> shadow user globals.

**What you get:**

A header line followed by per-channel sprite info, e.g.:
```
[filmloop-dump] member 2:145 'leftwall poster web' frame=20 init_data_entries=30 active_channels=1
[filmloop-raw]   f=0 ch=6 ink=9 blend=0 member=(2,140) 'leftwall_poster_web' size=59x64
[filmloop-raw]   f=1 ch=6 ink=9 blend=0 member=(2,140) 'leftwall_poster_web' size=59x64
... (one per init_data entry, capped at 80)
[filmloop-dump]   ch=1 ink=9 blend=0 member=(2,140) 'leftwall_poster_web' [Bitmap] bm=59x64 bd=8 obd=8 use_alpha=false pal=BuiltIn(SystemMac) pos=(231,156) size=59x64 flipH=false flipV=false fore/back=(255/0) color_flag=0 kf_frame=19
```

The `[filmloop-raw]` lines are an unfiltered view of every entry in
`channel_initialization_data` (so you can see channels that activate at
later frames, "reverse ink" companion sprites, etc.). The `[filmloop-dump]`
lines show only the channels that are *active at the current frame*,
with the resolved bitmap dimensions, bit-depth, palette, position, flip
flags, fore/back colours, and `color_flag`.

If a child is itself a filmloop, the helper recurses one level so you can
see the bitmaps inside.

**Use it when:**
- A filmloop renders incorrectly and you need to see the per-child ink,
  blend, palette, alpha, and member references
- You want to confirm which mask cast member ink=9 will resolve to
  (it's `cast_member + 1`)
- You're looking for "reverse ink" companion sprites in the raw dump

---

## `dirplayer_flashInstances`

The live per-sprite map of Flash (Ruffle) instances, exposed on `window`
by [src/services/flashPlayerManager.ts](../../blob/main/src/services/flashPlayerManager.ts)
during `initFlashBridge()`. Each entry pairs a sprite number with its
dedicated Ruffle player, the hidden DOM container, the captured canvas,
and the SWF source `(castLib, castMember)`.

**How to call:**
```js
dirplayer_flashInstances              // the Map
[...dirplayer_flashInstances.keys()]  // list of sprite keys
dirplayer_flashInstances.get("17")    // inspect sprite 17's instance
```

**What you get:**
A `Map<string, FlashInstance>` keyed by the sprite-number string. Each
`FlashInstance` carries:

| Field | Type | Meaning |
|---|---|---|
| `spriteNum` | number | Director sprite channel hosting this Flash |
| `castLib` / `castMember` | number | Source SWF cast member (diagnostics + cleanup) |
| `rufflePlayer` | element | Ruffle's `<player>` element (or stub in extension bridge mode) |
| `bridgeId` | string \| null | Set when this instance is driven by the main-world bridge (extension) instead of directly |
| `container` | `HTMLDivElement` | The hidden DOM div we hosted Ruffle inside |
| `canvas` | `HTMLCanvasElement` \| null | The internal canvas Ruffle renders to, once init'd |
| `width` / `height` | number | Initial sprite-rect dimensions used at load time |
| `animFrameId` | number \| null | RAF id of the frame-capture loop |
| `ready` | boolean | `false` until SWF init + 3s AS-init wait + queue-replay finish; queued ops wait for this |
| `pausedAtStart` | boolean | Mirrors Director's `the pausedAtStart of member` |

**Use it when:**
- A Flash sprite isn't rendering — check if its instance exists and
  has a `canvas` set
- Verifying that multiple sprites sharing one Flash member each got
  their own player (per-sprite refactor confirmation)
- Inspecting `.rufflePlayer` directly to call `GetVariable`,
  `CallFunction`, `IsPlaying`, etc. from DevTools without going
  through dirplayer's Lingo bridge

**Use cases (from DevTools):**
```js
// Compare playheads of three sprites sharing one Flash member
[10,11,12].forEach(n => {
  const inst = dirplayer_flashInstances.get(String(n));
  console.log(`sprite ${n}: _currentframe=${inst?.rufflePlayer.GetVariable('/:_currentframe')}`);
});

// Force a frame on an already-playing instance
dirplayer_flashInstances.get("17").rufflePlayer.GotoFrame(21, true);
```

---

## Notes

- These commands are **dev-only**: they're attached to `window` /
  `window.__vm` in [src/vm/callbacks.ts](../../blob/main/src/vm/callbacks.ts) and
  [src/components/VMProvider.tsx](../../blob/main/src/components/VMProvider.tsx)
  during VM initialisation. They are not part of the public Lingo /
  scripting API.
- Commands marked read-only don't mutate movie state.
  `dirplayer_flashInstances` exposes Ruffle player references that
  _can_ be mutated from the console (e.g. calling `GotoFrame` on a
  player) — handy for debugging, but not part of the supported API.
- For Shockwave3D commands, the member must already be parsed (i.e. the
  movie has touched it at least once). `exportW3dObj` will print an
  error if `parsed_scene` is missing.
- For page-level configuration of the polyfill (Flash socket proxy,
  fetch rewrites, click-to-play, manual init), see the
  **[Polyfill / Embedding](../Polyfill---Embedding)** wiki page.
